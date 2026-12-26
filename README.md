# IP Basecamp 🏔️
 
> **Your digital coordinates.**
 
A clean, modern tool for looking up your public IP address — no ads, no clutter, no tracking. Just your IP, front and center, wrapped in an outdoors-inspired experience.
 
**[Live Demo →](https://ip.ericfolenta.com)**
 
---
 
## Inspiration
 
IP Basecamp was born out of a love of hiking and the outdoors. Every time I needed to look up my IP address, I was met with the same cluttered, ad-filled websites that felt more like a billboard than a tool. I wanted to build something that felt calm, intentional, and a little bit like stepping outside.
 
The name comes from the idea of a basecamp — your starting point before a climb. In the same way, your IP address is your starting point on the internet: your digital coordinates in a vast network.
 
---
 
## Features
 
### The Essentials
- Displays your **public IPv4 address** instantly on load
- Displays your **public IPv6 address** if your network supports it
- One-click **copy to clipboard** for each address
- Shows your **approximate location** on a small hand-drawn map, with a circle for the accuracy radius in miles
- Runs a **Speedtest** when you press Start: download, upload, ping and jitter
- Clean error handling — if IPv6 isn't available, it says so gracefully
### The Fun Stuff
 
**A page from a field notebook**
Everything sits on a single dot-paper page. My IP is on the front and Speedtest is on the back, and switching between them flips the page over.
 
**A trail by day, a camp by night**
Hikers and their dogs walk the trail in light mode. In dark mode they stop for the night, with tents, a campfire and a sleeping dog.
 
**Live weather**
The scene follows the current weather where you are: clear, partly cloudy, cloudy, fog, rain, snow or thunderstorm. Hikers pull on ponchos or beanies to match. At night the campers sit under a tarp in the rain while the dog watches from the tent, and everyone turns in when there's a storm. If the lookup fails, the sky stays clear.
 
**A living mountain scene**
The background is a hand-painted canvas scene — a Firewatch-inspired landscape with three layers of mountain silhouettes, a treeline of spruce trees, and a sky that actually changes.
 
**Day and night mode**
Switch between light and dark mode using the toggle in the top-right corner. Choose from Dark, Light, or System (follows your OS setting automatically). The transition is the best part — watch the sun slowly descend toward the mountains as a warm sunset glow blooms on the horizon, then see the moon rise from behind the peaks as the sky deepens into night. Switch back and the process reverses.
 
**Twinkling stars**
In dark mode, the night sky fills with stars. 25% of them are brighter and twinkle more noticeably with a soft glow — the rest breathe gently in the background. All cycles are slow and organic, nothing harsh.
 
**Real moon phases**
The moon you see in dark mode reflects the actual current phase of the moon. Waxing crescent tonight? That's what you'll see. Full moon? It'll be there in full. No API required — the phase is calculated entirely in the browser and keeps updating while the page is open.
 
---
 
## Tech
 
IP Basecamp is intentionally minimal:
 
- **Vanilla HTML, CSS, and JavaScript** — no frameworks, no build tools
- **Single file** — the entire app is one `index.html`
- **No backend** — everything runs in your browser
- **No tracking** — no analytics, and nothing is stored except your light or dark choice, which stays in your own browser
- **Outside services** — your browser contacts ipify, GeoJS, OpenFreeMap and Open-Meteo when the page loads, and Cloudflare when you run a Speedtest. Like any website, each one sees your IP address. They are listed under Credits.
 
---
 
## Credits
 
### IP Lookup — [ipify](https://www.ipify.org)
 
IP addresses are fetched using the ipify API — a free, purpose-built, CORS-friendly service for browser-side IP lookup. Two endpoints are used:
 
- `https://api.ipify.org?format=json` — forces an IPv4 response
- `https://api64.ipify.org?format=json` — returns IPv6 if available, falls back to IPv4
ipify requires no API key and has no tracking or data collection. It's exactly what this project needed.
 
### Location — [GeoJS](https://www.geojs.io)
 
The city, coordinates and accuracy radius come from `https://get.geojs.io/v1/ip/geo.json`. It is free and needs no API key. The location is an estimate based on your IP address, not GPS.
 
### Map — [OpenFreeMap](https://openfreemap.org)
 
The map is drawn in the browser from OpenFreeMap vector tiles, which are free and need no API key. The code reads the shapes of the water, main roads, borders and towns, then redraws them on a canvas as slightly wobbly ink lines.
 
Tiles are [© OpenMapTiles](https://www.openmaptiles.org/), with data from [OpenStreetMap](https://www.openstreetmap.org/copyright).
 
### Weather — [Open-Meteo](https://open-meteo.com)
 
Current weather comes from the Open-Meteo forecast API, which is free for non-commercial use and needs no API key. The page sends your estimated location rounded to about 7 miles, and checks again every 20 minutes. Weather data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
 
### Speedtest — [Cloudflare](https://speed.cloudflare.com)
 
Speeds are measured by sending test data to and from `speed.cloudflare.com`. A run uses up to 100 MB on fast connections.
 
### Moon Phase Calculation
 
No external API is used for moon data. The current phase is calculated entirely in JavaScript.
 
It starts from the average angle between the moon and the sun, then adds the largest corrections for the moon speeding up and slowing down along its orbit. The formula comes from Jean Meeus, *Astronomical Algorithms*, chapter 48. Checked against 99 phase times from the [US Naval Observatory](https://aa.usno.navy.mil/calculated/moon/phases?year=2027) for 2026 and 2027, it is within one hour of each.
 
The moon is then lit like a ball, with the sunlight coming from the matching angle, so the shape is right for any point in the cycle. The unlit side stays faintly visible, and a new moon is left dark on purpose.
 
---
 
## Hosting
 
IP Basecamp is designed to live on GitHub Pages — free, fast, and zero configuration.
 
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set the source to your `main` branch
4. Visit `yourusername.github.io/repo-name`
To use a custom domain, add a `CNAME` file with your domain and update your DNS settings. GitHub provides free SSL automatically via Let's Encrypt.
 
---
 
## Built With

IP Basecamp was built in collaboration with [Claude](https://claude.ai) by Anthropic. The outdoors and hiking theme was Eric's idea — Claude helped bring it to life through the feature design, canvas rendering, moon phase math, and day/night transition logic.

---

## License
 
MIT — do whatever you like with it.
