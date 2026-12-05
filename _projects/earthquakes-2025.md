---
name: Where the Ground Shook in 2025
tools: [Python, Altair, Vega-Lite]
image: assets/pngs/earthquakes_2025.png
description: An interactive look at all 8,559 earthquakes of magnitude 4.5 or larger recorded around the world in 2025.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

<!-- The charts were saved by Altair 5 (Vega-Lite 5.8 specs), newer than the template's bundled
     vega-lite 5.1.0, so they are drawn with these current versions. The custom_js files load
     after the page content and do not affect these charts. -->
<script src="https://cdn.jsdelivr.net/npm/vega@5"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-lite@5.20.1"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-embed@6"></script>

# Where the Ground Shook in 2025

**By Hongli Peng** · Final Project, Part 3

<div class="left">
{% include elements/button.html link="https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/usgs_2025_m45.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/Final_Project_Part3.ipynb" text="The Analysis" %}
</div>

## Every day, somewhere, the ground shook

In 2025, the U.S. Geological Survey (USGS) recorded **8,559 earthquakes of magnitude 4.5 or larger** around the world, about 23 every day. Most of them passed unnoticed: they happened under the ocean or far from towns. A few were among the strongest earthquakes ever measured, yet the strongest of the year was not the deadliest. This page lets you explore every one of them and explains what the patterns mean.

First, a word about **magnitude**, the number used to describe how strong an earthquake is. It measures how much energy the earthquake releases, and every step of 1 on the scale means about 32 times more energy. A magnitude 7 earthquake therefore releases about 1,000 times more energy than a magnitude 5. An earthquake of magnitude 4.5, the smallest kind on this page, is usually felt nearby but rarely causes damage. From about magnitude 6 upward, an earthquake can be destructive if it strikes close to where people live.

## Explore all 8,559 earthquakes

<div id="vis-dashboard" style="width: 100%; overflow-x: auto;"></div>

**How to use it.** Each dot on the map is one earthquake. Bigger dots are stronger earthquakes, and darker dots started deeper underground; hover over a dot to see where and when it happened. The charts below the map are connected to it and to each other:

- **Drag across the "How strong" chart** to keep only a range of magnitudes. For example, drag from 6 to 9 to see only the strong earthquakes.
- **Click a region** in the "Where" chart to see only that region. Hold shift to pick several.
- **Drag across the "When" timeline** to pick a range of days.
- **Double-click** a chart to clear what you picked there. The counter at the top always shows how many earthquakes are selected.

Try dragging across the tall spike at the end of July. On July 29, 2025 (UTC), a **magnitude 8.8 earthquake** struck under the sea off Russia's Kamchatka Peninsula. It is tied for the sixth-largest earthquake ever recorded by instruments (Schmidt, 2025). It was followed by a storm of aftershocks, the smaller earthquakes that follow a large one as the rock around the break settles. On July 30 alone there were **422 earthquakes**, about 18 times the daily average, and another magnitude 7.8 earthquake struck the same area on September 18. This one sequence is why Russia tops the "Where" chart: about 1,600 of Russia's 1,868 earthquakes in 2025 happened near Kamchatka on or after July 29.

## Why earthquakes line up in narrow belts

<div id="vis-plates" style="width: 100%; overflow-x: auto;"></div>

*Contextual visualization 1. Created by me (Hongli Peng) with Altair; the code is in [my analysis notebook](https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/Final_Project_Part3.ipynb). Plate boundaries: Bird (2003), GeoJSON version by Ahlenius (n.d.). Earthquakes: U.S. Geological Survey (n.d.).*

The dots on the map are not spread at random. They form thin lines, and the reason is plate tectonics. Earth's outer shell is broken into huge slabs, called **tectonic plates**, that drift a few centimeters per year, roughly as fast as your fingernails grow. Where two plates grind past each other, pull apart, or push together, rock gets stuck, stress builds up, and the rock eventually breaks: that sudden break is an earthquake. The black lines in the map above are the plate boundaries, and almost every dot sits on or next to one. The busiest belt is the "Ring of Fire" around the Pacific Ocean, which includes Japan, Indonesia, the Philippines, Alaska and the coast of South America.

The map also shows why depth matters. Most earthquakes (81%) start less than 70 km below the surface. The deepest ones, shown in dark brown, happen where one plate dives underneath another and keeps sinking into the Earth, and they can start more than 600 km down. Two-thirds of 2025's deep earthquakes (more than 300 km down) happened under Fiji and Tonga in the South Pacific, where the Pacific plate is sinking steeply. Because their shaking has to travel so far to reach the surface, deep earthquakes are usually much less damaging than shallow ones of the same magnitude.

## Big earthquakes are rare

<div id="vis-gr" style="width: 100%; overflow-x: auto;"></div>

*Contextual visualization 2. Created by me (Hongli Peng) with Altair from the USGS data; the code is in [my analysis notebook](https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/Final_Project_Part3.ipynb). The pattern it shows was first described by Gutenberg and Richter (1944).*

