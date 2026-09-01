# MeowEco Economy Wiki

Current documentation: `26.10.0`

MeowEco is a multi-currency economy plugin for Paper servers. Choose a language below to open the complete server-owner guide.

## Choose Your Language

| English | 简体中文 |
| --- | --- |
| [Open the English guide](WIKI_EN) | [打开中文使用指南](WIKI_CN) |

Every language page contains a switch at the top, and the Wiki sidebar remains available while browsing.

## Quick Start

1. Run Paper `26.1.x` or `26.2` on Java `25`.
2. Put the MeowEco JAR in `plugins/` and start the server once.
3. Edit `plugins/MeowEco/config.yml`.
4. Run `/meco reload` after changing currencies, rates, tax rules, or language.
5. Verify the installation with `/meco bal` and `/meco debug currencies`.

中文服切换语言：

```yaml
messages:
  language: "zh_CN"
```

保存后执行 `/meco reload`。

## What The Guides Cover

- Installation and first-run verification
- English and Chinese language switching
- SQLite and MySQL setup
- Currency, precision, transfer-tax, exchange-rate, and rich-tax configuration
- Player and administrator commands
- Permissions
- Migration from Vault economies, EssentialsX userdata, and CSV
- Transaction audit history and CSV exports
- Vault, PlaceholderAPI, and TrMenu integration
- Developer API usage
- Backups, upgrades, operations, and troubleshooting

## Project Links

- [Download on Modrinth](https://modrinth.com/plugin/meoweco)
- [Source code](https://github.com/xiaoyiluck666/MeowEco)
- [Releases](https://github.com/xiaoyiluck666/MeowEco/releases)
- [Issue tracker](https://github.com/xiaoyiluck666/MeowEco/issues)
