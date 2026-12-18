## Data Router Service - Telemetry: Send Events

EOS telemetry endpoint. Used by two clients:

- the launcher exe (`epic_dev` + `/telemetry/data`, sink `telemetry::sinks::eos_datarouter`, gated by `telemetry-eos-datarouter-sample-rate`)
- the social overlay web app (`AppID=egs-launcher-social`, batched every 2000 ms)

URL: https://api.epicgames.dev/telemetry/data \
Method: POST \
Auth Required: Yes (Bearer EOS client token; the overlay gets it from `window.ue.social.getclienttoken`)

## Headers
`Content-Type`: application/json <br/>
`Authorization`: Bearer token <br/>
`x-routing-x-epic-operational`: true (social overlay) <br/>

## Query Parameters
`AppID`: e.g. `egs-launcher-social` <br/>
`AppVersion`: Build hash, e.g. `48a8a998c785c6c7358b56ddc82474ca23ae565f` <br/>
`AppEnvironment`: `prod` <br/>
`UploadType`: `eteventstream` <br/>
`SessionID`: Optional <br/>
`UserID`: Optional, account id <br/>

## Body
```json
{
  "Events": [
    {}
  ]
}
```

The overlay sends `{ Events: [...] }` with `referrerPolicy: no-referrer` (and `keepalive` on unload). The exe's EOS sink logs `EOS Data Router batch sent` / `batch rejected` and uses this query set:

`SessionID`: Launcher session id <br/>
`AppID`: `UnrealEngineLauncher.Release` (prod), `UnrealEngineLauncher_GD.Release` (gamedev / ci), `.Dev` instead of `.Release` on non-release builds (unchanged in 0.137, `eglv2_lib::telemetry::sinks::eos_datarouter::eos_app_id`) <br/>
`AppVersion`: Launcher version, e.g. `0.95.1+ge288862` <br/>
`UserID`: Account id <br/>
`AppEnvironment`: `datacollector-binary` (fixed) up to 0.115. 0.137 no longer has that string; `eos_app_environment` sends `Prod` when the environment name is exactly `prod` and `GameDev` for anything else (`gamedev`, `ci`) <br/>
`UploadType`: `eteventstream` <br/>
