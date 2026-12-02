# Grizzly System Engineering | Public site and engineering portfolio

**[Caleb Clark’s engineering portfolio](https://grizzlyse.com/portfolio/) · [GitHub evidence index](https://github.com/cec406/Projects) · [Project catalog](https://grizzlyse.com/projects/)**

This repository is the source for [grizzlyse.com](https://grizzlyse.com/), including the Grizzly business site, Caleb Clark’s recruiter portfolio, and browser-based demos, learning apps, and games.

| Start here | What you’ll find | Source |
| --- | --- | --- |
| [Recruiter portfolio](https://grizzlyse.com/portfolio/) | Security experience and tools, plus case studies in portable local AI, workplace TAK and VPN integration, Kubernetes recovery, synthetic Go CoT/gRPC and C++ MAVLink labs, and operator software. | [`portfolio/`](portfolio/) |
| [Project catalog](https://grizzlyse.com/projects/) | Demos, runbooks, and project links organized by topic. | [`projects/`](projects/) |
| [Engineering Lab](https://grizzlyse.com/lab.html) | Lab hardware, private access notes, and interactive browser tools. | [`lab.html`](lab.html) |
| [GrizzWorks demo](https://grizzlyse.com/dashboard/?demo=1#/workorders) | Browser-only shop software with fictional data. The [separate application repository](https://github.com/cec406/applications/tree/main/dashboard) holds the Node server and packaging. | [`dashboard/`](dashboard/) |
| [Release Board demo](https://grizzlyse.com/release-board/?demo=1) | Browser-only deployment handoff board with fictional releases. The Node.js server, REST API, shared logic, and tests live in the evidence index. | [`release-board/`](release-board/) · [`Projects/release-board/`](https://github.com/cec406/Projects/tree/main/release-board) |
| [Grizzly Range](https://grizzlyse.com/range/) | Browser desktop and progress adapters for five synthetic training apps. | [`range/`](range/) |
| [Grizzly client services](https://grizzlyse.com/) | Systems design, deployment, and support for shops and field teams. | [`index.html`](index.html) |

## Browser training, games, and apps

| App | Focus | Source |
| --- | --- | --- |
| [ZeroDay Academy](https://grizzlyse.com/compsci/) | Command lines, programming, networking, and security fundamentals. | [`compsci/`](compsci/) |
| [GSEHACK](https://grizzlyse.com/gsehack/) | Beginner-friendly security simulations. | [`gsehack/`](gsehack/) |
| [CODEWATCH](https://grizzlyse.com/cybercrime/) | Fictional cybercrime and digital-forensics investigation game. | [`cybercrime/`](cybercrime/) |
| [GitCI/CD Hero](https://grizzlyse.com/gitcicd/) | Git, pipelines, containers, and DevSecOps practice. | [`gitcicd/`](gitcicd/) |
| [Cyber Aware](https://grizzlyse.com/csia/) | Security awareness training on phishing, passwords, and MFA. | [`csia/`](csia/) |
| [CSMath Hero](https://grizzlyse.com/csmath/) | Gamified mathematics for computer science. | [`csmath/`](csmath/) |
| [SpanishPod](https://grizzlyse.com/spanish/) | Spanish lessons, reading, games, and accent practice. | [`spanish/`](spanish/) |
| [RussianPod](https://grizzlyse.com/russian/) | Russian lessons, reading, games, and keyboard practice. | [`russian/`](russian/) |
| [ZONE PDA](https://grizzlyse.com/zone/) | Story-driven Russian language game. | [`zone/`](zone/) |
| [Station Demokratiya](https://grizzlyse.com/stationdemokratiya/) | Russian and Spanish vocabulary typing game. | [`stationdemokratiya/`](stationdemokratiya/) |
| [AFT Forge](https://grizzlyse.com/aft-forge/) | Local-first fitness planner built with React and TypeScript. | [`aft-forge/`](aft-forge/) |

Range scenarios are simulations, not live networks or investigations. Real security testing requires authorization and an agreed scope. The site primarily uses HTML, CSS, and JavaScript; the Engineering Lab also uses PyScript for its Python tools. Some apps save progress or demo data in the browser.

More source repositories: [Shop applications](https://github.com/cec406/applications) · [Cybersecurity utilities](https://github.com/cec406/Cyber) · [Python applications and games](https://github.com/cec406/Python-applications) · [GitHub profile](https://github.com/cec406)

## Preview and deploy

From the repository root, run `python3 -m http.server --bind 127.0.0.1 8000` and open `http://127.0.0.1:8000/portfolio/`. Serve over HTTP so the ES modules and training frames can load. AFT Forge is a separate Vite build: follow the [app instructions](aft-forge/README.md) to preview it.

Run `python3 .github/scripts/check-portfolio.py .` to check local portfolio links and assets. The [GitHub Pages workflow](.github/workflows/deploy.yml) repeats this check against the assembled artifact after substituting the compiled AFT Forge bundle at `/aft-forge/`.

### Update the Release Board demo

The canonical implementation and tests live in `Projects/release-board/`; this repository contains only the static demo. Copy the files from its `public/` directory into `release-board/` and copy `shared/domain.js` into `release-board/shared/domain.js`. Do not copy `server.js`, `src/`, tests, or runtime data into the public site. The `/release-board/` path automatically selects the synthetic browser-local demo; it does not run the Node server. Run the source tests, the site link checker, and preview the demo over HTTP before publishing both repositories.

### Site Survey example report

`site-survey/example.html` is a copy of the **synthetic, redacted** fixture generated by `Projects/site-survey/`. If the report template changes, regenerate the fixture using that project’s instructions and copy the reviewed file here. Never publish a report from a real site without authorization and a separate sensitivity review.

### Publish across repositories

1. Publish the evidence files and workflows in [Projects](https://github.com/cec406/Projects) first. The public portfolio links to paths on `Projects/main`; verify the migration reports, readiness reports, and Kubernetes validation notes resolve there.
2. Commit the site pages and all new assets and checker files, then publish this repository. Pages archives the committed tree, not changes left in the working directory. Review the public [portfolio](https://grizzlyse.com/portfolio/) and [catalog](https://grizzlyse.com/projects/) after Pages finishes.
3. Publish the README updates in the applications, Python, and Cyber repositories once the new site anchors are live. If using the [account profile draft](https://github.com/cec406/Projects/blob/main/GITHUB-PROFILE.md), publish it separately in `cec406/cec406`.

Pages currently publishes the tracked site tree except for the workflow directory and the replaced AFT Forge source. Unlisted routes and `noindex` are not access controls; don’t put private material in this repository. For manifests, deployment runbooks, and other code samples, see the [Projects repository](https://github.com/cec406/Projects).
