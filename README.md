# Hi, I'm Matt 👋

**Hands-on CTO and founding engineer of [AvatarFleet](https://avatarfleet.com)'s DriverHub.**
I built it from the first line of code: the applicant tracking, compliance and learning
platform trucking fleets use to hire and keep qualified drivers. 30+ years of engineering
behind it, from data centers and security programs to production SaaS.

### What drives me

- 🛠️ **I love to build.** Give me a blank repo and a real need, and I'm happy for days.
- 🧩 **I love to solve problems.** The messier the better: tangled data, stubborn
  integrations, a process everyone has just learned to live with.
- 😊 **I love to make others happy.** The best moment in this work is when a customer, a
  teammate or a driver says "that's exactly what I needed." Sitting with people to
  understand the problem, teaching, and growing teams are where that starts.

### What I'm building now

Where my time goes these days:

- **Turning one big platform into a fleet of small, focused apps.** I built *keel*, a shared
  Python framework (auth, roles, settings, audit, UI shell, deploy tooling), and a dozen-plus
  apps sit on it: HRIS and payroll sync, MVR monitoring, telematics, messaging, analytics,
  a public API, an MCP server, recruiting sources and more. One rulebook, one release
  process, every app shipping on its own.
- **Building software with AI agents as real teammates.** Claude Code writes most of my
  code now. My job has moved to architecture, product decisions and review: issues first,
  written standards the agents follow, CI that enforces them, and screenshots before UI
  ships. I'm learning a lot about what makes that work (and what doesn't). Proof it's
  working: I traded my 16" MacBook Pro for a MacBook Air. The heavy lifting
  happens in the lab; the laptop is just where I supervise an army of agents working on my
  behalf.
- **Connecting fleets to everything they use.** Dozens of production integrations across
  payroll and HRIS (ADP, Paylocity, Paycom), ATS (iCIMS, Indeed), screening and MVRs
  (HireRight, Asurint, Accurate, DriverIQ, SambaSafety), telematics (Samsara, TBS), training
  (LearnUpon) and messaging (Twilio, SparkPost). REST, SOAP, XML, JSON, GraphQL: whatever
  the other side speaks.
- **Keeping it secure.** I took the company through SOC 2 and have run the program for
  three years.

### What I reach for

- **Python 3.14** with **Quart** (async Flask, under keel and every app on it), **SQLAlchemy**
  and **Pydantic**, managed with **uv**. **Flask** on DriverHub, **FastAPI** where it fits.
- **PostgreSQL** (20+ years and counting), plus **DuckDB** for analytics
- **htmx** + **CoreUI** for server-rendered UIs that stay simple
- **MCP** (FastMCP) to give AI assistants safe, scoped access to real data
- **vLLM** with local models alongside frontier LLMs
- **Docker Compose** everywhere: one image per app, pull-based deploys, same stack on a
  laptop, a dev box or AWS
- **AWS** (EC2, RDS, ALB, S3), **GitHub Actions**, **Sentry**, **Twilio**

### The homelab

My homelab is where the work actually gets built: a seven-node **Proxmox** cluster on a
**25 Gb** network, running dozens of containers and VMs, plus dedicated local AI workstations:

- 🧠 Dual **NVIDIA RTX Pro 6000 Blackwell** serving **Qwen** through **vLLM**
- 🎙️ An **RTX 5090** for voice models
- 🍎 A **Mac mini M4** hosting the obligatory personal AI assistant du jour (currently Hermes)

The cluster runs:

- 🧪 **Staging environments** that mirror the production stack
- ✅ **Local CI runners**, so checks run fast and close to the code
- 🤖 **A private AI cloud**: local models and remote AI agents working on real tasks
- 💻 **Developer workstations**, ready to open from anywhere

**Caddy** fronts it all and **Tailscale** ties it together, so the whole lab is a few
keystrokes away from wherever the Air and I happen to be.

At home, the command deck is a **Mac Studio Ultra** driving a **57" Samsung** ultrawide and
three more 4K monitors: plenty of room to watch a lot of agents at once.

---

Build things. Solve problems. Make people happy. That's the whole job, and I still love it.

📍 Philadelphia area · [LinkedIn](https://www.linkedin.com/in/mjgraham123)

<p>
  <img height="32" src="https://cdn.simpleicons.org/python" alt="Python" />
  <img height="32" src="https://cdn.simpleicons.org/sqlalchemy" alt="SQLAlchemy" />
  <img height="32" src="https://cdn.simpleicons.org/pydantic" alt="Pydantic" />
  <img height="32" src="https://cdn.simpleicons.org/uv" alt="uv" />
  <img height="32" src="https://cdn.simpleicons.org/postgresql" alt="PostgreSQL" />
  <img height="32" src="https://cdn.simpleicons.org/duckdb" alt="DuckDB" />
  <img height="32" src="https://cdn.simpleicons.org/htmx" alt="htmx" />
  <img height="32" src="https://cdn.simpleicons.org/claude" alt="Claude" />
  <img height="32" src="https://cdn.simpleicons.org/modelcontextprotocol" alt="MCP" />
  <img height="32" src="https://cdn.simpleicons.org/docker" alt="Docker" />
  <img height="32" src="https://cdn.simpleicons.org/githubactions" alt="GitHub Actions" />
  <img height="32" src="https://cdn.simpleicons.org/proxmox" alt="Proxmox" />
  <img height="32" src="https://cdn.simpleicons.org/nvidia" alt="NVIDIA" />
  <img height="32" src="https://cdn.simpleicons.org/caddy" alt="Caddy" />
  <img height="32" src="https://cdn.simpleicons.org/tailscale" alt="Tailscale" />
  <img height="32" src="https://cdn.simpleicons.org/sentry" alt="Sentry" />
  <img height="32" src="https://cdn.simpleicons.org/twilio" alt="Twilio" />
</p>
