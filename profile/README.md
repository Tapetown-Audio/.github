# Tapetown Audio

Open-source audio workflow tools, format utilities, and reusable browser/CLI libraries built and maintained by [Tapetown Studio](https://www.tapetownstudio.com/) in Aarhus, Denmark.

Every tool in this organization is designed to run locally with zero file uploads, zero accounts, and zero tracking. Audio stays on the musician's or engineer's own machine.

## About Tapetown Studio

Tapetown Studio is an independent recording, mixing, and mastering studio founded in 2011 at Feedback in Viby. Our mix studio operates in central Aarhus, alongside our recording studio on Djursland. We are building [The Reserve](https://thereserve.dk/) at Friland on Djursland, inside Mols Bjerge National Park, about 30 minutes from Aarhus (under 10 minutes from Aarhus Airport), opening in 2027.

Since 2011, the studio team has worked with more than 200 artists across indie rock, post-punk, shoegaze, indie folk, Americana, and live albums. Mastering is handled in-house (Gustav Scheel), and with Emil Thomsen at ET Mastering.

- **Rasmus Bredvig** - producer and mixing engineer ([tapetownstudio.com/rasmus-bredvig](https://www.tapetownstudio.com/rasmus-bredvig) · [ORCID](https://orcid.org/0009-0009-3449-3097))
- **Gustav Scheel** - mixing and mastering engineer ([tapetownstudio.com/gustav-scheel](https://www.tapetownstudio.com/gustav-scheel))

## Public Repositories

Browse all 16 tools and 5 directories organized by record-making workflow stage at **[tools.tapetownstudio.com](https://tools.tapetownstudio.com/)**.

| Tool | Purpose | Web App / Package | License |
| :--- | :--- | :--- | :--- |
| `tapetown-tools-hub` | Canonical workflow index, comparison matrix, and record-making playbooks for all 16 tools and 5 directories | `tools.tapetownstudio.com` | MIT |
| `tapetown-preflight` | Browser-local multitrack and stereo master pre-flight checker (WAV/AIFF headers, alignment, dual-mono, clipping, headroom, DC offset) | `prep.tapetownstudio.com` · `@tapetown-audio/preflight-core` | MIT |
| `tapetown-indie-mcp` | Read-only Model Context Protocol (MCP) server for Tapetown's public independent record label directory, live sessions archive, and studio prep tools | `mcp.tapetownstudio.com` · `@tapetown-audio/indie-mcp` | MIT |
| `mix-notes-markers` | Universal plain-text mix revision notes to DAW markers converter (Pro Tools MIDI, REAPER CSV/Regions, Logic/Cubase/Studio One MIDI, Audacity) | `markers.tapetownstudio.com` · `@tapetown-audio/mix-notes-markers` | MIT |
| `release-credits` | Enter album or live-session credits once to generate Bandcamp, YouTube, distributor, press one-sheet, MusicBrainz/Discogs, and Schema.org `MusicAlbum` JSON-LD outputs | `credits.tapetownstudio.com` · `@tapetown-audio/release-credits` | MIT |
| `phase-lab` | Browser-local multi-mic WAV phase/delay cross-correlation analyzer, 2D bleed & 3:1 rule stage, and comb-filter response lab | `phase.tapetownstudio.com` · `@tapetown-audio/phase-lab` | MIT |
| `vinyl-side-planner` | Vinyl (12"/10"/7"/2xLP) and cassette side-length sequencer, linear groove-velocity visualizer, WAV sub-150 Hz stereo-bass & sibilance check, and cutting cue-sheet exporter | `vinylplanner.tapetownstudio.com` · `@tapetown-audio/vinyl-side-planner` | MIT |
| `recall-sheet` | Open `.recall.json` analog outboard recall sheet studio (SSL Fusion, SSL G-Bus, TEAC 3440, 1176, LA-2A, Pultec, API 550A), Mix Rev 1 vs. Rev 2 diff engine, and printable vector SVG/PDF sheets | `recall.tapetownstudio.com` · `@tapetown-audio/recall-sheet` | MIT |
| `room-acoustics` | Rectangular room modes (axial/tangential/oblique), Bolt & Bonello checks, draggable SBIR & first-reflection SVG floor/elevation plans, and Miki (1990) porous absorber model | `acoustics.tapetownstudio.com` · `@tapetown-audio/room-acoustics` | MIT |
| `tempo-map-extractor` | Browser-local beat & drift tracker, Spacebar tap-along mode, BPM vs. Time SVG curve, and DAW-ready Standard MIDI (`.mid`) tempo map exporter for unquantized live takes | `tempo.tapetownstudio.com` · `@tapetown-audio/tempo-map-extractor` | MIT |
| `session-bag` | Recording Academy P&E Wing archival hygiene checker and RFC 8493 BagIt SHA-256 bit-rot verifier (browser `SubtleCrypto` + Node CLI) | `archive.tapetownstudio.com` · `@tapetown-audio/session-bag` | MIT |
| `ab-match` | Browser-local ITU-R BS.1770-4 loudness-matched A/B/C/D mix and master comparator with attenuate-only level matching, automatic start-offset alignment, and blind A/B mode | `ab.tapetownstudio.com` · `@tapetown-audio/ab-match` | MIT |
| `null-delta` | Browser-local sample-accurate 180-degree polarity-flip null test, automatic FFT offset alignment, 7-band frequency delta analyzer, 3-way A/B/Delta auditioning, and 24-bit residual WAV export | `null.tapetownstudio.com` · `@tapetown-audio/null-delta` | MIT |
| `patchbay-craft` | Declarative `.patchbay.json` studio generating 1:1 millimeter-calibrated printable 19-inch 48-pt TRS and 96-pt TT patchbay strips with a 100.0 mm calibration ruler, DB25 AES59 pinouts, and auto signal-flow SVG | `patchbay.tapetownstudio.com` · `@tapetown-audio/patchbay-craft` | MIT |
| `stream-norm` | Browser-local ITU-R BS.1770-4 and EBU R128 streaming loudness normalization simulator and dynamic headroom matrix across Spotify, Apple Music, YouTube, Tidal, Amazon Music, Deezer, and Bandcamp | `loudness.tapetownstudio.com` · `@tapetown-audio/stream-norm` | MIT |
| `ir-sweep` | Browser-local Angelo Farina Exponential Sine Sweep room, spring, and cabinet Impulse Response capturer, FFT deconvolver, ISO 3382 Schroeder RT60 analyzer, ConvolverNode auditioner, and 24-bit WAV IR exporter | `ir.tapetownstudio.com` · `@tapetown-audio/ir-sweep` | MIT |
| `split-sheet` | Zero-account, browser-local songwriting, publishing, and master recording split-sheet builder and printable PDF generator with Release Credits JSON handoff | `splits.tapetownstudio.com` · `@tapetown-audio/split-sheet` | MIT |

## Free Tapetown Directories

- [Indie Record Labels Directory](https://indielabels.tapetownstudio.com/)
- [Tapetown Sessions Archive](https://sessions.tapetownstudio.com/)
- [Vinyl Pressing Plant Directory](https://vinylpressing.tapetownstudio.com/)
- [Cassette Duplication Plant Directory](https://cassetteduplication.tapetownstudio.com/)
- [Music Blogs Directory](https://musicblogs.tapetownstudio.com/)

## Licensing & Citation

- Code repositories are licensed under the **MIT License** unless noted otherwise.
- Open datasets and documentation schemas are licensed under **CC-BY-4.0**.
- Every repository includes a `CITATION.cff` file for academic, press, and documentation references.
