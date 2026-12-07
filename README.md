# gmt352-geospatial-project
## UN SDG 4 Investigation (Quality Education)
This project addresses **UN Sustainable Development Goal 4 (Quality Education)**, which aims to ensure inclusive and equitable quality education and promote lifelong learning opportunities for all.

In rural areas, access to quality education is not limited to the mere physical existence of a school building; it also depends on whether students can reach schools and well-equipped educational facilities safely, regularly, and within a reasonable travel time. Geographic location, road network conditions, and terrain topography are critical spatial factors that directly shape educational accessibility in rural settlements.

## Mini-World and Stakeholders (Yeniyol Village — Ardeşen, Rize)
The mini-world of this system is modeled around **Yeniyol Village in the Ardeşen district of Rize, Türkiye**, encompassing rural settlement units, educational facilities/access points, road/path networks, and terrain topography (elevation and slope). The objective is to spatially model the distance and physical accessibility challenges faced by rural settlements in reaching schools and quality education opportunities.

**Stakeholders (Actors):**
- **District / Provincial Education Planners:** Use the system to identify underserved rural settlements, plan student transportation or support programs, and evaluate regional disparities in educational access.
- **Local Municipalities and Road / Transportation Authorities:** Utilize spatial outputs to prioritize rural road maintenance, route improvements, and the mitigation of physical/topographic access barriers.
- **School Administrators and Education Coordinators:** Leverage distance and travel difficulty insights to support student attendance, scheduling, and academic assistance planning.
- **Students and Parents:** Act as end-beneficiaries and stakeholders regarding daily travel distance, route safety/difficulty, and access to quality educational resources.

## Legal and Ethical Considerations
- **Privacy and Personal Data Protection:** No personally identifiable information (PII), residential addresses, or sensitive student/family records will be used. All spatial analyses will be conducted at the settlement, facility, and synthetic record levels.
- **Data Licensing and Transparency:** Open geospatial datasets will be used in compliance with their respective licensing and attribution terms, and all synthetic database records generated for testing will be explicitly documented as non-real data.
- **Equity and Non-Discrimination:** Accessibility metrics are designed not to stigmatize or exclude remote communities, but to highlight spatial inequalities and support fair resource allocation and infrastructure improvements.

## System Requirements

### Functional Requirements
- **FR-01 (Spatial Data Management):** Store settlement units, educational facilities, road/route networks, and elevation/terrain data in a unified Coordinate Reference System (CRS) and migrate them from GeoPackage to PostGIS.
- **FR-02 (Distance and Accessibility Analysis):** Calculate distances from each rural settlement to the nearest school and designated quality education points, and identify settlements exceeding acceptable threshold distances.
- **FR-03 (Topographic Difficulty Classification):** Classify physical access difficulty along routes using elevation, slope, and road characteristics.
- **FR-04 (Querying and Analysis):** Execute and report at least five spatial and attribute queries supporting the defined use cases.
- **FR-05 (Stakeholder Outputs):** Generate maps, summary tables, and analytical outputs tailored to the decision-making needs of stakeholders.

### Non-Functional Requirements
- **NFR-01 (Data Integrity and Standards):** Maintain schema and layer integrity using GeoPackage standards, preventing invalid geometries, CRS mismatches, or missing mandatory attributes.
- **NFR-02 (Performance):** Ensure fast and reliable spatial query execution across all layers and at least 200 synthetic database records using spatial indexing.
- **NFR-03 (Reproducibility):** Keep database schemas, SQL queries, and project documentation well-structured and reproducible on GitHub.
- **NFR-04 (Measurement Accuracy):** Use appropriate map projections and metric units for all distance, area, and slope calculations.

## Extended UN SDG 4 Investigation and Scope Clarification
To align more closely with **UN SDG 4 (Quality Education)**, this project specifically relates to:
- **Target 4.1:** Equitable and quality primary and secondary education access for all.
- **Target 4.5:** Eliminating disparities in education and supporting access for vulnerable or geographically disadvantaged groups.
- **Target 4.a:** Safe, inclusive, and effective learning environments and supporting conditions.

Among these, **Target 4.5** is particularly central to this study because it examines spatial disparities in access to educational opportunities among rural settlements.

**Scope Note (Geographic Accessibility vs. Academic Quality):** This project does **not** directly measure the pedagogical or academic quality of instruction; rather, it models **geographic and physical accessibility** (such as distance, route conditions, and terrain difficulty) to schools and quality education opportunities.

## Why GeoPackage Instead of Shapefile?
- GeoPackage supports multiple spatial layers within a single file.
- It supports larger datasets without the traditional Shapefile size limitations.
- It stores spatial and attribute data together.
- It supports different geometry types and coordinate reference systems.
- It is based on SQLite and is an open standard.
- Shapefile requires multiple separate files to store a complete dataset.

GeoPackage was selected as the primary spatial data format because it provides a more flexible and integrated structure for managing multiple geospatial layers. The datasets will subsequently be transferred to PostGIS for spatial querying and database management.

## Project Repository
- **GitHub URL:** https://github.com/azraaltay/gmt352-geospatial-project
