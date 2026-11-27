# ECS Autoscaling — target tracking

Prefer **target tracking** over hand-tuned step scaling. You state the target
("keep CPU at 60%", "keep ~100 messages per task"), AWS creates and manages the
CloudWatch alarms for both scale-out and scale-in.

## Scalable target

```hcl
resource "aws_appautoscaling_target" "orders_api" {
  service_namespace  = "ecs"
  scalable_dimension = "ecs:service:DesiredCount"
  resource_id        = "service/${var.cluster_name}/${aws_ecs_service.orders_api.name}"
  min_capacity       = local.env.is_prod ? 2 : 1
  max_capacity       = local.env.is_prod ? 6 : 2
}
```

Pair with `lifecycle { ignore_changes = [desired_count] }` on the service, otherwise every
`terraform apply` resets the count that autoscaling chose.

## API: CPU target tracking

```hcl
resource "aws_appautoscaling_policy" "orders_api_cpu" {
  name               = "orders-api-cpu-${terraform.workspace}"
  policy_type        = "TargetTrackingScaling"
  service_namespace  = aws_appautoscaling_target.orders_api.service_namespace
  scalable_dimension = aws_appautoscaling_target.orders_api.scalable_dimension
  resource_id        = aws_appautoscaling_target.orders_api.resource_id

  target_tracking_scaling_policy_configuration {
    target_value       = 60
    scale_in_cooldown  = 300   # scale in slowly
    scale_out_cooldown = 60    # scale out quickly
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}
```

Add a second policy on `ECSServiceAverageMemoryUtilization` for memory-bound services, or
`ALBRequestCountPerTarget` when behind an ALB. With several policies, ECS scales out if
**any** asks and scales in only when **all** agree.

## Worker: SQS backlog per task

CPU is a poor signal for queue consumers that mostly wait on I/O. Scale on
"messages visible ÷ running tasks" using metric math:

```hcl
resource "aws_appautoscaling_policy" "orders_worker_backlog" {
  name               = "orders-worker-backlog-${terraform.workspace}"
  policy_type        = "TargetTrackingScaling"
  service_namespace  = aws_appautoscaling_target.orders_worker.service_namespace
  scalable_dimension = aws_appautoscaling_target.orders_worker.scalable_dimension
  resource_id        = aws_appautoscaling_target.orders_worker.resource_id

  target_tracking_scaling_policy_configuration {
    target_value       = 100            # acceptable messages per task
    scale_in_cooldown  = 300
    scale_out_cooldown = 60

    customized_metric_specification {
      metrics {
        id          = "visible"
        return_data = false
        metric_stat {
          stat = "Sum"
          metric {
            namespace   = "AWS/SQS"
            metric_name = "ApproximateNumberOfMessagesVisible"
            dimensions {
              name  = "QueueName"
              value = var.orders_queue_name
            }
          }
        }
      }
      metrics {
        id          = "tasks"
        return_data = false
        metric_stat {
          stat = "Average"
          metric {
            namespace   = "ECS/ContainerInsights"
            metric_name = "RunningTaskCount"
            dimensions {
              name  = "ClusterName"
              value = var.cluster_name
            }
            dimensions {
              name  = "ServiceName"
              value = aws_ecs_service.orders_worker.name
            }
          }
        }
      }
      metrics {
        id          = "backlog_per_task"
        expression  = "visible / IF(tasks > 0, tasks, 1)"
        label       = "Backlog per task"
        return_data = true
      }
    }
  }
}
```

`RunningTaskCount` requires Container Insights on the cluster. Choose `target_value` as
"seconds of acceptable latency × messages one task processes per second".

## Scale to zero (non-prod workers)

Target tracking cannot go below `min_capacity = 1` gracefully on an empty queue. For
dev/staging workers that may idle, either keep `min_capacity = 1` with the smallest size, or
use scheduled actions to stop the service outside working hours:

```hcl
resource "aws_appautoscaling_scheduled_action" "orders_worker_night" {
  count              = local.env.is_prod ? 0 : 1
  name               = "orders-worker-night"
  service_namespace  = aws_appautoscaling_target.orders_worker.service_namespace
  scalable_dimension = aws_appautoscaling_target.orders_worker.scalable_dimension
  resource_id        = aws_appautoscaling_target.orders_worker.resource_id
  schedule           = "cron(0 23 ? * MON-FRI *)"
  timezone           = "UTC"
  scalable_target_action {
    min_capacity = 0
    max_capacity = 0
  }
}
```

Pair it with a morning action that restores the normal min/max.

## Checklist

- [ ] Every production service has a scalable target and at least one policy
- [ ] API: CPU (and/or request count); worker: backlog per task
- [ ] Scale-out cooldown shorter than scale-in cooldown
- [ ] `max_capacity` respects downstream limits (DB connections, third-party rate limits)
- [ ] No commented-out scaling blocks left in the code
