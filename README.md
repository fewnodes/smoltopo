<img src="logo.png" alt="SmolTopo logo" width="128">

# SmolTopo

SmolTopo is a modelling program for networks. Imagine your network as a system of pipes. If you pour water in at one
end, it flows everywhere where the valves are open. SmolTopo does the same with your network, and shows you which valve
is closed.

It's not a simulator, so it doesn't send packets or emulate devices. It only calculates from the model what can reach
what.

## Current state

The project is in the planning state, therefore there are no binaries or working builds yet.

> Important! This is a test-only project. Please don't use it in production, because it's not tested enough.

## Planned features

- Devices from any vendor, with any kind of ports
- If something can't be reached, it shows which rule or setting blocks it
- Desktop, web and command line version, and an MCP server, so AI tools can use it too
- Its own text-based file format, and import / export modules for others, like Mermaid

## Contributing

If you find a bug or have an idea, feel free to open an issue.

## License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0-only), see [LICENSE](LICENSE).

It's part of [FewNodes](https://github.com/fewnodes), a few tools for small clusters.
