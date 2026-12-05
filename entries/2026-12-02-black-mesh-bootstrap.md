# Black Mesh bootstrap — a custom WireGuard mesh that boots and joins

- **Date:** 2026-12-02
- **Topic / tags:** Black Mesh, wgmesh, WireGuard, swarm, mesh networking
- **Question:** Can a node join the swarm with a one-time key and be a peer in minutes?
- **Method:** wgmesh agent (Slice S-B): makes its own keypair, registers with a one-time key, gets a mesh IP and peer list, writes wg0.conf (UDP 51820, keepalive 25). Controller `wgmesh-coordinator.service` on the R320 :8080. R320 node #1 (10.66.0.1, genesis), x390 node #2 (10.66.0.2).
- **Results:** Handshake proven, ping 3/3 both ways, traffic flowing. One-line fix at `agent/config.go:74` (PublicKey → Pubkey) made the live join work; committed locally Dec 2 (commit 9488821, not pushed). Endpoints still added by hand until S-D heartbeats exist. Allocator conflict decided on paper: reserved .1/.2 keep their addresses, allocation from .3.
- **What it means:** The mesh is live on Roy's own code. A fresh clone still doesn't contain the fix that reality required — that's the reproducibility gap the 100x review names.
- **What it doesn't prove:** No heartbeats, no peer list endpoint, no revoke yet. No ISO built yet (plan exists, milestones M0–M6).
- **Data / sources:** github.com/royhodge812/wgmesh; `/home/muse/wgmesh/README-BOOTSTRAP.md` (R320); `workspace/wgmesh-addressing-decision.md`; `workspace/wgmesh-join-draft.sh`; `workspace/your_files/black-mesh-100x-review/black-mesh-100x-review.docx`.
- **Package / code link:** github.com/royhodge812/wgmesh.
- **Status:** logged.
- **Next:** S-D heartbeats, `/peers` + `/revoke`, ISO M1 (plain Debian live ISO that boots in a VM).
