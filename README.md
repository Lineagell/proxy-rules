# muse-clash-rules

Clash / Mihomo rule-set for Muse (Meta) domains, so Muse traffic goes through your proxy.

## Usage

```yaml
rule-providers:
  muse:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/Lineagell/muse-clash-rules/main/muse.yaml"
    path: ./ruleset/muse.yaml
    interval: 86400

rules:
  - RULE-SET,muse,PROXY
```

Replace `PROXY` with your proxy group name, and put the `RULE-SET` line before `GEOIP,CN,DIRECT` and `MATCH`.

`muse.list` is the same rules in plain-text format for Shadowrocket / Surge.
