# Jazan Qudurat Performance Atlas

An interactive geospatial dashboard of **General Aptitude Test (Qudurat)** performance for
secondary schools across the **Jazan region**, Kingdom of Saudi Arabia, covering the academic
years **1444 and 1445 (Hijri)**.

**Author:** Dr. Ali Abutaleb, PhD, Remote Sensing and Geospatial Intelligence Consultant,
FUEL Professional Consulting
**GitHub:** [github.com/Abutaleb012](https://github.com/Abutaleb012)
**Data source:** Education and Training Evaluation Commission (ETEC), Kingdom of Saudi Arabia

![status](https://img.shields.io/badge/schools_mapped-12-46c39f)
![license](https://img.shields.io/badge/license-MIT-blue)

---

## What it does

The dashboard plots each school as a point on a map of Jazan, sized and colored by the metric
you select. You can filter by year, school gender, and test track, and switch the color scale
between average score and best national rank. A synced side panel ranks the visible schools,
and clicking any school opens its full record breakdown.

The whole pipeline is reproduced step by step in
[`jazan_qudurat_atlas.ipynb`](jazan_qudurat_atlas.ipynb): load the ETEC data, clean and
geocode the school names, join coordinates to performance records, and generate the map.

## Live map

Deployed through GitHub Pages from the `docs/` folder:

`https://Abutaleb012.github.io/jazan-qudurat-performance/`

To enable it: repository **Settings**, then **Pages**, set the source to the `main` branch and
the `/docs` folder.

## Repository layout

```
jazan-qudurat-performance/
  jazan_qudurat_atlas.ipynb     step-by-step pipeline notebook
  data/
    Performance_of_students_Jazan_region.csv   source data (ETEC)
    school_coordinates.csv                     geocoded school points (WGS84)
    map_data.json                              joined map dataset (generated)
  assets/
    atlas_template.html          dashboard template with data placeholder
  docs/
    index.html                   generated dashboard served by GitHub Pages
  requirements.txt
  LICENSE
```

## Running the notebook

```bash
pip install -r requirements.txt
jupyter notebook jazan_qudurat_atlas.ipynb
```

Run the cells in order. The final cells write `data/map_data.json` and `docs/index.html`.

## Method and honest coverage

School coordinates were geocoded from Google Maps by querying each school's Arabic name with
the region word `جازان`, then validated by place type and Arabic name overlap. Because Google
returns the nearest plausible place rather than nothing when a school is not found, every match
was checked before being kept, and unverified schools were dropped rather than placed at an
uncertain point.

This published version maps **12 schools** with confident matches. Names anchored to a town
(for example "the first secondary in Abu Arish") geocode reliably, while tribal or village
named schools often have no clear map entry and were left out. The notebook includes the
optional live geocoding hook so the set can be expanded whenever more schools are verified.

Coordinates are stored in WGS84 (EPSG:4326) because the deliverable is a web map.

## Credits

Analysis, geocoding, and cartography by Dr. Ali Abutaleb, FUEL Professional Consulting.
Performance data by ETEC. Base map tiles by CARTO and OpenStreetMap contributors.

## License

MIT. See [LICENSE](LICENSE).
