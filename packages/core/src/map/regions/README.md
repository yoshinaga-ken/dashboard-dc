# Choropleth GeoJSON Sources

- `us-states.json`: U.S. Census Bureau, 2023 Cartographic Boundary File
  (`cb_2023_us_state_500k`). Source:
  https://www2.census.gov/geo/tiger/GENZ2023/shp/cb_2023_us_state_500k.zip
  The Census Bureau's geospatial products are in the public domain.
  It contains the 50 states and the District of Columbia (territories are excluded).
- `world-countries.json`: existing bundled world country boundaries.
  The source was not recorded when this file was added. It is retained for backward compatibility.
- `world-country-codes.json`: name and ISO code index derived from `world-countries.json`
  for `normalizeRegionCode` (no geometry). Regenerate if country properties change.
- `jp-prefectures.json`: existing bundled Japan prefecture boundaries.
  The source was not recorded when this file was added. It is retained for backward compatibility.
- `ch-provinces.json`: simplified `gbOpen` ADM1 boundaries from geoBoundaries for mainland China
  (`chartMap.mapScope: "CN"`).
  Metadata: https://www.geoboundaries.org/api/current/gbOpen/CHN/ADM1/
  Data: https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CHN/ADM1/geoBoundaries-CHN-ADM1_simplified.geojson
  The source metadata identifies the data as public domain. The 31 mainland province-level
  divisions are included; Taiwan, Hong Kong, and Macao are excluded.
- `kr-regions.json`: simplified `gbOpen` ADM1 boundaries from geoBoundaries for South Korea
  (`chartMap.mapScope: "KR"`). Source: Natural Earth; the 17 regions use ISO 3166-2 codes.
  Data: https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/KOR/ADM1/geoBoundaries-KOR-ADM1_simplified.geojson
- `ru-regions.json`: simplified `gbOpen` ADM1 boundaries from geoBoundaries for Russia
  (`chartMap.mapScope: "RU"`). Source: OpenStreetMap, Wambacher; this 2017 dataset contains 83
  regions with ISO 3166-2 codes.
  Data: https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/RUS/ADM1/geoBoundaries-RUS-ADM1_simplified.geojson
- `ua`, `kz`, `ee`, and `lt`: geoBoundaries ADM1 data from OpenStreetMap contributors and
  Wambacher, licensed under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
  © OpenStreetMap contributors; see https://www.openstreetmap.org/copyright.
