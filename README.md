# DetNetWiFi — Documentation Repository

This repository collects the publications, tutorials, presentations, demo materials, and student theses produced by the **DetNetWiFi** research project at [fortiss GmbH](https://www.fortiss.org).

DetNetWiFi extends the IETF DetNet and IEEE TSN standards to Wi-Fi, covering time synchronisation (FTM/PTP), time-aware scheduling (TWT/TAS), multi-AP coordination (co-OFDMA), and QoS traffic classification over IEEE 802.11ax (Wi-Fi 6) networks.

---

## Repository layout

```
Papers/                 — peer-reviewed publications
Demos_Tutorials/        — tutorial slide decks and demo videos/posters
Presentations/          — keynotes and conference presentations
Reports/                — internal technical reports
Thesis_and_projects/    — master theses and student research projects
```

---

## Papers

| File | Venue | Year | Topic |
|------|-------|------|-------|
| [2026-Dynamic-RU-Allocation.pdf](Papers/2026-Dynamic-RU-Allocation.pdf) | arXiv (under submission) | 2026 | Dynamic Resource-Unit Allocation for Wi-Fi 6 OFDMA in DetNetWiFi |
| [2024-BookChapter\_DetNetWiFi.pdf](Papers/2024-BookChapter_DetNetWiFi.pdf) | Book chapter | 2024 | Comprehensive overview of the DetNetWiFi framework, architecture, and results |
| [2024-WPMC2024-Co-OFDMA-ProbabilisticAlg.pdf](Papers/2024-WPMC2024-Co-OFDMA-ProbabilisticAlg.pdf) | IEEE WPMC | 2024 | Probabilistic co-OFDMA channel-sharing algorithm for multi-AP DetNetWiFi |
| [2023-WiMob2023-FTM-Multi-AP-TSN.pdf](Papers/2023-WiMob2023-FTM-Multi-AP-TSN.pdf) | IEEE WiMob | 2023 | FTM-based ranging and synchronisation in multi-AP TSN scenarios |
| [2022-IEEENOMS2022\_TSNWiFi\_Schneider\_Sofia\_Kovatsch.pdf](Papers/2022-IEEENOMS2022_TSNWiFi_Schneider_Sofia_Kovatsch.pdf) | IEEE NOMS | 2022 | Initial TSN-over-Wi-Fi framework: TWT-based time-aware scheduling and wired/wireless TSN integration |
| [2022-WPMC2022-TSNWiFi\_TimeSync-7.pdf](Papers/2022-WPMC2022-TSNWiFi_TimeSync-7.pdf) | IEEE WPMC | 2022 | FTM-based time synchronisation for TSN Wi-Fi (FTM-PTP proposal) |

---

## Demos and Tutorials

| File | Year | Description |
|------|------|-------------|
| [2026-detnetwifi\_carousel.pdf](Demos_Tutorials/2026-detnetwifi_carousel.pdf) | 2026 | Demo carousel / poster summarising the current DetNetWiFi prototype |
| [2026-detnetwifi\_demo\_v2.mp4](Demos_Tutorials/2026-detnetwifi_demo_v2.mp4) | 2026 | Recorded demonstration video (ns-3.48 scenarios: TSNWifi, Scenario1, FTM, DRA, QoS) |
| [2022-IEEE\_WPMC2022\_Tutorial\_PartI.pdf](Demos_Tutorials/2022-IEEE_WPMC2022_Tutorial_PartI.pdf) | 2022 | IEEE WPMC Tutorial Part I — introduction to TSN, DetNet, and the Wi-Fi extension challenges |
| [2022-IEEE\_WPMC2022\_Tutorial\_PartII\_Multi-AP-Coordination\_Khelifi.pdf](Demos_Tutorials/2022-IEEE_WPMC2022_Tutorial_PartII_Multi-AP-Coordination_Khelifi.pdf) | 2022 | IEEE WPMC Tutorial Part II — multi-AP coordination and co-OFDMA concepts |
| [2022-IEEE\_WPMC2022\_Tutorial\_partIII\_v1.pdf](Demos_Tutorials/2022-IEEE_WPMC2022_Tutorial_partIII_v1.pdf) | 2022 | IEEE WPMC Tutorial Part III — ns-3 simulation framework walkthrough |

---

## Presentations

| File | Event | Year | Topic |
|------|-------|------|-------|
| [HannoverMesse2023\_5G\_Wireless\_DetNetWiFi\_RuteCSofia.pdf](Presentations/HannoverMesse2023_5G_Wireless_DetNetWiFi_RuteCSofia.pdf) | Hannover Messe | 2023 | 5G and Wi-Fi deterministic networking — DetNetWiFi demonstrator |
| [ftm\_wimob2023\_1\_.pdf](Presentations/ftm_wimob2023_1_.pdf) | IEEE WiMob | 2023 | FTM-based time synchronisation — conference presentation slides |
| [IIoT\_IARIAICNS2021\_KeynoteWireless.pdf](Presentations/IIoT_IARIAICNS2021_KeynoteWireless.pdf) | IARIA ICNS (Keynote) | 2021 | Wireless IIoT: challenges and deterministic networking over Wi-Fi |

---

## Theses and Student Projects

| File | Type | Year | Topic |
|------|------|------|-------|
| [Master\_Thesis\_DRA\_SaiMada\_2025.pdf](Thesis_and_projects/Master_Thesis_DRA_SaiMada_2025.pdf) | Master thesis | 2025 | Dynamic Resource-Unit Allocation (DRA) for Wi-Fi 6 OFDMA in DetNetWiFi (Sai Geetha Mada) |
| [FTM-Multi-AP-Master.pdf](Thesis_and_projects/FTM-Multi-AP-Master.pdf) | Master thesis | 2023 | FTM-based ranging and time synchronisation for multi-AP TSN scenarios |
| [FTM\_researchproject2022.pdf](Thesis_and_projects/FTM_researchproject2022.pdf) | Research project | 2022 | Fine Timing Measurement protocol implementation and validation in ns-3 |

---

## Simulation Code

### ns-3.48 (latest) — `detnetwifi-ns48`

The most recent codebase targets **ns-3.48** and is maintained in the sibling repository **`detnetwifi-ns48`** — see its own `README.md` for full installation and usage instructions.

Key contents:

| Path | Purpose |
|------|---------|
| `src/tsnwifi/` | New `tsnwifi` ns-3 module: Wi-Fi setup, FTM-based time sync, TWT sleep/awake cycle, STA priority, action-frame injection |
| `src/wifi/model/` & `src/wifi/helper/` | Modified ns-3.48 wifi files adding FTM (802.11mc) support and TSN hooks |
| `scratch/tsn-example1…5/` | Wired TSN baseline examples |
| `scratch/Dynamic-RU-Allocation/` | Wi-Fi 6 dynamic RU allocation (DRA) |
| `scratch/QoS-Traffic-Classes/` | QoS traffic class shaping with Time-Aware Shaper |
| `scratch/TSNWifi/` | Mixed wired+wireless TSN with TWT scheduling |
| `scratch/DetNetWifi-Scenario1/` | Multi-AP co-OFDMA with FTM time synchronisation |
| `scratch/DetNetWifi-FTM-example/` | Standalone FTM ranging example |
| `demo/detnetwifi_demo_v2.mp4` | Narrated demo video covering all scenarios |

Quick install:

```bash
git clone <detnetwifi-ns48-url> detnetwifi-ns48
cd detnetwifi-ns48
./install.sh /path/to/ns-allinone-3.48/ns-3.48
cd /path/to/ns-allinone-3.48/ns-3.48
./ns3 configure --enable-examples --enable-tests
./ns3 build
./ns3 run DetNetWiFI_Scenario1
```

### ns-3.36

```bash
git clone https://git.fortiss.org/iiot/ns3-detnetwifi-framework/ns3-36-detnetwifi.git
```

Copy `src/{clock,tsnwifi,core,network,wifi,tsn}` and `scratch/` into your ns-3.36.1 tree, then:

```bash
./ns3 configure --enable-examples --enable-tests
./ns3 build
```

### ns-3.34 (original)

```bash
git clone https://git.fortiss.org/iiot_external/detnetwifi-ns3.git
```

Build with:

```bash
./waf configure --cxx-standard=-std=c++17
./waf build
```

---

## Version history

| Version | Main contributors | Year |
|---------|------------------|------|
| ns-3.34 (original) | Sugandh Mohan, Chitiphat Chongaroemsang, Ahmed Ansari, Manel Khelifi, Rute C. Sofia | 2022–2023 |
| ns-3.36 port | Samyuktha Indrasena, Sai Geetha Mada, Rute C. Sofia | 2024–2025 |
| ns-3.48 port | Rute C. Sofia | 2026 |

---

## License

GNU General Public License version 2. See individual source files for copyright notices.