Small earthquakes vastly outnumber big ones. In 2025 there were 2,129 earthquakes of magnitude 5 or more, 145 of magnitude 6 or more, 16 of magnitude 7 or more, and just one of magnitude 8 or more. Each step up of one magnitude makes earthquakes roughly ten times rarer. The chart above shows this on a special "logarithmic" axis, where each gridline is 10 times the one below it, so the steady drop becomes an almost straight line. Seismologists call this the Gutenberg-Richter law. It is one of the main tools they use to estimate how often a region should expect a large, damaging earthquake.

## Strength is not the same as harm

The biggest earthquake of 2025 was not the deadliest. The magnitude 8.8 Kamchatka earthquake struck under the sea off a thinly populated coast, and no deaths were reported (Schmidt, 2025). The **magnitude 7.7 earthquake in Myanmar** on March 28 released far less energy, but it was shallow and struck on land, about 19 km from Mandalay, the country's second-largest city. It killed 3,768 people and injured more than 5,000 (ReliefWeb, 2025).

That is the main lesson of this data. Where an earthquake strikes, how deep it starts, and how well buildings are built nearby matter as much as its magnitude. The map shows that the world's earthquakes are concentrated in predictable places along plate boundaries. The places where those belts run through crowded cities are where earthquake preparation saves the most lives.

## How the charts were made

- **Map (central chart and contextual chart 1).** Earthquake locations are drawn on a world map, because location is the point of the data. I used the "Equal Earth" map projection, which keeps the relative size of regions correct (unlike the more familiar Mercator map, which makes places near the poles look much bigger than they are).
- **Colors.** Depth is an ordered category (shallow, intermediate, deep), so it uses an ordered color scale from light orange to dark brown: the deeper the earthquake, the darker the dot. The same colors are used on both maps. Bars are one plain blue, because their color carries no extra meaning. In the region chart, gray marks the regions you have not selected.
- **"How strong" chart.** A histogram (bars over a range of numbers) is the usual way to show how values are spread out. I made one non-standard choice: its vertical axis is logarithmic (log scale). On a normal axis, the roughly 2,200 earthquakes of magnitude 4.5 dwarf everything else, and the bars for the 16 earthquakes of magnitude 7 or more would be invisible.
- **"Where" chart.** Regions are categories, so they get a bar chart, sorted from most to fewest earthquakes, with all smaller regions grouped as "Other" at the bottom.
- **"When" timeline.** Each bar is one day's count. I used bars instead of a line because every day is a separate total, and bars make single-day spikes, like July 30, stand out.
- **Gutenberg-Richter chart (contextual chart 2).** This also uses a logarithmic vertical axis, the non-standard choice explained above, because it turns the "ten times rarer per step" pattern into a straight line that is easy to see. The dashed gray line is the best-fitting straight line.

## Data and sources

- U.S. Geological Survey. (n.d.). *ANSS Comprehensive Earthquake Catalog (ComCat): Earthquakes of magnitude 4.5 and larger, January 1 to December 31, 2025* [Data set]. Retrieved from [https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2026-01-01&minmagnitude=4.5&orderby=time-asc](https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2026-01-01&minmagnitude=4.5&orderby=time-asc)
- Bird, P. (2003). An updated digital model of plate boundaries. *Geochemistry, Geophysics, Geosystems, 4*(3), 1027. [https://doi.org/10.1029/2001GC000252](https://doi.org/10.1029/2001GC000252)
- Ahlenius, H. (n.d.). *Tectonic plates: Bird (2003) plate boundaries in GIS formats* [Data set; Open Data Commons Attribution License]. GitHub. [https://github.com/fraxen/tectonicplates](https://github.com/fraxen/tectonicplates)
- Gutenberg, B., & Richter, C. F. (1944). Frequency of earthquakes in California. *Bulletin of the Seismological Society of America, 34*(4), 185–188.
- ReliefWeb. (2025). *Myanmar: Earthquake - Mar 2025* (death and injury figures from the AHA Centre, as of July 2, 2025). [https://reliefweb.int/disaster/eq-2025-000043-mmr](https://reliefweb.int/disaster/eq-2025-000043-mmr)
- Schmidt, J. (2025, July 30). Magnitude 8.8 earthquake strikes western Pacific. *Eos*. [https://eos.org/research-and-developments/magnitude-8-8-earthquake-strikes-western-pacific](https://eos.org/research-and-developments/magnitude-8-8-earthquake-strikes-western-pacific)
- World basemap: *world-110m* from the Vega datasets collection (based on Natural Earth data). [https://github.com/vega/vega-datasets](https://github.com/vega/vega-datasets)

<script>
  var opts = {actions: false};
  vegaEmbed("#vis-dashboard", "{{ site.baseurl }}/assets/json/quake_dashboard.json", opts).catch(console.error);
  vegaEmbed("#vis-plates", "{{ site.baseurl }}/assets/json/plates_map.json", opts).catch(console.error);
  vegaEmbed("#vis-gr", "{{ site.baseurl }}/assets/json/gutenberg_richter.json", opts).catch(console.error);
</script>
