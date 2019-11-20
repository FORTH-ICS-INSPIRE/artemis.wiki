**UNDER CONSTRUCTION**

# Building a custom tap
Indicative skeleton for a `custom_taps.py`:
```
import argparse
import json
import os
import time
from copy import deepcopy

import pytricia
import redis
from kombu import Connection
from kombu import Exchange
from kombu import Producer
from utils import get_ip_version
from utils import get_logger
from utils import key_generator
from utils import load_json
from utils import mformat_validator
from utils import normalize_msg_path
from utils import ping_redis
from utils import RABBITMQ_URI
from utils import REDIS_HOST
from utils import REDIS_PORT

...
log = get_logger()
redis = redis.Redis(host=REDIS_HOST, port=REDIS_PORT)
...

def parse_custom_tap(connection, prefixes_file):
    exchange = Exchange("bgp-update", channel=connection, type="direct", durable=False)
    exchange.declare()

    prefixes = load_json(prefixes_file)
    assert prefixes is not None
    prefix_tree = {"v4": pytricia.PyTricia(32), "v6": pytricia.PyTricia(128)}
    for prefix in prefixes:
        ip_version = get_ip_version(prefix)
        prefix_tree[ip_version].insert(prefix, "")

    validator = mformat_validator()
    with Producer(connection) as producer:
       ...

...
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="My Custom Monitor/Tap")
    parser.add_argument(
        "-p",
        "--prefixes",
        type=str,
        dest="prefixes_file",
        default=None,
        help="Prefix(es) to be monitored (json file with prefix list)",
    )

    args = parser.parse_args()
    ping_redis(redis)

    try:
        with Connection(RABBITMQ_URI) as connection:
            parse_custom_tap(connection, args.prefixes_file)
    except Exception:
        log.exception("exception")
    except KeyboardInterrupt:
        pass
```