- `no`: geoBoundaries ADM1 data from Kartverket, licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- `by`: geoBoundaries ADM1 data from CIESIN, licensed under
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- `lv`: geoBoundaries ADM1 data from the Geoportal of Latvia, licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- `az`: geoBoundaries ADM2 data derived from [Azerbaijan districts numbered](https://commons.wikimedia.org/wiki/File:Azerbaijan_districts_numbered.png)
  by [Golbez](https://commons.wikimedia.org/wiki/User:Golbez), licensed under
  [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
  The simplified geometry and ISO codes are modified from the source.
- For these eight datasets, geometries were simplified to 0.01 degrees and names and
  ISO 3166-2 codes were added or corrected. The source years are historical: Ukraine and
  Kazakhstan 2017, Norway 2022, Belarus 2005, Azerbaijan 2020, Estonia 2016, Latvia 2021,
  and Lithuania 2017. Boundaries may differ from present-day divisions. Kazakhstan excludes
  Shymkent and later subdivisions; Norway predates the 2024 county changes. Estonia's
  2016 county geometries use newer county codes, and its invalid Ida-Viru geometry was repaired.
  Latvia's Rēzeknes novads code was corrected
  to `LV-077`. Azerbaijan's source has two Lankaran District features, and Shusha City
  and Shusha District share `AZ-SUS`; these features are colored together by code.
- `hk-regions.json`: Natural Earth 1:10m Admin 0 geometry for Hong Kong S.A.R. (public domain).
  It represents the whole territory as one region, not the 18 districts. Data:
  https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_10m_admin_0_countries.geojson
- `*-regions.json`: simplified `gbOpen` boundaries from geoBoundaries for the European, Korean,
  Russian, Middle Eastern, African, South Asian, East Asian, Southeast Asian, North/Central
  American, and South American country `chartMap.mapScope` codes below. Italy and Azerbaijan use ADM2;
  other countries use ADM1. The datasets listed below come from
  the same geoBoundaries snapshot, except Hong Kong, which uses the Natural Earth dataset above.
  Their geometries are simplified to 0.01 degrees. Code and geometry adjustments are documented
  in the region-code notes.

The table lists every geometry dataset in this directory and its `chartMap.mapScope` code.
`world-country-codes.json` is a lookup index without geometry, so it is not listed separately.

| Code | Country / scope | Regions / features | Source |
| --- | --- | ---: | --- |
| [`world`](#world) | World | 176 countries | Source not recorded; existing bundled boundaries retained for compatibility |
| [`JP`](#japan) | Japan | 47 | Source not recorded; existing bundled boundaries retained for compatibility |
| [`CN`](#china-mainland) | China (mainland) | 31 | geoBoundaries ([ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CHN/ADM1/geoBoundaries-CHN-ADM1_simplified.geojson)) |
| [`KR`](#south-korea) | South Korea | 17 | Natural Earth ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/KOR/ADM1/geoBoundaries-KOR-ADM1_simplified.geojson)) |
| [`KP`](#north-korea) | North Korea | 11 | World Food Programme, OCHA ROAP ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PRK/ADM1/geoBoundaries-PRK-ADM1_simplified.geojson)) |
| [`TW`](#taiwan) | Taiwan | 22 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/TWN/ADM1/geoBoundaries-TWN-ADM1_simplified.geojson)) |
| [`HK`](#hong-kong) | Hong Kong S.A.R. (whole territory; not district-level) | 1 | Natural Earth 1:10m Admin 0 ([source data](https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_10m_admin_0_countries.geojson)) |
| [`US`](#united-states) | United States | 51 | U.S. Census Bureau, 2023 Cartographic Boundary File ([source data](https://www2.census.gov/geo/tiger/GENZ2023/shp/cb_2023_us_state_500k.zip)) |
| [`CA`](#canada) | Canada | 13 | Statistics Canada (StatCan) ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CAN/ADM1/geoBoundaries-CAN-ADM1_simplified.geojson)) |
| [`MX`](#mexico) | Mexico | 32 | Instituto Nacional de Estadística y Geografía (INEGI) ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/MEX/ADM1/geoBoundaries-MEX-ADM1_simplified.geojson)) |
| [`GT`](#guatemala) | Guatemala | 22 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/GTM/ADM1/geoBoundaries-GTM-ADM1_simplified.geojson)) |
| [`HT`](#haiti) | Haiti | 10 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/HTI/ADM1/geoBoundaries-HTI-ADM1_simplified.geojson)) |
| [`DO`](#dominican-republic) | Dominican Republic | 32 | Natural Earth ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/DOM/ADM1/geoBoundaries-DOM-ADM1_simplified.geojson)) |
| [`HN`](#honduras) | Honduras | 18 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/HND/ADM1/geoBoundaries-HND-ADM1_simplified.geojson)) |
| [`CU`](#cuba) | Cuba | 16 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CUB/ADM1/geoBoundaries-CUB-ADM1_simplified.geojson)) |
| [`BR`](#brazil) | Brazil | 27 | geoBoundaries (`gbOpen` ADM1; [source data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/BRA/ADM1/geoBoundaries-BRA-ADM1_simplified.geojson)) |
| [`CO`](#colombia) | Colombia | 33 | geoBoundaries (`gbOpen` ADM1; [source data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/COL/ADM1/geoBoundaries-COL-ADM1_simplified.geojson)) |
| [`AR`](#argentina) | Argentina | 24 | geoBoundaries (`gbOpen` ADM1; [source data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/ARG/ADM1/geoBoundaries-ARG-ADM1_simplified.geojson)) |
| [`PE`](#peru) | Peru | 26 | geoBoundaries (`gbOpen` ADM1; [source data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PER/ADM1/geoBoundaries-PER-ADM1_simplified.geojson)) |
| [`CL`](#chile) | Chile | 16 | geoBoundaries (`gbOpen` ADM1; [source data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CHL/ADM1/geoBoundaries-CHL-ADM1_simplified.geojson)) |
| [`VE`](#venezuela) | Venezuela | 25 | geoBoundaries (`gbOpen` ADM1; [source data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/VEN/ADM1/geoBoundaries-VEN-ADM1_simplified.geojson)) |
| [`DE`](#germany) | Germany | 16 | Federal Agency for Cartography and Geodesy ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/DEU/ADM1/geoBoundaries-DEU-ADM1_simplified.geojson)) |
| [`FR`](#france) | France | 13 | IGN-F ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/FRA/ADM1/geoBoundaries-FRA-ADM1_simplified.geojson)) |
| [`GB`](#united-kingdom) | United Kingdom | 4 | Eurostat, European Commission ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/GBR/ADM1/geoBoundaries-GBR-ADM1_simplified.geojson)) |
| [`IT`](#italy) | Italy | 20 | ISTAT ([geoBoundaries ADM2 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/ITA/ADM2/geoBoundaries-ITA-ADM2_simplified.geojson)) |
| [`ES`](#spain) | Spain | 19 | Instituto Geográfico Nacional ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/ESP/ADM1/geoBoundaries-ESP-ADM1_simplified.geojson)) |
| [`PL`](#poland) | Poland | 16 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/POL/ADM1/geoBoundaries-POL-ADM1_simplified.geojson)) |
| [`NL`](#netherlands) | Netherlands | 12 | National Georegister ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/NLD/ADM1/geoBoundaries-NLD-ADM1_simplified.geojson)) |
| [`BE`](#belgium) | Belgium | 3 | Eurostat, European Commission ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/BEL/ADM1/geoBoundaries-BEL-ADM1_simplified.geojson)) |
| [`PT`](#portugal) | Portugal | 20 | DG Territory ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PRT/ADM1/geoBoundaries-PRT-ADM1_simplified.geojson)) |
| [`CZ`](#czechia) | Czechia | 14 | Czech Office for Surveying ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CZE/ADM1/geoBoundaries-CZE-ADM1_simplified.geojson)) |
| [`SE`](#sweden) | Sweden | 21 | geoBoundaries, Erik Frohne ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/SWE/ADM1/geoBoundaries-SWE-ADM1_simplified.geojson)) |
| [`AT`](#austria) | Austria | 9 | Federal Office for Metrology and Survey ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/AUT/ADM1/geoBoundaries-AUT-ADM1_simplified.geojson)) |
| [`CH`](#switzerland) | Switzerland | 26 | Federal Office of Topography swisstopo ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CHE/ADM1/geoBoundaries-CHE-ADM1_simplified.geojson)) |
| [`DK`](#denmark) | Denmark | 5 | geoBoundaries, Web Vectors Map ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/DNK/ADM1/geoBoundaries-DNK-ADM1_simplified.geojson)) |
| [`FI`](#finland) | Finland | 19 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/FIN/ADM1/geoBoundaries-FIN-ADM1_simplified.geojson)) |
| [`RU`](#russia) | Russia | 83 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/RUS/ADM1/geoBoundaries-RUS-ADM1_simplified.geojson)) |
| [`UA`](#ukraine) | Ukraine | 27 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/UKR/ADM1/geoBoundaries-UKR-ADM1_simplified.geojson)) |
| [`KZ`](#kazakhstan) | Kazakhstan | 16 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/KAZ/ADM1/geoBoundaries-KAZ-ADM1_simplified.geojson)) |
| [`NO`](#norway) | Norway | 11 | Kartverket ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/NOR/ADM1/geoBoundaries-NOR-ADM1_simplified.geojson)) |
| [`BY`](#belarus) | Belarus | 7 | CIESIN ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/BLR/ADM1/geoBoundaries-BLR-ADM1_simplified.geojson)) |
| [`AZ`](#azerbaijan) | Azerbaijan | 79 | Wikipedia ([geoBoundaries ADM2 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/AZE/ADM2/geoBoundaries-AZE-ADM2_simplified.geojson)) |
| [`EE`](#estonia) | Estonia | 15 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/EST/ADM1/geoBoundaries-EST-ADM1_simplified.geojson)) |
| [`LV`](#latvia) | Latvia | 43 | Geoportal of Latvia ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/LVA/ADM1/geoBoundaries-LVA-ADM1_simplified.geojson)) |
| [`LT`](#lithuania) | Lithuania | 10 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/LTU/ADM1/geoBoundaries-LTU-ADM1_simplified.geojson)) |
| [`IN`](#india) | India | 36 | DataMeet India community ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/IND/ADM1/geoBoundaries-IND-ADM1_simplified.geojson)) |
| [`PK`](#pakistan) | Pakistan | 7 | geoBoundaries, Wikipedia ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PAK/ADM1/geoBoundaries-PAK-ADM1_simplified.geojson)) |
| [`BD`](#bangladesh) | Bangladesh | 8 | geoBoundaries, Wikimedia Commons ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/BGD/ADM1/geoBoundaries-BGD-ADM1_simplified.geojson)) |
| [`AF`](#afghanistan) | Afghanistan | 34 | Wikimedia, geoBoundaries ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/AFG/ADM1/geoBoundaries-AFG-ADM1_simplified.geojson)) |
| [`NP`](#nepal) | Nepal | 7 | Survey Department of Nepal ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/NPL/ADM1/geoBoundaries-NPL-ADM1_simplified.geojson)) |
| [`IR`](#iran) | Iran | 31 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/IRN/ADM1/geoBoundaries-IRN-ADM1_simplified.geojson)) |
| [`SA`](#saudi-arabia) | Saudi Arabia | 13 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/SAU/ADM1/geoBoundaries-SAU-ADM1_simplified.geojson)) |
| [`IQ`](#iraq) | Iraq | 18 | geoBoundaries, Wikimedia Commons ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/IRQ/ADM1/geoBoundaries-IRQ-ADM1_simplified.geojson)) |
| [`QA`](#qatar) | Qatar | 8 | geoBoundaries, Qatar Open Data Portal ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/QAT/ADM1/geoBoundaries-QAT-ADM1_simplified.geojson)) |
| [`KW`](#kuwait) | Kuwait | 6 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/KWT/ADM1/geoBoundaries-KWT-ADM1_simplified.geojson)) |
| [`JO`](#jordan) | Jordan | 12 | geoBoundaries, Wikimedia ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/JOR/ADM1/geoBoundaries-JOR-ADM1_simplified.geojson)) |
| [`BH`](#bahrain) | Bahrain | 4 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/BHR/ADM1/geoBoundaries-BHR-ADM1_simplified.geojson)) |
| [`AE`](#united-arab-emirates) | United Arab Emirates | 7 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/ARE/ADM1/geoBoundaries-ARE-ADM1_simplified.geojson)) |
| [`EG`](#egypt) | Egypt | 27 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/EGY/ADM1/geoBoundaries-EGY-ADM1_simplified.geojson)) |
| [`DZ`](#algeria) | Algeria | 48 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/DZA/ADM1/geoBoundaries-DZA-ADM1_simplified.geojson)) |
| [`MA`](#morocco) | Morocco | 12 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/MAR/ADM1/geoBoundaries-MAR-ADM1_simplified.geojson)) |
| [`MM`](#myanmar) | Myanmar | 12 | Myanmar Analytics Project, geoBoundaries ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/MMR/ADM1/geoBoundaries-MMR-ADM1_simplified.geojson)) |
| [`SG`](#singapore) | Singapore | 5 | Urban Redevelopment Authority, derived from ADM3 ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/SGP/ADM1/geoBoundaries-SGP-ADM1_simplified.geojson)) |
| [`ID`](#indonesia) | Indonesia | 34 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/IDN/ADM1/geoBoundaries-IDN-ADM1_simplified.geojson)) |
| [`PH`](#philippines) | Philippines | 17 | National Mapping and Resource Information Authority (NAMRIA), Philippines Statistics Authority (PSA), OCHA Philippines ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/PHL/ADM1/geoBoundaries-PHL-ADM1_simplified.geojson)) |
| [`VN`](#vietnam) | Vietnam | 63 | geoBoundaries, Wikipedia ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/VNM/ADM1/geoBoundaries-VNM-ADM1_simplified.geojson)) |
| [`TH`](#thailand) | Thailand | 77 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/THA/ADM1/geoBoundaries-THA-ADM1_simplified.geojson)) |
| [`MY`](#malaysia) | Malaysia | 16 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/MYS/ADM1/geoBoundaries-MYS-ADM1_simplified.geojson)) |
| [`KH`](#cambodia) | Cambodia | 25 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/KHM/ADM1/geoBoundaries-KHM-ADM1_simplified.geojson)) |
| [`ZA`](#south-africa) | South Africa | 9 | OCHA ROSEA, South African Municipal Demarcation Board ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/ZAF/ADM1/geoBoundaries-ZAF-ADM1_simplified.geojson)) |
| [`NG`](#nigeria) | Nigeria | 37 | GRID3 ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/NGA/ADM1/geoBoundaries-NGA-ADM1_simplified.geojson)) |
| [`KE`](#kenya) | Kenya | 47 | RCMRD GeoPortal, Africa GeoPortal ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/KEN/ADM1/geoBoundaries-KEN-ADM1_simplified.geojson)) |
| [`ET`](#ethiopia) | Ethiopia | 6 | Open Africa, Code for Ethiopia ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/ETH/ADM1/geoBoundaries-ETH-ADM1_simplified.geojson)) |
| [`GH`](#ghana) | Ghana | 16 | OpenStreetMap ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/GHA/ADM1/geoBoundaries-GHA-ADM1_simplified.geojson)) |
| [`TZ`](#tanzania) | Tanzania | 31 | Tanzania National Bureau of Statistics ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/TZA/ADM1/geoBoundaries-TZA-ADM1_simplified.geojson)) |
| [`CI`](#côte-divoire) | Côte d'Ivoire | 14 | World Bank Group, OCHA Côte d’Ivoire ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CIV/ADM1/geoBoundaries-CIV-ADM1_simplified.geojson)) |
| [`CD`](#democratic-republic-of-the-congo) | Democratic Republic of the Congo | 26 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/COD/ADM1/geoBoundaries-COD-ADM1_simplified.geojson)) |
| [`AO`](#angola) | Angola | 18 | U.S. Census Bureau ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/AGO/ADM1/geoBoundaries-AGO-ADM1_simplified.geojson)) |
| [`UG`](#uganda) | Uganda | 4 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/UGA/ADM1/geoBoundaries-UGA-ADM1_simplified.geojson)) |
| [`MZ`](#mozambique) | Mozambique | 10 | OpenStreetMap, Wambacher ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/MOZ/ADM1/geoBoundaries-MOZ-ADM1_simplified.geojson)) |
| [`CM`](#cameroon) | Cameroon | 10 | geoBoundaries, Wikimedia ([geoBoundaries ADM1 data](https://www.geoboundaries.org/data/snapshots/1c423398df24ddf6e730b116567d2181c9782778d0459c3f3b76ca2f9f12b6bc/gbOpen/CMR/ADM1/geoBoundaries-CMR-ADM1_simplified.geojson)) |

### Region names and codes

The table lists every feature in the GeoJSON files used by the `chartMap.mapScope` values. World-map
entries are countries (`ISO_A2 / ISO_A3`); `-99` means the source has no ISO code for that entry.
The other entries are regions. Japan lists Japanese and English names, and China lists Chinese and
English names. ISO 3166-2 codes are used for regions where available. Italy and Spain codes were
mapped from subdivision names because their source records did not provide subdivision codes.
Other region codes come from the source `shapeISO` property, normalized to the two-letter country
prefix. South African province codes are aligned with ISO 3166-2. Nepal uses current province
codes, Mexico City is normalized to `MX-CMX`, and North Korean codes are given a hyphen separator.
Singapore planning-region codes are assigned from their names, and Vietnam's Côn Đảo feature is
merged into Bà Rịa–Vũng Tàu. Afghanistan's underscore separator is changed to a hyphen. Iran's
duplicate Mazandaran source features are merged. Tanzania and Côte d'Ivoire
region codes are mapped from region names because their source records do not include subdivision
codes ([ISO 3166-2:TZ](https://www.iso.org/obp/ui/#iso:code:3166:TZ),
[ISO 3166-2:CI](https://www.iso.org/obp/ui/#iso:code:3166:CI)). Argentina and Colombia codes are
mapped from subdivision names because their source records lack ISO codes; Chile codes are mapped
because its source contains only the country code. See
[ISO 3166-2:AR](https://www.iso.org/obp/ui/#iso:code:3166:AR),
[ISO 3166-2:CO](https://www.iso.org/obp/ui/#iso:code:3166:CO), and
[ISO 3166-2:CL](https://www.iso.org/obp/ui/#iso:code:3166:CL). Peru's source code `PE-LMA*` is
normalized to `PE-LMA`. Argentina's source typo `La Roja` is corrected to `La Rioja`; Brazil's
`Rio Granda do Norte` and `Rio de Jeneiro` are corrected to `Rio Grande do Norte` and `Rio de Janeiro`.
Myanmar's `Saigang` / `Tanitharyi` are corrected to `Sagaing` / `Tanintharyi`, and North Korea's
`Jagang` is corrected to `Chagang`.
Labels preserve each source
spelling except for the noted current-name corrections, so they may differ from ISO-preferred
spelling or casing.
Hong Kong is represented by one whole-territory boundary, with the synthetic region ID `HK-ALL`;
it is not divided into districts.

#### World

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `world` | Fiji | `FJ / FJI` |
| 2 | `world` | Tanzania | `TZ / TZA` |
| 3 | `world` | W. Sahara | `EH / ESH` |
| 4 | `world` | Canada | `CA / CAN` |
| 5 | `world` | United States of America | `US / USA` |
| 6 | `world` | Kazakhstan | `KZ / KAZ` |
| 7 | `world` | Uzbekistan | `UZ / UZB` |
| 8 | `world` | Papua New Guinea | `PG / PNG` |
| 9 | `world` | Indonesia | `ID / IDN` |
| 10 | `world` | Argentina | `AR / ARG` |
| 11 | `world` | Chile | `CL / CHL` |
| 12 | `world` | Dem. Rep. Congo | `CD / COD` |
| 13 | `world` | Somalia | `SO / SOM` |
| 14 | `world` | Kenya | `KE / KEN` |
| 15 | `world` | Sudan | `SD / SDN` |
| 16 | `world` | Chad | `TD / TCD` |
| 17 | `world` | Haiti | `HT / HTI` |
| 18 | `world` | Dominican Rep. | `DO / DOM` |
| 19 | `world` | Russia | `RU / RUS` |
| 20 | `world` | Bahamas | `BS / BHS` |
| 21 | `world` | Falkland Is. | `FK / FLK` |
| 22 | `world` | Norway | `-99 / -99` |
| 23 | `world` | Greenland | `GL / GRL` |
| 24 | `world` | Fr. S. Antarctic Lands | `TF / ATF` |
| 25 | `world` | Timor-Leste | `TL / TLS` |
| 26 | `world` | South Africa | `ZA / ZAF` |
| 27 | `world` | Lesotho | `LS / LSO` |
| 28 | `world` | Mexico | `MX / MEX` |
| 29 | `world` | Uruguay | `UY / URY` |
| 30 | `world` | Brazil | `BR / BRA` |
| 31 | `world` | Bolivia | `BO / BOL` |
| 32 | `world` | Peru | `PE / PER` |
| 33 | `world` | Colombia | `CO / COL` |
| 34 | `world` | Panama | `PA / PAN` |
| 35 | `world` | Costa Rica | `CR / CRI` |
| 36 | `world` | Nicaragua | `NI / NIC` |
| 37 | `world` | Honduras | `HN / HND` |
| 38 | `world` | El Salvador | `SV / SLV` |
| 39 | `world` | Guatemala | `GT / GTM` |
| 40 | `world` | Belize | `BZ / BLZ` |
| 41 | `world` | Venezuela | `VE / VEN` |
| 42 | `world` | Guyana | `GY / GUY` |
| 43 | `world` | Suriname | `SR / SUR` |
| 44 | `world` | France | `-99 / -99` |
| 45 | `world` | Ecuador | `EC / ECU` |
| 46 | `world` | Puerto Rico | `PR / PRI` |
| 47 | `world` | Jamaica | `JM / JAM` |
| 48 | `world` | Cuba | `CU / CUB` |
| 49 | `world` | Zimbabwe | `ZW / ZWE` |
| 50 | `world` | Botswana | `BW / BWA` |
| 51 | `world` | Namibia | `NA / NAM` |
| 52 | `world` | Senegal | `SN / SEN` |
| 53 | `world` | Mali | `ML / MLI` |
| 54 | `world` | Mauritania | `MR / MRT` |
| 55 | `world` | Benin | `BJ / BEN` |
| 56 | `world` | Niger | `NE / NER` |
| 57 | `world` | Nigeria | `NG / NGA` |
| 58 | `world` | Cameroon | `CM / CMR` |
| 59 | `world` | Togo | `TG / TGO` |
| 60 | `world` | Ghana | `GH / GHA` |
| 61 | `world` | Côte d'Ivoire | `CI / CIV` |
| 62 | `world` | Guinea | `GN / GIN` |
| 63 | `world` | Guinea-Bissau | `GW / GNB` |
| 64 | `world` | Liberia | `LR / LBR` |
| 65 | `world` | Sierra Leone | `SL / SLE` |
| 66 | `world` | Burkina Faso | `BF / BFA` |
| 67 | `world` | Central African Rep. | `CF / CAF` |
| 68 | `world` | Congo | `CG / COG` |
| 69 | `world` | Gabon | `GA / GAB` |
| 70 | `world` | Eq. Guinea | `GQ / GNQ` |
| 71 | `world` | Zambia | `ZM / ZMB` |
| 72 | `world` | Malawi | `MW / MWI` |
| 73 | `world` | Mozambique | `MZ / MOZ` |
| 74 | `world` | eSwatini | `SZ / SWZ` |
| 75 | `world` | Angola | `AO / AGO` |
| 76 | `world` | Burundi | `BI / BDI` |
| 77 | `world` | Israel | `IL / ISR` |
| 78 | `world` | Lebanon | `LB / LBN` |
| 79 | `world` | Madagascar | `MG / MDG` |
| 80 | `world` | Palestine | `PS / PSE` |
| 81 | `world` | Gambia | `GM / GMB` |
| 82 | `world` | Tunisia | `TN / TUN` |
| 83 | `world` | Algeria | `DZ / DZA` |
| 84 | `world` | Jordan | `JO / JOR` |
| 85 | `world` | United Arab Emirates | `AE / ARE` |
| 86 | `world` | Qatar | `QA / QAT` |
| 87 | `world` | Kuwait | `KW / KWT` |
| 88 | `world` | Iraq | `IQ / IRQ` |
| 89 | `world` | Oman | `OM / OMN` |
| 90 | `world` | Vanuatu | `VU / VUT` |
| 91 | `world` | Cambodia | `KH / KHM` |
| 92 | `world` | Thailand | `TH / THA` |
| 93 | `world` | Laos | `LA / LAO` |
| 94 | `world` | Myanmar | `MM / MMR` |
| 95 | `world` | Vietnam | `VN / VNM` |
| 96 | `world` | North Korea | `KP / PRK` |
| 97 | `world` | South Korea | `KR / KOR` |
| 98 | `world` | Mongolia | `MN / MNG` |
| 99 | `world` | India | `IN / IND` |
| 100 | `world` | Bangladesh | `BD / BGD` |
| 101 | `world` | Bhutan | `BT / BTN` |
| 102 | `world` | Nepal | `NP / NPL` |
| 103 | `world` | Pakistan | `PK / PAK` |
| 104 | `world` | Afghanistan | `AF / AFG` |
| 105 | `world` | Tajikistan | `TJ / TJK` |
| 106 | `world` | Kyrgyzstan | `KG / KGZ` |
| 107 | `world` | Turkmenistan | `TM / TKM` |
| 108 | `world` | Iran | `IR / IRN` |
| 109 | `world` | Syria | `SY / SYR` |
| 110 | `world` | Armenia | `AM / ARM` |
| 111 | `world` | Sweden | `SE / SWE` |
| 112 | `world` | Belarus | `BY / BLR` |
| 113 | `world` | Ukraine | `UA / UKR` |
| 114 | `world` | Poland | `PL / POL` |
| 115 | `world` | Austria | `AT / AUT` |
| 116 | `world` | Hungary | `HU / HUN` |
| 117 | `world` | Moldova | `MD / MDA` |
| 118 | `world` | Romania | `RO / ROU` |
| 119 | `world` | Lithuania | `LT / LTU` |
| 120 | `world` | Latvia | `LV / LVA` |
| 121 | `world` | Estonia | `EE / EST` |
| 122 | `world` | Germany | `DE / DEU` |
| 123 | `world` | Bulgaria | `BG / BGR` |
| 124 | `world` | Greece | `GR / GRC` |
| 125 | `world` | Turkey | `TR / TUR` |
| 126 | `world` | Albania | `AL / ALB` |
| 127 | `world` | Croatia | `HR / HRV` |
| 128 | `world` | Switzerland | `CH / CHE` |
| 129 | `world` | Luxembourg | `LU / LUX` |
| 130 | `world` | Belgium | `BE / BEL` |
| 131 | `world` | Netherlands | `NL / NLD` |
| 132 | `world` | Portugal | `PT / PRT` |
| 133 | `world` | Spain | `ES / ESP` |
| 134 | `world` | Ireland | `IE / IRL` |
| 135 | `world` | New Caledonia | `NC / NCL` |
| 136 | `world` | Solomon Is. | `SB / SLB` |
| 137 | `world` | New Zealand | `NZ / NZL` |
| 138 | `world` | Australia | `AU / AUS` |
| 139 | `world` | Sri Lanka | `LK / LKA` |
| 140 | `world` | China | `CN / CHN` |
| 141 | `world` | Taiwan | `CN-TW / TWN` |
| 142 | `world` | Italy | `IT / ITA` |
| 143 | `world` | Denmark | `DK / DNK` |
| 144 | `world` | United Kingdom | `GB / GBR` |
| 145 | `world` | Iceland | `IS / ISL` |
| 146 | `world` | Azerbaijan | `AZ / AZE` |
| 147 | `world` | Georgia | `GE / GEO` |
| 148 | `world` | Philippines | `PH / PHL` |
| 149 | `world` | Malaysia | `MY / MYS` |
| 150 | `world` | Brunei | `BN / BRN` |
| 151 | `world` | Slovenia | `SI / SVN` |
| 152 | `world` | Finland | `FI / FIN` |
| 153 | `world` | Slovakia | `SK / SVK` |
| 154 | `world` | Czechia | `CZ / CZE` |
| 155 | `world` | Eritrea | `ER / ERI` |
| 156 | `world` | Japan | `JP / JPN` |
| 157 | `world` | Paraguay | `PY / PRY` |
| 158 | `world` | Yemen | `YE / YEM` |
| 159 | `world` | Saudi Arabia | `SA / SAU` |
| 160 | `world` | N. Cyprus | `-99 / -99` |
| 161 | `world` | Cyprus | `CY / CYP` |
| 162 | `world` | Morocco | `MA / MAR` |
| 163 | `world` | Egypt | `EG / EGY` |
| 164 | `world` | Libya | `LY / LBY` |
| 165 | `world` | Ethiopia | `ET / ETH` |
| 166 | `world` | Djibouti | `DJ / DJI` |
| 167 | `world` | Somaliland | `-99 / -99` |
| 168 | `world` | Uganda | `UG / UGA` |
| 169 | `world` | Rwanda | `RW / RWA` |
| 170 | `world` | Bosnia and Herz. | `BA / BIH` |
| 171 | `world` | North Macedonia | `MK / MKD` |
| 172 | `world` | Serbia | `RS / SRB` |
| 173 | `world` | Montenegro | `ME / MNE` |
| 174 | `world` | Kosovo | `-99 / -99` |
| 175 | `world` | Trinidad and Tobago | `TT / TTO` |
| 176 | `world` | S. Sudan | `SS / SSD` |


#### Japan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `JP` | 京都府 / Kyoto | `JP-26` |
| 2 | `JP` | 佐賀県 / Saga | `JP-41` |
| 3 | `JP` | 熊本県 / Kumamoto | `JP-43` |
| 4 | `JP` | 香川県 / Kagawa | `JP-37` |
| 5 | `JP` | 愛知県 / Aichi | `JP-23` |
| 6 | `JP` | 栃木県 / Tochigi | `JP-09` |
| 7 | `JP` | 山梨県 / Yamanashi | `JP-19` |
| 8 | `JP` | 滋賀県 / Shiga | `JP-25` |
| 9 | `JP` | 群馬県 / Gunma | `JP-10` |
| 10 | `JP` | 宮城県 / Miyagi | `JP-04` |
| 11 | `JP` | 静岡県 / Shizuoka | `JP-22` |
| 12 | `JP` | 茨城県 / Ibaraki | `JP-08` |
| 13 | `JP` | 沖縄県 / Okinawa | `JP-47` |
| 14 | `JP` | 山形県 / Yamagata | `JP-06` |
| 15 | `JP` | 和歌山県 / Wakayama | `JP-30` |
| 16 | `JP` | 長崎県 / Nagasaki | `JP-42` |
| 17 | `JP` | 秋田県 / Akita | `JP-05` |
| 18 | `JP` | 岡山県 / Okayama | `JP-33` |
| 19 | `JP` | 福岡県 / Fukuoka | `JP-40` |
| 20 | `JP` | 岐阜県 / Gifu | `JP-21` |
| 21 | `JP` | 青森県 / Aomori | `JP-02` |
| 22 | `JP` | 大阪府 / Osaka | `JP-27` |
| 23 | `JP` | 長野県 / Nagano | `JP-20` |
| 24 | `JP` | 大分県 / Oita | `JP-44` |
| 25 | `JP` | 三重県 / Mie | `JP-24` |
| 26 | `JP` | 広島県 / Hiroshima | `JP-34` |
| 27 | `JP` | 北海道 / Hokkaido | `JP-01` |
| 28 | `JP` | 兵庫県 / Hyogo | `JP-28` |
| 29 | `JP` | 千葉県 / Chiba | `JP-12` |
| 30 | `JP` | 富山県 / Toyama | `JP-16` |
| 31 | `JP` | 東京都 / Tokyo | `JP-13` |
| 32 | `JP` | 埼玉県 / Saitama | `JP-11` |
| 33 | `JP` | 山口県 / Yamaguchi | `JP-35` |
| 34 | `JP` | 福島県 / Fukushima | `JP-07` |
| 35 | `JP` | 石川県 / Ishikawa | `JP-17` |
| 36 | `JP` | 福井県 / Fukui | `JP-18` |
| 37 | `JP` | 愛媛県 / Ehime | `JP-38` |
| 38 | `JP` | 奈良県 / Nara | `JP-29` |
| 39 | `JP` | 島根県 / Shimane | `JP-32` |
| 40 | `JP` | 岩手県 / Iwate | `JP-03` |
| 41 | `JP` | 鳥取県 / Tottori | `JP-31` |
| 42 | `JP` | 徳島県 / Tokushima | `JP-36` |
| 43 | `JP` | 鹿児島県 / Kagoshima | `JP-46` |
| 44 | `JP` | 新潟県 / Niigata | `JP-15` |
| 45 | `JP` | 高知県 / Kochi | `JP-39` |
| 46 | `JP` | 宮崎県 / Miyazaki | `JP-45` |
| 47 | `JP` | 神奈川県 / Kanagawa | `JP-14` |

#### China (mainland)

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CN` | 海南省 / Hainan Province | `CN-46` |
| 2 | `CN` | 广西壮族自治区 / Guangxi Zhuang Autonomous Region | `CN-45` |
| 3 | `CN` | 福建省 / Fujian Province | `CN-35` |
| 4 | `CN` | 云南省 / Yunnan Province | `CN-53` |
| 5 | `CN` | 贵州省 / Guizhou Province | `CN-52` |
| 6 | `CN` | 江西省 / Jiangxi Province | `CN-36` |
| 7 | `CN` | 湖南省 / Hunan Province | `CN-43` |
| 8 | `CN` | 浙江省 / Zhejiang Province | `CN-33` |
| 9 | `CN` | 上海市 / Shanghai Municipality | `CN-31` |
| 10 | `CN` | 重庆市 / Chongqing Municipality | `CN-50` |
| 11 | `CN` | 湖北省 / Hubei Province | `CN-42` |
| 12 | `CN` | 四川省 / Sichuan Province | `CN-51` |
| 13 | `CN` | 安徽省 / Anhui Province | `CN-34` |
| 14 | `CN` | 江苏省 / Jiangsu Province | `CN-32` |
| 15 | `CN` | 河南省 / Henan Province | `CN-41` |
| 16 | `CN` | 西藏自治区 / Tibet Autonomous Region | `CN-54` |
| 17 | `CN` | 山东省 / Shandong Province | `CN-37` |
| 18 | `CN` | 青海省 / Qinghai Province | `CN-63` |
| 19 | `CN` | 宁夏回族自治区 / Ningxia Hui Autonomous Region | `CN-64` |
| 20 | `CN` | 陕西省 / Shaanxi Province | `CN-61` |
| 21 | `CN` | 天津市 / Tianjin Municipality | `CN-12` |
| 22 | `CN` | 山西省 / Shanxi Province | `CN-14` |
| 23 | `CN` | 北京市 / Beijing Municipality | `CN-11` |
| 24 | `CN` | 甘肃省 / Gansu Province | `CN-62` |
| 25 | `CN` | 河北省 / Hebei Province | `CN-13` |
| 26 | `CN` | 辽宁省 / Liaoning Province | `CN-21` |
| 27 | `CN` | 吉林省 / Jilin Province | `CN-22` |
| 28 | `CN` | 新疆维吾尔自治区 / Xinjiang Uyghur Autonomous Region | `CN-65` |
| 29 | `CN` | 内蒙古自治区 / Inner Mongolia Autonomous Region | `CN-15` |
| 30 | `CN` | 黑龙江省 / Heilongjiang Province | `CN-23` |
| 31 | `CN` | 广东省 / Guangdong Province | `CN-44` |

#### South Korea

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `KR` | Gangwon | `KR-42` |
| 2 | `KR` | Gyeonggi | `KR-41` |
| 3 | `KR` | South Chungcheong | `KR-44` |
| 4 | `KR` | Incheon | `KR-28` |
| 5 | `KR` | North Jeolla | `KR-45` |
| 6 | `KR` | South Jeolla | `KR-46` |
| 7 | `KR` | South Gyeongsang | `KR-48` |
| 8 | `KR` | Busan | `KR-26` |
| 9 | `KR` | Ulsan | `KR-31` |
| 10 | `KR` | North Gyeongsang | `KR-47` |
| 11 | `KR` | Jeju | `KR-49` |
| 12 | `KR` | Seoul | `KR-11` |
| 13 | `KR` | Daejeon | `KR-30` |
| 14 | `KR` | Sejong | `KR-50` |
| 15 | `KR` | North Chungcheong | `KR-43` |
| 16 | `KR` | Gwangju | `KR-29` |
| 17 | `KR` | Daegu | `KR-27` |

#### North Korea

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `KP` | Chagang | `KP-05` |
| 2 | `KP` | Kangwon | `KP-04` |
| 3 | `KP` | Nampo | `KP-11` |
| 4 | `KP` | North Hamgyong | `KP-02` |
| 5 | `KP` | North Hwanghae | `KP-08` |
| 6 | `KP` | North Pyongan | `KP-06` |
| 7 | `KP` | Pyongyang | `KP-10` |
| 8 | `KP` | Ryanggang | `KP-01` |
| 9 | `KP` | South Hamgyong | `KP-03` |
| 10 | `KP` | South Hwanghae | `KP-09` |
| 11 | `KP` | South Pyongan | `KP-07` |

#### Taiwan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `TW` | Hsinchu County | `TW-HSQ` |
| 2 | `TW` | Miaoli County | `TW-MIA` |
| 3 | `TW` | Matsu Islands | `TW-LIE` |
| 4 | `TW` | Kinmen | `TW-KIN` |
| 5 | `TW` | Chiayi County | `TW-CYQ` |
| 6 | `TW` | Yilan County | `TW-ILA` |
| 7 | `TW` | Nantou County | `TW-NAN` |
| 8 | `TW` | Changhua County | `TW-CHA` |
| 9 | `TW` | Pingtung County | `TW-PIF` |
| 10 | `TW` | Taitung County | `TW-TTT` |
| 11 | `TW` | Hualien County | `TW-HUA` |
| 12 | `TW` | Penghu | `TW-PEN` |
| 13 | `TW` | Yunlin County | `TW-YUN` |
| 14 | `TW` | Chiayi | `TW-CYI` |
| 15 | `TW` | Hsinchu | `TW-HSZ` |
| 16 | `TW` | Keelung | `TW-KEE` |
| 17 | `TW` | Taichung | `TW-TXG` |
| 18 | `TW` | Taoyuan | `TW-TAO` |
| 19 | `TW` | New Taipei | `TW-NWT` |
| 20 | `TW` | Tainan | `TW-TNN` |
| 21 | `TW` | Taipei | `TW-TPE` |
| 22 | `TW` | Kaohsiung | `TW-KHH` |

#### Hong Kong

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `HK` | Hong Kong | `HK-ALL` |


#### United States

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `US` | New Mexico | `US-NM` |
| 2 | `US` | South Dakota | `US-SD` |
| 3 | `US` | California | `US-CA` |
| 4 | `US` | Kentucky | `US-KY` |
| 5 | `US` | Alabama | `US-AL` |
| 6 | `US` | Georgia | `US-GA` |
| 7 | `US` | Arkansas | `US-AR` |
| 8 | `US` | Pennsylvania | `US-PA` |
| 9 | `US` | Missouri | `US-MO` |
| 10 | `US` | Colorado | `US-CO` |
| 11 | `US` | Utah | `US-UT` |
| 12 | `US` | Oklahoma | `US-OK` |
| 13 | `US` | Tennessee | `US-TN` |
| 14 | `US` | Wyoming | `US-WY` |
| 15 | `US` | New York | `US-NY` |
| 16 | `US` | Indiana | `US-IN` |
| 17 | `US` | Kansas | `US-KS` |
| 18 | `US` | Idaho | `US-ID` |
| 19 | `US` | Alaska | `US-AK` |
| 20 | `US` | Nevada | `US-NV` |
| 21 | `US` | Illinois | `US-IL` |
| 22 | `US` | Vermont | `US-VT` |
| 23 | `US` | Minnesota | `US-MN` |
| 24 | `US` | Iowa | `US-IA` |
| 25 | `US` | South Carolina | `US-SC` |
| 26 | `US` | New Hampshire | `US-NH` |
| 27 | `US` | Delaware | `US-DE` |
| 28 | `US` | District of Columbia | `US-DC` |
| 29 | `US` | Connecticut | `US-CT` |
| 30 | `US` | Michigan | `US-MI` |
| 31 | `US` | Massachusetts | `US-MA` |
| 32 | `US` | Florida | `US-FL` |
| 33 | `US` | New Jersey | `US-NJ` |
| 34 | `US` | North Dakota | `US-ND` |
| 35 | `US` | Maryland | `US-MD` |
| 36 | `US` | Maine | `US-ME` |
| 37 | `US` | Hawaii | `US-HI` |
| 38 | `US` | Rhode Island | `US-RI` |
| 39 | `US` | Montana | `US-MT` |
| 40 | `US` | Arizona | `US-AZ` |
| 41 | `US` | Nebraska | `US-NE` |
| 42 | `US` | Washington | `US-WA` |
| 43 | `US` | Texas | `US-TX` |
| 44 | `US` | Ohio | `US-OH` |
| 45 | `US` | Wisconsin | `US-WI` |
| 46 | `US` | Oregon | `US-OR` |
| 47 | `US` | Mississippi | `US-MS` |
| 48 | `US` | North Carolina | `US-NC` |
| 49 | `US` | Virginia | `US-VA` |
| 50 | `US` | West Virginia | `US-WV` |
| 51 | `US` | Louisiana | `US-LA` |

#### Canada

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CA` | Newfoundland and Labrador | `CA-NL` |
| 2 | `CA` | Prince Edward Island | `CA-PE` |
| 3 | `CA` | Nova Scotia | `CA-NS` |
| 4 | `CA` | New Brunswick | `CA-NB` |
| 5 | `CA` | Quebec | `CA-QB` |
| 6 | `CA` | Ontario | `CA-ON` |
| 7 | `CA` | Manitoba | `CA-MB` |
| 8 | `CA` | Saskatchewan | `CA-SK` |
| 9 | `CA` | Alberta | `CA-AB` |
| 10 | `CA` | British Columbia | `CA-BC` |
| 11 | `CA` | Yukon | `CA-YT` |
| 12 | `CA` | Northwest Territories | `CA-NT` |
| 13 | `CA` | Nunavut | `CA-NU` |

#### Mexico

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `MX` | Aguascalientes | `MX-AGU` |
| 2 | `MX` | Baja California | `MX-BCN` |
| 3 | `MX` | Baja California Sur | `MX-BCS` |
| 4 | `MX` | Campeche | `MX-CAM` |
| 5 | `MX` | Chiapas | `MX-CHP` |
| 6 | `MX` | Chihuahua | `MX-CHH` |
| 7 | `MX` | Coahuila de Zaragoza | `MX-COA` |
| 8 | `MX` | Colima | `MX-COL` |
| 9 | `MX` | Ciudad de México | `MX-CMX` |
| 10 | `MX` | Durango | `MX-DUR` |
| 11 | `MX` | Guanajuato | `MX-GUA` |
| 12 | `MX` | Guerrero | `MX-GRO` |
| 13 | `MX` | Hidalgo | `MX-HID` |
| 14 | `MX` | Jalisco | `MX-JAL` |
| 15 | `MX` | State of Mexico | `MX-MEX` |
| 16 | `MX` | Michoacan de Ocampo | `MX-MIC` |
| 17 | `MX` | Morelos | `MX-MOR` |
| 18 | `MX` | Nayarit | `MX-NAY` |
| 19 | `MX` | Nuevo Leon | `MX-NLE` |
| 20 | `MX` | Oaxaca | `MX-OAX` |
| 21 | `MX` | Puebla | `MX-PUE` |
| 22 | `MX` | Queretaro de Arteaga | `MX-QUE` |
| 23 | `MX` | Quintana Roo | `MX-ROO` |
| 24 | `MX` | San Luis Potosi | `MX-SLP` |
| 25 | `MX` | Sinaloa | `MX-SIN` |
| 26 | `MX` | Sonora | `MX-SON` |
| 27 | `MX` | Tabasco | `MX-TAB` |
| 28 | `MX` | Tamaulipas | `MX-TAM` |
| 29 | `MX` | Tlaxcala | `MX-TLA` |
| 30 | `MX` | Veracruz de Ignacio de la Llave | `MX-VER` |
| 31 | `MX` | Yucatan | `MX-YUC` |
| 32 | `MX` | Zacatecas | `MX-ZAC` |

#### Guatemala

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `GT` | Alta Verapaz | `GT-AV` |
| 2 | `GT` | Suchitepéquez | `GT-SU` |
| 3 | `GT` | El Progreso | `GT-PR` |
| 4 | `GT` | Zacapa | `GT-ZA` |
| 5 | `GT` | Petén | `GT-PE` |
| 6 | `GT` | Quiché | `GT-QC` |
| 7 | `GT` | Chiquimula | `GT-CQ` |
| 8 | `GT` | Sacatepéquez | `GT-SA` |
| 9 | `GT` | Guatemala | `GT-GU` |
| 10 | `GT` | Izabal | `GT-IZ` |
| 11 | `GT` | Jalapa | `GT-JA` |
| 12 | `GT` | San Marcos | `GT-SM` |
| 13 | `GT` | Huehuetenango | `GT-HU` |
| 14 | `GT` | Totonicapán | `GT-TO` |
| 15 | `GT` | Quetzaltenango | `GT-QZ` |
| 16 | `GT` | Retalhuleu | `GT-RE` |
| 17 | `GT` | Baja Verapaz | `GT-BV` |
| 18 | `GT` | Sololá | `GT-SO` |
| 19 | `GT` | Escuintla | `GT-ES` |
| 20 | `GT` | Chimaltenango | `GT-CM` |
| 21 | `GT` | Jutiapa | `GT-JU` |
| 22 | `GT` | Santa Rosa | `GT-SR` |

#### Haiti

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `HT` | Département de l'Ouest | `HT-OU` |
| 2 | `HT` | Département de la Grande-Anse | `HT-GA` |
| 3 | `HT` | Département des Nippes | `HT-NI` |
| 4 | `HT` | Département du Sud-Est | `HT-SE` |
| 5 | `HT` | Nord-Ouest Department | `HT-NO` |
| 6 | `HT` | Département du Nord | `HT-ND` |
| 7 | `HT` | Nord-Est Department | `HT-NE` |
| 8 | `HT` | Centre Department | `HT-CE` |
| 9 | `HT` | Artibonite Department | `HT-AR` |
| 10 | `HT` | Sud Department | `HT-SD` |

#### Dominican Republic

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `DO` | Monte Cristi | `DO-15` |
| 2 | `DO` | Dajabón | `DO-05` |
| 3 | `DO` | La Estrelleta | `DO-07` |
| 4 | `DO` | Independencia | `DO-10` |
| 5 | `DO` | Pedernales | `DO-16` |
| 6 | `DO` | La Altagracia | `DO-11` |
| 7 | `DO` | El Seybo | `DO-08` |
| 8 | `DO` | Hato Mayor | `DO-30` |
| 9 | `DO` | Samaná | `DO-20` |
| 10 | `DO` | María Trinidad Sánchez | `DO-14` |
| 11 | `DO` | Espaillat | `DO-09` |
| 12 | `DO` | Puerto Plata | `DO-18` |
| 13 | `DO` | Barahona | `DO-04` |
| 14 | `DO` | Azua | `DO-02` |
| 15 | `DO` | Peravia | `DO-17` |
| 16 | `DO` | San Cristóbal | `DO-21` |
| 17 | `DO` | Santo Domingo | `DO-32` |
| 18 | `DO` | Distrito Nacional | `DO-01` |
| 19 | `DO` | San Pedro de Macorís | `DO-23` |
| 20 | `DO` | La Romana | `DO-12` |
| 21 | `DO` | Valverde | `DO-27` |
| 22 | `DO` | Santiago Rodríguez | `DO-26` |
| 23 | `DO` | La Vega | `DO-13` |
| 24 | `DO` | Hermanas | `DO-19` |
| 25 | `DO` | Duarte | `DO-06` |
| 26 | `DO` | Santiago | `DO-25` |
| 27 | `DO` | Bahoruco | `DO-03` |
| 28 | `DO` | San Juan | `DO-22` |
| 29 | `DO` | Monseñor Nouel | `DO-28` |
| 30 | `DO` | Sánchez Ramírez | `DO-24` |
| 31 | `DO` | San José de Ocoa | `DO-31` |
| 32 | `DO` | Monte Plata | `DO-29` |

#### Honduras

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `HN` | Gracias a Dios | `HN-GD` |
| 2 | `HN` | Bay Islands | `HN-IB` |
| 3 | `HN` | Choluteca | `HN-CH` |
| 4 | `HN` | Colón | `HN-CL` |
| 5 | `HN` | El Paraíso | `HN-EP` |
| 6 | `HN` | Olancho | `HN-OL` |
| 7 | `HN` | Valle | `HN-VA` |
| 8 | `HN` | Atlántida | `HN-AT` |
| 9 | `HN` | Comayagua | `HN-CM` |
| 10 | `HN` | Copán | `HN-CP` |
| 11 | `HN` | Cortés | `HN-CR` |
| 12 | `HN` | Francisco Morazán | `HN-FM` |
| 13 | `HN` | Intibucá | `HN-IN` |
| 14 | `HN` | La Paz | `HN-LP` |
| 15 | `HN` | Lempira | `HN-LE` |
| 16 | `HN` | Ocotepeque | `HN-OC` |
| 17 | `HN` | Santa Bárbara | `HN-SB` |
| 18 | `HN` | Yoro | `HN-YO` |

#### Cuba

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CU` | Isle of Youth | `CU-99` |
| 2 | `CU` | Havana | `CU-03` |
| 3 | `CU` | Matanzas | `CU-04` |
| 4 | `CU` | Pinar del Rio | `CU-01` |
| 5 | `CU` | Camagüey | `CU-09` |
| 6 | `CU` | Ciego de Avila | `CU-08` |
| 7 | `CU` | Cienfuegos | `CU-06` |
| 8 | `CU` | Granma | `CU-12` |
| 9 | `CU` | Guantánamo | `CU-14` |
| 10 | `CU` | Holguín | `CU-11` |
| 11 | `CU` | Las Tunas | `CU-10` |
| 12 | `CU` | Santiago de Cuba | `CU-13` |
| 13 | `CU` | Sancti Spiritus | `CU-07` |
| 14 | `CU` | Villa Clara | `CU-05` |
| 15 | `CU` | Artemisa | `CU-15` |
| 16 | `CU` | Mayabeque | `CU-16` |


#### Brazil

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `BR` | Roraima | `BR-RR` |
| 2 | `BR` | Amapa | `BR-AP` |
| 3 | `BR` | Amazonas | `BR-AM` |
| 4 | `BR` | Para | `BR-PA` |
| 5 | `BR` | Maranhao | `BR-MA` |
| 6 | `BR` | Ceara | `BR-CE` |
| 7 | `BR` | Rio Grande do Norte | `BR-RN` |
| 8 | `BR` | Paraiba | `BR-PB` |
| 9 | `BR` | Piaui | `BR-PI` |
| 10 | `BR` | Pernambuco | `BR-PE` |
| 11 | `BR` | Alagoas | `BR-AL` |
| 12 | `BR` | Acre | `BR-AC` |
| 13 | `BR` | Rondonia | `BR-RO` |
| 14 | `BR` | Sergipe | `BR-SE` |
| 15 | `BR` | Tocantins | `BR-TO` |
| 16 | `BR` | Bahia | `BR-BA` |
| 17 | `BR` | Mato Grosso | `BR-MT` |
| 18 | `BR` | Goias | `BR-GO` |
| 19 | `BR` | Distrito Federal | `BR-DF` |
| 20 | `BR` | Minas Gerais | `BR-MG` |
| 21 | `BR` | Espirito Santo | `BR-ES` |
| 22 | `BR` | Mato Grosso do Sul | `BR-MS` |
| 23 | `BR` | Rio de Janeiro | `BR-RJ` |
| 24 | `BR` | Sao Paulo | `BR-SP` |
| 25 | `BR` | Parana | `BR-PR` |
| 26 | `BR` | Santa Catarina | `BR-SC` |
| 27 | `BR` | Rio Grande do Sul | `BR-RS` |

#### Colombia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CO` | Distrito Capital de Bogotá | `CO-DC` |
| 2 | `CO` | Caldas | `CO-CAL` |
| 3 | `CO` | Caquetá | `CO-CAQ` |
| 4 | `CO` | Cundinamarca | `CO-CUN` |
| 5 | `CO` | Meta | `CO-MET` |
| 6 | `CO` | Quindío | `CO-QUI` |
| 7 | `CO` | Risaralda | `CO-RIS` |
| 8 | `CO` | Santander | `CO-SAN` |
| 9 | `CO` | Tolima | `CO-TOL` |
| 10 | `CO` | Casanare | `CO-CAS` |
| 11 | `CO` | San Andrés, Providencia y Santa Catalina | `CO-SAP` |
| 12 | `CO` | Guaviare | `CO-GUV` |
| 13 | `CO` | Antioquia | `CO-ANT` |
| 14 | `CO` | Atlántico | `CO-ATL` |
| 15 | `CO` | Bolívar | `CO-BOL` |
| 16 | `CO` | Boyacá | `CO-BOY` |
| 17 | `CO` | Cauca | `CO-CAU` |
| 18 | `CO` | Cesar | `CO-CES` |
| 19 | `CO` | Córdoba | `CO-COR` |
| 20 | `CO` | Chocó | `CO-CHO` |
| 21 | `CO` | La Guajira | `CO-LAG` |
| 22 | `CO` | Magdalena | `CO-MAG` |
| 23 | `CO` | Norte de Santander | `CO-NSA` |
| 24 | `CO` | Sucre | `CO-SUC` |
| 25 | `CO` | Valle del Cauca | `CO-VAC` |
| 26 | `CO` | Arauca | `CO-ARA` |
| 27 | `CO` | Putumayo | `CO-PUT` |
| 28 | `CO` | Amazonas | `CO-AMA` |
| 29 | `CO` | Guainía | `CO-GUA` |
| 30 | `CO` | Vaupés | `CO-VAU` |
| 31 | `CO` | Vichada | `CO-VID` |
| 32 | `CO` | Nariño | `CO-NAR` |
| 33 | `CO` | Huila | `CO-HUI` |

#### Argentina

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `AR` | Entre Ríos | `AR-E` |
| 2 | `AR` | Catamarca | `AR-K` |
| 3 | `AR` | Chaco | `AR-H` |
| 4 | `AR` | Chubut | `AR-U` |
| 5 | `AR` | Ciudad Autónoma de Buenos Aires | `AR-C` |
| 6 | `AR` | Córdoba | `AR-X` |
| 7 | `AR` | Corrientes | `AR-W` |
| 8 | `AR` | Formosa | `AR-P` |
| 9 | `AR` | Jujuy | `AR-Y` |
| 10 | `AR` | La Pampa | `AR-L` |
| 11 | `AR` | La Rioja | `AR-F` |
| 12 | `AR` | Mendoza | `AR-M` |
| 13 | `AR` | Misiones | `AR-N` |
| 14 | `AR` | Neuquén | `AR-Q` |
| 15 | `AR` | Río Negro | `AR-R` |
| 16 | `AR` | Salta | `AR-A` |
| 17 | `AR` | San Juan | `AR-J` |
| 18 | `AR` | San Luis | `AR-D` |
| 19 | `AR` | Santa Cruz | `AR-Z` |
| 20 | `AR` | Santa Fe | `AR-S` |
| 21 | `AR` | Santiago del Estero | `AR-G` |
| 22 | `AR` | Tierra del Fuego | `AR-V` |
| 23 | `AR` | Tucumán | `AR-T` |
| 24 | `AR` | Buenos Aires | `AR-B` |

#### Peru

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `PE` | Puno | `PE-PUN` |
| 2 | `PE` | Tumbes | `PE-TUM` |
| 3 | `PE` | Piura | `PE-PIU` |
| 4 | `PE` | Lambayeque | `PE-LAM` |
| 5 | `PE` | Cajamarca | `PE-CAJ` |
| 6 | `PE` | Amazonas | `PE-AMA` |
| 7 | `PE` | La Libertad | `PE-LAL` |
| 8 | `PE` | Ancash | `PE-ANC` |
| 9 | `PE` | San Martín | `PE-SAM` |
| 10 | `PE` | Huánuco | `PE-HUC` |
| 11 | `PE` | Pasco | `PE-PAS` |
| 12 | `PE` | Lima | `PE-LIM` |
| 13 | `PE` | El Callao | `PE-CAL` |
| 14 | `PE` | Municipalidad Metropolitana de Lima | `PE-LMA` |
| 15 | `PE` | Ucayali | `PE-UCA` |
| 16 | `PE` | Junín | `PE-JUN` |
| 17 | `PE` | Ica | `PE-ICA` |
| 18 | `PE` | Huancavelica | `PE-HUV` |
| 19 | `PE` | Madre de Dios | `PE-MDD` |
| 20 | `PE` | Cusco | `PE-CUS` |
| 21 | `PE` | Apurímac | `PE-APU` |
| 22 | `PE` | Ayacucho | `PE-AYA` |
| 23 | `PE` | Arequipa | `PE-ARE` |
| 24 | `PE` | Moquegua | `PE-MOQ` |
| 25 | `PE` | Tacna | `PE-TAC` |
| 26 | `PE` | Loreto | `PE-LOR` |

#### Chile

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CL` | Región de Antofagasta | `CL-AN` |
| 2 | `CL` | Región de Arica y Parinacota | `CL-AP` |
| 3 | `CL` | Región de Atacama | `CL-AT` |
| 4 | `CL` | Región de Aysén del Gral.Ibañez del Campo | `CL-AI` |
| 5 | `CL` | Región de Coquimbo | `CL-CO` |
| 6 | `CL` | Región de La Araucanía | `CL-AR` |
| 7 | `CL` | Región de Los Lagos | `CL-LL` |
| 8 | `CL` | Región de Los Ríos | `CL-LR` |
| 9 | `CL` | Región de Magallanes y Antártica Chilena | `CL-MA` |
| 10 | `CL` | Región de Ñuble | `CL-NB` |
| 11 | `CL` | Región de Tarapacá | `CL-TA` |
| 12 | `CL` | Región de Valparaíso | `CL-VS` |
| 13 | `CL` | Región del Bío-Bío | `CL-BI` |
| 14 | `CL` | Región del Libertador Bernardo O'Higgins | `CL-LI` |
| 15 | `CL` | Región del Maule | `CL-ML` |
| 16 | `CL` | Región Metropolitana de Santiago | `CL-RM` |

#### Venezuela

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `VE` | Amazonas | `VE-Z` |
| 2 | `VE` | Anzoátegui | `VE-B` |
| 3 | `VE` | Apure | `VE-C` |
| 4 | `VE` | Aragua | `VE-D` |
| 5 | `VE` | Barinas | `VE-E` |
| 6 | `VE` | Bolívar | `VE-F` |
| 7 | `VE` | Carabobo | `VE-G` |
| 8 | `VE` | Cojedes | `VE-H` |
| 9 | `VE` | Delta Amacuro | `VE-Y` |
| 10 | `VE` | Distrito Capital | `VE-A` |
| 11 | `VE` | Falcón | `VE-I` |
| 12 | `VE` | Guárico | `VE-J` |
| 13 | `VE` | La Guaira | `VE-X` |
| 14 | `VE` | Lara | `VE-K` |
| 15 | `VE` | Mérida | `VE-L` |
| 16 | `VE` | Miranda | `VE-M` |
| 17 | `VE` | Monagas | `VE-N` |
| 18 | `VE` | Nueva Esparta | `VE-O` |
| 19 | `VE` | Portuguesa | `VE-P` |
| 20 | `VE` | Sucre | `VE-R` |
| 21 | `VE` | Táchira | `VE-S` |
| 22 | `VE` | Trujillo | `VE-T` |
| 23 | `VE` | Yaracuy | `VE-U` |
| 24 | `VE` | Zulia | `VE-V` |
| 25 | `VE` | Dependencias Federales | `VE-W` |

#### Germany

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `DE` | Baden-Württemberg | `DE-BW` |
| 2 | `DE` | Bayern | `DE-BY` |
| 3 | `DE` | Berlin | `DE-BE` |
| 4 | `DE` | Brandenburg | `DE-BB` |
| 5 | `DE` | Bremen | `DE-HB` |
| 6 | `DE` | Hamburg | `DE-HH` |
| 7 | `DE` | Hessen | `DE-HE` |
| 8 | `DE` | Mecklenburg-Vorpommern | `DE-MV` |
| 9 | `DE` | Niedersachsen | `DE-NI` |
| 10 | `DE` | Nordrhein-Westfalen | `DE-NW` |
| 11 | `DE` | Rheinland-Pfalz | `DE-RP` |
| 12 | `DE` | Saarland | `DE-SL` |
| 13 | `DE` | Sachsen | `DE-SN` |
| 14 | `DE` | Sachsen-Anhalt | `DE-ST` |
| 15 | `DE` | Schleswig-Holstein | `DE-SH` |
| 16 | `DE` | Thüringen | `DE-TH` |

#### France

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `FR` | Île-de-France | `FR-IDF` |
| 2 | `FR` | Centre-Val de Loire | `FR-CVL` |
| 3 | `FR` | Bourgogne-Franche-Comté | `FR-BFC` |
| 4 | `FR` | Normandie | `FR-NOR` |
| 5 | `FR` | Hauts-de-France | `FR-HDF` |
| 6 | `FR` | Grand Est | `FR-GES` |
| 7 | `FR` | Pays de la Loire | `FR-PDL` |
| 8 | `FR` | Bretagne | `FR-BRE` |
| 9 | `FR` | Nouvelle-Aquitaine | `FR-NAQ` |
| 10 | `FR` | Occitanie | `FR-OCC` |
| 11 | `FR` | Auvergne-Rhône-Alpes | `FR-ARA` |
| 12 | `FR` | Provence-Alpes-Côte d'Azur | `FR-PAC` |
| 13 | `FR` | Corse | `FR-20R` |

#### United Kingdom

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `GB` | Northern Ireland | `GB-NIR` |
| 2 | `GB` | England | `GB-ENG` |
| 3 | `GB` | Scotland | `GB-SCT` |
| 4 | `GB` | Wales | `GB-WLS` |

#### Italy

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `IT` | Piemonte | `IT-21` |
| 2 | `IT` | Valle d'Aosta | `IT-23` |
| 3 | `IT` | Lombardia | `IT-25` |
| 4 | `IT` | Trentino-Alto Adige | `IT-32` |
| 5 | `IT` | Veneto | `IT-34` |
| 6 | `IT` | Friuli Venezia Giulia | `IT-36` |
| 7 | `IT` | Liguria | `IT-42` |
| 8 | `IT` | Emilia-Romagna | `IT-45` |
| 9 | `IT` | Toscana | `IT-52` |
| 10 | `IT` | Umbria | `IT-55` |
| 11 | `IT` | Marche | `IT-57` |
| 12 | `IT` | Lazio | `IT-62` |
| 13 | `IT` | Abruzzo | `IT-65` |
| 14 | `IT` | Molise | `IT-67` |
| 15 | `IT` | Campania | `IT-72` |
| 16 | `IT` | Puglia | `IT-75` |
| 17 | `IT` | Basilicata | `IT-77` |
| 18 | `IT` | Calabria | `IT-78` |
| 19 | `IT` | Sicilia | `IT-82` |
| 20 | `IT` | Sardegna | `IT-88` |

#### Spain

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `ES` | Canarias | `ES-CN` |
| 2 | `ES` | Ciudad Autónoma de Melilla | `ES-ML` |
| 3 | `ES` | Ciudad Autónoma de Ceuta | `ES-CE` |
| 4 | `ES` | La Rioja | `ES-RI` |
| 5 | `ES` | País Vasco/Euskadi | `ES-PV` |
| 6 | `ES` | Comunidad Foral de Navarra | `ES-NC` |
| 7 | `ES` | Región de Murcia | `ES-MC` |
| 8 | `ES` | Comunidad de Madrid | `ES-MD` |
| 9 | `ES` | Galicia | `ES-GA` |
| 10 | `ES` | Extremadura | `ES-EX` |
| 11 | `ES` | Comunitat Valenciana | `ES-VC` |
| 12 | `ES` | Cataluña/Catalunya | `ES-CT` |
| 13 | `ES` | Castilla-La Mancha | `ES-CM` |
| 14 | `ES` | Castilla y León | `ES-CL` |
| 15 | `ES` | Cantabria | `ES-CB` |
| 16 | `ES` | Illes Balears | `ES-IB` |
| 17 | `ES` | Principado de Asturias | `ES-AS` |
| 18 | `ES` | Aragón | `ES-AR` |
| 19 | `ES` | Andalucía | `ES-AN` |

#### Poland

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `PL` | Subcarpathian Voivodeship | `PL-PK` |
| 2 | `PL` | Podlaskie Voivodeship | `PL-PD` |
| 3 | `PL` | Łódź Voivodeship | `PL-LD` |
| 4 | `PL` | Lower Silesian Voivodeship | `PL-DS` |
| 5 | `PL` | Opole Voivodeship | `PL-OP` |
| 6 | `PL` | Świętokrzyskie Voivodeship | `PL-SK` |
| 7 | `PL` | Masovian Voivodeship | `PL-MZ` |
| 8 | `PL` | Greater Poland Voivodeship | `PL-WP` |
| 9 | `PL` | Lesser Poland Voivodeship | `PL-MA` |
| 10 | `PL` | Lubusz Voivodeship | `PL-LB` |
| 11 | `PL` | Kuyavian-Pomeranian Voivodeship | `PL-KP` |
| 12 | `PL` | Pomeranian Voivodeship | `PL-PM` |
| 13 | `PL` | West Pomeranian Voivodeship | `PL-ZP` |
| 14 | `PL` | Lublin Voivodeship | `PL-LU` |
| 15 | `PL` | Warmian-Masurian Voivodeship | `PL-WN` |
| 16 | `PL` | Silesian Voivodeship | `PL-SL` |

#### Netherlands

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `NL` | Groningen | `NL-GR` |
| 2 | `NL` | Drenthe | `NL-DR` |
| 3 | `NL` | Utrecht | `NL-UT` |
| 4 | `NL` | Flevoland | `NL-FL` |
| 5 | `NL` | Overijssel | `NL-OV` |
| 6 | `NL` | Noord-Holland | `NL-NH` |
| 7 | `NL` | Gelderland | `NL-GE` |
| 8 | `NL` | Zuid-Holland | `NL-ZH` |
| 9 | `NL` | Fryslân | `NL-FR` |
| 10 | `NL` | Noord-Brabant | `NL-NB` |
| 11 | `NL` | Limburg | `NL-LI` |
| 12 | `NL` | Zeeland | `NL-ZE` |

#### Belgium

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `BE` | Brussels Hoofdstedelijk | `BE-BRU` |
| 2 | `BE` | Vlaams Gewest | `BE-VLG` |
| 3 | `BE` | Wallonne Gewest | `BE-WAL` |

#### Portugal

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `PT` | Região Autónoma da Madeira | `PT-30` |
| 2 | `PT` | Região Autónoma dos Açores | `PT-20` |
| 3 | `PT` | AVEIRO | `PT-01` |
| 4 | `PT` | BEJA | `PT-02` |
| 5 | `PT` | BRAGA | `PT-03` |
| 6 | `PT` | BRAGANÇA | `PT-04` |
| 7 | `PT` | CASTELO BRANCO | `PT-05` |
| 8 | `PT` | COIMBRA | `PT-06` |
| 9 | `PT` | ÉVORA | `PT-07` |
| 10 | `PT` | FARO | `PT-08` |
| 11 | `PT` | GUARDA | `PT-09` |
| 12 | `PT` | LEIRIA | `PT-10` |
| 13 | `PT` | LISBOA | `PT-11` |
| 14 | `PT` | PORTALEGRE | `PT-12` |
| 15 | `PT` | PORTO | `PT-13` |
| 16 | `PT` | SANTARÉM | `PT-14` |
| 17 | `PT` | SETÚBAL | `PT-15` |
| 18 | `PT` | VIANA DO CASTELO | `PT-16` |
| 19 | `PT` | VILA REAL | `PT-17` |
| 20 | `PT` | VISEU | `PT-18` |

#### Czechia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CZ` | Hlavní město Praha | `CZ-10` |
| 2 | `CZ` | Středočeský kraj | `CZ-20` |
| 3 | `CZ` | Jihočeský kraj | `CZ-31` |
| 4 | `CZ` | Plzeňský kraj | `CZ-32` |
| 5 | `CZ` | Karlovarský kraj | `CZ-41` |
| 6 | `CZ` | Ústecký kraj | `CZ-42` |
| 7 | `CZ` | Liberecký kraj | `CZ-51` |
| 8 | `CZ` | Královéhradecký kraj | `CZ-52` |
| 9 | `CZ` | Pardubický kraj | `CZ-53` |
| 10 | `CZ` | Kraj Vysočina | `CZ-63` |
| 11 | `CZ` | Jihomoravský kraj | `CZ-64` |
| 12 | `CZ` | Olomoucký kraj | `CZ-71` |
| 13 | `CZ` | Moravskoslezský kraj | `CZ-80` |
| 14 | `CZ` | Zlínský kraj | `CZ-72` |

#### Sweden

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `SE` | Västernorrlands län | `SE-Y` |
| 2 | `SE` | Västerbottens län | `SE-AC` |
| 3 | `SE` | Jämtlands län | `SE-Z` |
| 4 | `SE` | Gävleborgs län | `SE-X` |
| 5 | `SE` | Dalarnas län | `SE-W` |
| 6 | `SE` | Uppsala län | `SE-C` |
| 7 | `SE` | Västmanlands län | `SE-U` |
| 8 | `SE` | Örebro län | `SE-T` |
| 9 | `SE` | Värmlands län | `SE-S` |
| 10 | `SE` | Västra Götalands län | `SE-O` |
| 11 | `SE` | Hallands län | `SE-N` |
| 12 | `SE` | Skåne län | `SE-M` |
| 13 | `SE` | Kronobergs län | `SE-G` |
| 14 | `SE` | Blekinge län | `SE-K` |
| 15 | `SE` | Kalmar län | `SE-H` |
| 16 | `SE` | Jönköpings län | `SE-F` |
| 17 | `SE` | Stockholms län | `SE-AB` |
| 18 | `SE` | Östergötlands län | `SE-E` |
| 19 | `SE` | Södermanlands län | `SE-D` |
| 20 | `SE` | Norrbottens län | `SE-BD` |
| 21 | `SE` | Gotlands län | `SE-I` |

#### Austria

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `AT` | Burgenland | `AT-1` |
| 2 | `AT` | Kärnten | `AT-2` |
| 3 | `AT` | Niederösterreich | `AT-3` |
| 4 | `AT` | Oberösterreich | `AT-4` |
| 5 | `AT` | Salzburg | `AT-5` |
| 6 | `AT` | Steiermark | `AT-6` |
| 7 | `AT` | Tirol | `AT-7` |
| 8 | `AT` | Vorarlberg | `AT-8` |
| 9 | `AT` | Wien | `AT-9` |

#### Switzerland

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CH` | Aargau | `CH-AG` |
| 2 | `CH` | Appenzell Ausserrhoden | `CH-AR` |
| 3 | `CH` | Appenzell Innerrhoden | `CH-AI` |
| 4 | `CH` | Basel-Landschaft | `CH-BL` |
| 5 | `CH` | Basel-Stadt | `CH-BS` |
| 6 | `CH` | Bern | `CH-BE` |
| 7 | `CH` | Fribourg | `CH-FR` |
| 8 | `CH` | Genève | `CH-GE` |
| 9 | `CH` | Glarus | `CH-GL` |
| 10 | `CH` | Graubünden | `CH-GR` |
| 11 | `CH` | Jura | `CH-JU` |
| 12 | `CH` | Luzern | `CH-LU` |
| 13 | `CH` | Neuchâtel | `CH-NE` |
| 14 | `CH` | Nidwalden | `CH-NW` |
| 15 | `CH` | Obwalden | `CH-OW` |
| 16 | `CH` | Schaffhausen | `CH-SH` |
| 17 | `CH` | Schwyz | `CH-SZ` |
| 18 | `CH` | Solothurn | `CH-SO` |
| 19 | `CH` | St. Gallen | `CH-SG` |
| 20 | `CH` | Thurgau | `CH-TG` |
| 21 | `CH` | Ticino | `CH-TI` |
| 22 | `CH` | Uri | `CH-UR` |
| 23 | `CH` | Valais | `CH-VS` |
| 24 | `CH` | Vaud | `CH-VD` |
| 25 | `CH` | Zug | `CH-ZG` |
| 26 | `CH` | Zürich | `CH-ZH` |

#### Denmark

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `DK` | Nordjylland | `DK-81` |
| 2 | `DK` | Midtjylland | `DK-82` |
| 3 | `DK` | Sjælland | `DK-85` |
| 4 | `DK` | Hovedstaden | `DK-84` |
| 5 | `DK` | Syddanmark | `DK-83` |

#### Finland

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `FI` | Uusimaa | `FI-18` |
| 2 | `FI` | Finland Proper | `FI-19` |
| 3 | `FI` | Southern Savonia | `FI-04` |
| 4 | `FI` | Northern Savonia | `FI-15` |
| 5 | `FI` | Tavastia Proper | `FI-06` |
| 6 | `FI` | Central Finland | `FI-08` |
| 7 | `FI` | Pirkanmaa | `FI-11` |
| 8 | `FI` | South Ostrobothnia | `FI-03` |
| 9 | `FI` | Keski-Pohjanmaa | `FI-07` |
| 10 | `FI` | Päijät-Häme | `FI-16` |
| 11 | `FI` | Lapland | `FI-10` |
| 12 | `FI` | Northern Ostrobothnia | `FI-14` |
| 13 | `FI` | Kainuu | `FI-05` |
| 14 | `FI` | North Karelia | `FI-13` |
| 15 | `FI` | Ostrobothnia | `FI-12` |
| 16 | `FI` | Satakunta | `FI-17` |
| 17 | `FI` | South Karelia | `FI-02` |
| 18 | `FI` | Kymenlaakso | `FI-09` |
| 19 | `FI` | Åland Islands | `FI-01` |

#### Russia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `RU` | Altai Krai | `RU-ALT` |
| 2 | `RU` | Republic of Mordovia | `RU-MO` |
| 3 | `RU` | Tula Oblast | `RU-TUL` |
| 4 | `RU` | Kurgan Oblast | `RU-KGN` |
| 5 | `RU` | Ingushetia | `RU-IN` |
| 6 | `RU` | Khanty-Mansiysk Autonomous Okrug – Ugra | `RU-KHM` |
| 7 | `RU` | Kirov Oblast | `RU-KIR` |
| 8 | `RU` | Komi Republic | `RU-KO` |
| 9 | `RU` | Kostroma Oblast | `RU-KOS` |
| 10 | `RU` | Krasnoyarsk Krai | `RU-KYA` |
| 11 | `RU` | Zabaykalsky Krai | `RU-ZAB` |
| 12 | `RU` | Sverdlovsk Oblast | `RU-SVE` |
| 13 | `RU` | Volgograd Oblast | `RU-VGG` |
| 14 | `RU` | Irkutsk Oblast | `RU-IRK` |
| 15 | `RU` | Perm Krai | `RU-PER` |
| 16 | `RU` | Pskov Oblast | `RU-PSK` |
| 17 | `RU` | Rostov Oblast | `RU-ROS` |
| 18 | `RU` | Ryazan Oblast | `RU-RYA` |
| 19 | `RU` | Adygea | `RU-AD` |
| 20 | `RU` | Samara Oblast | `RU-SAM` |
| 21 | `RU` | Khakassia | `RU-KK` |
| 22 | `RU` | Tambov Oblast | `RU-TAM` |
| 23 | `RU` | Tatarstan | `RU-TA` |
| 24 | `RU` | Tomsk Oblast | `RU-TOM` |
| 25 | `RU` | Nizhny Novgorod Oblast | `RU-NIZ` |
| 26 | `RU` | Republic of Karelia | `RU-KR` |
| 27 | `RU` | Arkhangelsk Oblast | `RU-ARK` |
| 28 | `RU` | Astrakhan Oblast | `RU-AST` |
| 29 | `RU` | Belgorod Oblast | `RU-BEL` |
| 30 | `RU` | Bryansk Oblast | `RU-BRY` |
| 31 | `RU` | Buryatia | `RU-BU` |
| 32 | `RU` | Chechnya | `RU-CE` |
| 33 | `RU` | Chelyabinsk Oblast | `RU-CHE` |
| 34 | `RU` | Chuvashia | `RU-CU` |
| 35 | `RU` | Tyumen Oblast | `RU-TYU` |
| 36 | `RU` | North Ossetia–Alania | `RU-SE` |
| 37 | `RU` | Penza Oblast | `RU-PNZ` |
| 38 | `RU` | Amur Oblast | `RU-AMU` |
| 39 | `RU` | Kabardino-Balkaria | `RU-KB` |
| 40 | `RU` | Krasnodar Krai | `RU-KDA` |
| 41 | `RU` | Kursk Oblast | `RU-KRS` |
| 42 | `RU` | Leningrad oblast | `RU-LEN` |
| 43 | `RU` | Mari El | `RU-ME` |
| 44 | `RU` | Moscow | `RU-MOW` |
| 45 | `RU` | Moscow Oblast | `RU-MOS` |
| 46 | `RU` | Murmansk Oblast | `RU-MUR` |
| 47 | `RU` | Nenets Autonomous Okrug | `RU-NEN` |
| 48 | `RU` | Novgorod Oblast | `RU-NGR` |
| 49 | `RU` | Novosibirsk Oblast | `RU-NVS` |
| 50 | `RU` | Omsk Oblast | `RU-OMS` |
| 51 | `RU` | Oryol Oblast | `RU-ORL` |
| 52 | `RU` | Saint Petersburg | `RU-SPE` |
| 53 | `RU` | Sakhalin Oblast | `RU-SAK` |
| 54 | `RU` | Sakha Republic | `RU-SA` |
| 55 | `RU` | Saratov Oblast | `RU-SAR` |
| 56 | `RU` | Smolensk Oblast | `RU-SMO` |
| 57 | `RU` | Stavropol Krai | `RU-STA` |
| 58 | `RU` | Tuva | `RU-TY` |
| 59 | `RU` | Tver Oblast | `RU-TVE` |
| 60 | `RU` | Udmurtia | `RU-UD` |
| 61 | `RU` | Kaluga Oblast | `RU-KLU` |
| 62 | `RU` | Lipetsk Oblast | `RU-LIP` |
| 63 | `RU` | Magadan Oblast | `RU-MAG` |
| 64 | `RU` | Ulyanovsk Oblast | `RU-ULY` |
| 65 | `RU` | Vladimir Oblast | `RU-VLA` |
| 66 | `RU` | Vologda Oblast | `RU-VLG` |
| 67 | `RU` | Yaroslavl Oblast | `RU-YAR` |
| 68 | `RU` | Voronezh Oblast | `RU-VOR` |
| 69 | `RU` | Yamalo-Nenets Autonomous Okrug | `RU-YAN` |
| 70 | `RU` | Altai Republic | `RU-AL` |
| 71 | `RU` | Ivanovo Oblast | `RU-IVA` |
| 72 | `RU` | Jewish Autonomous Oblast | `RU-YEV` |
| 73 | `RU` | Kalmykia | `RU-KL` |
| 74 | `RU` | Kamchatka Krai | `RU-KAM` |
| 75 | `RU` | Karachay-Cherkessia | `RU-KC` |
| 76 | `RU` | Kemerovo Oblast | `RU-KEM` |
| 77 | `RU` | Khabarovsk Krai | `RU-KHA` |
| 78 | `RU` | Chukotka Autonomous Okrug | `RU-CHU` |
| 79 | `RU` | Dagestan | `RU-DA` |
| 80 | `RU` | Kaliningrad | `RU-KGD` |
| 81 | `RU` | Orenburg Oblast | `RU-ORE` |
| 82 | `RU` | Primorsky Krai | `RU-PRI` |
| 83 | `RU` | Bashkortostan | `RU-BA` |


#### Ukraine

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `UA` | Kherson Oblast | `UA-65` |
| 2 | `UA` | Volyn Oblast | `UA-07` |
| 3 | `UA` | Rivne Oblast | `UA-56` |
| 4 | `UA` | Zhytomyr Oblast | `UA-18` |
| 5 | `UA` | Kyiv Oblast | `UA-32` |
| 6 | `UA` | Chernihiv Oblast | `UA-74` |
| 7 | `UA` | Sumy Oblast | `UA-59` |
| 8 | `UA` | Kharkiv Oblast | `UA-63` |
| 9 | `UA` | Luhansk Oblast | `UA-09` |
| 10 | `UA` | Donetsk Oblast | `UA-14` |
| 11 | `UA` | Zaporizhia Oblast | `UA-23` |
| 12 | `UA` | Lviv Oblast | `UA-46` |
| 13 | `UA` | Ivano-Frankivsk Oblast | `UA-26` |
| 14 | `UA` | Zakarpattia Oblast | `UA-21` |
| 15 | `UA` | Ternopil Oblast | `UA-61` |
| 16 | `UA` | Chernivtsi Oblast | `UA-77` |
| 17 | `UA` | Odessa Oblast | `UA-51` |
| 18 | `UA` | Mykolaiv Oblast | `UA-48` |
| 19 | `UA` | Autonomous Republic of Crimea | `UA-43` |
| 20 | `UA` | Vinnytsia Oblast | `UA-05` |
| 21 | `UA` | Khmelnytskyi Oblast | `UA-68` |
| 22 | `UA` | Cherkasy Oblast | `UA-71` |
| 23 | `UA` | Poltava Oblast | `UA-53` |
| 24 | `UA` | Dnipropetrovsk Oblast | `UA-12` |
| 25 | `UA` | Kirovohrad Oblast | `UA-35` |
| 26 | `UA` | Kyiv | `UA-30` |
| 27 | `UA` | Sevastopol | `UA-40` |

#### Kazakhstan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `KZ` | Pavlodar Region | `KZ-PAV` |
| 2 | `KZ` | Jambyl Region | `KZ-ZHA` |
| 3 | `KZ` | Kostanay Region | `KZ-KUS` |
| 4 | `KZ` | Mangystau Region | `KZ-MAN` |
| 5 | `KZ` | Karaganda Region | `KZ-KAR` |
| 6 | `KZ` | Kyzylorda Region | `KZ-KZY` |
| 7 | `KZ` | East Kazakhstan Region | `KZ-VOS` |
| 8 | `KZ` | Aktobe Region | `KZ-AKT` |
| 9 | `KZ` | Atyrau Region | `KZ-ATY` |
| 10 | `KZ` | South Kazakhstan Region | `KZ-YUZ` |
| 11 | `KZ` | Akmola Region | `KZ-AKM` |
| 12 | `KZ` | Almaty Region | `KZ-ALM` |
| 13 | `KZ` | North Kazakhstan Region | `KZ-SEV` |
| 14 | `KZ` | Almaty | `KZ-ALA` |
| 15 | `KZ` | West Kazakhstan Region | `KZ-ZAP` |
| 16 | `KZ` | Astana | `KZ-AST` |

#### Norway

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `NO` | Vestfold og Telemark | `NO-38` |
| 2 | `NO` | Agder | `NO-42` |
| 3 | `NO` | Viken | `NO-30` |
| 4 | `NO` | Rogaland | `NO-11` |
| 5 | `NO` | Nordland | `NO-18` |
| 6 | `NO` | Møre og Romsdal | `NO-15` |
| 7 | `NO` | Vestland | `NO-46` |
| 8 | `NO` | Oslo | `NO-03` |
| 9 | `NO` | Trøndelag | `NO-50` |
| 10 | `NO` | Troms og Finnmark | `NO-54` |
| 11 | `NO` | Innlandet | `NO-34` |

#### Belarus

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `BY` | Gomel | `BY-HO` |
| 2 | `BY` | Vitebsk | `BY-VI` |
| 3 | `BY` | Grodno | `BY-HR` |
| 4 | `BY` | Brest | `BY-BR` |
| 5 | `BY` | Mogilev | `BY-MA` |
| 6 | `BY` | Minsk | `BY-MI` |
| 7 | `BY` | Minsk City | `BY-HM` |

#### Azerbaijan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `AZ` | Khachmaz District | `AZ-XAC` |
| 2 | `AZ` | Shabran District | `AZ-SBN` |
| 3 | `AZ` | Siazan District | `AZ-SIY` |
| 4 | `AZ` | Khizi District | `AZ-XIZ` |
| 5 | `AZ` | Qusar District | `AZ-QUS` |
| 6 | `AZ` | Quba District | `AZ-QBA` |
| 7 | `AZ` | Absheron District | `AZ-ABS` |
| 8 | `AZ` | Sumqayit City | `AZ-SM` |
| 9 | `AZ` | Baku City | `AZ-BA` |
| 10 | `AZ` | Gobustan District | `AZ-QOB` |
| 11 | `AZ` | Shamakhi District | `AZ-SMI` |
| 12 | `AZ` | Qabala District | `AZ-QAB` |
| 13 | `AZ` | Ismailli District | `AZ-ISM` |
| 14 | `AZ` | Agsu District | `AZ-AGU` |
| 15 | `AZ` | Hajigabul District | `AZ-HAC` |
| 16 | `AZ` | Shirvan City | `AZ-SR` |
| 17 | `AZ` | Oghuz District | `AZ-OGU` |
| 18 | `AZ` | Ganja City | `AZ-GA` |
| 19 | `AZ` | Shusha City | `AZ-SUS` |
| 20 | `AZ` | Khankendi City | `AZ-XA` |
| 21 | `AZ` | Yevlakh City | `AZ-YE` |
| 22 | `AZ` | Naftalan City | `AZ-NA` |
| 23 | `AZ` | Shaki City | `AZ-SA` |
| 24 | `AZ` | Salyan District | `AZ-SAL` |
| 25 | `AZ` | Sabirabad District | `AZ-SAB` |
| 26 | `AZ` | Lankaran City | `AZ-LA` |
| 27 | `AZ` | Neftchala District | `AZ-NEF` |
| 28 | `AZ` | Lankaran District | `AZ-LAN` |
| 29 | `AZ` | Shaki District | `AZ-SAK` |
| 30 | `AZ` | Mingachevir City | `AZ-MI` |
| 31 | `AZ` | Yevlakh District | `AZ-YEV` |
| 32 | `AZ` | Qakh District | `AZ-QAX` |
| 33 | `AZ` | Zaqatala District | `AZ-ZAQ` |
| 34 | `AZ` | Balakan District | `AZ-BAL` |
| 35 | `AZ` | Masally District | `AZ-MAS` |
| 36 | `AZ` | Lankaran District | `AZ-LAN` |
| 37 | `AZ` | Astara District | `AZ-AST` |
| 38 | `AZ` | Lerik District | `AZ-LER` |
| 39 | `AZ` | Yardymli District | `AZ-YAR` |
| 40 | `AZ` | Jalilabad District | `AZ-CAL` |
| 41 | `AZ` | Bilasuvar District | `AZ-BIL` |
| 42 | `AZ` | Saatly District | `AZ-SAT` |
| 43 | `AZ` | Agdash District | `AZ-AGS` |
| 44 | `AZ` | Goychay District | `AZ-GOY` |
| 45 | `AZ` | Ujar District | `AZ-UCA` |
| 46 | `AZ` | Kurdamir District | `AZ-KUR` |
| 47 | `AZ` | Zardab District | `AZ-ZAR` |
| 48 | `AZ` | Imishli District | `AZ-IMI` |
| 49 | `AZ` | Barda District | `AZ-BAR` |
| 50 | `AZ` | Aghjabadi District | `AZ-AGC` |
| 51 | `AZ` | Beylagan District | `AZ-BEY` |
| 52 | `AZ` | Samukh District | `AZ-SMX` |
| 53 | `AZ` | Goranboy District | `AZ-GOR` |
| 54 | `AZ` | Tartar District | `AZ-TAR` |
| 55 | `AZ` | Kalbajar District | `AZ-KAL` |
| 56 | `AZ` | Agdam District | `AZ-AGM` |
| 57 | `AZ` | Goygol District | `AZ-GYG` |
| 58 | `AZ` | Shamkir District | `AZ-SKR` |
| 59 | `AZ` | Dashkasan District | `AZ-DAS` |
| 60 | `AZ` | Gadabay District | `AZ-GAD` |
| 61 | `AZ` | Tovuz District | `AZ-TOV` |
| 62 | `AZ` | Agstafa District | `AZ-AGA` |
| 63 | `AZ` | Qazakh District | `AZ-QAZ` |
| 64 | `AZ` | Lachin District | `AZ-LAC` |
| 65 | `AZ` | Khojaly District | `AZ-XCI` |
| 66 | `AZ` | Shusha District | `AZ-SUS` |
| 67 | `AZ` | Khojavend District | `AZ-XVD` |
| 68 | `AZ` | Fuzuli District | `AZ-FUZ` |
| 69 | `AZ` | Jabrayil District | `AZ-CAB` |
| 70 | `AZ` | Qubadli District | `AZ-QBI` |
| 71 | `AZ` | Zangilan District | `AZ-ZAN` |
| 72 | `AZ` | Ordubad District | `AZ-ORD` |
| 73 | `AZ` | Julfa District | `AZ-CUL` |
| 74 | `AZ` | Shahbuz District | `AZ-SAH` |
| 75 | `AZ` | Nakhchivan City | `AZ-NV` |
| 76 | `AZ` | Babek District | `AZ-BAB` |
| 77 | `AZ` | Kangarli District | `AZ-KAN` |
| 78 | `AZ` | Sharur District | `AZ-SAR` |
| 79 | `AZ` | Sadarak District | `AZ-SAD` |

#### Estonia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `EE` | Saare maakond | `EE-74` |
| 2 | `EE` | Pärnu maakond | `EE-68` |
| 3 | `EE` | Hiiu maakond | `EE-39` |
| 4 | `EE` | Lääne maakond | `EE-56` |
| 5 | `EE` | Ida-Viru maakond | `EE-45` |
| 6 | `EE` | Harju maakond | `EE-37` |
| 7 | `EE` | Lääne-Viru maakond | `EE-60` |
| 8 | `EE` | Tartu maakond | `EE-79` |
| 9 | `EE` | Valga maakond | `EE-81` |
| 10 | `EE` | Viljandi maakond | `EE-84` |
| 11 | `EE` | Põlva maakond | `EE-64` |
| 12 | `EE` | Järva maakond | `EE-52` |
| 13 | `EE` | Rapla maakond | `EE-71` |
| 14 | `EE` | Võru maakond | `EE-87` |
| 15 | `EE` | Jõgeva maakond | `EE-50` |

#### Latvia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `LV` | Alūksnes novads | `LV-007` |
| 2 | `LV` | Līvānu novads | `LV-056` |
| 3 | `LV` | Gulbenes novads | `LV-033` |
| 4 | `LV` | Ventspils novads | `LV-106` |
| 5 | `LV` | Valkas novads | `LV-101` |
| 6 | `LV` | Salaspils novads | `LV-087` |
| 7 | `LV` | Jelgavas | `LV-JEL` |
| 8 | `LV` | Rēzeknes | `LV-REZ` |
| 9 | `LV` | Jūrmalas | `LV-JUR` |
| 10 | `LV` | Ventspils | `LV-VEN` |
| 11 | `LV` | Rīga | `LV-RIX` |
| 12 | `LV` | Liepājas | `LV-LPX` |
| 13 | `LV` | Dienvidkurzemes novads | `LV-112` |
| 14 | `LV` | Kuldīgas novads | `LV-050` |
| 15 | `LV` | Saldus novads | `LV-088` |
| 16 | `LV` | Talsu novads | `LV-097` |
| 17 | `LV` | Tukuma novads | `LV-099` |
| 18 | `LV` | Dobeles novads | `LV-026` |
| 19 | `LV` | Jelgavas novads | `LV-041` |
| 20 | `LV` | Mārupes novads | `LV-062` |
| 21 | `LV` | Bauskas novads | `LV-016` |
| 22 | `LV` | Ogres novads | `LV-067` |
| 23 | `LV` | Aizkraukles novads | `LV-002` |
| 24 | `LV` | Jēkabpils novads | `LV-042` |
| 25 | `LV` | Ludzas novads | `LV-058` |
| 26 | `LV` | Rēzeknes novads | `LV-077` |
| 27 | `LV` | Balvu novads | `LV-015` |
| 28 | `LV` | Madonas novads | `LV-059` |
| 29 | `LV` | Smiltenes novads | `LV-094` |
| 30 | `LV` | Cēsu novads | `LV-022` |
| 31 | `LV` | Valmieras novads | `LV-113` |
| 32 | `LV` | Ādažu novads | `LV-011` |
| 33 | `LV` | Ropažu novads | `LV-080` |
| 34 | `LV` | Siguldas novads | `LV-091` |
| 35 | `LV` | Preiļu novads | `LV-073` |
| 36 | `LV` | Krāslavas novads | `LV-047` |
| 37 | `LV` | Daugavpils | `LV-DGV` |
| 38 | `LV` | Ķekavas novads | `LV-052` |
| 39 | `LV` | Olaines novads | `LV-068` |
| 40 | `LV` | Saulkrastu novads | `LV-089` |
| 41 | `LV` | Limbažu novads | `LV-054` |
| 42 | `LV` | Augšdaugavas novads | `LV-111` |
| 43 | `LV` | Varakļānu novads | `LV-102` |

#### Lithuania

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `LT` | Utena County | `LT-UT` |
| 2 | `LT` | Marijampole County | `LT-MR` |
| 3 | `LT` | Vilnius County | `LT-VL` |
| 4 | `LT` | Panevezys County | `LT-PN` |
| 5 | `LT` | Kaunas County | `LT-KU` |
| 6 | `LT` | Alytus County | `LT-AL` |
| 7 | `LT` | Klaipeda County | `LT-KL` |
| 8 | `LT` | Telsiai County | `LT-TE` |
| 9 | `LT` | Siauliai County | `LT-SA` |
| 10 | `LT` | Taurage County | `LT-TA` |

#### India

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `IN` | Arunachal Pradesh | `IN-AR` |
| 2 | `IN` | Assam | `IN-AS` |
| 3 | `IN` | Chandigarh | `IN-CH` |
| 4 | `IN` | Karnataka | `IN-KA` |
| 5 | `IN` | Manipur | `IN-MN` |
| 6 | `IN` | Meghalaya | `IN-ML` |
| 7 | `IN` | Mizoram | `IN-MA` |
| 8 | `IN` | Nagaland | `IN-NL` |
| 9 | `IN` | Punjab | `IN-PB` |
| 10 | `IN` | Rajasthan | `IN-RJ` |
| 11 | `IN` | Sikkim | `IN-SK` |
| 12 | `IN` | Tripura | `IN-TR` |
| 13 | `IN` | Uttarakhand | `IN-UK` |
| 14 | `IN` | Telangana | `IN-TG` |
| 15 | `IN` | Bihar | `IN-BR` |
| 16 | `IN` | Kerala | `IN-KL` |
| 17 | `IN` | Madhya Pradesh | `IN-MP` |
| 18 | `IN` | Andaman & Nicobar | `IN-AN` |
| 19 | `IN` | Gujarat | `IN-GJ` |
| 20 | `IN` | Lakshadweep | `IN-LD` |
| 21 | `IN` | Odisha | `IN-OD` |
| 22 | `IN` | Dadra and Nagar Haveli and Daman and Diu | `IN-DD` |
| 23 | `IN` | Jammu & Kashmir | `IN-JK` |
| 24 | `IN` | Chhattisgarh | `IN-CG` |
| 25 | `IN` | Delhi | `IN-DL` |
| 26 | `IN` | Goa | `IN-GA` |
| 27 | `IN` | Haryana | `IN-HR` |
| 28 | `IN` | Himachal Pradesh | `IN-HP` |
| 29 | `IN` | Jharkhand | `IN-JH` |
| 30 | `IN` | Tamil Nadu | `IN-TN` |
| 31 | `IN` | Uttar Pradesh | `IN-UP` |
| 32 | `IN` | West Bengal | `IN-WB` |
| 33 | `IN` | Andhra Pradesh | `IN-AP` |
| 34 | `IN` | Puducherry | `IN-PY` |
| 35 | `IN` | Maharashtra | `IN-MH` |
| 36 | `IN` | Ladakh | `IN-LA` |

#### Pakistan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `PK` | Balochistan | `PK-BA` |
| 2 | `PK` | Sindh | `PK-SD` |
| 3 | `PK` | Gilgit-Baltistan | `PK-GB` |
| 4 | `PK` | Azad Kashmir | `PK-JK` |
| 5 | `PK` | Khyber Pakhtunkhwa | `PK-KP` |
| 6 | `PK` | Punjab | `PK-PB` |
| 7 | `PK` | Islamabad Capital Territory | `PK-IS` |

#### Bangladesh

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `BD` | Chittagong | `BD-B` |
| 2 | `BD` | Dhaka | `BD-C` |
| 3 | `BD` | Mymensingh | `BD-H` |
| 4 | `BD` | Rajshani | `BD-E` |
| 5 | `BD` | Rangpur | `BD-F` |
| 6 | `BD` | Sylhet | `BD-G` |
| 7 | `BD` | Khulna | `BD-D` |
| 8 | `BD` | Barisal | `BD-A` |

#### Afghanistan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `AF` | Kandahar | `AF-KAN` |
| 2 | `AF` | Zabul | `AF-ZAB` |
| 3 | `AF` | Uruzgan | `AF-URU` |
| 4 | `AF` | Daykundi | `AF-DAY` |
| 5 | `AF` | Ghanzi | `AF-GHA` |
| 6 | `AF` | Paktika | `AF-PKA` |
| 7 | `AF` | Khost | `AF-KHO` |
| 8 | `AF` | Paktia | `AF-PIA` |
| 9 | `AF` | Logar | `AF-LOG` |
| 10 | `AF` | Wardak | `AF-WAR` |
| 11 | `AF` | Kabul | `AF-KAB` |
| 12 | `AF` | Nangarhar | `AF-NAN` |
| 13 | `AF` | Laghman | `AF-LAG` |
| 14 | `AF` | Kapisa | `AF-KAP` |
| 15 | `AF` | Parwan | `AF-PAR` |
| 16 | `AF` | Panjshir | `AF-PAN` |
| 17 | `AF` | Kunar | `AF-KNR` |
| 18 | `AF` | Nuristan | `AF-NUR` |
| 19 | `AF` | Baghlan | `AF-BGL` |
| 20 | `AF` | Bamyan | `AF-BAM` |
| 21 | `AF` | Samangan | `AF-SAM` |
| 22 | `AF` | Kunduz | `AF-KDZ` |
| 23 | `AF` | Takhar | `AF-TAK` |
| 24 | `AF` | Balkh | `AF-BAL` |
| 25 | `AF` | Sar-e Pol | `AF-SAR` |
| 26 | `AF` | Jowzjan | `AF-JOW` |
| 27 | `AF` | Faryab | `AF-FYB` |
| 28 | `AF` | Badghis | `AF-BDG` |
| 29 | `AF` | Ghor | `AF-GHO` |
| 30 | `AF` | Herat | `AF-HER` |
| 31 | `AF` | Farah | `AF-FRA` |
| 32 | `AF` | Nimruz | `AF-NIM` |
| 33 | `AF` | Helmand | `AF-HEL` |
| 34 | `AF` | Badakhshan | `AF-BDN` |

#### Nepal

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `NP` | Koshi | `NP-P1` |
| 2 | `NP` | Madhesh | `NP-P2` |
| 3 | `NP` | Bagmati | `NP-P3` |
| 4 | `NP` | Gandaki | `NP-P4` |
| 5 | `NP` | Lumbini | `NP-P5` |
| 6 | `NP` | Karnali | `NP-P6` |
| 7 | `NP` | Sudurpashchim | `NP-P7` |


#### Iran

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `IR` | Mazandaran | `IR-21` |
| 2 | `IR` | North Khorasan | `IR-31` |
| 3 | `IR` | Kerman | `IR-15` |
| 4 | `IR` | Ilam | `IR-05` |
| 5 | `IR` | Lorestan | `IR-20` |
| 6 | `IR` | Markazi | `IR-22` |
| 7 | `IR` | Chaharmahal and Bakhtiari | `IR-08` |
| 8 | `IR` | Kermanshah | `IR-17` |
| 9 | `IR` | Hamadan | `IR-24` |
| 10 | `IR` | Qazvin | `IR-28` |
| 11 | `IR` | Gilan | `IR-19` |
| 12 | `IR` | Zanjan | `IR-11` |
| 13 | `IR` | Semnan | `IR-12` |
| 14 | `IR` | Isfahan | `IR-04` |
| 15 | `IR` | Kohgiluyeh and Boyer-Ahmad | `IR-18` |
| 16 | `IR` | Kurdistan | `IR-16` |
| 17 | `IR` | West Azerbaijan | `IR-02` |
| 18 | `IR` | Fars | `IR-14` |
| 19 | `IR` | Bushehr | `IR-06` |
| 20 | `IR` | Ardabil | `IR-03` |
| 21 | `IR` | Golestan | `IR-27` |
| 22 | `IR` | Razavi Khorasan | `IR-30` |
| 23 | `IR` | South Khorasan | `IR-29` |
| 24 | `IR` | Sistan and Baluchestan | `IR-13` |
| 25 | `IR` | Qom | `IR-26` |
| 26 | `IR` | Alborz | `IR-09` |
| 27 | `IR` | East Azerbaijan | `IR-01` |
| 28 | `IR` | Yazd | `IR-25` |
| 29 | `IR` | Hormozgan | `IR-23` |
| 30 | `IR` | Khuzestan | `IR-10` |
| 31 | `IR` | Tehran | `IR-07` |

#### Saudi Arabia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `SA` | Eastern Region | `SA-04` |
| 2 | `SA` | Najran Region | `SA-10` |
| 3 | `SA` | Northern Borders Region | `SA-08` |
| 4 | `SA` | Hayel Region | `SA-06` |
| 5 | `SA` | Riyadh Region | `SA-01` |
| 6 | `SA` | 'Asir Region | `SA-14` |
| 7 | `SA` | Makkah Region | `SA-02` |
| 8 | `SA` | Tabuk Region | `SA-07` |
| 9 | `SA` | Al Madinah Region | `SA-03` |
| 10 | `SA` | Al-Qassim Region | `SA-05` |
| 11 | `SA` | Al Bahah Region | `SA-11` |
| 12 | `SA` | Jazan Region | `SA-09` |
| 13 | `SA` | Al Jawf Region | `SA-12` |

#### Iraq

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `IQ` | Al-Anbar | `IQ-AN` |
| 2 | `IQ` | Karbala | `IQ-KA` |
| 3 | `IQ` | An-Najaf | `IQ-NA` |
| 4 | `IQ` | Babil | `IQ-BB` |
| 5 | `IQ` | Baghdad | `IQ-BG` |
| 6 | `IQ` | Al-Qadisiyah | `IQ-QA` |
| 7 | `IQ` | Al-Muthanna | `IQ-MU` |
| 8 | `IQ` | Dhi Qar | `IQ-DQ` |
| 9 | `IQ` | Al-Basrah | `IQ-BA` |
| 10 | `IQ` | Maysan | `IQ-MA` |
| 11 | `IQ` | Wasit | `IQ-WA` |
| 12 | `IQ` | Ninawa | `IQ-NI` |
| 13 | `IQ` | Dohuk | `IQ-DA` |
| 14 | `IQ` | Salah al-Din | `IQ-SD` |
| 15 | `IQ` | Diyala | `IQ-DI` |
| 16 | `IQ` | Kirkuk | `IQ-KI` |
| 17 | `IQ` | Erbil | `IQ-AR` |
| 18 | `IQ` | Al-Sulaimaniyah | `IQ-SU` |

#### Qatar

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `QA` | Al Khor and Al Thakhira | `QA-KH` |
| 2 | `QA` | Al Wakra | `QA-WA` |
| 3 | `QA` | Al Shamal | `QA-MS` |
| 4 | `QA` | Al Rayyan | `QA-RA` |
| 5 | `QA` | Al Sheehaniya | `QA-SH` |
| 6 | `QA` | Doha | `QA-DA` |
| 7 | `QA` | Umm Slal | `QA-US` |
| 8 | `QA` | Al Daayen | `QA-ZA` |

#### Kuwait

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `KW` | Ahmadi | `KW-AH` |
| 2 | `KW` | Al Asimah | `KW-KU` |
| 3 | `KW` | Farwaniya | `KW-FA` |
| 4 | `KW` | Hawalli | `KW-HA` |
| 5 | `KW` | Jahra | `KW-JA` |
| 6 | `KW` | Mubarak Al-Kabeer | `KW-MU` |

#### Jordan

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `JO` | Ma'an | `JO-MN` |
| 2 | `JO` | Karak | `JO-KA` |
| 3 | `JO` | Madaba | `JO-MD` |
| 4 | `JO` | Balqa | `JO-BA` |
| 5 | `JO` | Jerash | `JO-JA` |
| 6 | `JO` | Ajloun | `JO-AJ` |
| 7 | `JO` | Irbid | `JO-IR` |
| 8 | `JO` | Mafraq | `JO-MA` |
| 9 | `JO` | Tafilah | `JO-AT` |
| 10 | `JO` | Aqaba | `JO-AQ` |
| 11 | `JO` | Amman | `JO-AM` |
| 12 | `JO` | Zarqa | `JO-AZ` |

#### Bahrain

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `BH` | Northern Governorate | `BH-17` |
| 2 | `BH` | Southern Governorate | `BH-14` |
| 3 | `BH` | Capital Governorate | `BH-13` |
| 4 | `BH` | Muharraq Governorate | `BH-15` |

#### United Arab Emirates

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `AE` | Abu Dhabi | `AE-AZ` |
| 2 | `AE` | Ajman | `AE-AJ` |
| 3 | `AE` | Dubai | `AE-DU` |
| 4 | `AE` | Fujairah | `AE-FU` |
| 5 | `AE` | Ras al-Khaimah | `AE-RK` |
| 6 | `AE` | Sharjah | `AE-SH` |
| 7 | `AE` | Umm al-Quwain | `AE-UQ` |

#### Egypt

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `EG` | North Sinai Governorate | `EG-SIN` |
| 2 | `EG` | South Sinai Governorate | `EG-JS` |
| 3 | `EG` | Aswan Governorate | `EG-ASN` |
| 4 | `EG` | Red Sea Governorate | `EG-BA` |
| 5 | `EG` | Matrouh Governorate | `EG-MT` |
| 6 | `EG` | New Valley Governorate | `EG-WAD` |
| 7 | `EG` | Alexandria Governorate | `EG-ALX` |
| 8 | `EG` | Ismailia Governorate | `EG-IS` |
| 9 | `EG` | Suez Governorate | `EG-SUZ` |
| 10 | `EG` | Gharbiyya Governorate | `EG-GH` |
| 11 | `EG` | Faiyum Governorate | `EG-FYM` |
| 12 | `EG` | Beni Suef Governorate | `EG-BNS` |
| 13 | `EG` | Minya Governate | `EG-MN` |
| 14 | `EG` | Asyut Governorate | `EG-AST` |
| 15 | `EG` | Sohag Governorate | `EG-SHG` |
| 16 | `EG` | Qena Governorate | `EG-KN` |
| 17 | `EG` | Luxor Governate | `EG-LX` |
| 18 | `EG` | Giza Governorate | `EG-GZ` |
| 19 | `EG` | Monufia Governorate | `EG-MNF` |
| 20 | `EG` | Beheira Governorate | `EG-BH` |
| 21 | `EG` | Cairo Governorate | `EG-C` |
| 22 | `EG` | Qalyubia Governorate | `EG-KB` |
| 23 | `EG` | Dakahlia Governorate | `EG-DK` |
| 24 | `EG` | Damietta Governorate | `EG-DT` |
| 25 | `EG` | Kafr el-Sheikh Governorate | `EG-KFS` |
| 26 | `EG` | Port Said Governorate | `EG-PTS` |
| 27 | `EG` | Al Sharqia Governorate | `EG-SHR` |

#### Algeria

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `DZ` | Tiaret | `DZ-14` |
| 2 | `DZ` | Ouargla | `DZ-30` |
| 3 | `DZ` | Saïda | `DZ-20` |
| 4 | `DZ` | Aïn Defla | `DZ-44` |
| 5 | `DZ` | Adrar | `DZ-01` |
| 6 | `DZ` | Aïn Témouchent | `DZ-46` |
| 7 | `DZ` | Béchar | `DZ-08` |
| 8 | `DZ` | Biskra | `DZ-07` |
| 9 | `DZ` | Bordj Bou Arreridj‎ | `DZ-34` |
| 10 | `DZ` | Chlef | `DZ-02` |
| 11 | `DZ` | Constantine | `DZ-25` |
| 12 | `DZ` | El Tarf | `DZ-36` |
| 13 | `DZ` | Ghardaia | `DZ-47` |
| 14 | `DZ` | Tindouf | `DZ-37` |
| 15 | `DZ` | Skikda | `DZ-21` |
| 16 | `DZ` | Tipaza | `DZ-42` |
| 17 | `DZ` | Tissemsilt | `DZ-38` |
| 18 | `DZ` | Tlemcen | `DZ-13` |
| 19 | `DZ` | Sidi Bel Abbès | `DZ-22` |
| 20 | `DZ` | Sétif | `DZ-19` |
| 21 | `DZ` | Relizane | `DZ-48` |
| 22 | `DZ` | Oum El Bouaghi | `DZ-04` |
| 23 | `DZ` | Naâma | `DZ-45` |
| 24 | `DZ` | M'Sila | `DZ-28` |
| 25 | `DZ` | Mila | `DZ-43` |
| 26 | `DZ` | Illizi | `DZ-33` |
| 27 | `DZ` | Guelma | `DZ-24` |
| 28 | `DZ` | Djelfa | `DZ-17` |
| 29 | `DZ` | El Oued | `DZ-39` |
| 30 | `DZ` | Batna | `DZ-05` |
| 31 | `DZ` | Algiers | `DZ-16` |
| 32 | `DZ` | Laghouat | `DZ-03` |
| 33 | `DZ` | Jijel | `DZ-18` |
| 34 | `DZ` | Mascara | `DZ-29` |
| 35 | `DZ` | Médéa | `DZ-26` |
| 36 | `DZ` | Mostaganem | `DZ-27` |
| 37 | `DZ` | Tébessa | `DZ-12` |
| 38 | `DZ` | Boumerdès | `DZ-35` |
| 39 | `DZ` | Blida | `DZ-09` |
| 40 | `DZ` | Bejaia | `DZ-06` |
| 41 | `DZ` | Tamanrasset | `DZ-11` |
| 42 | `DZ` | Khenchela | `DZ-40` |
| 43 | `DZ` | Oran | `DZ-31` |
| 44 | `DZ` | Bouira | `DZ-10` |
| 45 | `DZ` | El Bayadh | `DZ-32` |
| 46 | `DZ` | Annaba | `DZ-23` |
| 47 | `DZ` | Souk Ahras | `DZ-41` |
| 48 | `DZ` | Tizi Ouzou | `DZ-15` |

#### Morocco

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `MA` | Laâyoune-Sakia El Hamra | `MA-11` |
| 2 | `MA` | Tangier-Tetouan-Al Hoceima | `MA-01` |
| 3 | `MA` | Oriental | `MA-02` |
| 4 | `MA` | Drâa-Tafilalet | `MA-08` |
| 5 | `MA` | Souss-Massa | `MA-09` |
| 6 | `MA` | Guelmim-Oued Noun | `MA-10` |
| 7 | `MA` | Casablanca-Settat | `MA-06` |
| 8 | `MA` | Marrakech-Safi | `MA-07` |
| 9 | `MA` | Dakhla-Oued Ed-Dahab | `MA-12` |
| 10 | `MA` | Rabat-Salé-Kenitra | `MA-04` |
| 11 | `MA` | Fez-Meknes | `MA-03` |
| 12 | `MA` | Béni Mellal-Khénifra | `MA-05` |


#### Myanmar

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `MM` | Ayeyarwady | `MM-07` |
| 2 | `MM` | Sagaing | `MM-01` |
| 3 | `MM` | Kachin | `MM-11` |
| 4 | `MM` | Kayin | `MM-13` |
| 5 | `MM` | Magway | `MM-03` |
| 6 | `MM` | Mandalay | `MM-04` |
| 7 | `MM` | Mon | `MM-15` |
| 8 | `MM` | Rakhine | `MM-16` |
| 9 | `MM` | Tanintharyi | `MM-05` |
| 10 | `MM` | Bago | `MM-02` |
| 11 | `MM` | Yangon | `MM-06` |
| 12 | `MM` | Shan | `MM-17` |

#### Singapore

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `SG` | Central Region | `SG-01` |
| 2 | `SG` | East Region | `SG-04` |
| 3 | `SG` | North-East Region | `SG-02` |
| 4 | `SG` | North Region | `SG-03` |
| 5 | `SG` | West Region | `SG-05` |

#### Indonesia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `ID` | Bali | `ID-BA` |
| 2 | `ID` | West Nusa Tenggara | `ID-NB` |
| 3 | `ID` | Banten | `ID-BT` |
| 4 | `ID` | Central Java | `ID-JT` |
| 5 | `ID` | West Java | `ID-JB` |
| 6 | `ID` | Central Kalimantan | `ID-KT` |
| 7 | `ID` | South Kalimantan | `ID-KS` |
| 8 | `ID` | West Kalimantan | `ID-KB` |
| 9 | `ID` | Central Sulawesi | `ID-ST` |
| 10 | `ID` | Gorontalo | `ID-GO` |
| 11 | `ID` | North Sulawesi | `ID-SA` |
| 12 | `ID` | South Sulawesi | `ID-SN` |
| 13 | `ID` | Southeast Sulawesi | `ID-SG` |
| 14 | `ID` | West Sulawesi | `ID-SR` |
| 15 | `ID` | Aceh | `ID-AC` |
| 16 | `ID` | Bengkulu | `ID-BE` |
| 17 | `ID` | Jambi | `ID-JA` |
| 18 | `ID` | Lampung | `ID-LA` |
| 19 | `ID` | Riau | `ID-RI` |
| 20 | `ID` | West Sumatra | `ID-SB` |
| 21 | `ID` | South Sumatra | `ID-SS` |
| 22 | `ID` | North Sumatra | `ID-SU` |
| 23 | `ID` | East Nusa Tenggara | `ID-NT` |
| 24 | `ID` | Maluku | `ID-MA` |
| 25 | `ID` | North Maluku | `ID-MU` |
| 26 | `ID` | East Java | `ID-JI` |
| 27 | `ID` | Bangka-Belitung Islands | `ID-BB` |
| 28 | `ID` | Riau Islands | `ID-KR` |
| 29 | `ID` | Papua | `ID-PA` |
| 30 | `ID` | West Papua | `ID-PB` |
| 31 | `ID` | East Kalimantan | `ID-KI` |
| 32 | `ID` | North Kalimantan | `ID-KU` |
| 33 | `ID` | Special Region of Yogyakarta | `ID-YO` |
| 34 | `ID` | Jakarta Special Capital Region | `ID-JK` |

#### Philippines

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `PH` | ARMM | `PH-14` |
| 2 | `PH` | CAR | `PH-15` |
| 3 | `PH` | NCR | `PH-00` |
| 4 | `PH` | Ilocos Region | `PH-01` |
| 5 | `PH` | Cagayan Valley | `PH-02` |
| 6 | `PH` | Central Luzon | `PH-03` |
| 7 | `PH` | Calabarzon | `PH-40` |
| 8 | `PH` | Mimaropa | `PH-41` |
| 9 | `PH` | Zamboanga Peninsula | `PH-09` |
| 10 | `PH` | Bicol Region | `PH-05` |
| 11 | `PH` | Western Visayas | `PH-06` |
| 12 | `PH` | Central Visayas | `PH-07` |
| 13 | `PH` | Eastern Visayas | `PH-08` |
| 14 | `PH` | Northern Mindanao | `PH-10` |
| 15 | `PH` | Davao Region | `PH-11` |
| 16 | `PH` | Soccsksargen | `PH-12` |
| 17 | `PH` | Caraga | `PH-13` |

#### Vietnam

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `VN` | An Giang | `VN-44` |
| 2 | `VN` | Bà Rịa–Vũng Tàu | `VN-43` |
| 3 | `VN` | Bắc Giang | `VN-54` |
| 4 | `VN` | Bắc Kạn | `VN-53` |
| 5 | `VN` | Bạc Liêu | `VN-55` |
| 6 | `VN` | Bắc Ninh | `VN-56` |
| 7 | `VN` | Bến Tre | `VN-50` |
| 8 | `VN` | Bình Định | `VN-31` |
| 9 | `VN` | Bình Dương | `VN-57` |
| 10 | `VN` | Bình Phước | `VN-58` |
| 11 | `VN` | Bình Thuận | `VN-40` |
| 12 | `VN` | Cà Mau | `VN-59` |
| 13 | `VN` | Cần Thơ | `VN-CT` |
| 14 | `VN` | Cao Bằng | `VN-04` |
| 15 | `VN` | Đà Nẵng | `VN-DN` |
| 16 | `VN` | Đắk Lắk | `VN-33` |
| 17 | `VN` | Đắk Nông | `VN-72` |
| 18 | `VN` | Điện Biên | `VN-71` |
| 19 | `VN` | Đồng Nai | `VN-39` |
| 20 | `VN` | Đồng Tháp | `VN-45` |
| 21 | `VN` | Gia Lai | `VN-30` |
| 22 | `VN` | Hà Giang | `VN-03` |
| 23 | `VN` | Hà Nam | `VN-63` |
| 24 | `VN` | Hà Nội | `VN-HN` |
| 25 | `VN` | Hà Tĩnh | `VN-23` |
| 26 | `VN` | Hải Dương | `VN-61` |
| 27 | `VN` | Hải Phòng | `VN-HP` |
| 28 | `VN` | Hậu Giang | `VN-73` |
| 29 | `VN` | Ho Chi Minh | `VN-SG` |
| 30 | `VN` | Hòa Bình | `VN-14` |
| 31 | `VN` | Hưng Yên | `VN-66` |
| 32 | `VN` | Khánh Hòa | `VN-34` |
| 33 | `VN` | Kiên Giang | `VN-47` |
| 34 | `VN` | Kon Tum | `VN-28` |
| 35 | `VN` | Lai Châu | `VN-01` |
| 36 | `VN` | Lâm Đồng | `VN-35` |
| 37 | `VN` | Lạng Sơn | `VN-09` |
| 38 | `VN` | Lào Cai | `VN-02` |
| 39 | `VN` | Long An | `VN-41` |
| 40 | `VN` | Nam Định | `VN-67` |
| 41 | `VN` | Nghệ An | `VN-22` |
| 42 | `VN` | Ninh Bình | `VN-18` |
| 43 | `VN` | Ninh Thuận | `VN-36` |
| 44 | `VN` | Phú Thọ | `VN-68` |
| 45 | `VN` | Phú Yên | `VN-32` |
| 46 | `VN` | Quảng Bình | `VN-24` |
| 47 | `VN` | Quảng Nam | `VN-27` |
| 48 | `VN` | Quảng Ngãi | `VN-29` |
| 49 | `VN` | Quảng Ninh | `VN-13` |
| 50 | `VN` | Quảng Trị | `VN-25` |
| 51 | `VN` | Sóc Trăng | `VN-52` |
| 52 | `VN` | Sơn La | `VN-05` |
| 53 | `VN` | Tây Ninh | `VN-37` |
| 54 | `VN` | Thái Bình | `VN-20` |
| 55 | `VN` | Thái Nguyên | `VN-69` |
| 56 | `VN` | Thanh Hóa | `VN-21` |
| 57 | `VN` | Thừa Thiên Huế | `VN-26` |
| 58 | `VN` | Tiền Giang | `VN-46` |
| 59 | `VN` | Trà Vinh | `VN-51` |
| 60 | `VN` | Tuyên Quang | `VN-07` |
| 61 | `VN` | Vĩnh Long | `VN-49` |
| 62 | `VN` | Vĩnh Phúc | `VN-70` |
| 63 | `VN` | Yên Bái | `VN-06` |

#### Thailand

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `TH` | Roi Et Province | `TH-45` |
| 2 | `TH` | Phayao Province | `TH-56` |
| 3 | `TH` | Nakhon Sawan Province | `TH-60` |
| 4 | `TH` | Nong Bua Lam Phu Province | `TH-39` |
| 5 | `TH` | Chachoengsao Province | `TH-24` |
| 6 | `TH` | Surin Province | `TH-32` |
| 7 | `TH` | Nakhon Ratchasima Province | `TH-30` |
| 8 | `TH` | Sukhothai Province | `TH-64` |
| 9 | `TH` | Phetchaburi Province | `TH-76` |
| 10 | `TH` | Chaiyaphum Province | `TH-36` |
| 11 | `TH` | Phetchabun Province | `TH-67` |
| 12 | `TH` | Surat Thani Province | `TH-84` |
| 13 | `TH` | Si Sa Ket Province | `TH-33` |
| 14 | `TH` | Nong Khai Province | `TH-43` |
| 15 | `TH` | Bangkok | `TH-10` |
| 16 | `TH` | Khon Kaen Province | `TH-40` |
| 17 | `TH` | Loei Province | `TH-42` |
| 18 | `TH` | Saraburi Province | `TH-19` |
| 19 | `TH` | Uthai Thani Province | `TH-61` |
| 20 | `TH` | Chumphon Province | `TH-86` |
| 21 | `TH` | Kalasin | `TH-46` |
| 22 | `TH` | Phitsanulok Province | `TH-65` |
| 23 | `TH` | Ranong Province | `TH-85` |
| 24 | `TH` | Udon Thani Province | `TH-41` |
| 25 | `TH` | Sakon Nakhon Province | `TH-47` |
| 26 | `TH` | Chiang Rai Province | `TH-57` |
| 27 | `TH` | Tak Province | `TH-63` |
| 28 | `TH` | Nakhon Pathom Province | `TH-73` |
| 29 | `TH` | Lamphun Province | `TH-51` |
| 30 | `TH` | Trat Province | `TH-23` |
| 31 | `TH` | Ratchaburi Province | `TH-70` |
| 32 | `TH` | Yasothon Province | `TH-35` |
| 33 | `TH` | Phrae Province | `TH-54` |
| 34 | `TH` | Yala Province | `TH-95` |
| 35 | `TH` | Uttaradit Province | `TH-53` |
| 36 | `TH` | Buri Ram Province | `TH-31` |
| 37 | `TH` | Kamphaeng Phet Province | `TH-62` |
| 38 | `TH` | Lampang Province | `TH-52` |
| 39 | `TH` | Nonthaburi Province | `TH-12` |
| 40 | `TH` | Bueng Kan Province | `TH-38` |
| 41 | `TH` | Narathiwat Province | `TH-96` |
| 42 | `TH` | Ubon Ratchathani Province | `TH-34` |
| 43 | `TH` | Prachuap Khiri Khan Province | `TH-77` |
| 44 | `TH` | Songkhla Province | `TH-90` |
| 45 | `TH` | Phuket Province | `TH-83` |
| 46 | `TH` | Ang Thong Province | `TH-15` |
| 47 | `TH` | Maha Sarakham Province | `TH-44` |
| 48 | `TH` | Trang Province | `TH-92` |
| 49 | `TH` | Suphan Buri Province | `TH-72` |
| 50 | `TH` | Sing Buri Province | `TH-17` |
| 51 | `TH` | Samut Songkhram Province | `TH-75` |
| 52 | `TH` | Rayong Province | `TH-21` |
| 53 | `TH` | Prachin Buri Province | `TH-25` |
| 54 | `TH` | Phra Nakhon Si Ayutthaya Province | `TH-14` |
| 55 | `TH` | Phichit Province | `TH-66` |
| 56 | `TH` | Phatthalung Province | `TH-93` |
| 57 | `TH` | Phangnga Province | `TH-82` |
| 58 | `TH` | Pattani Province | `TH-94` |
| 59 | `TH` | Pathum Thani Province | `TH-13` |
| 60 | `TH` | Nakhon Si Thammarat Province | `TH-80` |
| 61 | `TH` | Nakhon Nayok Province | `TH-26` |
| 62 | `TH` | Mukdahan Province | `TH-49` |
| 63 | `TH` | Lopburi Province | `TH-16` |
| 64 | `TH` | Krabi Province | `TH-81` |
| 65 | `TH` | Chon Buri Province | `TH-20` |
| 66 | `TH` | Chiang Mai Province | `TH-50` |
| 67 | `TH` | Chai Nat Province | `TH-18` |
| 68 | `TH` | Amnat Charoen Province | `TH-37` |
| 69 | `TH` | Samut Sakhon Province | `TH-74` |
| 70 | `TH` | Samut Prakan Province | `TH-11` |
| 71 | `TH` | Nan Province | `TH-55` |
| 72 | `TH` | Chanthaburi Province | `TH-22` |
| 73 | `TH` | Nakhon Phanom Province | `TH-48` |
| 74 | `TH` | Kanchanaburi Province | `TH-71` |
| 75 | `TH` | Mae Hong Son Province | `TH-58` |
| 76 | `TH` | Sa Kaeo Province | `TH-27` |
| 77 | `TH` | Satun Province | `TH-91` |

#### Malaysia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `MY` | Selangor | `MY-10` |
| 2 | `MY` | Johor | `MY-01` |
| 3 | `MY` | Kuala Lumpur | `MY-14` |
| 4 | `MY` | Malacca | `MY-04` |
| 5 | `MY` | Negeri Sembilan | `MY-05` |
| 6 | `MY` | Sabah | `MY-12` |
| 7 | `MY` | Sarawak | `MY-13` |
| 8 | `MY` | Kelantan | `MY-03` |
| 9 | `MY` | Putrajaya | `MY-16` |
| 10 | `MY` | Terengganu | `MY-11` |
| 11 | `MY` | Pahang | `MY-06` |
| 12 | `MY` | Kedah | `MY-02` |
| 13 | `MY` | Perlis | `MY-09` |
| 14 | `MY` | Perak | `MY-08` |
| 15 | `MY` | Penang | `MY-07` |
| 16 | `MY` | Labuan | `MY-15` |

#### Cambodia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `KH` | Stung Treng | `KH-19` |
| 2 | `KH` | Preah Vihear | `KH-13` |
| 3 | `KH` | Kampong Thom | `KH-6` |
| 4 | `KH` | Phnom Penh | `KH-12` |
| 5 | `KH` | Koh Kong | `KH-9` |
| 6 | `KH` | Kep | `KH-23` |
| 7 | `KH` | Kampot | `KH-7` |
| 8 | `KH` | Takeo | `KH-21` |
| 9 | `KH` | Kandal | `KH-8` |
| 10 | `KH` | Pursat | `KH-15` |
| 11 | `KH` | Ratanakiri Province | `KH-16` |
| 12 | `KH` | Kampong Chhnang | `KH-4` |
| 13 | `KH` | Pailin | `KH-24` |
| 14 | `KH` | Bantey Meanchey | `KH-1` |
| 15 | `KH` | Siem Reap | `KH-17` |
| 16 | `KH` | Oddar Meanchey | `KH-22` |
| 17 | `KH` | Kampong Cham | `KH-3` |
| 18 | `KH` | Mondulkiri | `KH-11` |
| 19 | `KH` | Kratie | `KH-10` |
| 20 | `KH` | Prey Veng | `KH-14` |
| 21 | `KH` | Kampong Speu | `KH-5` |
| 22 | `KH` | Svay Rieng | `KH-20` |
| 23 | `KH` | Preah Sihanouk | `KH-18` |
| 24 | `KH` | Tbong Khmum | `KH-25` |
| 25 | `KH` | Battambang | `KH-2` |


#### South Africa

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `ZA` | Eastern Cape | `ZA-EC` |
| 2 | `ZA` | Free State | `ZA-FS` |
| 3 | `ZA` | Gauteng | `ZA-GP` |
| 4 | `ZA` | KwaZulu-Natal | `ZA-KZN` |
| 5 | `ZA` | Limpopo | `ZA-LP` |
| 6 | `ZA` | Mpumalanga | `ZA-MP` |
| 7 | `ZA` | North West | `ZA-NW` |
| 8 | `ZA` | Northern Cape | `ZA-NC` |
| 9 | `ZA` | Western Cape | `ZA-WC` |

#### Nigeria

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `NG` | Cross River | `NG-CR` |
| 2 | `NG` | Abuja Federal Capital Territory | `NG-FC` |
| 3 | `NG` | Ogun | `NG-OG` |
| 4 | `NG` | Oyo | `NG-OY` |
| 5 | `NG` | Sokoto | `NG-SO` |
| 6 | `NG` | Zamfara | `NG-ZA` |
| 7 | `NG` | Lagos | `NG-LA` |
| 8 | `NG` | Akwa Ibom | `NG-AK` |
| 9 | `NG` | Bayelsa | `NG-BY` |
| 10 | `NG` | Ondo | `NG-ON` |
| 11 | `NG` | Delta | `NG-DE` |
| 12 | `NG` | Rivers | `NG-RI` |
| 13 | `NG` | Kwara | `NG-KW` |
| 14 | `NG` | Kogi | `NG-KO` |
| 15 | `NG` | Benue | `NG-BE` |
| 16 | `NG` | Borno | `NG-BO` |
| 17 | `NG` | Katsina | `NG-KT` |
| 18 | `NG` | Plateau | `NG-PL` |
| 19 | `NG` | Edo | `NG-ED` |
| 20 | `NG` | Jigawa | `NG-JI` |
| 21 | `NG` | Anambra | `NG-AN` |
| 22 | `NG` | Kano | `NG-KN` |
| 23 | `NG` | Nasarawa | `NG-NA` |
| 24 | `NG` | Kebbi | `NG-KE` |
| 25 | `NG` | Imo | `NG-IM` |
| 26 | `NG` | Gombe | `NG-GO` |
| 27 | `NG` | Adamawa | `NG-AD` |
| 28 | `NG` | Yobe | `NG-YO` |
| 29 | `NG` | Abia | `NG-AB` |
| 30 | `NG` | Ekiti | `NG-EK` |
| 31 | `NG` | Osun | `NG-OS` |
| 32 | `NG` | Bauchi | `NG-BA` |
| 33 | `NG` | Niger | `NG-NI` |
| 34 | `NG` | Kaduna | `NG-KD` |
| 35 | `NG` | Enugu | `NG-EN` |
| 36 | `NG` | Taraba | `NG-TA` |
| 37 | `NG` | Ebonyi | `NG-EB` |

#### Kenya

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `KE` | Turkana | `KE-43` |
| 2 | `KE` | Marsabit | `KE-25` |
| 3 | `KE` | Mandera | `KE-24` |
| 4 | `KE` | Wajir | `KE-46` |
| 5 | `KE` | West Pokot | `KE-47` |
| 6 | `KE` | Samburu | `KE-37` |
| 7 | `KE` | Isiolo | `KE-09` |
| 8 | `KE` | Baringo | `KE-01` |
| 9 | `KE` | Elgeyo-Marakwet | `KE-05` |
| 10 | `KE` | Trans Nzoia | `KE-42` |
| 11 | `KE` | Bungoma | `KE-03` |
| 12 | `KE` | Garissa | `KE-07` |
| 13 | `KE` | Uasin Gishu | `KE-44` |
| 14 | `KE` | Kakamega | `KE-11` |
| 15 | `KE` | Laikipia | `KE-20` |
| 16 | `KE` | Busia | `KE-04` |
| 17 | `KE` | Meru | `KE-26` |
| 18 | `KE` | Nandi | `KE-32` |
| 19 | `KE` | Siaya | `KE-38` |
| 20 | `KE` | Nakuru | `KE-31` |
| 21 | `KE` | Vihiga | `KE-45` |
| 22 | `KE` | Nyandarua | `KE-35` |
| 23 | `KE` | Tharaka | `KE-41` |
| 24 | `KE` | Kericho | `KE-12` |
| 25 | `KE` | Kisumu | `KE-17` |
| 26 | `KE` | Nyeri | `KE-36` |
| 27 | `KE` | Tana River | `KE-40` |
| 28 | `KE` | Kitui | `KE-18` |
| 29 | `KE` | Kirinyaga | `KE-15` |
| 30 | `KE` | Embu | `KE-06` |
| 31 | `KE` | Homa Bay | `KE-08` |
| 32 | `KE` | Bomet | `KE-02` |
| 33 | `KE` | Nyamira | `KE-34` |
| 34 | `KE` | Narok | `KE-33` |
| 35 | `KE` | Kisii | `KE-16` |
| 36 | `KE` | Murang'a | `KE-29` |
| 37 | `KE` | Migori | `KE-27` |
| 38 | `KE` | Kiambu | `KE-13` |
| 39 | `KE` | Machakos | `KE-22` |
| 40 | `KE` | Kajiado | `KE-10` |
| 41 | `KE` | Nairobi | `KE-30` |
| 42 | `KE` | Makueni | `KE-23` |
| 43 | `KE` | Lamu | `KE-21` |
| 44 | `KE` | Kilifi | `KE-14` |
| 45 | `KE` | Taita Taveta | `KE-39` |
| 46 | `KE` | Kwale | `KE-19` |
| 47 | `KE` | Mombasa | `KE-28` |

#### Ethiopia

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `ET` | Addis Ababa | `ET-AA` |
| 2 | `ET` | Amhara | `ET-AM` |
| 3 | `ET` | Beneshangul Gumu | `ET-BE` |
| 4 | `ET` | Oromia | `ET-OR` |
| 5 | `ET` | Somali | `ET-SO` |
| 6 | `ET` | Tigray | `ET-TI` |

#### Ghana

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `GH` | Western North Region | `GH-WN` |
| 2 | `GH` | Ahafo Region | `GH-AF` |
| 3 | `GH` | Bono East Region | `GH-BE` |
| 4 | `GH` | Savannah Region | `GH-SV` |
| 5 | `GH` | North East Region | `GH-NE` |
| 6 | `GH` | Oti Region | `GH-OT` |
| 7 | `GH` | Western Region | `GH-WP` |
| 8 | `GH` | Eastern Region | `GH-EP` |
| 9 | `GH` | Northern Region | `GH-NP` |
| 10 | `GH` | Central Region | `GH-CP` |
| 11 | `GH` | Ashanti Region | `GH-AH` |
| 12 | `GH` | Bono Region | `GH-BO` |
| 13 | `GH` | Volta Region | `GH-TV` |
| 14 | `GH` | Upper West Region | `GH-UW` |
| 15 | `GH` | Upper East Region | `GH-UE` |
| 16 | `GH` | Greater Accra Region | `GH-AA` |

#### Tanzania

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `TZ` | Arusha | `TZ-01` |
| 2 | `TZ` | Dar-es-salaam | `TZ-02` |
| 3 | `TZ` | Dodoma | `TZ-03` |
| 4 | `TZ` | Iringa | `TZ-04` |
| 5 | `TZ` | Kagera | `TZ-05` |
| 6 | `TZ` | Kaskazini Pemba | `TZ-06` |
| 7 | `TZ` | Kaskazini Unguja | `TZ-07` |
| 8 | `TZ` | Katavi | `TZ-28` |
| 9 | `TZ` | Kigoma | `TZ-08` |
| 10 | `TZ` | Kilimanjaro | `TZ-09` |
| 11 | `TZ` | Kusini Pemba | `TZ-10` |
| 12 | `TZ` | Kusini Unguja | `TZ-11` |
| 13 | `TZ` | Lindi | `TZ-12` |
| 14 | `TZ` | Mara | `TZ-13` |
| 15 | `TZ` | Songwe | `TZ-31` |
| 16 | `TZ` | Mtwara | `TZ-17` |
| 17 | `TZ` | Njombe | `TZ-29` |
| 18 | `TZ` | Rukwa | `TZ-20` |
| 19 | `TZ` | Ruvuma | `TZ-21` |
| 20 | `TZ` | Tabora | `TZ-24` |
| 21 | `TZ` | Simiyu | `TZ-30` |
| 22 | `TZ` | Mwanza | `TZ-18` |
| 23 | `TZ` | Tanga | `TZ-25` |
| 24 | `TZ` | Mbeya | `TZ-14` |
| 25 | `TZ` | Pwani | `TZ-19` |
| 26 | `TZ` | Geita | `TZ-27` |
| 27 | `TZ` | Morogoro | `TZ-16` |
| 28 | `TZ` | Singida | `TZ-23` |
| 29 | `TZ` | Shinyanga | `TZ-22` |
| 30 | `TZ` | Manyara | `TZ-26` |
| 31 | `TZ` | Mjini Magharibi | `TZ-15` |

#### Côte d'Ivoire

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CI` | Bas-Sassandra | `CI-BS` |
| 2 | `CI` | Denguele | `CI-DN` |
| 3 | `CI` | District Autonome D'Abidjan | `CI-AB` |
| 4 | `CI` | District Autonome De Yamoussoukro | `CI-YM` |
| 5 | `CI` | Goh-Djiboua | `CI-GD` |
| 6 | `CI` | Lacs | `CI-LC` |
| 7 | `CI` | Montagnes | `CI-MG` |
| 8 | `CI` | Sassandra-Marahoue | `CI-SM` |
| 9 | `CI` | Savanes | `CI-SV` |
| 10 | `CI` | Valle Du Bandama | `CI-VB` |
| 11 | `CI` | Woroba | `CI-WR` |
| 12 | `CI` | Zanzan | `CI-ZZ` |
| 13 | `CI` | Lagunes | `CI-LG` |
| 14 | `CI` | Comoe | `CI-CM` |

#### Democratic Republic of the Congo

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CD` | Upper Uele | `CD-HU` |
| 2 | `CD` | Ituri | `CD-IT` |
| 3 | `CD` | Tshopo | `CD-TO` |
| 4 | `CD` | Lower Uele | `CD-BU` |
| 5 | `CD` | Mongala | `CD-MO` |
| 6 | `CD` | Nord-Ubangi | `CD-NU` |
| 7 | `CD` | Tshuapa | `CD-TU` |
| 8 | `CD` | Équateur | `CD-EQ` |
| 9 | `CD` | Haut-Katanga | `CD-HK` |
| 10 | `CD` | Haut-Lomami | `CD-HL` |
| 11 | `CD` | Kongo-Central | `CD-BC` |
| 12 | `CD` | Kwango | `CD-KG` |
| 13 | `CD` | Sankuru | `CD-SA` |
| 14 | `CD` | Sud-Ubangi | `CD-SU` |
| 15 | `CD` | Tanganyika | `CD-TA` |
| 16 | `CD` | Kasai | `CD-KS` |
| 17 | `CD` | Kasai-Oriental | `CD-KE` |
| 18 | `CD` | Maniema | `CD-MA` |
| 19 | `CD` | North Kivu | `CD-NK` |
| 20 | `CD` | South Kivu | `CD-SK` |
| 21 | `CD` | Central Kasai | `CD-KC` |
| 22 | `CD` | Lomami | `CD-LO` |
| 23 | `CD` | Lualaba | `CD-LU` |
| 24 | `CD` | Kinshasa | `CD-KN` |
| 25 | `CD` | Kwilu | `CD-KL` |
| 26 | `CD` | Mai-Ndombe | `CD-MN` |

#### Angola

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `AO` | Bengo | `AO-BGO` |
| 2 | `AO` | Benguela | `AO-BGU` |
| 3 | `AO` | Bié | `AO-BIE` |
| 4 | `AO` | Cabinda | `AO-CAB` |
| 5 | `AO` | Cunene | `AO-CNN` |
| 6 | `AO` | Huambo | `AO-HUA` |
| 7 | `AO` | Huíla | `AO-HUI` |
| 8 | `AO` | Cuando Cubango | `AO-CCU` |
| 9 | `AO` | Cuanza Norte | `AO-CNO` |
| 10 | `AO` | Cuanza Sul | `AO-CUS` |
| 11 | `AO` | Luanda | `AO-LUA` |
| 12 | `AO` | Lunda Norte | `AO-LNO` |
| 13 | `AO` | Lunda Sul | `AO-LSU` |
| 14 | `AO` | Malanje | `AO-MAL` |
| 15 | `AO` | Moxico | `AO-MOX` |
| 16 | `AO` | Namibe | `AO-NAM` |
| 17 | `AO` | Uíge | `AO-UIG` |
| 18 | `AO` | Zaire | `AO-ZAI` |

#### Uganda

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `UG` | Northern Region | `UG-N` |
| 2 | `UG` | Eastern Region | `UG-E` |
| 3 | `UG` | Central Region | `UG-C` |
| 4 | `UG` | Western Region | `UG-W` |

#### Mozambique

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `MZ` | Cabo Delgado | `MZ-P` |
| 2 | `MZ` | Nampula | `MZ-N` |
| 3 | `MZ` | Niassa | `MZ-A` |
| 4 | `MZ` | Gaza | `MZ-G` |
| 5 | `MZ` | Inhambane | `MZ-I` |
| 6 | `MZ` | Manica | `MZ-B` |
| 7 | `MZ` | Maputo | `MZ-L` |
| 8 | `MZ` | Sofala | `MZ-S` |
| 9 | `MZ` | Tete | `MZ-T` |
| 10 | `MZ` | Zambézia | `MZ-Q` |

#### Cameroon

| No | mapScope | Region name | Region code |
| ---: | --- | --- | --- |
| 1 | `CM` | Centre | `CM-CE` |
| 2 | `CM` | Far North | `CM-EN` |
| 3 | `CM` | North | `CM-NO` |
| 4 | `CM` | North-West | `CM-NW` |
| 5 | `CM` | Adamaoua | `CM-AD` |
| 6 | `CM` | East | `CM-ES` |
| 7 | `CM` | South | `CM-SU` |
| 8 | `CM` | South-West | `CM-SW` |
| 9 | `CM` | West | `CM-OU` |
| 10 | `CM` | Littoral | `CM-LT` |
Region properties:

- Countries use `ISO_A2` and `ISO_A3`.
- Japan prefectures use `nam_ja`, `nam`, title-case `NAME_EN`, and `ISO3166_2`.
- U.S. states use `NAME`, USPS (`STUSPS`), FIPS (`STATEFP`/`FIPS`, two-digit strings),
  and `ISO3166_2` (`US-XX`).
- China province-level divisions use simplified Chinese `NAME_zh`, English `NAME_EN`,
  and `ISO3166_2` (`CN-XX`).
- European, Korean, Russian, Middle Eastern, African, South Asian, North/Central American, and
  South American regions use `NAME`, `NAME_EN`, and `ISO3166_2` with the respective country prefix.
- Hong Kong uses the Natural Earth whole-territory outline and the synthetic `HK-ALL` region ID;
  district-level boundaries are not included.
