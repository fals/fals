# Hi there, I'm Filipe 👋

Senior Software Engineer with 15+ years building distributed systems. These days I work close to the metal of cloud native: **Kubernetes**, **container runtimes and checkpoint/restore**, and **AI developer tooling**, the agents and harnesses that write and test code.

## 🚀 What I'm Working On

- **Container live migration on Kubernetes**: moving running pods between nodes without restarts at [CAST AI](https://github.com/castai). That means CRIU, CNI networking and the cluster plumbing around them.
- **Checkpoint/Restore (CRIU)**: fixes and features in TTY/pty restore, fsnotify/inotify watches, ghost files, unix sockets, TCP repair and compressed page-server migration, plus CUDA plugin builds.
- **Kubernetes upstream**: reviewing [KEP-5823: Pod-Level Checkpoint/Restore](https://github.com/kubernetes/enhancements/pull/5851).
- **AI coding agents and their tooling**: building test infrastructure and minimal agent harnesses for LLM coding agents.

## 🌟 Featured Projects (2026)

| Project | What it is |
| --- | --- |
| [fals/prova](https://github.com/fals/prova) | Tests with memory, experiments with proof. Structured test execution, run history, flaky detection and statistical perf experiments for LLM coding agents. Rust. |
| [fals/slop](https://github.com/fals/slop) | The coding agent whose only tool is bash. Minimal agent harness in Rust: skills instead of MCP, Claude Code compatible hooks. |
| [castai/criu](https://github.com/castai/criu) | CAST AI's CRIU fork powering container live migration. C. |
| [castai/amazon-vpc-cni-k8s](https://github.com/castai/amazon-vpc-cni-k8s) | AWS VPC CNI fork: pod IP retention and reuse during live migration. Go. |
| [getkimchi/kimchi](https://github.com/getkimchi/kimchi) | Terminal coding agent with multi-model orchestration: bash tool guard, LSP, ferment loop, rtk support. TypeScript. |
| [castai/clm-portfolio](https://github.com/castai/clm-portfolio) | Real-world apps (Airflow + Spark, AKS, secrets-store CSI) validated on container live migration. |
| [fals/pi-cursor-rules-plugin](https://github.com/fals/pi-cursor-rules-plugin) | Pi agent extension that injects Cursor-style project rules per turn. |

Upstream contributions also include [checkpoint-restore/criu](https://github.com/checkpoint-restore/criu), [castai/helm-charts](https://github.com/castai/helm-charts) and [castai/terraform-provider-castai](https://github.com/castai/terraform-provider-castai).

> Much of my work happens in private repositories. If you're curious what I'm building behind the scenes, reach out!

## 🛠️ Tech Toolbox

**Languages:** Rust | Go | C | TypeScript | C#  
**Kubernetes and runtimes:** Kubernetes | CRIU | containerd / CRI | CNI (AWS VPC CNI) | Helm | Terraform  
**Linux:** namespaces | cgroups | ptys / devpts | inotify | TCP repair  
**AI tooling:** coding agents | agent harnesses | LLM evals and test feedback loops  
**Cloud:** AWS | Google Cloud | Azure

## 🤝 Connect with Me

- 📍 Brussels, Belgium  
- 📫 [fals.xp@gmail.com](mailto:fals.xp@gmail.com)  
- 🔗 [LinkedIn](https://linkedin.com/in/filipe-augusto-lima-de-souza-95a16833)  
- 📝 [blog.fals.io](https://blog.fals.io)  

---

Happy to chat about Kubernetes internals, checkpoint/restore, or building tools for coding agents.
