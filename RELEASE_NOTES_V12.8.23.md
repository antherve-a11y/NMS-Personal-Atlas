# 🚀 NMS Personal Atlas V12.8.23 — Explore • Scan • Identify

**Standalone Windows Edition · Français / English / Deutsch · December 15, 2026**

NMS Personal Atlas is a free, independent companion application for No Man's Sky. It turns compatible game-save data into an interactive personal atlas of star systems, planets, discoveries, companions, fleets, equipment, settlements, infrastructure and galactic trade, without modifying original game saves.

V12.8.23 brings together the improvements developed since the public V12.8.4 release, with a particular focus on space exploration, settlements, persistent discovery history and a cleaner player-facing interface.

## 🌌 Cosmos — a more personal space exploration experience

- Improved space POI classification using supported native game identifiers and reference tables, rather than guesses based on procedural names.
- A dedicated personal discovery gallery, distinguishing local save-journal entries, detected objects, map observations and individually supported personal discoveries.
- Automatic synchronization of supported space exploration information, scoped to the selected profile, save context and star system.
- More conservative identification and deduplication: clearly redundant provisional visual cards are hidden without deleting journal entries or changing counters.
- Streamlined Systems and Cosmos views, with redundant displays and research-only panels removed from the normal player interface.
- Unsupported types and unproven totals remain explicitly unknown. A visible object or a native Discovered/Completed state does not automatically establish a personal visit.

## 🏘️ Settlements — detailed building analysis

- Expanded settlement overview and a dedicated building gallery based on supported save data.
- Individual building cards, C/B/A/S class badges, class filters and detailed building comparisons.
- Available information on productivity, maintenance costs, maximum population, happiness and Sentinel-related effects, where supported by the evidence.
- Supported building names, upgrade stages and reconstructed contributions, with conditional estimates distinguished from observed values. Decorative objects and settlement hubs are excluded from the normal building gallery.
- Reconstructed building contributions are not presented as universally exact net settlement totals.

## 🪐 Live Sync and persistent exploration history

- Stable intermediate save snapshots are captured and queued in order, helping retain exploration history even when new saves arrive rapidly.
- Lightweight history processing avoids recalculating every ship, companion, settlement and trade view for each frequent save.
- Improved planetary discovery displays using current save information and previously retained Atlas history. Missing records are not automatically treated as zero discoveries.
- Multi-Atlas profile and context separation remain central to the design. Back up personal data before upgrading.

## 🧬 Companions, interface and distribution

- Consistent C/B/A/S visual badges for supported companion statistics, without changing the underlying grade calculations.
- Previously introduced Xeno damage, shield and protection previews are retained, including uncertainty markers where applicable.
- Cleaner Cosmos navigation and gallery presentation, with player-facing information prioritized over development diagnostics.
- French, English and German interface support, bundled runtime, illustrations, icons and application resources.
- Complete standalone Windows ZIP; no separate Python installation is required for normal startup.

## 🛡️ Security and transparency

**VirusTotal: 0/47 detections — December 15, 2026 (reported scan).**

Archive: `NMS_Personal_Atlas_V12.8.23.zip`

SHA-256: `b7e10a610a1c16cc434f533fbfc993f6b08de752804bd238ac7953ff5cf4b0a6`

[View the VirusTotal report](https://www.virustotal.com/gui/file/b7e10a610a1c16cc434f533fbfc993f6b08de752804bd238ac7953ff5cf4b0a6/detection) · [Security policy](https://github.com/antherve-a11y/NMS-Personal-Atlas/blob/main/SECURITY.md)

The result applies only to the exact archive matching this SHA-256. Some engines did not complete analysis; a zero-detection result is not a guarantee of safety or a comprehensive security audit. Atlas is designed not to modify original game saves. Some features, including Cosmos synchronization and optional equipment diagnostics, use read-only Windows process-memory access. Keep antivirus protection enabled.

## 💻 Installation / upgrade

Windows 10/11, 64-bit. No separate Python installation is required.

1. Download the complete V12.8.23 ZIP from this GitHub Release.
2. Back up your existing Atlas installation, `NMSFaunaAnalyzerData` and any isolated Multi-Atlas profile data.
3. Extract the entire archive into a new writable folder outside the game installation.
4. Open the NMS Personal Atlas folder and run `LANCER_ATLAS.cmd`. Keep the console open while using Atlas.
5. Select your Multi-Atlas save slot and check your retained discovery history before removing your old installation.

Atlas opens locally in your browser, normally at http://127.0.0.1:8532. Do not delete your personal data directory. The supplied integrity and offline-runtime verification scripts can help diagnose installation problems.

## ❤️ Special thanks

Thank you to all Travelers for their feedback and testing, especially Drekwaris, NaloMeli, Nyrdin, mariusv-github, and the creator's brother for his support.

NMS Personal Atlas is an independent community project developed with significant AI assistance and guided by technical research, testing and player feedback. It is not affiliated with or endorsed by Hello Games.

**See you among the stars, Travelers! ✨**
