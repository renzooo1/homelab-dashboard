<p align="center"><img src="docs/logo.png" width="96" alt="Homelab logo"></p>

<h1 align="center">Homelab dashboard</h1>

<p align="center">A calm, one-screen dashboard for a small Proxmox VE cluster of mini PCs.</p>

---

## What it does

- **Overview at a glance.** Open issues first ("Memory on Mini PC 3 at 85%"), then nodes online, cluster CPU, memory and storage, a memory chart and recent events.
- **A page per mini PC.** CPU with load, memory, storage, uptime, memory history, events, and a table of every container and VM, with Start, Stop and Restart.
- **Add device.** A step-by-step flow to add a new mini PC to the cluster.
- **Navigation drawer.** Slides in from the left on click, or when the mouse touches the left edge.
- **Use your own data.** Paste the output of `pvesh get /cluster/resources --output-format json` to see a snapshot of a real cluster. Nothing leaves the page.

The current version is a front-end demo with simulated live data. The planned version adds a small backend that reads the Proxmox API with a read-only token.

## Run it

It is a single HTML file with no build step:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
```

Or serve the folder with any static file server.

## Design choices

- One screen first: problems on top, details one click deeper (progressive disclosure).
- Bars with an 80% threshold marker instead of gauges, because length is read faster and more accurately than angles.
- Grey for normal, amber only when something needs attention.
- Status always in words as well as colour, contrast checked against WCAG 2.2 AA, touch targets of at least 36–44 px.
- Spacing on a Fibonacci scale (3, 8, 13, 21, 34, 55, 89 px); type in Outfit and Plus Jakarta Sans.

## Data sources (planned backend)

| On screen | Proxmox VE API |
| --- | --- |
| Nodes online, quorum | `GET /cluster/status` |
| Node CPU, load, memory, uptime | `GET /nodes/{node}/status` |
| Node storage | `GET /nodes/{node}/storage` |
| Containers and VMs | `GET /cluster/resources?type=vm` |
| Memory history | `GET /nodes/{node}/rrddata` |
| Events | `GET /cluster/tasks` |

## Stack

HTML, CSS and plain JavaScript. Planned: Vue 3 + TypeScript front end, C# minimal API backend.

## License

MIT, see [LICENSE](LICENSE).
