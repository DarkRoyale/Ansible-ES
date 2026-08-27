## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   es-1      │     │   es-2      │     │   es-3      │
│ (master)    │◄───►│ (master)    │◄───►│ (master)    │
│   data      │     │   data      │     │   data      │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                    ┌──────▼──────┐
                    │  HAProxy    │  (192.168.240.21:9200)
                    │             │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌─────────┐  ┌─────────┐  ┌─────────┐
        │Prometheus│  │ Grafana │  │Filebeat │
        └─────────┘  └─────────┘  └─────────┘
```

## Components

| Component | Version | Role |
|-----------|---------|------|
| Elasticsearch | 8.15.0 | 3-node cluster (TLS, auth) |
| HAProxy | 2.8 | TLS termination, LB |
| Prometheus | 2.47 | Metrics collection |
| Grafana | 10.1 | Dashboards |
| Filebeat | 8.15 | Log shipping |
| Lynis | latest | Compliance auditing |

## Quick Start

### Prerequisites
- Vagrant 2.3+
- VMware Desktop / VirtualBox
- Ansible 2.15+
- 16 GB RAM minimum (3× ES @ 2 GB each + HAProxy + Mon)

### Deploy
```bash
# 1. Configure cluster size in cluster.yml
# 2. Start VMs
vagrant up

# 3. Deploy
ansible-playbook playbooks/site.yml
```

### Access
| Service | URL | Credentials |
|---------|-----|-------------|
| Elasticsearch | https://192.168.240.21:9200 | `elastic` / vault password |
| Prometheus | http://192.168.240.31:9090 | — |
| Grafana | http://192.168.240.31:3000 | `admin` / vault password |
| HAProxy Stats | http://192.168.240.21:8405/stats | — |

## Configuration
| File | Purpose |
|------|---------|
| `cluster.yml` | Cluster topology (node count, resources) |
| `inventory/lab/group_vars/all/vars.yml` | Global vars |
| `inventory/lab/group_vars/es/vars.yml` | ES settings |
| `inventory/lab/group_vars/es/vault.yml` | Secrets (vault encrypted) |
