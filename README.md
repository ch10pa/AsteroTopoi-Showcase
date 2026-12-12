# Starry Greece

“Both places are Bortle 3. Which one would you take a telescope to?”

I built **Starry Greece** for nights when I’m deciding how far to drive and where to set up. The map shows how far the glow of a town reaches into the countryside. The notes for each place tell you what the last stretch looks like, which way to face and what might shine straight into your eyes.

The atlas is in Greek and covers **96 potential observing spots** across the mainland and islands.

**[Explore the map](https://starry-greece.pages.dev/)** · [Τοποθεσίες / Locations](https://starry-greece.pages.dev/#locations) · [Οδηγός / Field guide](https://starry-greece.pages.dev/#guide)

[![Starry Greece showing the glow around Athens and Thessaloniki, telescope markers across the mainland and islands, and the Bortle scale](images/starry-greece.png)](https://starry-greece.pages.dev/)

## A beach or a mountain meadow?

Open [Παραλία Δεβελίκι on the map](https://starry-greece.pages.dev/#map/develiki). Switch to **Δορυφορική εικόνα** for a daytime view of the coast. At [Develiki Beach](https://starry-greece.pages.dev/#spot/develiki) in Chalkidiki, the sea lies to the south. It’s a short walk to the shore, but a passing car, a boat or a nearby taverna could put a light right where you want to look.

Now take a look at [Λιβάδι Γκριλάς](https://starry-greece.pages.dev/#spot/lagkadia-grilas), a meadow above Lagkadia in Arcadia. It’s also Bortle 3, but here you’d be carrying your gear uphill along the Menalon Trail. The walnut trees could get in the way of a low shot. Before setting out, check whether the gate along the route stays open at night.

If I were packing a heavy tripod, that walk would matter as much as the number on the map. Both profiles say **“Δεν το έχουμε ελέγξει από κοντά.”** I haven’t checked either place in person.

## Try it near home

- **Χάρτης** · Search for a town or village, then tap the coloured map to see the estimated brightness overhead. A telescope opens a location card. A numbered circle opens a list of nearby places.
- **Πιο κοντά σε μένα** · Enter a starting point or share your location once. The atlas calculates distances on your device and gives priority to places on the same landmass or connected by a bridge. Distances are in a straight line.
- **Τοποθεσίες** · Filter by region, Bortle class, access or nighttime visits. Look for **Ορίζοντας και φώτα** in a profile to check which way the view opens up and where nearby lights might get in the way.

## What changes as the sky gets brighter?

In the [field guide](https://starry-greece.pages.dev/#guide/bortle), follow Vega, Deneb and Altair through the nine Bortle classes. The chart keeps the same patch of sky in view. It draws **3,480 stars** at class 1 and **20** at class 9. Try picking out the Summer Triangle at both ends of the scale.

Those counts illustrate the difference. What you can see on a given night also depends on the Moon, the air and how long your eyes have had to adjust.

## How I built the map

I used **Leaflet** and **JavaScript** for the map and **GSAP** for the interactive guide. **Cloudflare Pages** serves the map tiles, satellite imagery and place search data alongside the site.

The colours are estimates of artificial sky brightness based on lighting from **2014**. They change gradually even within a single Bortle class. Zooming in reveals roads and paths, but the sky estimate still covers roughly a kilometre. A new streetlamp can make a big difference on the ground.

[How the estimates work](https://starry-greece.pages.dev/#about) · [Sources and licences](https://starry-greece.pages.dev/credits)

---

An independent project by [@ch10pa](https://github.com/ch10pa). This repository is a public tour of the atlas. The website lives in a separate private repository.

<details>
<summary>Map screenshot credits</summary>

Sky brightness adapted from [Falchi et al. (2016), GFZ Data Services](https://doi.org/10.5880/GFZ.1.4.2016.001), *The New World Atlas of Artificial Night Sky Brightness*, [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). I cropped the data to Greece, reprojected it, applied a colour scale and estimated Bortle classes using the [BortleBuddy thresholds](https://app.bortlebuddy.com/lightpollutionmap). The sky layer in this screenshot is for noncommercial use.

Greek boundaries and coastlines adapted from [geodata.gov.gr via the American School of Classical Studies at Athens](https://ascsa.edu.gr/excavations/ancient-corinth/digital-corinth/maps-gis-data-and-archaeological-data-for-corinth-and-greece), simplified and reprojected under [CC BY 3.0 Greece](https://creativecommons.org/licenses/by/3.0/gr/). Place labels selected from [© GeoNames contributors](https://www.geonames.org/export/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Additional geography from [Natural Earth](https://www.naturalearthdata.com/). Mapped features include data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) under the [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).

[Full map credits and modifications](https://starry-greece.pages.dev/credits#cartography)

</details>
