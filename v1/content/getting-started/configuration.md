---
title: "Configuration"
weight: 6
chapter: false
---

ThingsDB can start with a [configuration file](https://github.com/thingsdb/ThingsDB/blob/main/thingsdb.example.conf) and/or with environment variables. However be aware that the environment variables will overwrite the configuration file settings if both apply to the same setting.

Variable | Default | Description
-------- | ------- | -----------
`THINGSDB_ANO_CACHE_SIZE` | `100` | Per-collection cache size used for anonymous types. A value of `0` disables the [anonymous type](../../data-types/anomyous) cache.
`THINGSDB_BIND_CLIENT_ADDR` | `127.0.0.1` | Bind client connections to this address. Accepts both IPv4 addresses (like `0.0.0.0`) and IPv6 addresses (like `::`).
`THINGSDB_BIND_NODE_ADDR` | `127.0.0.1` | Bind node connections to this address. Accepts both IPv4 addresses (like `0.0.0.0`) and IPv6 addresses (like `::`).
`THINGSDB_CACHE_EXPIRATION_TIME` | `900` | Cached queries not used within this expiration time *(in seconds)* are removed from the cache while the node is in *away* mode. A value of `0` disables the query cache.
`THINGSDB_GCLOUD_KEY_FILE` | *disabled* | Service authentication file *(e.g., `service_account.json`)* used for creating backups in Google Cloud Storage. Support is disabled if not configured. Note that `gcloud` must be installed to use this service.
`THINGSDB_HTTP_API_PORT` | *disabled* | TCP port for listening to HTTP API calls *(`9210` is commonly used when enabled)*.
`THINGSDB_HTTP_STATUS_PORT` | *disabled* | TCP port for listening to health and readiness checks *(`8080` is commonly used when enabled)*.
`THINGSDB_IP_SUPPORT` | `ALL` | Listen on IPv4 (`IPV4ONLY`), IPv6 (`IPV6ONLY`), or both (`ALL`) addresses.
`THINGSDB_LISTEN_CLIENT_PORT` | `9200` | TCP port for client socket connections.
`THINGSDB_LISTEN_NODE_PORT` | `9220` | TCP port for node connections.
`THINGSDB_MAXLEN_QUERY_CACHE` | `1500` | Queries longer than this maximum length will not be cached unless caching is disabled *(see `THINGSDB_CACHE_EXPIRATION_TIME`)*. A value of `0` means no limit, which is useful for integration testing when setting up collections via a test script.
`THINGSDB_MODULES_PATH` | *depends* | Path where ThingsDB modules are stored. Defaults to `/usr/lib/thingsdb-modules` for *root* and `~/.thingsdb-modules/` for a normal user.
`THINGSDB_NODE_NAME` | *hostname* | Name under which ThingsDB publishes itself to other nodes.
`THINGSDB_PIPE_CLIENT_NAME` | *disabled* | Named pipe for client connections. Disabled if not configured.
`THINGSDB_PYTHON_INTERPRETER` | `python` | Interpreter used for running `*.py` module files *(may also be an absolute path like `/usr/bin/python`)*. Logs an *informational message* if not found when starting ThingsDB.
`THINGSDB_QUERY_DURATION_ERROR` | *disabled* | Log an error message when a query takes longer than X second(s) *(accepts a floating-point value like `1.5`)*.
`THINGSDB_QUERY_DURATION_WARN` | *disabled* | Log a warning message when a query takes longer than X second(s) *(accepts a floating-point value like `1.5`)*.
`THINGSDB_RESULT_SIZE_LIMIT` | `20971520` *(20 MiB)* | Maximum packed data size in bytes when packing properties for a thing. If exceeded, packing stops and a [`RESULT_TOO_LARGE`](../../errors/#internal-errors) error is returned. Used to prevent excessive payloads, typically when a high `deep` value is used.
`THINGSDB_SHUTDOWN_PERIOD` | `6` | Grace period in seconds before shutting down, allowing clients to reconnect to another node. *Note: Only used in multi-node setups.*
`THINGSDB_STORAGE_PATH` | *depends* | Directory where ThingsDB stores data. Defaults to `/var/lib/thingsdb/` for *root* and `~/.thingsdb/` for a normal user.
`THINGSDB_THRESHOLD_FULL_STORAGE` | `1000` | Number of events required before initiating a full database store.
`THINGSDB_THRESHOLD_QUERY_CACHE` | `1` | Queries with a length equal to or greater than this threshold are cached by the node *(unless caching is disabled; see `THINGSDB_CACHE_EXPIRATION_TIME`)*. By default, all non-empty queries are cached.
`THINGSDB_WS_PORT` | *disabled* | [WebSocket](../../connect/websocket) port *(`9270` is commonly used when enabled)*.
`THINGSDB_WS_KEY_FILE` | *none* | Path to the private key file *(required for [Secure WebSockets](../../connect/websocket/#secure-websockets))*.
`THINGSDB_WS_CERT_FILE` | *none* | Path to the certificate file *(required for [Secure WebSockets](../../connect/websocket/#secure-websockets))*.
`THINGSDB_ZONE` | `0` | Start the node in this [zone](../../overview/dictionary) number. Zones are used for forwarding queries while in *away* mode.

Additionally, the environment variable `THINGSDB_INIT`, `THINGSDB_SECRET`, `THINGSDB_DEPLOY` and `THINGSDB_AUTO_REBUILD` can be used to replace command line arguments which is [documented here](../start-up-node/#flags-as-environment-variable).
