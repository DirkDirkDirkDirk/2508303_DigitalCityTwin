# Midterm Assignment – Answer Sheet

**Student name:** Dirk van de Ruit
**Student number:** 2508303
**Date:** _submission date_

## Preparation: existing Digital Twins

### Example 1: 3D Rotterdam

**Link for access:** (3drotterdam.nl)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The goal of the digital twin is to not just be a nice-looking twin of Rotterdam (which it also is), but also accurately represent reality. There are even trees, lamp posts, cables, and pipes in the digital twin. For all adresses you can see a lot of information such as the neighborhood, year of construction, status. A fun feature is that you can see shadows. |
| What questions can it answer? | Like I mentioned above, it can provide basically all the kadaster (building information) answers. Also you can see shadows at any time of the day, along with a video that shows a whole day of shadows. For new buildings it could check how this affects existing buildings. It can also show where you can excavate by clicking it yourself. |
| What is positive? | I really like how it looks, and it also renders quite smooth. It is not too complex, and gives a lot of information but not all at once. It is very detailed at a LOD 2 level, which is good for its purpose. |
| What would you have done differently? | There is no live sensor in the viewer, which would be nice to add. Rotterdam collects real-time data (traffic, air quality, waste bins) via its Open Urban Platform, none of it is visible in the public 3D viewer. Adding a "live data" toggle would turn it from a static 3D map into a true live twin. |
| Who are the target audience and stakeholders? | Stakeholder include the municipality of Rotterdam, technology partners, and utility/grid operators.The target audience overlaps with the stakeholders, including urban planners, architects, real estate developers,developers, and Rotterdam residents (or others who find it interesting). |
| How are outcomes measured? | Faster processing times for building permits and smoother infrastructure maintenance. Volume of open 3D dataset downloads, third-party smart city applications built on the data. It can contribute to a level of citizen engagement in urban development projects. |

### Example 2: Old Zurich in Photos

