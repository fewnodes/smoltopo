<img src="logo.png" alt="smoltopo logo" width="128">

# smoltopo

**"Why can't I ping it?"** It's DNS. But now you can prove it.

smoltopo is a static network modeller. You draw the network, it tells you what can reach what, and which rule
stops the rest.

Think of water in pipes. Pour some in at one end, see where it comes out. If it doesn't come out, somebody
closed a valve, and smoltopo tells you which one. It was probably you, on a Friday.

## Does it work?

No. This is a plan with a logo. The logo is done.

## The plan

- **Any device, any port.** Not just the brand you got certified in.
- **Reachability with an explanation:** not only "no", but "no, because of this rule".
- **Desktop, web, command line and MCP**, so your AI can draw the network too, and you can argue with it.
- **Its own readable file format.** Everything else (mermaid, for example) is an import/export module.

## What it won't be

A simulator. No packets were harmed, because there are no packets.

## License

GPL-3.0-only, see [LICENSE](LICENSE). No warranty, not even a smol one.

Part of [FewNodes](https://github.com/fewnodes): tools for smol on-prem systems.
