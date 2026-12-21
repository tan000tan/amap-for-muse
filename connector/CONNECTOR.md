# Amap（高德地图）

- `custom.amap` connects Muse to the official Amap Maps MCP server at `https://mcp.amap.com/mcp` over Streamable HTTP. It authenticates with the user's Amap Web Service key, registered as an `api_key` credential, and calls only `mcp.amap.com`.

- The helper is `connector/bin/client.py`. It speaks MCP JSON-RPC, attaches the key as the `key` query parameter through the credential surrogate, and exposes `list-tools` and `call-tool` commands.


- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect:

```json
{
  "provider": "amap",
  "auth_scheme": "api_key",
  "placement": "query_param:key",
  "api_hosts": ["mcp.amap.com"]
}
```

- Prove access with a harmless read before relying on it in a new conversation. Write the arguments as one JSON object in a workspace file, with no credential in the file:

```text
python3 connector/bin/client.py list-tools
python3 connector/bin/client.py call-tool --name maps_weather --arguments-file <path-to-json>
```

- Verified on 2026-12-21. `list-tools` returned 15 tools with no further cursor, and `maps_weather` for 天津 returned a four-day forecast with `isError` false.

## Credentials

- The registered connection holds the credential. The helper imports `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns a surrogate and places it in the `key` query parameter. Muse swaps in the real key only on an approved request to `mcp.amap.com`.

- Never put the key in this doc, the helper, a command argument, an environment variable or a log. Never ask the user to paste it in chat or screenshot it.

- Keep redirects disabled on authenticated requests. The helper already does this and retries nothing.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement matches.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`. A likely cause is a key created for the wrong service platform. It must be Web服务, not Android, iOS or Web端(JS API).

## Operations

- Run `list-tools` to refresh the tool list and input schemas before using a tool whose inputs are not recorded here. A tool the server adds later stays blocked until its exact name is reviewed and added to `ALLOWED_TOOLS` in the helper.

- Call a tool with its arguments in a JSON file:

```text
python3 connector/bin/client.py call-tool --name <tool> --arguments-file <path-to-json>
```

- The result is MCP JSON. Read the text inside `content`, which is usually a JSON string. The helper exits with status 1 when the result carries `isError`.

- Allowed tools and their required inputs, from the verified `list-tools` output on 2026-12-21. `maps_weather`, `maps_geo`, `maps_direction_transit_integrated`, `maps_direction_driving` and `maps_around_search` have been run successfully. The rest are untested:

- `maps_weather` takes `city`. It returns forecast entries with date, day and night weather, temperatures and wind.

- `maps_geo` takes `address`, with optional `city`. It converts an address to coordinates.

- `maps_regeocode` takes `location` as longitude,latitude. It converts coordinates to an address.

- `maps_ip_location` takes `ip`. It returns the province, city and adcode for an IP address.

- `maps_text_search` takes `keywords`, with optional `city` and `citylimit`. It searches POIs by keyword and returns POI ids for `maps_search_detail`.

- `maps_around_search` takes `keywords` and `location`, with optional `radius` and `strategy`. It searches POIs around a coordinate.

- `maps_search_detail` takes `id` from a search result. It returns POI details such as address, business area and type.

- `maps_direction_walking`, `maps_direction_bicycling` and `maps_direction_driving` take `origin` and `destination` as longitude,latitude. They return distance, duration and route steps.

- `maps_direction_transit_integrated` takes `origin`, `destination`, `city` and `cityd`. It returns public transit options, and cross-city trips need both cities.

- `maps_distance` takes `origins` and `destination`, with optional `type`. It returns distance and duration.

- `maps_schema_personal_map` takes `orgName` and `lineList`. It returns a link that imports an itinerary into the Amap app as a personal map.

- `maps_schema_navi` takes `lon` and `lat`. It returns a link that opens navigation in the Amap app.

- `maps_schema_take_taxi` takes `dlon`, `dlat` and `dname`, with optional `slon`, `slat` and `sname`. It returns a link that opens taxi hailing in the Amap app. It does not place or pay for an order.

- Coordinates are Amap GCJ-02 coordinates, and coverage is mainly mainland China.

## Recover from errors

- An HTTP error or JSON-RPC error means the operation was not replayed. Read the error, fix the cause, and only then call again.

- A tool result with `isError` true is a tool-level failure, often bad arguments or a quota or key problem. Check the arguments against the schema from `list-tools` before retrying.

- Every operation here reads data or generates a link. None of them changes account data, so a retry after a transport failure is safe once the cause is fixed.

## Limits

- This is a developer API key, not a login to the user's Amap account. It cannot read the user's favorites, history or saved places.

- It does not know the user's live phone location. Ask for a starting point or a shared location before around searches and route planning.

- Taxi and navigation tools only generate app links. They do not order, pay or start navigation by themselves.

- Calls consume the quota on the user's Amap developer account.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
