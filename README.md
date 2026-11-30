<div align="center">

  <a href="https://github.com/NousResearch/hermes-agent">
    <img src="https://github.com/user-attachments/assets/ac2f5702-c842-4b2e-9340-737481fa0ece" width="96" height="96" alt="Nous Research Hermes mark" />
  </a>

  # Hermes Plugins

  **Make Hermes your own.**

  Desktop panels, agent tools, web backends and model providers for [Hermes Agent](https://github.com/NousResearch/hermes-agent).
  Every one is listed in the official Hermes plugin catalog, pinned to a reviewed commit, one command away.

  <sub>POWERED BY <a href="https://github.com/NousResearch/hermes-agent">HERMES AGENT</a> &nbsp;·&nbsp; COMMUNITY PLUGINS &nbsp;·&nbsp; <!-- COUNT -->30<!-- /COUNT --> IN THE CATALOG &nbsp;·&nbsp; <!-- OUTSIDE_COUNT -->7<!-- /OUTSIDE_COUNT --> MORE OUTSIDE IT</sub>

  <br /><br />

  [Browse the site](https://adolanium.github.io/hermes-plugins/) &nbsp;·&nbsp; [The plugins](#the-collection) &nbsp;·&nbsp; [Outside the catalog](#outside-the-catalog) &nbsp;·&nbsp; [Install one](#install-one-in-two-commands) &nbsp;·&nbsp; [How this list is built](#how-this-list-is-built)

</div>

![A dithered colonnade of retro windows, each holding a plugin's emblem, presented by a statue of Hermes](assets/hero.webp)

## Powered by Hermes

These are community plugins for [Hermes Agent](https://github.com/NousResearch/hermes-agent), the open agent from Nous Research. Each one plugs into a public Hermes surface (a Desktop panel, an agent tool, a web or model provider) and none of them patch Hermes itself.

The plugins in [The collection](#the-collection) are in the [Hermes plugin catalog](https://hermes-agent.nousresearch.com/docs/plugins/by/adolanium). That means a maintainer reviewed each one, and every install checks out the exact commit that was reviewed. The ones [outside the catalog](#outside-the-catalog) install straight from GitHub instead.

## The collection

<!-- PLUGINS:START -->
<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-asgard"><img src="assets/banners/hermes-asgard.webp" alt="Asgard banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-asgard">Asgard</a></strong> &nbsp;<sub>DESKTOP · v0.2.2</sub><br />Twelve Norse gods carved in runestone and wood: Odin, Thor, Freyja, Loki, Frigg, Baldur, Tyr, Heimdall, Hel, Skadi, Freyr and Bragi, as Hermes Desktop themes. Install once, then switch with /skin &lt;name&gt;. Matching terminal skins ship in cli/skins.<br /><code>hermes plugins install hermes-asgard</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-borealis"><img src="assets/banners/hermes-borealis.webp" alt="Borealis banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-borealis">Borealis</a></strong> &nbsp;<sub>DESKTOP · v0.3.0</sub><br />A Hermes Desktop theme with a live dithered landscape behind the window: aurora curtains over mountain ridges and a mirroring lake by night, a two-ink pink and teal dawn by day. Install once, then switch with /skin borealis.<br /><code>hermes plugins install hermes-borealis</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-data"><img src="assets/banners/data.webp" alt="Hermes Data banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-data">Hermes Data</a></strong> &nbsp;<sub>DESKTOP · v0.1.8</sub><br />An agentic report page. Open an Excel workbook, a CSV or a JSON file and Hermes finds the story: it suggests a headline and a handful of charts, and you accept the ones you want onto the page. Every number on a chart is computed from your rows; the model picks columns and wording, never figures. Ask about the table or about one chart and an agent answers with a chart and its sources. Split a chart by a second column, point at any mark and list the rows behind it, export the report as a web page, Markdown or SVG. Once you allow it, any chat can read your reports and propose charts.<br /><code>hermes plugins install data</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-osint-map"><img src="assets/banners/hermes-osint-map.webp" alt="Hermes OSINT Map banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-osint-map">Hermes OSINT Map</a></strong> &nbsp;<sub>DESKTOP · v0.5.0</sub><br />A live situational-awareness globe in Hermes Desktop: earthquakes (USGS), disaster alerts (GDACS), natural events (NASA EONET), US severe weather (NWS), military and nearby aircraft (adsb.lol), satellites propagated live from CelesTrak elements, GDELT news incidents, about 5,000 official traffic cameras (Transport for London, with its short JamCam video clips, Caltrans, the Hong Kong Transport Department and Singapore LTA), shipping chokepoints and an opt-in live cyber-attack layer on a dithered 3D globe, with satellite orbits, aircraft tracks, a camera wall, a tour of what matters right now, day and night shading and night-vision, thermal and CRT looks, country dossiers (World Bank facts, events, headlines), NOAA space weather, markets, a feed of events, headlines and alerts, and a passive recon toolkit (DNS, RDAP, TLS, security headers, CT subdomains, CVE with CISA KEV, IP, GitHub, MAC). Seven agent tools (osint_situation, osint_events, osint_country, osint_recon, osint_news, osint_watch, osint_show) answer from the same sources in any chat; osint_show lets Hermes fly the Desktop globe, pin places and switch layers while it answers, and the page&#39;s Brief me, Ask Hermes and dossier buttons open a chat that uses them. In Hermes Desktop, answers about a place end with a live map card. Watches check an area on a schedule and alert only on new events. No keys needed; an optional TWELVEDATA_API_KEY (plugin setting, read through Hermes&#39;s secret scope) adds equities and commodities. Unofficial; not affiliated with any data provider.<br /><code>hermes plugins install hermes-osint-map</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-sheets"><img src="assets/banners/sheets.webp" alt="Hermes Sheets banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-sheets">Hermes Sheets</a></strong> &nbsp;<sub>DESKTOP · v0.1.10</sub><br />An agentic spreadsheet. Ask for a sheet and a Hermes agent finds the rows on the web, each with its source, or bring your own. Hermes suggests typed columns, fills only the ones you pick, explains what the answers add up to, and, once you allow it, lets any chat read your grids and propose cells, columns and rows that you approve and can undo. Formula columns, a totals row, cell formatting with highlight rules, and Excel import and export are built in.<br /><code>hermes plugins install sheets</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-whiteboard"><img src="assets/banners/whiteboard.webp" alt="Hermes Whiteboard banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-whiteboard">Hermes Whiteboard</a></strong> &nbsp;<sub>DESKTOP · v0.1.10</sub><br />An agentic whiteboard. Say what you&#39;re planning and Hermes lays it out as a route, columns or a map, with hand-drawn stickers. Add rough notes and Hermes proposes groups, owners and action items that you accept one by one and can take back. Hand an action item to Hermes and an agent does it on the board and delivers the result next to the note with its sources, or run the whole route and get a brief at the end. Select anything and ask about it. Once you allow it, any chat can read your boards and propose changes. Link a board to the chat its work is in: the board shows what that chat is doing, and the chat hears what you change on the board. Send notes to Hermes Kanban or lay a Kanban board out as a whiteboard.<br /><code>hermes plugins install whiteboard</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-kemet"><img src="assets/banners/hermes-kemet.webp" alt="Kemet banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-kemet">Kemet</a></strong> &nbsp;<sub>DESKTOP · v0.2.2</sub><br />Twelve Egyptian gods in painted relief and gold leaf: Thoth, Ra, Isis, Osiris, Anubis, Horus, Bastet, Sekhmet, Set, Nut, Ptah and Hathor, as Hermes Desktop themes. Install once, then switch with /skin &lt;name&gt;. Matching terminal skins ship in cli/skins.<br /><code>hermes plugins install hermes-kemet</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-ledgerline"><img src="assets/banners/hermes-ledgerline.webp" alt="Ledgerline banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-ledgerline">Ledgerline</a></strong> &nbsp;<sub>DESKTOP · v0.1.10</sub><br />Inspect session costs and usage in Hermes Desktop.<br /><code>hermes plugins install hermes-ledgerline</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-memory-pane"><img src="assets/banners/hermes-memory-pane.webp" alt="Memory Pane banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-memory-pane">Memory Pane</a></strong> &nbsp;<sub>DESKTOP · v0.1.0</sub><br />A Hermes Desktop pane for the built-in memory: see what the focused chat remembered, updated or forgot, and edit, delete or undo any entry without leaving the conversation. Works alongside the built-in memory; not a memory provider.<br /><code>hermes plugins install hermes-memory-pane</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-nous-prices"><img src="assets/banners/hermes-nous-prices.webp" alt="Nous Prices banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-nous-prices">Nous Prices</a></strong> &nbsp;<sub>DESKTOP · v0.1.4</sub><br />Browse Nous Portal model prices and account balances in Hermes Desktop.<br /><code>hermes plugins install hermes-nous-prices</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-office"><img src="assets/banners/hermes-office.webp" alt="Office banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-office">Office</a></strong> &nbsp;<sub>DESKTOP</sub><br />View and manage Bot Mode agents in a shared office in Hermes Desktop.<br /><code>hermes plugins install hermes-office</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-pantheon"><img src="assets/banners/hermes-pantheon.webp" alt="Pantheon banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-pantheon">Pantheon</a></strong> &nbsp;<sub>DESKTOP · v0.4.2</sub><br />Eighteen Hermes Desktop themes in dithered classical marble, one god each: all twelve Olympians plus Hades, Nyx, Helios, Selene and Medusa. Install once, then switch with /skin &lt;name&gt;. Matching terminal skins ship in cli/skins.<br /><code>hermes plugins install hermes-pantheon</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-resetwatch"><img src="assets/banners/hermes-resetwatch.webp" alt="Resetwatch banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-resetwatch">Resetwatch</a></strong> &nbsp;<sub>DESKTOP · v0.2.30</sub><br />Track subscription quotas and reset times in Hermes Desktop.<br /><code>hermes plugins install hermes-resetwatch</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-rss"><img src="assets/banners/hermes-rss.webp" alt="RSS banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-rss">RSS</a></strong> &nbsp;<sub>DESKTOP · v0.0.6</sub><br />Read RSS and Atom feeds and discuss articles in Hermes Desktop.<br /><code>hermes plugins install hermes-rss</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-session-diff"><img src="assets/banners/hermes-session-diff.webp" alt="Session Diff banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-session-diff">Session Diff</a></strong> &nbsp;<sub>DESKTOP</sub><br />Persistent session file diffs, run comparisons, and individual edit history in Hermes Desktop.<br /><code>hermes plugins install hermes-session-diff</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-ssh"><img src="assets/banners/hermes-ssh.webp" alt="SSH banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-ssh">SSH</a></strong> &nbsp;<sub>DESKTOP</sub><br />Manage SSH connections and remote workspaces in Hermes Desktop.<br /><code>hermes plugins install hermes-ssh</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-stave"><img src="assets/banners/stave.webp" alt="Stave banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-stave">Stave</a></strong> &nbsp;<sub>DESKTOP · v0.1.0</sub><br />Describe a piece of music and Hermes writes it as sheet music in Hermes Desktop: it plans the form, writes every bar in ABC notation, checks bar lengths, instrument ranges, guitar chord shapes and syntax and repairs what fails, then engraves the score. Playback lights each note as it sounds, guitar parts get TAB, and you change any bars you select by asking in words, with undo. Exports PDF, SVG, MIDI, WAV and ABC. Two agent tools (stave_check, stave_open) and the stave:compose skill let any chat compose and open pieces on the page.<br /><code>hermes plugins install stave</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-tailscale"><img src="assets/banners/hermes-tailscale.webp" alt="Tailscale banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-tailscale">Tailscale</a></strong> &nbsp;<sub>DESKTOP · v0.0.10</sub><br />Browse Tailscale devices and connect to remote Hermes instances in Hermes Desktop.<br /><code>hermes plugins install hermes-tailscale</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-terminal"><img src="assets/banners/hermes-terminal.webp" alt="Terminal banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-terminal">Terminal</a></strong> &nbsp;<sub>DESKTOP · v0.0.5</sub><br />Run the Hermes terminal interface in a Hermes Desktop workspace tab.<br /><code>hermes plugins install hermes-terminal</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-toolsmith"><img src="assets/banners/hermes-toolsmith.webp" alt="Toolsmith banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-toolsmith">Toolsmith</a></strong> &nbsp;<sub>DESKTOP · v1.0.1</sub><br />Local developer tools, transformation recipes, and reviewed chat handoff inside Hermes Desktop.<br /><code>hermes plugins install hermes-toolsmith</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-lang-he"><img src="assets/banners/hermes-lang-he.webp" alt="Hebrew banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-lang-he">Hebrew</a></strong> &nbsp;<sub>GENERAL · v0.1.0</sub><br />Hebrew (עברית) language pack for Hermes — core CLI, gateway and tips (3,396 of 3,486 keys on main), TUI (1,331 of 1,356) and Desktop (5,153 of 5,245), with Desktop flipped right-to-left. Hermes bundles no Hebrew, so the pack ships all three catalogs; values identical to English and entries whose English wording depends on an argument (on/off, show/hide) are omitted so they fall back to English.<br /><code>hermes plugins install hermes-lang-he</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-clinepass"><img src="assets/banners/clinepass.webp" alt="ClinePass banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-clinepass">ClinePass</a></strong> &nbsp;<sub>MODELS · v1.2.3</sub><br />ClinePass model provider with live model discovery and a curated fallback catalog.<br /><code>hermes plugins install clinepass</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-gadget-sdk"><img src="assets/banners/gadget.webp" alt="Hermes Gadget banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-gadget-sdk">Hermes Gadget</a></strong> &nbsp;<sub>PLATFORMS · v0.6.0</sub><br />Talk to your Hermes from small ESP32 devices with a screen, microphone and speaker: hold a button, ask, and hear the answer. Adds a gateway platform where each device is a chat, plus tools to list devices, show a card on a screen and run device actions (LEDs, relays).<br /><code>hermes plugins install gadget</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-devin"><img src="assets/banners/devin.webp" alt="Hermes Devin banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-devin">Hermes Devin</a></strong> &nbsp;<sub>TOOLS · v0.1.1</sub><br />Delegate coding tasks to the Devin CLI, on your computer or in Devin Cloud, with live progress cards and change review in Hermes Desktop. Every launch goes through Hermes approval; Cloud runs need a separate Cloud-managed-permissions confirmation.<br /><code>hermes plugins install devin</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-tripo"><img src="assets/banners/hermes-tripo.webp" alt="Hermes Tripo banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-tripo">Hermes Tripo</a></strong> &nbsp;<sub>TOOLS · v0.4.0</sub><br />Make 3D models with Tripo from text, photos or four views, then rig, animate, split into parts, re-UV and convert them for Godot, Unity, Unreal, Roblox, AR or printing. Results open in an interactive 3D viewer inside Hermes Desktop, with a library that shows where each model came from, and every credit-spending call asks first with its cost.<br /><code>hermes plugins install hermes-tripo</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-plugin-openalex"><img src="assets/banners/openalex.webp" alt="OpenAlex banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-plugin-openalex">OpenAlex</a></strong> &nbsp;<sub>TOOLS</sub><br />Scholarly search, citation traversal, grouped counts, and fulltext access through OpenAlex with session spending limits.<br /><code>hermes plugins install openalex</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-plugin-shodan"><img src="assets/banners/shodan.webp" alt="Shodan banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-plugin-shodan">Shodan</a></strong> &nbsp;<sub>TOOLS</sub><br />Search internet-connected hosts, open ports, DNS and CVEs through Shodan, with a credit ledger that stops before your monthly query credits run out.<br /><code>hermes plugins install shodan</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-voice-lab"><img src="assets/banners/hermes-voice-lab.webp" alt="Voice Lab banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-voice-lab">Voice Lab</a></strong> &nbsp;<sub>VOICE · v0.5.0</sub><br />A voice you can play inside Hermes, made by a physical model of a throat, tongue, lips and nose with air pushed through them in real time: no samples and no TTS model. Drag her tongue and lips on a side-profile portrait with a live cutaway, play notes and sing lyrics from the keyboard, beatbox on pads. The agent plays her too: it speaks lines, writes songs and beats, changes her voice, and jams with you (play a phrase, pause, and Hermes sings an answer).<br /><code>hermes plugins install hermes-voice-lab</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-cloudflare-web-search"><img src="assets/banners/cloudflare-web-search.webp" alt="Cloudflare Web Search banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-cloudflare-web-search">Cloudflare Web Search</a></strong> &nbsp;<sub>WEB · v1.0.1</sub><br />Cloudflare Web Search backend for Hermes&#39; existing web_search tool, with Ceramic, Exa, or Linkup selected in plugin settings. Search only; keep a separate extract backend.<br /><code>hermes plugins install cloudflare-web-search</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-jina"><img src="assets/banners/hermes-jina.webp" alt="Hermes Jina banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-jina">Hermes Jina</a></strong> &nbsp;<sub>WEB · v0.1.0</sub><br />Jina Reader web backend for web_extract (r.jina.ai, works without a key) and web_search<br /><code>hermes plugins install hermes-jina</code></td>
</tr>
</table>
<!-- PLUGINS:END -->

## Outside the catalog

<!-- OUTSIDE_COUNT -->7<!-- /OUTSIDE_COUNT --> more public plugins that aren't in the Hermes catalog yet: under review, experimental, or not submitted. They install straight from GitHub at the latest commit and haven't been reviewed by Hermes maintainers, so read each README before you install.

<!-- OUTSIDE:START -->
<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-glyphwake"><img src="assets/banners/glyphwake.webp" alt="Glyphwake banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-glyphwake">Glyphwake</a></strong> &nbsp;<sub>DESKTOP · v0.1.0 · NOT IN CATALOG</sub><br />Click the empty chat in Hermes Desktop and watch a wave of ASCII characters decode into a wordmark.<br /><code>hermes plugins install Adolanium/hermes-glyphwake</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-horizon"><img src="assets/banners/hermes-horizon.webp" alt="Horizon banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-horizon">Horizon</a></strong> &nbsp;<sub>DESKTOP · v0.1.0 · NOT IN CATALOG</sub><br />Horizon: a live dithered Earth theme for Hermes Desktop. Real coastlines, the real day and night line, and city lights on the horizon.<br /><code>hermes plugins install Adolanium/hermes-horizon</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-nous"><img src="assets/banners/hermes-nous.webp" alt="Nous banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-nous">Nous</a></strong> &nbsp;<sub>DESKTOP · v0.2.0 · NOT IN CATALOG</sub><br />Nous Research characters as 80s game heroes: themes for Hermes Desktop in light and dark.<br /><code>hermes plugins install Adolanium/hermes-nous</code></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-threatmap"><img src="assets/banners/hermes-threatmap.webp" alt="Threat Map banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-threatmap">Threat Map</a></strong> &nbsp;<sub>DESKTOP · v0.1.0 · NOT IN CATALOG</sub><br />A dithered 3D globe of live cyberattacks inside Hermes Desktop, from Check Point&#39;s public threat map feed. Unofficial and for personal, non-commercial use; a demo mode runs without the live feed.<br /><a href="https://github.com/Adolanium/hermes-threatmap#readme">Setup guide</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/Flymes"><img src="assets/banners/flymes.webp" alt="Flymes banner" /></a><br /><strong><a href="https://github.com/Adolanium/Flymes">Flymes</a></strong> &nbsp;<sub>TOOLS · v0.3.0 · NOT IN CATALOG</sub><br />An experiment: a simulated fruit fly connectome, built from real fly brain wiring, picks the agent&#39;s next tool call, with a live Desktop panel to watch it decide.<br /><a href="https://github.com/Adolanium/Flymes#install">Setup guide</a></td>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-plugin-resume-session"><img src="assets/banners/resume-session.webp" alt="Resume Session banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-plugin-resume-session">Resume Session</a></strong> &nbsp;<sub>TOOLS · v0.3.1 · NOT IN CATALOG</sub><br />Pick up recent Claude Code, Codex and Cursor sessions inside Hermes, with a compact pick-up card and the foreign transcript kept as inert history.<br /><code>hermes plugins install Adolanium/hermes-plugin-resume-session --enable</code></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Adolanium/hermes-deepseek-web"><img src="assets/banners/hermes-deepseek-web.webp" alt="Hermes DeepSeek Web banner" /></a><br /><strong><a href="https://github.com/Adolanium/hermes-deepseek-web">Hermes DeepSeek Web</a></strong> &nbsp;<sub>WEB · v0.1.0 · NOT IN CATALOG</sub><br />DeepSeek Search &amp; Fetch web backend for Hermes Agent: search the web and read any page as Markdown<br /><code>hermes plugins install Adolanium/hermes-deepseek-web</code></td>
<td width="50%"></td>
</tr>
</table>
<!-- OUTSIDE:END -->

## Install one in two commands

```bash
hermes plugins install <name>
hermes plugins enable <name>
```

Hermes Desktop has the same install button on its catalog page. Some plugins need an API key or a Desktop restart; each plugin's README says what it needs.

Updates arrive only after a reviewed pin bump lands in the catalog. Then `hermes plugins update <name>` brings them in.

## How this list is built

| | |
| --- | --- |
| **From the catalog**<br />`scripts/build.mjs` reads [`plugin-catalog/`](https://github.com/NousResearch/hermes-agent/tree/main/plugin-catalog) in Hermes Agent and keeps every entry whose repository is ours. Then it adds our other public repositories that have a `plugin.yaml`, marked as outside the catalog. Repositories in `exclude` are skipped. | **At the pinned version**<br />Names, descriptions, versions and pins come from the catalog entry, so the page shows what an install actually gets. |
| **Refreshed daily**<br />GitHub Actions rebuilds and deploys the [site](https://adolanium.github.io/hermes-plugins/) on every push, on demand and daily at 05:23 UTC. A failed refresh keeps the last good page online. | **No dependencies**<br />Node.js 22 or newer and nothing else. `GITHUB_TOKEN` is optional and only raises the API rate limit. |

To refresh by hand:

```bash
node scripts/build.mjs
```

This rewrites `index.html` and the gallery above, between the `PLUGINS` markers. Edit `template.html` for the page layout. Banners live in `assets/banners/<catalog name>.webp`; a plugin without one falls back to the `image:` in its catalog entry. `media.json` adds a screenshot or demo link to a card.

<div align="center">
  <br />
  <sub>Independent community plugins. Hermes Agent and the Hermes mark belong to <a href="https://nousresearch.com">Nous Research</a>; these plugins are not official Nous Research products.</sub>
</div>
