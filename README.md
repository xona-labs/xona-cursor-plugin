# Xona Plugins for Cursor

Plugin marketplace repo for [Xona](https://xpay.xona-agent.com) — agent
wallets, x402/USDC payments, paid API discovery, and security scans inside
Cursor.

## Plugins

| Plugin | Description |
|---|---|
| [**xona**](xona/) | Give Cursor's agent its own wallet: discover 20k+ paid APIs, pay per call with x402/USDC, run paid security scans on the repo you're in, and scaffold payments into the agents you build. |

## Install

**Team marketplace:** in the Cursor Dashboard go to **Plugins → Import GitHub
repository** and point it at this repo. The `xona` plugin then appears in the
**Customize** panel in the editor sidebar.

**Local testing:** copy the plugin directory to Cursor's local plugins folder:

```bash
git clone https://github.com/xona-labs/xona-cursor-plugin
mkdir -p ~/.cursor/plugins/local
cp -r xona-cursor-plugin/xona ~/.cursor/plugins/local/xona
```

Then restart Cursor and enable it from the Customize panel.

See [xona/README.md](xona/README.md) for what the plugin does and its safety
model.

## License

MIT © Xona Labs
