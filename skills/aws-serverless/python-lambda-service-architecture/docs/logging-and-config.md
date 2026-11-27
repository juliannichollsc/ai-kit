# Logging and Configuration

## Config resolver: batch, cache with TTL, raise

```python
# util.py
import os
import time
import boto3

_TTL_SECONDS = int(os.environ.get("CONFIG_TTL_SECONDS", "300"))
_cache: dict[str, tuple[str, float]] = {}      # env_name -> (value, fetched_at)
_ssm = boto3.client("ssm")


class ConfigError(RuntimeError):
    pass


def _ssm_env_names() -> list[str]:
    return [k for k in os.environ if k.endswith("_SSM")]


def preload(env_names: list[str] | None = None) -> None:
    """Fetch all *_SSM parameters in batches of 10 (GetParameters limit)."""
    names = env_names or _ssm_env_names()
    path_to_env = {os.environ[n]: n for n in names if os.environ.get(n)}
    paths = list(path_to_env)
    now = time.monotonic()
    for i in range(0, len(paths), 10):
        resp = _ssm.get_parameters(Names=paths[i:i + 10], WithDecryption=True)
        if resp.get("InvalidParameters"):
            raise ConfigError(f"Missing SSM parameters: {resp['InvalidParameters']}")
        for p in resp["Parameters"]:
            _cache[path_to_env[p["Name"]]] = (p["Value"], now)


def get_config(env_name: str, default: str | None = None) -> str:
    cached = _cache.get(env_name)
    if cached and time.monotonic() - cached[1] < _TTL_SECONDS:
        return cached[0]
    if not os.environ.get(env_name):
        if default is not None:
            return default
        raise ConfigError(f"Environment variable {env_name} is not set")
    preload([env_name])
    return _cache[env_name][0]


def set_local_config(values: dict[str, str]) -> None:
    """Local runs and tests: inject values so no AWS call is made."""
    _cache.update({k: (v, float("inf")) for k, v in values.items()})   # never expires
```

Notes:

- `InvalidParameters` lists paths that do not exist — surface them at cold start
  instead of failing deep inside business code.
- TTL lets a rotated password take effect without redeploying. On an auth error
  from the database, clear the cache entry and rebuild the engine once.
- The AWS Parameters and Secrets Lambda Extension is an alternative: local HTTP
  cache with TTL, no code-level caching needed.
- Values are never logged. Log the **path** when something is missing.

## Structured JSON logger

```python
# config/logger_setup.py
import json
import logging
from datetime import datetime, timezone

SERVICE = "orders"
COMPONENT = "orders-ingest"


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        entry = {
            "timestamp": datetime.now(timezone.utc).isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "service": SERVICE,
            "component": COMPONENT,
            "message": record.getMessage(),
        }
        for key in ("correlation_id", "details"):
            if hasattr(record, key):
                entry[key] = getattr(record, key)
        if record.exc_info:
            entry["exception"] = self.formatException(record.exc_info)
        return json.dumps(entry, default=str)     # Decimal, datetime, UUID


logger = logging.getLogger(f"{SERVICE}.{COMPONENT}")
logger.handlers.clear()                          # avoid duplicates on warm re-import
logger.propagate = False                         # Lambda's root handler would double-log
logger.setLevel(logging.INFO)
_handler = logging.StreamHandler()
_handler.setFormatter(JsonFormatter())
logger.addHandler(_handler)
```

Usage:

```python
logger.info("order upserted", extra={"correlation_id": cid,
                                      "details": {"order_ref": ref, "status": status}})
logger.exception("order failed", extra={"correlation_id": cid})
```

Rules:

- `correlation_id` = `context.aws_request_id` at the top; switch to a business
  key (order reference, S3 key) when processing a specific item.
- Message is a stable, searchable phrase; variables go in `details`. Avoid
  f-strings in the message — they break log grouping and metric filters.
- Use `logger.exception` inside `except` to capture the stack trace.
- No `print()`: it bypasses level filtering and the JSON shape.
- Never log full payloads that may contain personal data; log identifiers.
- Log level from an env var (`LOG_LEVEL`) so debug can be enabled without code
  changes. Powertools for AWS Lambda (Python) is a solid off-the-shelf option
  that implements all of the above plus metrics and tracing.

## Summary log per invocation

End every invocation with one line that operators can chart:

```python
logger.info("batch summary", extra={"correlation_id": cid, "details": {
    "received": len(records), "ok": ok, "failed": len(failures), "skipped": skipped}})
```

A CloudWatch metric filter on `$.details.failed > 0` gives an alarm without
custom metrics code.

## Local runner

```python
# run_local.py
import json
import sys
from pathlib import Path

from dotenv import dotenv_values

import util

cfg = dotenv_values(".env")                       # local, git-ignored
util.set_local_config({
    "DB_HOST_SSM": cfg["DB_HOST"],
    "DB_USER_SSM": cfg["DB_USER"],
    "DB_PASSWORD_SSM": cfg["DB_PASSWORD"],
    "DB_NAME_SSM": cfg["DB_NAME"],
})

from lambda_function import lambda_handler        # import AFTER config injection


class FakeContext:
    aws_request_id = "local-run"
    def get_remaining_time_in_millis(self) -> int:
        return 300_000


event_file = Path(sys.argv[1] if len(sys.argv) > 1 else "events/sqs-sample.json")
print(json.dumps(lambda_handler(json.loads(event_file.read_text()), FakeContext()),
                 indent=2, default=str))
```

- The real handler runs unchanged; only configuration is substituted.
- Sample events live in `events/` and contain fake data only.
- Ship a `.env.template` with variable names and no values; `.env` is git-ignored.
- Destructive local flags (reset tables) must refuse to run unless the host is
  `localhost` / a container.
