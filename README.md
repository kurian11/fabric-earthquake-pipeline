# Worldwide Earthquake Pipeline on Microsoft Fabric

An end-to-end data engineering project on Microsoft Fabric. It pulls earthquake events from the USGS API, refines them through a Bronze, Silver and Gold lakehouse with PySpark, and presents them in an interactive Power BI map. A Data Factory pipeline runs the three stages in order.

`Microsoft Fabric` · `PySpark` · `Delta Lake` · `Data Factory` · `Power BI` · `REST API` · `SQL`

![Worldwide Earthquake Events report in Power BI](images/dashboard.png)

> Learning project, built by following a guided Microsoft Fabric tutorial. Earthquake data comes from the public [USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/).

## The problem

USGS publishes earthquake events as nested GeoJSON, with timestamps in Unix milliseconds and no country field. That is hard to filter, map or summarise directly. The goal was a repeatable pipeline that turns the raw feed into a clean reporting table, so a report user can explore where and when significant earthquakes happen.

## Architecture

```mermaid
flowchart LR
    A[USGS API<br/>GeoJSON] --> B[Bronze<br/>raw JSON files]
    B --> C[Silver<br/>typed Delta table]
    C --> D[Gold<br/>enriched Delta table]
    D --> E[Semantic model] --> F[Power BI report]
    P[Data Factory pipeline] -. runs .-> B
    P -. runs .-> C
    P -. runs .-> D
```

## What I did

- **Bronze: ingested the raw data.** A notebook calls the API for a given date window and saves the raw event records as a dated JSON file in the Lakehouse.
- **Silver: structured it.** PySpark flattens the nested JSON into 11 columns, converts the timestamps to UTC, and keeps only events inside the window (start inclusive, end exclusive) so consecutive loads do not overlap.
- **Gold: enriched it.** Reverse geocoding adds an approximate country code from each event's coordinates, and the USGS significance score is grouped into Low (under 100), Moderate (100 to 499) and High (500 and above).
- **Orchestrated it.** A Data Factory pipeline chains the three notebooks on success and passes the dates in as parameters: yesterday to today, in UTC.
- **Reported on it.** A Power BI report on a semantic model over the Gold table, with a world map, date and intensity slicers, and cards for total earthquakes and maximum magnitude.

## What the report shows

For the initial six-day load (11 to 16 September 2026, UTC):

| Finding | Evidence |
|---|---|
| Earthquakes are constant | 2,396 events in six days, about 400 a day |
| The strongest reached magnitude 6.5 | Off Indonesia, 11 September |
| Low-significance events cluster in the US | The red points sit almost entirely over Alaska and the western and central US |

The last row says as much about the data as the planet: USGS records small earthquakes in far more detail in the US than elsewhere, so event counts should not be compared between countries.

## Limitations and next steps

- **Reruns can create duplicates.** Silver and Gold append, so loading the same window twice repeats rows. The fix is a Delta `MERGE` on the event ID, which would also pick up later USGS revisions.
- **Country codes are approximate.** Offshore earthquakes get the country of the nearest known populated place.
- **Missing significance is classed as High.** The current rule needs an explicit Unknown class.
- **Large backfills need splitting.** The API returns at most 20,000 events per request.

## Tools

Microsoft Fabric (Lakehouse, Notebooks, Environments, Data Factory) · PySpark · Delta Lake · Python (`requests`, `reverse_geocoder`) · SQL analytics endpoint · Power BI with ArcGIS maps

---

### Short blurb (for a portfolio index or LinkedIn)

> **Worldwide Earthquake Pipeline on Microsoft Fabric**: Built an end-to-end pipeline that pulls earthquake data from the USGS API, refines it through a Bronze, Silver and Gold lakehouse with PySpark and Delta tables, and serves an interactive Power BI map. Data Factory runs the three stages with date parameters.
