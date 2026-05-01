# Renovate Configs

This is our repository for global [Renovate Bot](https://docs.renovatebot.com/) configs.

## Docs

Renovate Docs: <https://docs.renovatebot.com/>

## Configs

### [default.json](default.json)

This is our global default config.

It

- uses the recommended Renovate config
- sets @cosmadora as assignees
- sets the ~dependencies label to merge requests and dependency dashboards (soon)

to use it, create the following file in your GitHub repo:

```plain
renovate.json
```

with the following content

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": ["local>lila-network/renovate-configs:default"],
    "description": "lila.network default config"
}
```
