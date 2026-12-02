# GrizzWorks browser demo

This directory contains the **static, browser-only demo** of GrizzWorks, a shop operations application with work orders, a wall display, inventory, quotes, and invoicing. It uses fictional sample data; use it to explore workflows, not to store real business or sensitive information.

- [Open the work-order demo](https://grizzlyse.com/dashboard/?demo=1#/workorders)
- [Open the wall display](https://grizzlyse.com/dashboard/display.html)
- [Read the portfolio case study](https://grizzlyse.com/portfolio/#grizzworks)
- [Full application source and server documentation](https://github.com/cec406/applications/tree/main/dashboard)

## Preview locally

From the **site repository root**, serve the site over HTTP:

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

Open <http://127.0.0.1:8000/dashboard/?demo=1#/workorders>. Keep the `dashboard/public/` and `dashboard/shared/` directories together: the browser app imports the shared data and accounting logic. The `demo=1` parameter explicitly selects browser mode.

## Data and scope

The demo normally saves changes in this browser's local storage, not a shared server database. Browser settings, clearing site data, or unavailable storage can cause data to be lost; when local storage is unavailable the demo falls back to memory. **Settings → Reset demo data** restores the sample records while retaining settings. The wall display in browser mode uses the same browser-local data; it is not a shared display across different devices.

This site checkout does not include the Node server, server tests, or deployment packaging. For the self-hosted application, setup, security considerations, and operational guidance, use the [full application repository](https://github.com/cec406/applications/tree/main/dashboard).
