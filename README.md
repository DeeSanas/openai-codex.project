# Viettel Smart City Platform Reference Architecture (Viettel Private Cloud)

## (1) Executive summary
- Production-grade, security-zoned Smart City platform on Viettel Private Cloud (OpenStack + Ceph + Kubernetes) with explicit DMZ, App, VMS-IVA, IoT-ITS, Data, and Management zones.
- Public access is strictly HTTPS via WAF → Public LB/Reverse Proxy VIP → private Kubernetes Ingress, isolating application services from direct internet exposure.
- Private/hybrid connectivity supports CCTV, sensors, and traffic systems via Private APN/MPLS/Metro-E/IPsec VPN through HA firewalls; no public-internet transit for telemetry or video.
- High availability is built-in for OpenStack control plane, Ceph, and Kubernetes with multi-node HA pairs and dedicated node pools per zone, including GPU for VMS-IVA.
- Data Lake is S3-compatible (Ceph RGW) with RAW/CURATED/ANALYTICS tiers and controlled, policy-based data movement.
- Observability integrates logs, metrics, and security telemetry into a unified monitoring and SIEM pipeline.
- Two-site hybrid model (Edge DC and Central DC/NOC) ensures local buffering/processing and governance integration with clear routing and security patterns.

## (2) Architecture zones + flows
### Security zones (explicit segmentation)
- **DMZ / Public Zone**: WAF + Public L7 LB/Reverse Proxy VIP only; terminates TLS and forwards to private K8s ingress.
- **App Zone**: IOC dashboards, city applications, API services on Kubernetes.
- **VMS-IVA Zone**: GPU node pool; video ingestion, analytics, model serving.
- **IoT-ITS Zone**: MQTT brokers, stream ingestion, device gateways, ITS analytics.
- **Data Zone**: Data Lake (Ceph RGW), analytics engines, isolated by default; no direct internet egress.
- **Management Zone**: SSO/IAM, monitoring, logging, CI/CD, private registry, bastion (optional).

### Traffic flows (explicit and consistent)
- **Public user/operator access**:
  - Internet → **WAF** → **Public LB/Reverse Proxy VIP** → **Private K8s Ingress** → IOC/App services.
  - HTTPS-only enforced; TLS termination at WAF/LB with re-encryption to private ingress as required.
- **Private/hybrid connectivity for city systems**:
  - CCTV/Sensors/Traffic systems → **Private APN/MPLS/Metro-E/IPsec VPN** → **Firewall HA pair** → IoT/ITS ingestion and/or On-prem VMS/NVR.
- **On-prem integration**:
  - **Edge DC ↔ Private Cloud** for local ingestion, buffering, legacy VMS interop.
  - **Central DC/NOC ↔ Private Cloud** for governance, legacy system exchange, city data federation.
- **Data movement**:
  - IoT/ITS + VMS metadata/events → **Data Lake (Ceph RGW)**.
  - Controlled, policy-governed flows from Data Lake → Analytics/BI (no default egress).
- **Security constraint**:
  - No CCTV/sensor traffic traverses public internet without secured private tunnel.

### HA and production callouts
- **OpenStack control plane HA**: Keystone, Neutron, Nova, Glance in clustered/active-active mode.
- **Ceph**: MON/MGR/OSD HA; interfaces include **RBD** (block), **CephFS** (shared), **RGW** (S3-compatible).
- **Kubernetes HA**: Multi-master control plane; worker pools per zone; GPU pool for VMS-IVA.
- **Security**: Firewall HA pair (active/standby), WAF in DMZ, optional IDS/IPS.
- **Microsegmentation**: Calico or Cilium network policies; default deny with explicit allow.
- **Backup/DR**: Snapshot/replication with defined RPO/RTO placeholders.

## (3) Component mapping (AWS → Viettel Private Cloud equivalents)
| AWS Construct | Viettel Private Cloud Equivalent |
| --- | --- |
| VPC/Subnets | Tenant networks + VRF/VLAN/security groups |
| NAT Gateway | Edge firewall/NAT or NAT gateway VM pair |
| ALB | Public L7 LB/Reverse Proxy VIP (NGINX/HAProxy/F5) |
| WAF | WAF service/appliance integrated with LB |
| EKS | Kubernetes platform |
| S3 Data Lake | Ceph RGW object storage |
| CloudWatch/Flow Logs | ELK + Prometheus/Grafana + syslog/NetFlow/SIEM pipeline |
| Transit Gateway/DX/VPN | MPLS L3VPN / Metro-E / IPsec VPN hub-and-spoke |