**Link for access:** (https://ralucanicola.github.io/zurich-map/)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | The goal is to create an interactive 3D cultural and historical map of Zurich where you can select areas and see historical photographs while seeing the current Zurich layout. |
| What questions can it answer? | It answers where in modern Zurich a historical photograph was taken, and from what perspective (although I am not personally able to see the pictures unfortunately). It can answer how the city has changed, and which and where historical moments took place. |
| What is positive? | I really like the style, as the digital twin is made to look a bit older. The pictures are easy to find if you want to move to a certain location (assuming you know Zurich). The twin is entirely built on open datasets and the complete source code is shared via Github.   |
| What would you have done differently? | It would be nice to add stories to the pictures. Or to truly make it an interactive digital twin a function that allows to go through the buildings over time through a slider, although this would likely be very difficult. |
| Who are the target audience and stakeholders? | The stakeholders are the creator, ETH Zurich Library (providers of the pictures), the city of Zurich. The target audience is Zurich residents, tourists, historians, educators, as well as those looking to build a digital twin themselves, they are able to look at the code (I might also look into this one for the modelling). |
| How are outcomes measured? | This is not really applicable here. Perhaps they can see how often different pictures are viewed to determine hotspots. |

## 1. Decision Making

### 1.1 Your study case

**Study case:** Because I study in Enschede and have lived here now for more than seven years, I have chosen an area in Enschede due to my familiarity. One area in Enschede that is particularly interesting is the neighborhood Roombeek. In the year 2000 this neighborhood was the center of the firework disaster, leading to massive damages. Over time they have rebuilt this neighborhood, and now it’s a very diverse neighborhood. The neighborhood has diverse building typologies, some still in the historic style, and others much more modern. I will combine this with another subject I find important, which is sustainability. Because of the different typologies, it will be interesting to test how these affect solar energy yield potential and heat exposure. As a result, we can see which roofs benefit more from solar panels and which would benefit from becoming green roofs.
The selected area corresponds to approximately 257100-258500 (X) and 472000-473200 (Y) following the map shown in the image below. The area of interest is restricted only to Roombeek to ensure that the computation can be performed quickly and keeps the 3D CityJSON data of manageable size. This way the processing via Python and rendering will be smooth.

**What is your Digital Twin goal?**
To build a 3D model of the Roombeek neighborhood in Enschede (~450 buildings) that combines rooftop solar energy potential with local heat risk, helping policy officers decide where to fund solar panels, green roofs, or both.

**What questions can your Digital Twin answer?**
Which buildings in Roombeek have the most potential to produce solar energy?
Which buildings suffer from high local heat?
Which roofs are more suited for solar panels, a green roof (or a combination perhaps)?

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| **Municipal Sustainability Policy Officers** (Gemeente Enschede) | The civil servants responsible for deciding where to spend green-roof subsidies and solar panel programs under the *Warmtetransitie* vision put in place by Enschede (Heat Transition). | A clear list of eligible buildings showing whether to fund solar panels, green roofs, or both, without needing to merge 2D maps manually. | Simple weight sliders (solar vs. heat), clear 3D visual color-coding, filtering by building type/size, and one-click CSV priority list exports. | **Medium** – Comfortable reading 2D municipal maps and dashboards, but not specialized 3D GIS programmers. | **High** – Experts in local climate policy, subsidy rules, and urban sustainability targets. |
| **Municipal Urban Planners** | Technical staff at Gemeente Enschede who work with spatial data and urban design. | Smooth integration with existing Dutch open data (BAG/BGT/3DBAG) and standard web services so data does not need manual conversion. | Standard OGC API – Features endpoints (`pygeoapi`), clean GeoJSON/CityJSON files, and accurate LoD 2.2 roof geometries. | **High** – Daily users of GIS tools (like QGIS), spatial standards, and 3D city datasets. | **Medium** – Strong knowledge of spatial planning and urban layout, though less focused on detailed solar yield math. |
| **Roombeek Residents & Building Owners** (consisting of homeowners, housing corporations, commercial owners) | People and organizations who own or live in and use the ~450 residential and commercial buildings in Roombeek. | Knowing easily whether their own roof is eligible for a municipal subsidy and how much energy or cooling benefit they could get. | An easy-to-understand 3D visual map where they can click their building to see plain-language recommendations (Solar, Green, or Biosolar) and basic numbers. | **Low** – Most residents are non-technical users who need intuitive visuals | **Low** – Familiar with their own home and energy bills, but generally unfamiliar with urban heat islands. |
| **External Developers, Researchers** | Academic researchers (e.g., ITC / University of Twente) and tech developers building follow-up tools or cross-sector analyses. | Well-documented, open-licensed datasets and APIs that can be queried programmatically. | Open-source code, CC-BY /A documented REST/OGC API (`OpenAPI / Swagger UI`) for automated data retrieval. | **High** – Experienced with Python, APIs, spatial data formats, and computational modeling. | **Medium to High** – Varies by focus. |

**Summary of the user requirements: what are the expected outcomes and measurements?**

Expected Outcomes include a 3D priority map and filters for different building type and roof size. A clear recommendation is needed for the different stakeholders listed above. Interactive policy sliders can determine the weights for solar power and heat relief. 

Requirements include building information (function, construction year, floor area), solar potential (roof area, tilt, orientation, annual yield), heat risk, and a priority score. 

**How will you measure these outcomes?**
Below are the SMART goals set up to measure the outcomes.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| **Usable Rooftop Solar Yield** | Estimated annual electricity generated by eligible roof segments in Roombeek, calculated from 3DBAG LoD 2.2 roof tilt/azimuth and KNMI Station Twenthe irradiance data. | kWh / year (per building) & GWh / year (neighborhood total) | Annually (recalculated with annual 3DBAG and KNMI updates) |
| **Surrounding Heat Absorbing Surface Ratio** | Share of heat absorbing surfaces within a 50-meter buffer around each building footprint, derived from BGT topographic polygons to identify local heat-trapping hotspots. | % of 50 m area | Semi-annually (aligned with BGT land-cover updates) |
| **Eligible Flat Roof Area for Green Rooofs** | Total surface area of flat roof segments (tilt < 10° and ≥ 40 m²) on non-monument residential and commercial buildings suitable for extensive green roofs. | m² | Annually (aligned with 3DBAG updates) |
| **Intervention Priority Score** | Normalized, policy-weighted score combining rooftop solar generation potential and local urban heat exposure to rank buildings for municipal subsidy allocation. | Score (0–100) | On-demand (dynamically updated in the dashboard via policy sliders) |

## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| **3DBAG (3D Buildings)** | Gives 3D roof shapes (LoD 2.2), roof tilt, and roof direction to calculate solar power and green roof space. | Yes | Open source (CC-BY 4.0) | TU Delft / 3DGI (`api.3dbag.nl`) | Download CityJSON files for Roombeek using a Python script (`requests` + `cjio`). |
| **BAG (Building Registry)** | Gives building function (residential/commercial), age, and size to filter out ineligible buildings (like monuments). | Yes | Open source (CC0 Public Domain) | Kadaster via PDOK (`api.pdok.nl/kadaster/bag/ogc/v2`) | Fetch GeoJSON building footprints via the PDOK OGC API using Python (`geopandas` / `requests`). |
| **BGT (Topographic Map)** | Shows where paved roads and green parks are around each building (50 m buffer) to measure local heat risk. | Yes | Open source (CC0 Public Domain) | Kadaster via PDOK (`api.pdok.nl/kadaster/bgt/ogc/v1`) | Request green and paved land-cover polygons via the PDOK OGC API in Python. |
| **KNMI Weather Data** | Gives hourly solar radiation and air temperature from Station Twenthe (4 km away) to estimate yearly solar yield. | Yes | Open source (CC-BY / CC0 Public Domain) | KNMI Data Platform (`dataplatform.knmi.nl`) | Download CSV/JSON weather files via the KNMI Open Data API (with an API key) and cache locally. |
| **Cross-Sector Heat & Housing Indicators** | Adds extra neighborhood heat and housing risk metrics to make the heat priority score more accurate. | Yes | Open source (CC-BY 4.0) | Cárdenas-León et al. (2026c) dataset | Download the GeoPackage/CSV file and join it to the buildings in Python (`geopandas`). |

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

The datasets interact through shared building IDs and a common Dutch coordinate system EPSG: 28992. 3DBAG roof geometries are joined with BAG building records using their building ID, linking each 3D roof shape to its building function, year of construction, and size. Building footprints are overlaid with BGT polygons (the 50m buffer) and heat grids to measure heat-absorbing as opposed to green surfaces. Roof segments' tilt and orientation are combined with solar radiation data from KNMI station Twenthe.

### 3.2 How can you process the data?

The data is processed automatically through Python without manual 3D modeling by fetching datasets 3DBAG PDOK and KNMI and filtering only to 2.2 LoD roof shapes. Python libraries numpy and shapely can help with calculations for the solar yield, and geopandas for the spatial analysis. A dashboard will be made using Streamlit. 

### 3.3 Flowchart

flowchart TD
    %% Data Sources
    subgraph Data ["1. Open Data Sources"]
        A1["3DBAG API<br/>(3D LoD 2.2 Roofs)"]
        A2["PDOK BAG API<br/>(Building Info & Footprints)"]
        A3["PDOK BGT API<br/>(Green & Paved Ground)"]
        A4["KNMI Weather API<br/>(Solar Radiation & Temperature)"]
        A5["Leon's dataset<br/>(Heat & Housing Metrics)"]
    end

    %% Data Relationships & Processing
    subgraph Process ["2. Python Processing & Linking"]
        B1["Join by Building ID<br/>(Filter eligible roofs)"]
        B2["Calculate Solar Yield (kWh/yr)<br/>(Roof tilt/direction + KNMI weather)"]
        B3["Run 50m Spatial Buffer<br/>(% Green vs. Paved + Heat metrics)"]
        B4["Compute Priority Score (0–100)<br/>& Recommend Roof Type"]
    end

    %% Storage & Delivery
    subgraph Output ["3. Storage, API & User Interface"]
        C1[("Enriched CityJSON<br/>& GeoJSON Files")]
        C2["pygeoapi Server<br/>(OGC API - Features)"]
        C3["Streamlit + PyDeck<br/>(Interactive 3D Dashboard)"]
        C4(["Municipal Policy Officer<br/>(Sliders, 3D Map & CSV Export)"])
    end

    %% Connections
    A1 & A2 --> B1
    B1 & A4 --> B2
    A2 & A3 & A5 --> B3
    B2 & B3 --> B4
    B4 --> C1
    C1 --> C2 & C3
    C2 --> C3
    C3 --> C4

I hope that in Github this becomes a flowchart, the formatting should be right (used AI to draft the formatting given the input)

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| **1. Data Acquisition** | Bounded API requests to download 3D buildings, building registries, land cover, and weather data, then filtering to keep only LoD 2.2 roofs. | Python (`requests`, `cjio`) | This automates data collection for Roombeek without manual downloads and removes unused vertices. |
| **2. Rooftop Solar Yield Calculation** | Extracting 3D `RoofSurface` polygons, computing surface information (tilt and azimuth), and combining them with KNMI data. | Python (`NumPy`, `Shapely`) | Vector math calculates exact roof angles from LoD 2.2 geometry, making it more accurate |
| **3. Local Heat Buffer Analysis** | Drawing a 50-meter buffer around each building footprint, intersecting BGT green/paved polygons, and joining neighborhood heat indicators. | Python (`GeoPandas`) | Can handle spatial overlays and buffer math in Dutch coordinates (`EPSG:28992`). |
| **4. Combining Indicators & Storage** | Normalizing solar and heat values into 0–100 priority scores, assigning roof recommendations, and saving updated datasets. | Python (`pandas`, `cjio`) | Avoids the complexity of setting up a heavy database while keeping files small, fast to load, and version-controllable on GitHub. |
| **5. Web Service Publishing** | Serving the enriched building dataset through an OGC API | `pygeoapi` | Native to Python |
| **6. 3D Visualization & Decision Dashboard** | Rendering interactive 3D buildings styled by priority score alongside policy weight sliders and KPI visuals. | `Streamlit` + `PyDeck` | Keeps the entire app in Python without needing JavaScript/C# game engines, while using WebGL for smooth 3D rendering in the browser. |

## 4. Insights

### 4.1 UI mockup

I used Figma to create the UI Mockup, it can be found here: 
[![Midterm UI mockup](figures/midterm/UI%20mockup%20for%20Midterm%20Assignment.png)]

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The user interacts on the browser in the Streamlit+PyDeck dashboard without needing 3D program expertise. The user can filter buildings by function (residential/commercial/mixed) and minimum roof size, and move policy sliders to adjust what they find important, solar yield or heat relief. Users can click on individual buildings to inspect their specific scores and export the final priority list as a CSV file. 

**What are the expected outcomes?**

My plans are quite ambitious, so I'm not sure if I will be able to include everything that I have put. Either way, the minimum outcome is the prediction function which tells the user if a solar PV, a green roof, or a mixed solution is the best. However, it would be very nice if the digital twin could actually make use of real-time data.
