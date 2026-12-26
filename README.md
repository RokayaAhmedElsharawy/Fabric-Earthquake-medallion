# Fabric-Earthquake-medallion
Global Earthquake Monitor: End-to-End Data Engineering on Microsoft Fabric
An end-to-end data engineering and reporting solution built on Microsoft Fabric. It ingests live earthquake events from the USGS Earthquake API, refines them through a Medallion architecture (Bronze, Silver, Gold) in a Lakehouse, orchestrates the flow with a Data Factory pipeline, and serves the results in a Power BI report through a semantic model.

Dashboard

Credit: this project was built by following the excellent tutorial and notebooks by Malvik Vaghadia (MIT License). See What I changed and added for my own work on top of it.
Tech stack
Area	Tools
Platform	Microsoft Fabric (Lakehouse, OneLake, Data Factory, Power BI)
Processing	Python, PySpark, Delta Lake
Orchestration	Fabric Data Pipeline (Notebook activities)
Reporting	Fabric Semantic Model, Power BI
Extras	Custom Spark Environment (extra Python library), reverse_geocoder
How it works
Layer	Notebook	What it does
Bronze	01 ... Bronze Layer Processing	Calls the USGS API for a date range and stores the raw JSON in the Lakehouse
Silver	02 ... Silver Layer Processing	Flattens the JSON, selects and renames columns, converts the epoch timestamps, writes a Delta table
Gold	03 ... Gold Layer Processing	Adds the country code from latitude and longitude (reverse geocoding) and classifies each event by significance (Low, Moderate, High), writes the business-ready Delta table

The pipeline passes start_date and end_date as parameters to the notebooks, so the date range is controlled in one place.

Gold table: key columns

id, latitude, longitude, Depth, title, place_description, sig, magnitude, magType, time, updated, country_code, sig_class

The report
KPI cards: total earthquakes and maximum significance
Bubble map by country, colored by significance class
Slicers: date range and sig_class