## (4) Mermaid diagram
```mermaid
flowchart TB
  Internet((Internet)) --> WAF[WAF]
  WAF --> L7LB[Public L7 LB/Reverse Proxy VIP]
  L7LB --> K8sIngress[Private K8s Ingress]

  subgraph ViettelPrivateCloud[Viettel Private Cloud]
    subgraph DMZ[DMZ / Public Zone]
      WAF
      L7LB
    end

    subgraph AppZone[App Zone]
      K8sIngress
      IOC[IOC Dashboards & City Apps]
    end

    subgraph VMSZone[VMS-IVA Zone]
      VMS[Video Ingestion]
      IVA[GPU Analytics]
    end

    subgraph IoTZone[IoT / ITS Zone]
      MQTT[MQTT Brokers]
      Stream[Stream Ingestion]
      ITS[ITS Real-Time Analytics]
    end

    subgraph DataZone[Data Zone]
      DataLake[Ceph RGW Data Lake]
      Analytics[Analytics/BI]
    end

    subgraph MgmtZone[Management Zone]
      IAM[SSO/IAM]
      Obs[Monitoring/Logging]
      CICD[CI/CD + Registry]
    end
  end

  IOC --> VMS
  IOC --> MQTT
  MQTT --> DataLake
  ITS --> DataLake
  VMS --> DataLake
  DataLake --> Analytics

  subgraph EdgeDC[Edge DC]
    EdgeIngest[Local Ingestion/Buffering]
    EdgeVMS[Legacy VMS/NVR]
  end

  subgraph CentralDC[Central DC / NOC]
    Gov[Governance/Legacy Systems]
  end

  CCTV[ CCTVs / Sensors / Traffic Systems ] --> PrivateWAN[Private APN/MPLS/Metro-E/IPsec]
  PrivateWAN --> FWHA[Firewall HA Pair]
  FWHA --> MQTT
  FWHA --> VMS
  EdgeIngest <--> PrivateWAN
  EdgeVMS <--> PrivateWAN
  Gov <--> PrivateWAN

  Internet -. public user access .-> WAF
  PrivateWAN -. private/hybrid connectivity .-> FWHA
```

## (5) Platform blueprints
### Kubernetes layer design
- **Namespaces**: `ioc`, `vms`, `iot-its`, `data`, `ops`.
- **Node pools**:
  - `workers-general` for IOC and general services.
  - `workers-gpu` for VMS-IVA (taints/tolerations, GPU device plugin).
  - `workers-ops` for monitoring/logging/CI/CD.
- **Ingress**:
  - Public ingress via DMZ WAF + L7 LB to private K8s Ingress Controller.
  - Internal ingress for east-west traffic (private VIP only).
- **Network policies (default deny + explicit allow)**:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: ioc
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-from-k8s-ingress
  namespace: ioc
spec:
  podSelector:
    matchLabels:
      app: ioc-web
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ops
      podSelector:
        matchLabels:
          app: ingress-controller
    ports:
    - protocol: TCP
      port: 443
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-data-lake-egress
  namespace: iot-its
spec:
  podSelector:
    matchLabels:
      app: iot-stream
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: data
    ports:
    - protocol: TCP
      port: 443
  policyTypes:
  - Egress
```

### Ceph storage design
- **Storage classes**:
  - `ceph-rbd` for block volumes (stateful services, DBs).
  - `cephfs` for shared file systems.
- **RGW bucket layout** (Data Lake):
  - `datalake-raw/` (ingestion, immutable, short retention).
  - `datalake-curated/` (validated/normalized datasets).
  - `datalake-analytics/` (aggregates, feature stores, BI extracts).
- **Lifecycle placeholders**:
  - RAW → CURATED after validation; CURATED → ANALYTICS for downstream use.
  - Retention policies per dataset class (e.g., raw: 30–90 days; curated: 1–3 years; analytics: per BI requirements).

### Observability & logging pipeline
- **Logs**: App logs → Fluent Bit/Fluentd → ELK (or equivalent).
- **Metrics**: Prometheus → Grafana dashboards.
- **Security**: WAF + Firewall + IDS/IPS → SIEM.
- **Network flow**: NetFlow/IPFIX to collector and SIEM.

### Hybrid connectivity design
- **Two-site model**:
  - **Edge DC**: local buffering, VMS/NVR interop, low-latency processing.
  - **Central DC/NOC**: governance, legacy city systems, data exchange.
- **Connectivity options**:
  - MPLS L3VPN or Metro-E for primary private WAN.
  - IPsec VPN for secure backup path.
  - Private APN for IoT devices and sensors.
- **Routing/security patterns**:
  - Hub-and-spoke with firewall HA at hub; VRFs per zone; route filtering between data and app zones.

## (6) Production checklist
- HA validation for OpenStack, Ceph, and Kubernetes control plane.
- Failover tests for firewall HA pair, WAF, and L7 LB.
- Backup/restore drills and DR replication tests with defined RPO/RTO.
- Capacity planning for GPU workloads, storage growth, and peak ingestion rates.
- Security hardening: CIS benchmarks, network policy enforcement, vulnerability scanning.
- SSO/IAM integration and RBAC review.
- Patch management for OpenStack, Kubernetes, and critical workloads.
- Certificate lifecycle management and TLS rotation.
