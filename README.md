# proxy-rules

Rule-sets for Clash / Mihomo and Shadowrocket / Surge, maintained for personal use.

| Rule-set | Clash / Mihomo | Shadowrocket / Surge | Purpose |
|---|---|---|---|
| Muse | `muse.yaml` | `muse.list` | Route Muse (Meta) traffic through your proxy |
| Apple AI | `apple-ai.yaml` | `apple-ai.list` | Apple Intelligence / Siri / Relay domains; route to a supported-region proxy (e.g. US node) |

## Clash / Mihomo

```yaml
rule-providers:
  muse:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Lineagell/proxy-rules/main/muse.yaml"
    path: ./ruleset/muse.yaml
    interval: 86400
  apple-ai:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Lineagell/proxy-rules/main/apple-ai.yaml"
    path: ./ruleset/apple-ai.yaml
    interval: 86400

rules:
  - RULE-SET,muse,PROXY
  - RULE-SET,apple-ai,US
```

Replace `PROXY` / `US` with your proxy group names, and put the `RULE-SET` lines before `GEOIP,CN,DIRECT` and `MATCH`.

## Shadowrocket / Surge

Add to the `[Rule]` section, before `GEOIP,CN,DIRECT` and `FINAL`:

```
RULE-SET,https://raw.githubusercontent.com/Lineagell/proxy-rules/main/muse.list,PROXY
RULE-SET,https://raw.githubusercontent.com/Lineagell/proxy-rules/main/apple-ai.list,US
```

## Sources

- `apple-ai` is synced from [RocM301/Apple-Rule](https://github.com/RocM301/Apple-Rule) (`Apple AI-New`), with `DOMAIN,guzzoni.apple.com` kept first. Checked weekly for upstream updates.
