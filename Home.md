Welcome to the timeseries wiki!

# Application parts (TODO)

## Server
This part handles, stores and serves timeseries. This is a simple `erlang` application, called `timeseries`.

### HTTP / WebSocket endpoints
- `/info`
- `/save/:token` and `/load/:token` streaming (WebSocket) endpoints
- `/upload/:token` (not implmented) and `/download/:token` endpoints

### motion storage
- in-memory
- file

## CLI (WIP - not implmented)

## Client

TODO

# Use cases (server)

## Info
```
+-------------+ "http://<server>/info"                       +--------+
| HTTP client |<---------------------------------------------| Server |
+-------------+                                              +--------+
```

## Save motion

### WebSocket
```
+-----------+ "ws://<server>/save/:token"                  +--------+
| WS client |<------------------------------------------->>| Server |
+-----------+                                              +--------+
```

### HTTP (WIP - not implmented)
```
+-------------+ "http://<server>/upload/:token"              +--------+
| HTTP client |--------------------------------------------->| Server |
+-------------+                                              +--------+
```

## Load motion

### WebSocket
```
+-----------+ "ws://<server>/load/:token"                  +--------+
| WS client |<<------------------------------------------->| Server |
+-----------+                                              +--------+
```

### HTTP
```
+-------------+ "http://<server>/download/:token"          +--------+
| HTTP client |<-------------------------------------------| Server |
+-------------+                                            +--------+
```

### CLI (WIP - not implmented)
```
+-----+ "timeseries-cli save -f <motion>"          +--------+
| CLI |<-------------------------------------------| Server |
+-----+                                            +--------+
```