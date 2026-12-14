# John Donnelly

**Systems and infrastructure engineer · United Kingdom**

Linux and Kubernetes on bare metal · failure testing and recovery · supply-chain security

[Portfolio](https://jadapps.app/studio) · [JAD Apps on GitHub](https://github.com/JAD-Apps) · [hello@jadapps.app](mailto:hello@jadapps.app)

---

**Software people can use. Systems others can maintain.**

I build systems on the assumption that they will fail, test that they recover, and write down how they work so that someone else can run them. I work as a Senior Systems Specialist and run JAD Apps, where I ship my own products.

## Infrastructure

Described in general terms, because the systems belong to my employer.

- **Bare-metal cluster build.** Designed and commissioned a highly available Linux cluster: MAAS provisioning, k3s, a redundant switch pair running community SONiC, and BGP with BFD for fast failover.
- **Failure testing before production.** Rehearsed the full build in a virtual replica, then broke it deliberately: node loss, cable pulls and power loss, with scripted node replacement and decommissioning.
- **Distributed storage.** TiKV and Raft tuning, plus an opt-in encrypted storage stack with configuration checks.
- **Handover as a release.** Versioned, checksummed bundles with exact file inventories, a guarded installer, disaster-recovery runbooks, and an acceptance status recorded per component.

## Work you can inspect

| Project | What it shows |
| --- | --- |
| [JADGuard](https://github.com/John-Donnelly/JADGuard) | A dependency gate for npm, pnpm, yarn and Bun lockfiles. Refuses to install when the resolved tree contains known malware, and reports in SARIF for code scanning. Published on npm as `@jadapp/guard`. |
| [one-time-key-escrow](https://github.com/John-Donnelly/one-time-key-escrow) | A key that can be claimed exactly once. The write that releases the key also destroys it, and a test proves that eight simultaneous claims produce one winner. |
| [ecsie-architecture](https://github.com/John-Donnelly/ecsie-architecture) | Design record and benchmark harness for my sparse Mixture-of-Experts inference runtime. A 35B-parameter model runs in 8 GB of VRAM at 22–35 tokens/sec, with raw logs published. |
| [Instill](https://instill.jadapps.app) | Pre-release. Linux packages are installed in isolated virtual machines, and the observed behaviour is published as signed evidence. |
| [Inklet](https://github.com/JAD-Apps/Inklet) | A native Windows text editor with a piece-tree engine over memory-mapped files. Measured on a 10 GB, 113-million-line file with sub-millisecond median typing latency. |

## Also

Through [JAD Apps](https://github.com/JAD-Apps) I ship native Windows applications on the Microsoft Store and a browser-based file-tools platform at [jadapps.app](https://jadapps.app). For something less serious, [Knitting Pattern Maker](https://github.com/John-Donnelly/KnittingPatternMaker) turns any image into a printable knitting pattern.

## Contact

Hiring for infrastructure, platform or security engineering, or stuck on a hard systems problem? Email [hello@jadapps.app](mailto:hello@jadapps.app).
