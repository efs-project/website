# EFS Website

The homepage for the [Ethereum File System (EFS)](https://efs.eth.limo) — an open source public good for organizing onchain data.

This is a single static HTML page with no build step. It is published to IPFS and resolved through the `efs.eth` ENS name.

## View locally

No dependencies. Either open `index.html` directly in a browser, or serve it:

```sh
python3 -m http.server 8765
# then open http://localhost:8765
```

Contributors using [Claude Code](https://claude.com/claude-code) get a working preview out of the box via the bundled `.claude/launch.json` (run `/preview website`).

## Where things live

- **Live site:** <https://efs.eth.limo>
- **Devnet app:** <https://app.efs.eth.limo>
- **Protocol & specs:** [efs-project/contracts](https://github.com/efs-project/contracts)
- **All repos:** [efs-project on GitHub](https://github.com/efs-project)
- **Community:** [Discord](https://discord.gg/Erp3ZYDQBh) · [X / Twitter](https://twitter.com/efs_project) · [Blog](https://paragraph.com/@efs)

## Contributing

Issues and pull requests welcome. This is a marketing landing page — keep changes scoped, preserve the terminal aesthetic, and make sure all asset paths stay relative so the page works from any IPFS gateway.

## License

[MIT](LICENSE)
