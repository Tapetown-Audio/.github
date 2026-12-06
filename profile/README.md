# Tapetown Audio

Open-source audio workflow tools, format utilities, and reusable browser/CLI libraries built and maintained by [Tapetown Studio](https://www.tapetownstudio.com/) in Aarhus, Denmark.

Every tool in this organization is designed to run locally with zero file uploads, zero accounts, and zero tracking. Audio stays on the musician's or engineer's own machine.

## About Tapetown Studio

Tapetown Studio is an independent recording, mixing, and mastering studio founded in 2011 at Feedback in Viby. Our mix studio operates in central Aarhus, alongside our recording studio on Djursland. We are building [The Reserve](https://thereserve.dk/) at Friland on Djursland, inside Mols Bjerge National Park, about 30 minutes from Aarhus (under 10 minutes from Aarhus Airport), opening in 2027.

Since 2011, the studio team has worked with more than 200 artists across indie rock, post-punk, shoegaze, indie folk, Americana, and live albums. Mastering is handled in-house (Gustav Scheel), and with Emil Thomsen at ET Mastering.

- **Rasmus Bredvig** - producer and mixing engineer ([tapetownstudio.com/rasmus-bredvig](https://www.tapetownstudio.com/rasmus-bredvig) · [ORCID](https://orcid.org/0009-0009-3449-3097))
- **Gustav Scheel** - mixing and mastering engineer ([tapetownstudio.com/gustav-scheel](https://www.tapetownstudio.com/gustav-scheel))

## Public Repositories

| Tool | Purpose | Web App / Package | License |
| :--- | :--- | :--- | :--- |
| `tapetown-preflight` | Browser-local multitrack and stereo master pre-flight checker (WAV/AIFF headers, alignment, dual-mono, clipping, headroom, DC offset) | `prep.tapetownstudio.com` · `@tapetown-audio/preflight-core` | MIT |
| `tapetown-indie-mcp` | Read-only Model Context Protocol (MCP) server for Tapetown's public independent record label directory, live sessions archive, and studio prep tools | `mcp.tapetownstudio.com` · `@tapetown-audio/indie-mcp` | MIT |
| `mix-notes-markers` | Universal plain-text mix revision notes to DAW markers converter (Pro Tools MIDI, REAPER CSV/Regions, Logic/Cubase/Studio One MIDI, Audacity) | `markers.tapetownstudio.com` · `@tapetown-audio/mix-notes-markers` | MIT |
| `release-credits` | Enter album or live-session credits once to generate Bandcamp, YouTube, distributor, press one-sheet, MusicBrainz/Discogs, and Schema.org `MusicAlbum` JSON-LD outputs | `credits.tapetownstudio.com` · `@tapetown-audio/release-credits` | MIT |

## Free Tapetown Directories

- [Indie Record Labels Directory](https://indielabels.tapetownstudio.com/)
- [Tapetown Sessions Archive](https://sessions.tapetownstudio.com/)
- [Vinyl Pressing Plant Directory](https://vinylpressing.tapetownstudio.com/)
- [Cassette Duplication Plant Directory](https://cassetteduplication.tapetownstudio.com/)

## Licensing & Citation

- Code repositories are licensed under the **MIT License** unless noted otherwise.
- Open datasets and documentation schemas are licensed under **CC-BY-4.0**.
- Every repository includes a `CITATION.cff` file for academic, press, and documentation references.
