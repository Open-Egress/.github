# Open Egress 🚀

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Go Version](https://img.shields.io/badge/Go-1.24%2B-00ADD8?logo=go)](https://golang.org/doc/devel/release.html)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

**Stop paying the "NAT Tax."**

Open Egress is an open-source, high-performance, and managed-feel alternative to expensive Cloud NAT Gateways (AWS NAT Gateway, Azure NAT Gateway, GCP Cloud NAT).

While cloud providers charge ~$32/month + **$0.045 per GB** of data processing, Open Egress allows you to run your egress traffic through lightweight, self-healing instances for a fraction of the cost.

---

## 📖 Table of Contents

- [🌟 Why Open Egress?](#-why-open-egress)
- [🏗 Architecture](#-architecture)
- [🛠 Tech Stack](#-tech-stack)
- [🚀 Quick Start (Agent)](#-quick-start-agent)
- [🛠 Development](#-development)
- [🗺 Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🌟 Why Open Egress?

| Feature | Cloud Managed NAT | Open Egress |
| :--- | :--- | :--- |
| **Data Processing Fee** | $0.045 / GB | **$0.00 / GB** |
| **Hourly Cost** | ~$32 / Month | **~$4 / Month** (e.g., t4g.nano) |
| **Visibility** | Limited | **Full** (eBPF/iptables metrics) |
| **Control** | Proprietary/Black Box | **Open Source** (Go + Linux) |

---

## 🏗 Architecture

Open Egress is split into three decoupled components to ensure high availability and a tiny footprint:

1. **Open Egress Agent**: A stateless Go binary running on ARM64/AMD64 instances. It manages `nftables` for masquerading and reports health/traffic metrics.
2. **Open Egress Control**: The "Brain." It monitors agents and uses Cloud APIs (AWS SDK, etc.) to automatically update VPC Route Tables if an instance fails.
3. **Open Egress UI**: A dashboard built with Templ & HTMX to visualize traffic, health, and—most importantly—how much money you've saved.

---

## 🛠 Tech Stack

- **Language:** [Go 1.24+](https://go.dev/) (Static binaries, no CGO)
- **Networking:** Linux `nftables` / `iptables`
- **Database:** [SQLite](https://sqlite.org/) (via [sqlc](https://sqlc.dev/))
- **Frontend:** [Templ](https://templ.guide/) + [HTMX](https://htmx.org/) + [Tailwind CSS](https://tailwindcss.com/)
- **Infrastructure:** [Terraform](https://www.terraform.io/) / [OpenTofu](https://opentofu.org/) modules (Coming soon)

---

## 🚀 Quick Start (Agent)

The agent is designed to be deployed via Cloud-Init or UserData.

1. **Download the binary** from the [Releases](https://github.com/open-egress/open-egress/releases) page (pick `arm64` for Graviton/Ampere).
2. **Configure Environment**:

    ```bash
    export CONTROL_PLANE_URL="https://your-control-plane.com"
    export API_KEY="your-secret-key"
    ```

3. **Run the Agent**:

    ```bash
    sudo ./open-egress-agent
    ```

---

## 🛠 Development

If you are developing locally, use the provided `Makefile` commands:

```bash
make build-all    # Builds for AMD64 and ARM64
make test         # Runs the networking test suite
```

---

## 🗺 Roadmap

- [ ] **Phase 1:** AWS Support (EC2 Route Table failover)
- [ ] **Phase 2:** Multi-cloud Support (Azure, GCP, Oracle)
- [ ] **Phase 3:** Egress Filtering (Allow/Deny lists by FQDN)
- [ ] **Phase 4:** eBPF-based packet acceleration for 10Gbps+ throughput

---

## 🤝 Contributing

We love contributors! Since this is a multi-repo project, please check the specific repository you want to work on.

Looking for a challenge? Help us optimize the Go `nftables` wrapper for high-concurrency environments.

---

## 📄 License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.
