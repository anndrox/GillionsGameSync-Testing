# Gillions Game Sync Testing

This is the feed for early builds of Gillions Game Sync, a Dalamud plugin that connects your FINAL FANTASY XIV character to [Gillions](https://gillions.app). Use Stable for everyday play.

## What it shares

Sharing is optional, and you can try the plugin window without pairing. Testing pairs only with the Gillions TEST site, for testers with approved access, and you choose what it shares in Game Sync settings there. The [privacy page](https://github.com/anndrox/GillionsGameSync/blob/main/docs/privacy.md) says what the plugin reads, sends and keeps and how to switch it off; [what only the Testing version does](https://github.com/anndrox/GillionsGameSync/blob/main/docs/privacy.md#the-testing-version) has its own section.

## Install

In Dalamud, go to **Settings > Experimental > Custom Plugin Repositories**. Add the URL for your channel and save. Then open the plugin installer and install the matching plugin.

### Testing (early builds)

Disable Stable and any development copies first. Install **Gillions Game Sync Testing** and open `/gillionssynctest` in game. Keep your Stable settings and pairing. See the [Testing guide](docs/testing-guide.md#install) if you already use an older Testing feed.

```text
https://raw.githubusercontent.com/anndrox/GillionsGameSync-Testing/main/data/GillionsGameSyncTesting.json
```

### Stable

Install **Gillions Game Sync** and follow the [Stable pairing steps](https://github.com/anndrox/GillionsGameSync#stable). Disable Testing before turning Stable back on.

```text
https://raw.githubusercontent.com/anndrox/GillionsGameSync/main/data/GillionsGameSync.json
```

## Support

Visit [Gillions Help](https://gillions.app/help) for setup and troubleshooting. See the [Testing bug report guide](docs/testing-guide.md#quick-test-and-bug-report) for what to include in a report.

## For developers

See the [developer docs](docs/README.md) for Testing notes and release records. [MIT licence](LICENSE).
