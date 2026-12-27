# 07 Hybrid, edge and IoT architecture

**Step 115 of 204** · [Stage 8: Data, hybrid, migration and other clouds](../LEARNING-PATH.md#stage-8-data-hybrid-migration-and-other-clouds) · about 3 h


> Information reflects December 2026. Azure first; verify product names and features, which change often.

## 1. Title and learning goals
- Design hybrid connectivity and management with Azure Arc.
- Choose when to run on-premises or at the edge.
- Design an IoT telemetry and command pipeline.

## 2. Level path
- **Novice:** sections 4–6 and 15. **Practitioner:** 7–9, 13 and 16. **Architect:** 10–14.

## 3. Prerequisites
[networking](../02%20Core%20Azure/02-Azure-Networking-Fundamentals.md); [Streaming](02-Streaming-and-Real-Time-Data-Architecture.md).

## 4. Why
Many enterprises keep workloads on premises for latency, data residency, connectivity limits or sunk cost; factories, retail stores and vehicles need local processing.

## 5. What it is
**Plain language.** Managing and connecting systems that live partly in the cloud and partly in your own sites or devices.
**Technical definition.** *Hybrid*: on-premises plus cloud under common management (Azure Arc projects servers, Kubernetes and data services into Azure). *Edge*: compute near data sources (Azure Local, IoT Edge). *IoT*: devices → gateway → cloud ingestion (IoT Hub/MQTT) → processing.

**Analogy.** A chain of shops. Head office sets the rules and wants to see the sales. But each shop must be able to sell when the phone line is dead. **The edge is the shop, and the cloud is head office.**

## 6. How it works
![Animated diagram: 6. How it works](../images/08-07-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    Dev[Sensors / devices] --> Edge[Edge gateway: local rules, ML inference, buffer] -->|MQTT/AMQP, intermittent link| Hub[IoT Hub / MQTT broker]
    Hub --> Stream[Stream processing] --> Lake[(Lake)] & Alerts
    Cloud[Cloud: device twin, config, OTA updates] --> Edge
    OnPrem[(On-prem servers + Arc)] -.management plane.-> Azure[Azure portal / Policy / Defender]
```

</details>
1. Connectivity: VPN or ExpressRoute for sites; offline-tolerant design at the edge.
2. Identity: device identity (certificates/TPM), workload identity.
3. Local processing and store-and-forward.
4. Central management: policy, patching, monitoring via Arc.
5. Secure update (OTA) with rollback.

### Walk through it: a cold room full of medicine
A warehouse stores medicine that must stay between 2 and 8 degrees.

1. **Sensors** measure the temperature every ten seconds.
2. A small **computer on site** receives the values. If it is too warm for two minutes, it starts the alarm **itself**, with no internet needed.
3. It sends one average per minute to the cloud, not every value. This saves traffic and cost.
4. **The connection fails** for five hours. The computer keeps the values on its disk and sends them later, in the right order, with the original time.
5. **In the cloud,** reports for the authorities, a view of all 40 sites, and a warning when a cooler slowly gets weaker.

**What belongs where?**

| On site | In the cloud |
|---|---|
| What must work without a connection | What needs data from all sites |
| Decisions within milliseconds | Training of models, long reports |
| Safety | History for years |

**Hybrid servers.** Some servers stay in the building for years. **Azure Arc** shows them in the same portal as the cloud, with the same rules, updates and alerts.

## 7. Need and when to use it
Use edge for low latency, bandwidth cost, offline operation, data residency. **Avoid** distributed edge estates without management automation.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other / open source |
|---|---|---|---|---|
| Hybrid management | Azure Arc | EKS Anywhere, Systems Manager hybrid, Outposts | GKE Enterprise, Anthos (verify naming) | Rancher, OpenShift |
| On-prem cloud stack | Azure Local (formerly Azure Stack HCI; verify) | AWS Outposts | Google Distributed Cloud | VMware, Proxmox |
| IoT ingestion/management | IoT Hub, Azure IoT Operations (verify), IoT Edge | IoT Core (verify status), Greengrass | IoT Core retired (verify); partners | Mosquitto/EMQX MQTT, ThingsBoard |
| Edge inference | ONNX Runtime, IoT Edge modules | SageMaker Edge (verify), Greengrass | Edge TPU, LiteRT | TensorFlow Lite |

Azure Arc/Local suit Microsoft-centric hybrids; confirm the current IoT service roadmap per cloud before designing, as products have been retired and renamed.

## 9. How to use it (hands-on, Azure first)
1. Onboard a server with Arc: install the Connected Machine agent and `azcmagent connect` using a service principal with placeholders (`<tenant-id>`, `<sub-id>`).
2. Apply Azure Policy and Defender to the Arc server.
3. IoT: create an IoT Hub, register a device with an X.509 certificate or SAS (lab only), send telemetry with the device SDK.
4. Route telemetry to Event Hubs/storage; build an alert.
5. Simulate disconnection; confirm buffering and recovery.

## 10. Architecture patterns and a reference scenario
Factory:
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/08-07-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    PLC[Machines/PLC] --> GW[Edge gateway: anomaly model] --> Hub[IoT Hub] --> TS[(Time-series store)] --> Dash[Dashboards + maintenance alerts]
    Dash --> Cmd[Command back to gateway]
```

</details>

### Worked failure walkthrough: the update that silenced 2,000 devices
1. **What happened.** A new version was sent to all devices at once. It contained a wrong network setting.
2. **Signal.** The number of connected devices falls from 2,000 to zero in ten minutes.
3. **The real problem.** Without a network they cannot receive a correction. People had to drive to 40 sites.
4. **Fix.** Two versions on every device. It starts the new one, and if it cannot reach the cloud within five minutes, it goes back to the old one **by itself**.
5. **Prevent.** Updates in rings: 5 devices, then 50, then one site, then all, with a day in between. Stop automatically when fewer devices report back than expected.

**A second failure: one key for all.** All devices had the same password. One was stolen, and the attacker could speak for all of them. **Fix:** every device has its own certificate, and a single device can be blocked.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Offline operation, redundant links. |
| Security | Device identity, signed updates, network segmentation (OT/IT). |
| Cost Optimization | Bandwidth and device fleet cost (check pricing). |
| Operational Excellence | Fleet management, OTA rollouts, remote diagnostics. |
| Performance Efficiency | Local inference for latency. |

## 12. Security, governance and cost
OT networks need segmentation; certificate lifecycle; physical tamper risks; secure boot.

## 13. Common pitfalls and anti-patterns
- Assuming constant connectivity.
- Unmanaged device fleets.
- Shared device credentials.
- No rollback for firmware.

## 14. Solution Architect decision lens
**Trade-offs:** local autonomy vs central control. **Stakeholder questions:** Connectivity quality? Latency? Regulations? Who maintains sites? **Checklist:** [ ] connectivity plan [ ] device identity [ ] OTA [ ] offline mode [ ] fleet monitoring.

## 15. Glossary
- **Hybrid:** partly in the cloud and partly in your own place.
- **Edge:** computing close to where the data is made.
- **Azure Arc:** manages servers and clusters outside Azure with Azure's tools.
- **IoT Hub:** the Azure service that connects devices.
- **MQTT:** a light protocol for devices.
- **Device twin:** the cloud's copy of a device's state and settings.
- **OTA:** over the air: updating devices from a distance.
- **Store-and-forward:** keep data locally, and send it when the connection returns.
- **OT:** operational technology: the systems that run machines.
- **Gateway:** one front door for all API calls.

## 16. Self-check questions and an exercise
1. What does Azure Arc do?
2. Why store-and-forward?
3. Why device identity?

**Exercise.** Design telemetry for 10,000 retail-store devices with intermittent connectivity.

**Answers.** 1) Extends Azure management to non-Azure resources. 2) Handles offline periods without losing data. 3) Per-device authentication and revocation. Exercise: per-store gateway buffering, MQTT to IoT Hub, per-device certificates, OTA in rings.

## 17. Further reading
- Azure Arc documentation (verify)
- Azure IoT reference architecture (verify)

- [Azure Arc overview](https://learn.microsoft.com/azure/azure-arc/overview) and [Azure IoT reference architecture](https://learn.microsoft.com/azure/architecture/reference-architectures/iot) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Verify:** product names, features and links change often; check current official documentation.

---
**Previous:** [Zero Trust security architecture](06-Zero-Trust-Security-Architecture.md) · **Next:** [Cloud migration and modernisation](08-Cloud-Migration-and-Modernisation.md) · [Learning path](../LEARNING-PATH.md)
