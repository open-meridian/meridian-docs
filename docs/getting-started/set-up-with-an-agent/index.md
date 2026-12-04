# Set up with an agent

Each page here stands up one integration of Open Meridian with an open-source library, on a
development deployment on your own machine. Give a coding agent the page's address: it runs the
steps it can, through the `meridian` CLI and the deployment's MCP surface, and hands you the steps
only you can do, such as signing in and giving access. The data is your deployment's own.

| Page | What it stands up |
|---|---|
| [FINOS Workspace](finos-workspace.md) | Workspace's dashboards as a plugin, showing the FX reference rates your deployment records from the European Central Bank. |
| [Dockview](dockview.md) | A read-only desk of Dockview panels: a blotter, positions, a watchlist, a price chart and an instrument picker. |

Each page is complete by itself, its first seven steps the same on both. The code of each
integration is in its fork, on the `open-meridian` branch, under `open-meridian/`.
