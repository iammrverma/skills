# iammrverma's Claude Code plugins

A marketplace of Claude Code plugins. Add it once, then install any plugin from it.

```
/plugin marketplace add iammrverma/skills
```

## Plugins

| Plugin | What it does | Install |
|--------|--------------|---------|
| [ui-refresh](https://github.com/iammrverma/ui-refresh) | Restyles an existing app's UI: shows your own screens in four styles side by side, then applies the one you pick. | `/plugin install ui-refresh@iammrverma` |

## Adding a plugin

Each plugin lives in its own repo. To list one here, add an entry to
`.claude-plugin/marketplace.json`:

```json
{
  "name": "<plugin>",
  "source": { "source": "github", "repo": "iammrverma/<plugin>" },
  "description": "...",
  "version": "1.0.0"
}
```

Users pick up new plugins by updating the marketplace from the `/plugin` menu.
