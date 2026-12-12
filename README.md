# Starry Greece

“Where can we go tonight to see more stars and still be home by midnight?”

**Starry Greece** is a free light pollution map and field guide for stargazing and astrophotography. It’s written in Greek. Explore **96 potential observing spots** across mainland Greece and the islands, or check the sky above a place you already know.

I built Starry Greece because I could trace a road all the way to a beach on a map and still have no idea whether the glow from the next town would wash out the stars. I wanted to find darker skies close to home and know how far I’d have to carry a tripod once I parked.

**[Explore the map](https://starry-greece.pages.dev/)** · [Τοποθεσίες / Locations](https://starry-greece.pages.dev/#locations) · [Οδηγός / Field guide](https://starry-greece.pages.dev/#guide)

[![Starry Greece showing the glow around Athens and Thessaloniki, telescope markers across the mainland and islands, and the Bortle scale](images/starry-greece.png)](https://starry-greece.pages.dev/)

## A quick tour from Athens

1. Search for `Athens` on the map and pick **Αθήνα**. [Central Athens](https://starry-greece.pages.dev/#map/11/37.98376/23.72784) shows **Bortle 8**. On a scale of 1 to 9, lower means darker.
2. Choose **Πιο κοντά σε μένα** → **Γράψε πόλη ή χωριό** and enter Athens again. The finder suggests [Charakas Beach](https://starry-greece.pages.dev/#map/pr-charakas), **Bortle 4**, 41.4 km away in a straight line.
3. Tap the **Moon** on the beach card. Look for **Χωρίς φεγγάρι** to see when you can watch the stars without moonlight.
4. Open [Δες την τοποθεσία](https://starry-greece.pages.dev/#spot/pr-charakas) and look for **Ορίζοντας και φώτα**. The view opens southwest across the Saronic Gulf. Due south, it’s partly blocked.

On a clear, moonless night, Charakas looks like a promising spot to spread out a blanket and watch the stars over the sea. I’d check for glare from the coastal road before settling in.

## Reading the map

- **Colours** show the estimated brightness overhead. A dark blue can turn lighter as you approach a village, even within the same Bortle class.
- **A telescope** opens a location card. **A numbered circle** opens a list of the places grouped there.
- **Δορυφορική εικόνα** switches to daytime satellite imagery. Try it at [Develiki Beach](https://starry-greece.pages.dev/#map/develiki) to see the hills behind the village and the open sea to the south.
- **Found your own spot?** Tap anywhere on the coloured map and choose **Σύνδεσμος** to copy a link to that point.

## When will the sky be darkest?

Tap a telescope or pick your own point on the [map](https://starry-greece.pages.dev/). Open the Moon panel to see its phase, how much of it is lit and when it rises and sets. The table shows both dates so you can tell which times fall after midnight.

**Blue marks the hours when daylight has faded and the Moon is below the horizon.** Gold means the Moon is up. Say the sky gets dark at 19:00 and the Moon sets at 21:00. If you want to spot faint stars, aim for 21:00 or later. If the Moon stays up until dawn, the whole bar is gold.

## Choosing a spot

In [Τοποθεσίες](https://starry-greece.pages.dev/#locations), filter by area, Bortle class, ease of access and visiting arrangements. The nearby finder prioritises places on the same landmass or connected by a bridge. If you opt into GPS, your device calculates the distances locally.

Take the [beach near Loutra Eleftheron](https://starry-greece.pages.dev/#spot/kavala-loutra-akrogiali), west of Kavala. The map shows Bortle 3 and the sea opens up to the south. But can you park at the end of the track? Do headlights sweep across the sand? Those are the questions behind the notes on driving, parking, walking and nearby lights.

**“Δεν το έχουμε ελέγξει από κοντά”** means we haven’t checked the spot in person. Each profile links to its sources so you can see what to confirm before going.

## What happens to the faint stars?

Find Vega, Deneb and Altair in the [interactive guide](https://starry-greece.pages.dev/#guide/bortle). The chart shows the same patch of sky at all nine Bortle classes, from **3,480 stars** at class 1 to **20** at class 9.

The guide also covers [moonlight and weather](https://starry-greece.pages.dev/#guide/finding), [what to bring](https://starry-greece.pages.dev/#guide/visiting) and [how your eyes adjust](https://starry-greece.pages.dev/#guide/vision). Try looking at the same constellation when you arrive and again after 20 to 30 minutes in the dark.

## How I built it

I used **JavaScript** and **Leaflet** for the map and **GSAP** for the guide. [SunCalc](https://github.com/mourner/suncalc) calculates the Moon and twilight times on your device. **Cloudflare Pages** serves the site, map tiles and search data. No account is needed.

The [World Atlas of Artificial Night Sky Brightness](https://doi.org/10.5880/GFZ.1.4.2016.001) gives us roughly one estimate per kilometre, based on **2014 lighting data**. Zooming in can show you the path down to a beach, but it can’t tell you if someone put up a lamp there last summer.

[How the estimates work](https://starry-greece.pages.dev/#about) · [Sources and licences](https://starry-greece.pages.dev/credits)

---

An independent project by [@ch10pa](https://github.com/ch10pa). This is the public showcase for Starry Greece.

<details>
<summary>Map screenshot credits</summary>

Sky brightness adapted from [Falchi et al. (2016), GFZ Data Services](https://doi.org/10.5880/GFZ.1.4.2016.001), *The New World Atlas of Artificial Night Sky Brightness*, [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). I cropped the data to Greece, reprojected it, applied a colour scale and estimated Bortle classes using the [BortleBuddy thresholds](https://app.bortlebuddy.com/lightpollutionmap). The sky layer in this screenshot is for noncommercial use.

Greek boundaries and coastlines adapted from [geodata.gov.gr via the American School of Classical Studies at Athens](https://ascsa.edu.gr/excavations/ancient-corinth/digital-corinth/maps-gis-data-and-archaeological-data-for-corinth-and-greece), simplified and reprojected under [CC BY 3.0 Greece](https://creativecommons.org/licenses/by/3.0/gr/). Place labels selected from [© GeoNames contributors](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Additional geography from [Natural Earth](https://www.naturalearthdata.com/). Mapped features include data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under the [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).

[Full map credits and modifications](https://starry-greece.pages.dev/credits#cartography)

</details>
