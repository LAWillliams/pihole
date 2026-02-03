## Development Status: WIP (Work in Progress)

### Current Status
The Kubernetes manifests are fully validated and functional. However, local testing on Windows 11 currently requires a manual proxy (like YogaDNS) due to host-level Port 53 conflicts with the Windows `SharedAccess` service.

### Known Issues
* **Minikube Tunnel (Windows):** The tunnel successfully patches the Service but may fail to bind UDP Port 53 locally due to OS-level privileged port restrictions.
* **Workaround:** For local validation, use Port 5053 and a DNS forwarder or test via `nslookup` interactive mode.

### Roadmap
- [ ] Deploy to Raspberry Pi (K3s) to resolve Port 53 binding issues.
- [ ] Implement an Ingress Controller for Web UI access.
- [ ] Add Prometheus/Grafana monitoring for DNS traffic stats.