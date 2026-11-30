# Open data APIs from official sources

Search-ready APIs built from official open data, with the source and licence cited in every record. Most datasets below have a free sample (JSONL + CSV) and schema on GitHub, and an API on Apify (search, filters, CSV/JSON export, pay per result). Themes are also exposed as MCP servers for AI agents.

Publisher: Henri Bousquet, adminglobalcostdata@gmail.com.

## Contents

- [French Company Data: SIRENE and BODACC](#french-company-data-sirene-and-bodacc)
- [French Public Procurement Contracts DECP](#french-public-procurement-contracts-decp)
- [Customs Tariffs, HS Codes and Rulings](#customs-tariffs-hs-codes-and-rulings)
- [Alps Mountain and Outdoor Places](#alps-mountain-and-outdoor-places)
- [Shipwrecks and World Ports](#shipwrecks-and-world-ports)
- [Product Recalls, Drugs and Health Registries](#product-recalls-drugs-and-health-registries)
- [French Commune Statistics, Finances and Fuel Prices](#french-commune-statistics-finances-and-fuel-prices)
- [World Cities, Institutions and Facilities Reference Data](#world-cities-institutions-and-facilities-reference-data)
- [AI Business Research: Tenders, Policies, Datasheets, Jobs](#ai-business-research-tenders-policies-datasheets-jobs)
- [Other datasets](#other-datasets)

## French Company Data: SIRENE and BODACC

French companies: SIRENE legal units, BODACC sales and creations, aid schemes, sale price benchmarks.

MCP server for AI agents: `io.github.adminglobalcostdata/france-company-data` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **France Companies Directory (INSEE SIRENE legal units)**: Search French legal entities from the INSEE SIRENE stock (companies, associations, public bodies): SIREN, name, NAF activity code, legal form, creation date, active/closed status. Individual entrepreneurs and non-diffusible units are excluded. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/france-companies-sirene)
- **France Company 360 by SIREN: Contracts, BODACC**: One card per French company (SIREN) crossing public contracts won, BODACC notices, official food-safety inspections and RGE, EPV and supplier labels. Legal entities only, at least two sources each. Embedded data, pay per row. [API](https://apify.com/phonic_lily/france-company-360-siren) · [free sample](https://github.com/adminglobalcostdata/france-company-360-siren)
- **France Company Creations and Radiations (BODACC)**: Search BODACC notices of company registrations and deregistrations (RCS creations and radiations) for French legal entities: date, SIREN, name, NAF, legal form, city and department. No individuals. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-company-registrations) · [free sample](https://github.com/adminglobalcostdata/france-company-registrations)
- **France Business Sales Notices (BODACC, companies)**: Search French business and going-concern sale notices (cessions de fonds de commerce) published in the BODACC, where the buyer is a legal entity: date, court registry, buyer SIREN and name, activity sold, location and stated sale price. No individuals. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-business-sales-bodacc) · [free sample](https://github.com/adminglobalcostdata/france-business-sales-bodacc)
- **France Business Sale Price Benchmarks by NAF and Dept**: Median and percentile selling prices of French businesses by NAF activity code and department (2,591 benchmarks computed from BODACC sale notices, 2024-07 to 2026-09, minimum 5 sales each). Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-business-sale-price-benchmarks) · [free sample](https://github.com/adminglobalcostdata/france-business-sale-price-benchmarks)
- **France Business Aid Schemes (national, regional, EU)**: Search 2,433 public aid schemes for French businesses (subsidies, loans, guarantees, tax relief): purpose, conditions, amounts, target companies, funders, territories and end date. No contact data. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-business-aid-schemes) · [free sample](https://github.com/adminglobalcostdata/france-business-aid-schemes)

## French Public Procurement Contracts DECP

French public contracts (DECP) since 2000: buyers, winning suppliers, amounts, CPV codes, dates..

MCP server for AI agents: `io.github.adminglobalcostdata/france-public-procurement` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **France Public Procurement Contracts (DECP) 2000-2026**: Search 1,056,588 French public procurement contracts notified 2000-2026 (DECP): buyer, supplier company, object, amount, CPV, procedure, date, duration, offers. Legal-entity suppliers only. Watch mode returns new contracts only. Pay per record. [API](https://apify.com/phonic_lily/france-public-contracts-decp)
- **France Public Contract Winners by SIREN (DECP)**: French public contract winners aggregated by supplier SIREN: contracts, declared total EUR, buyers, CPV codes, region, years. Embedded data, pay per row. [API](https://apify.com/phonic_lily/france-public-contract-winners) · [free sample](https://github.com/adminglobalcostdata/france-public-contract-winners)

## Customs Tariffs, HS Codes and Rulings

Customs duties and rulings: EU TARIC, US HTS, UK, CA, AU tariffs, HS concordance, BTI, ATAR, CBP..

MCP server for AI agents: `io.github.adminglobalcostdata/customs-tariffs-and-rulings` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **EU TARIC Tariff Measures - 162k duties by HS code**: Search 162,582 EU TARIC customs measures (duties, preferences, quotas, anti-dumping, controls) by HS code, origin country and measure type. Embedded official data, pay per record. [API](https://apify.com/phonic_lily/eu-taric-tariff-measures) · [free sample](https://github.com/adminglobalcostdata/eu-taric-tariff-measures)
- **UK Tariff Quotas 2026 - 779 quotas with volumes**: Search 779 UK tariff quotas for 2026 from the HMRC Trade Tariff: order number, volume, balance, status, validity, origin areas and commodity codes. Embedded data, pay per record. [API](https://apify.com/phonic_lily/uk-trade-tariff-quotas) · [free sample](https://github.com/adminglobalcostdata/uk-trade-tariff-quotas)
- **US HTS Tariff - 14,300 codes with duty rates**: Search 14,302 US Harmonized Tariff Schedule lines: general, special and column 2 duty rates, units, by HTS code or description. Embedded USITC data, pay per record. [API](https://apify.com/phonic_lily/us-hts-tariff) · [free sample](https://github.com/adminglobalcostdata/us-hts-tariff)
- **Canada Customs Tariff: 12,463 Items & Rates**: Search 12,463 Canadian Customs Tariff items (CBSA): MFN duty, preferential tariffs, units, by tariff item or description. Embedded unofficial copy of public federal law, pay per record. [API](https://apify.com/phonic_lily/ca-customs-tariff) · [free sample](https://github.com/adminglobalcostdata/ca-customs-tariff)
- **Australia Working Tariff: 5,735 Codes & Rates**: Search 5,735 Australian Customs Tariff (Schedule 3, ABF Working Tariff) codes with rates and units by code or description. Embedded CC BY data, pay per record. [API](https://apify.com/phonic_lily/au-working-tariff) · [free sample](https://github.com/adminglobalcostdata/au-working-tariff)
- **HS Code Concordance - US, EU, Canada, Australia**: HS code concordance: one record per 6-digit HS code, with US, EU, Canada and Australia national tariff codes, descriptions and duty rates. Pay per record. [API](https://apify.com/phonic_lily/customs-hs-code-concordance) · [free sample](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
- **HS Code Duties and Trade Flows: US EU CA AU**: One record per 6-digit HS code: base import duty rate in the US, EU, Canada and Australia, crossed with real EU27 trade flows (value, weight, top 3 partners). Pay per record. [API](https://apify.com/phonic_lily/hs-code-duties-and-trade-flows) · [free sample](https://github.com/adminglobalcostdata/hs-code-duties-and-trade-flows)
- **Trade Supplier Concentration (HHI) and Unit Prices**: Who supplies each country's imports and at what price per ton: HHI supplier concentration, top 3 suppliers with shares, and unit values with deviation from the median, per HS6 product and importing country (BACI 2024). Pay per record. [API](https://apify.com/phonic_lily/trade-supplier-concentration-and-unit-prices)
- **EU Binding Tariff Information - 5,258 EBTI rulings**: Search 5,258 valid EU Binding Tariff Information (EBTI/BTI) decisions by HS heading, issuing country, commodity code or text. Embedded data, pay per record. [API](https://apify.com/phonic_lily/eu-binding-tariff-information) · [free sample](https://github.com/adminglobalcostdata/eu-binding-tariff-information)
- **UK Advance Tariff Rulings (ATaR) - 6,483 HMRC rulings**: Search 6,483 UK HMRC Advance Tariff Rulings (ATaR) by HS heading, commodity code, keyword or description. Embedded OGL data, pay per record. [API](https://apify.com/phonic_lily/uk-atar-rulings)
- **US CBP CROSS Customs Rulings - 2,456 decisions**: Search 2,456 US CBP CROSS tariff classification rulings by HS heading, HTS code, date or subject text. Embedded public-domain data, pay per record. [API](https://apify.com/phonic_lily/us-cbp-customs-rulings) · [free sample](https://github.com/adminglobalcostdata/us-cbp-customs-rulings)

## Alps Mountain and Outdoor Places

Mountain outdoor data: Alpine peaks, passes, huts, refuges, ski resorts, crags, waterfalls, glaciers.

MCP server for AI agents: `io.github.adminglobalcostdata/alps-mountain-outdoor` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **Peaks, Passes & Viewpoints: DE AT CH FR (OSM+IGN)**: Search about 115,000 summits, mountain passes and viewpoints in Germany, Austria, Switzerland and France from OpenStreetMap, with elevation, prominence, local relief, isolation and IGN altitude. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/alps-peaks-and-passes) · [free sample](https://github.com/adminglobalcostdata/alps-peaks-and-passes)
- **Alpine Huts & Refuges: DE AT CH FR (OSM)**: Search about 2,400 mountain huts and refuges in Germany, Austria, Switzerland and France from OpenStreetMap: coordinates, elevation, beds, winter room, water, food, reservation. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/alps-huts-and-refuges) · [free sample](https://github.com/adminglobalcostdata/alps-huts-and-refuges)
- **Refuges.info: 3,400 Mountain Huts in France (CC BY-SA)**: Search 3,483 mountain refuges, huts and shelters of France from Refuges.info: coordinates, elevation, type, staffed or not, capacity. Embedded data, no scraping, pay per record. Share-alike licence. [API](https://apify.com/phonic_lily/refuges-info-fr) · [free sample](https://github.com/adminglobalcostdata/refuges-info-fr)
- **Ski Pistes, Lifts & Resorts: DE AT CH (OSM)**: Search about 22,500 ski pistes, aerialway lifts and ski resorts in Germany, Austria and Switzerland from OpenStreetMap: difficulty, grooming, lift type and capacity, resort area. Embedded data, pay per record. [API](https://apify.com/phonic_lily/ski-pistes-lifts-resorts)
- **Climbing Crags, Caves & Via Ferrata: DE AT CH FR (OSM)**: Search about 23,000 climbing crags, caves and via ferrata in Germany, Austria, Switzerland, France and Belgium from OpenStreetMap: grades, rock, routes, show caves, difficulty, access. Embedded data, pay per record. [API](https://apify.com/phonic_lily/climbing-crags-caves-via-ferrata)
- **Waterfalls, Beaches, Glaciers & Protected Areas (OSM)**: Search about 10,000 waterfalls, beaches, glaciers and protected areas in Germany, Austria, Switzerland, France and parts of Belgium from OpenStreetMap: height, surface, lifeguards, dogs, glacier area, protected-area area and centre. Embedded data, pay per record. [API](https://apify.com/phonic_lily/nature-waterfalls-beaches-glaciers-protected-areas)
- **DACH Towns and Villages Database (OpenStreetMap)**: Search 117,000 cities, towns, villages and hamlets of Germany, Austria and Switzerland from OpenStreetMap: coordinates, place class and population when tagged. Embedded data, pay per record. [API](https://apify.com/phonic_lily/places)

## Shipwrecks and World Ports

Maritime data: shipwreck positions, depths and heritage records, wreck marine life, world ports..

MCP server for AI agents: `io.github.adminglobalcostdata/shipwrecks-and-ports` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **Shipwreck Survey Data UKHO - depth, seabed, sonar remarks**: Search 67,387 shipwrecks with the UKHO survey record: depth, seabed, cargo, tonnage, dimensions, detection history and sonar remarks. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/wreck-survey)
- **Shipwreck Hazards - munitions zones and offshore infra**: Check 5,243 shipwrecks against EMODnet munitions dump areas and nearby offshore wind farms, cables, pipelines, platforms, dredge spoil and aggregate extraction. Embedded data, pay per record. [API](https://apify.com/phonic_lily/wreck-hazards)
- **Shipwreck Marine Life - OBIS species near wrecks**: Search 699,000 species observations from OBIS around 19,667 shipwrecks (0.25 degree area): scientific name, AphiaID, record counts, distance, dataset ids and licences. Only CC0 and CC BY datasets. Embedded data, pay per record. [API](https://apify.com/phonic_lily/wreck-marine-life)
- **UK Wreck Heritage - Canmore Scotland and MAIB reports**: Search 1,991 Scottish wreck sites from Historic Environment Scotland Canmore and 1,106 UK Marine Accident Investigation Branch reports. Names, site types, councils, accident dates and vessel types. Embedded data, pay per record. [API](https://apify.com/phonic_lily/wreck-heritage-uk-scotland)
- **Shipwreck Wikidata Links - QIDs, operators, builders**: Search 25,835 matches between wreck positions and Wikidata shipwreck entities: QID, label, Wikipedia link, operators, builders, conflicts, length. Proximity join with the distance given. Embedded data, pay per record. [API](https://apify.com/phonic_lily/wreck-wikidata)
- **World Ports Data: 3,800 ports, depths and facilities**: Search 3,804 world ports from the NGA World Port Index: coordinates, harbor size and type, channel and cargo depths, tidal range and UN/LOCODE. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/world-ports-data) · [free sample](https://github.com/adminglobalcostdata/world-ports-data)

## Product Recalls, Drugs and Health Registries

Recalls and health registries: FDA, France, Canada recalls, drug and device lists, food nutrients..

MCP server for AI agents: `io.github.adminglobalcostdata/product-safety-and-health-registries` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **FDA Recalls: 88,112 drug, food and device recalls**: Search 88,112 FDA enforcement reports (product recalls) across drugs, food and medical devices from openFDA: recall number, class, status, recalling company, reason, product description, distribution pattern and key dates. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/fda-product-recalls) · [free sample](https://github.com/adminglobalcostdata/fda-product-recalls)
- **FDA Drug NDC Directory: 138,262 US drug products**: Search 138,262 US drug products from the FDA National Drug Code (NDC) Directory via openFDA: brand and generic name, labeler, dosage form, route, marketing category, DEA schedule, active ingredients with strength, pharmacologic class, UNII and RxCUI. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/fda-drug-ndc-directory) · [free sample](https://github.com/adminglobalcostdata/fda-drug-ndc-directory)
- **FDA Device 510(k) & PMA: 233,950 clearances**: Search 233,950 US FDA medical device premarket submissions from openFDA: 176,529 510(k) clearances and 57,421 PMA approvals and supplements, with applicant company, device, product code, class, specialty, decision and dates. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/fda-device-510k-and-pma) · [free sample](https://github.com/adminglobalcostdata/fda-device-510k-and-pma)
- **France Medicines BDPM: 15,845 drugs, prices, generics**: Search 15,845 French medicinal products from the official public medicines database (BDPM): active substances, strengths, presentations (CIP13), marketing and authorisation status, holder company, prices, reimbursement rate, generic groups. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-medicines-bdpm) · [free sample](https://github.com/adminglobalcostdata/france-medicines-bdpm)
- **France Veterinary Medicines: 3,231 products (Anses)**: Search 3,231 veterinary medicines authorised in France (Anses / ANMV): active substances, target species, routes, withdrawal periods, authorisation status and holder, ATCvet codes, presentations, GTIN codes and prescription conditions. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/france-veterinary-medicines)
- **France Product Recalls RappelConso: 19,216 notices**: Search 19,216 French consumer product recall notices from RappelConso (DGCCRF, DGAL, DGEC, DGPR): brand, GTIN barcodes, batches, reason, risks, distributors, consumer actions and official notice links. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-product-recalls-rappelconso) · [free sample](https://github.com/adminglobalcostdata/france-product-recalls-rappelconso)
- **France Health & Social Facilities FINESS: 102,145 sites**: Search 102,145 French health and social establishments from the FINESS register (hospitals, pharmacies, nursing homes, labs, social services): name, category, address, SIRET, opening date and WGS84 coordinates with radius search. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-health-facilities-finess)
- **Canada Pesticide Products: 84,741 records, ARLA PPID**: Search 84,741 records from Health Canada's Pesticide Product Information Database: 21,860 registered and historical pesticide products and 62,881 registration applications, with active ingredients and CAS numbers, registrant, status, use sites and pests. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/canada-pesticide-products) · [free sample](https://github.com/adminglobalcostdata/canada-pesticide-products)
- **Canada Vehicle Recalls 1975-2026: 147,328 rows**: Search 147,328 rows of the Transport Canada Vehicle Recalls Database (18,044 recalls, 1975 to October 2026): make, model, model year, category, defective system, notification type, units affected and the recall description. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/canada-vehicle-recalls) · [free sample](https://github.com/adminglobalcostdata/canada-vehicle-recalls)
- **USDA Food Nutrients: 8,217 foods per 100 g**: Search 8,217 foods from USDA FoodData Central (Foundation and SR Legacy): energy, protein, fat, carbohydrate, fiber, sugars, sodium and 18 more nutrients per 100 g, with food category. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/usda-food-nutrients)

## French Commune Statistics, Finances and Fuel Prices

French communes: population stats, local finances, fuel prices, vehicle registrations, holidays..

MCP server for AI agents: `io.github.adminglobalcostdata/france-local-statistics` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **France Communes: Population, Location, Median Income**: All 34,969 French communes with INSEE code, department, coordinates, population and median income (Filosofi 2023, where available). Search by name, department, population or distance. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-commune-stats)
- **French Communes Finances 2021-2025 (OFGL Accounts)**: 174,251 records of French commune accounts (main budget), fiscal years 2021-2025 (OFGL): 53 aggregates (spending, revenue, investment, debt, savings, staff, taxes) plus per-inhabitant ratios for 34,875 communes. Last 5 years only: the full base is too large. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-communes-finances-ofgl)
- **France Fuel Prices by Commune: Gaps, Cheapest Station**: Fuel prices for every French commune (34,969) and fuel (diesel, SP95, SP98, E10, E85, LPG): mean, min, median, gap to the department and France, cheapest station in the commune and within 10 km, with population and median income. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-fuel-prices-by-commune)
- **France Fuel Stations: Prices by Fuel, Location, Services**: 9,948 French fuel stations with address, coordinates, services and the latest price of each fuel (diesel, SP95, SP98, E10, E85, LPG) with its update timestamp, from the official daily open-data feed. Search by place, price or distance. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-fuel-stations-prices)
- **France New Vehicle Registrations by Commune and Fuel**: 934,023 aggregate rows of new road-vehicle registrations in France by commune, powertrain (diesel, petrol, hybrid, electric, gas), user status and vehicle category, with yearly counts from 2010 to 2025 (SDES). Aggregates only, no vehicle or person data. Embedded data, pay per record. [API](https://apify.com/phonic_lily/france-vehicle-registrations)
- **France Bridge Days, Leave Windows and School Holidays**: French long weekends, bridge days (ponts) and the longest breaks for 1 to 10 days of leave, 2020-2030, with overlap against school vacations of zones A, B and C and the term-time days a parent would miss. Public holidays x school calendar. Pay per record. [API](https://apify.com/phonic_lily/france-bridge-days-and-school-holidays) · [free sample](https://github.com/adminglobalcostdata/france-bridge-days-and-school-holidays)

## World Cities, Institutions and Facilities Reference Data

Reference data: world cities, research institutions, power plants, emitters, flood stations, species.

MCP server for AI agents: `io.github.adminglobalcostdata/world-reference-datasets` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **GeoNames Cities 500+: 236,971 places worldwide**: Search 236,971 cities and settlements (population above 500 or admin seats) from GeoNames: coordinates, country, admin region, population, elevation, timezone. Data from GeoNames (CC BY 4.0). Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/geonames-cities-500) · [free sample](https://github.com/adminglobalcostdata/geonames-cities-500)
- **Natural Earth Populated Places: 7,342 cities worldwide**: Search 7,342 populated places from Natural Earth 1:10m (v5.1.2): names, country, admin region, coordinates, population estimates, capital and megacity flags, rank. Public domain. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/natural-earth-populated-places) · [free sample](https://github.com/adminglobalcostdata/natural-earth-populated-places)
- **ROR Research Organizations: 146,716 institutions**: Search 146,716 research organizations from the ROR registry (v2.15, 2026-10-20): universities, hospitals, companies, funders. Country, city, coordinates, website, Wikidata/ISNI/GRID ids, founding year, status. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/ror-research-organizations) · [free sample](https://github.com/adminglobalcostdata/ror-research-organizations)
- **OpenAlex Institutions: 143,455 universities and labs**: Search 143,455 research institutions from OpenAlex (snapshot 2026-10-14): universities, hospitals, companies, funders. Country, city, coordinates, ROR/Wikidata ids, works and citation counts, h-index, update year. CC0. Embedded data, pay per record. [API](https://apify.com/phonic_lily/openalex-institutions) · [free sample](https://github.com/adminglobalcostdata/openalex-institutions)
- **Global Power Plants: 34,936 plants with capacity and fuel**: Search 34,936 power plants worldwide from the WRI Global Power Plant Database v1.3.0: capacity (MW), primary and other fuels, coordinates, commissioning year, owner, reported and estimated generation. CC BY 4.0. Embedded data, no scraping, pay per record. [API](https://apify.com/phonic_lily/global-power-plants)
- **Canada GHG Emissions by Facility 2004-2024: 20,685 rows**: Search 20,685 facility-year records (2,843 facilities, 2004-2024) from Canada's Greenhouse Gas Reporting Program: emissions by gas in tonnes and CO2e, NAICS industry, location and reporting company. No personal contacts. Embedded data, pay per record. [API](https://apify.com/phonic_lily/canada-ghg-reporting-facilities)
- **UK Flood Monitoring Stations: 5,527 stations**: Search 5,527 Environment Agency flood-monitoring stations in England: name, river, catchment, town, coordinates and grid reference, status, opening date and monitored quantities (level, flow, rainfall). Station metadata only, no readings. Embedded data, pay per record. [API](https://apify.com/phonic_lily/uk-flood-monitoring-stations)
- **Canada Vehicle Fuel Ratings 1995-2026: 30,886 models**: Search 30,886 Natural Resources Canada fuel consumption ratings for new light-duty vehicles, model years 1995 to 2026: combustion, battery-electric and plug-in hybrid models with L/100 km, kWh/100 km, mpg, range, CO2 g/km and CO2/smog ratings. Embedded data, pay per record. [API](https://apify.com/phonic_lily/canada-vehicle-fuel-ratings)
- **CITES Species List - 36,900 species by appendix**: Search 36,908 species listed in CITES Appendix I, II or III by scientific name, common name or genus. Built from Wikidata (CC0), embedded, pay per record. [API](https://apify.com/phonic_lily/cites-species-wikidata)
- **Domain Risk and Authority: Rank, Disposable, .gov Type**: 1,023,939 domains with Majestic Million rank, referring subnets and rank change, a disposable-email flag, the official .gov organisation type, and a documented low / high / unrated email-risk label. Lookup by domain, TLD or rank. Embedded data, pay per record. [API](https://apify.com/phonic_lily/domain-risk-and-authority)

## AI Business Research: Tenders, Policies, Datasheets, Jobs

AI reads EU tenders, policy changes, PDF datasheets, job posts and podcast sponsors into clean JSON.

MCP server for AI agents: `io.github.adminglobalcostdata/ai-business-research-tools` on the [official MCP registry](https://registry.modelcontextprotocol.io/).

- **EU Tender Bid Qualifier: Go/No-Go on TED Tenders**: Reads EU public tender notices from TED (eForms) in full and tells your company whether to bid: fit score, go / no-go / check, blockers quoting the notice (insurance, turnover, licences, language), strengths, and what to check in the tender documents. Pay per qualified notice. [API](https://apify.com/phonic_lily/tender-bid-qualifier) · [free sample](https://github.com/adminglobalcostdata/tender-bid-qualifier)
- **Privacy Policy & Terms Change Explainer (AI)**: Compares any privacy policy, terms of service or cookie policy with its earlier version from the Internet Archive and explains, clause by clause, what changed for users: AI training, data sharing, arbitration, fees, retention. Pay per page compared. [API](https://apify.com/phonic_lily/policy-change-explainer) · [free sample](https://github.com/adminglobalcostdata/policy-change-explainer)
- **PDF Datasheet to Specs JSON: Any Manufacturer (AI)**: Turns any manufacturer's PDF datasheet into structured specs: attributes with value, unit, min / typ / max and test conditions, part numbers, certifications, dimensions. Electronics, power supplies, industrial parts, building products. Pay per datasheet. [API](https://apify.com/phonic_lily/datasheet-to-specs) · [free sample](https://github.com/adminglobalcostdata/datasheet-to-specs)
- **Company Tech Stack & Hiring Signals from Job Posts**: Give a company job board (Greenhouse, Lever, Ashby) or a name: get its tech stack counted over every open job, the teams hiring, and what it is building and likely to buy, each signal quoted from a posting. Pay per company. [API](https://apify.com/phonic_lily/job-posting-tech-signals) · [free sample](https://github.com/adminglobalcostdata/job-posting-tech-signals)
- **Podcast & YouTube Sponsor Finder - Ads, Codes**: Give podcasts (RSS, Apple Podcasts link or name) or YouTube channels: get every sponsor they read, with links, promo codes, number of episodes and first and last seen dates. For sponsorship sales, ad buyers and brand monitoring. Pay per show. [API](https://apify.com/phonic_lily/podcast-youtube-sponsor-finder) · [free sample](https://github.com/adminglobalcostdata/podcast-youtube-sponsor-finder)

## Other datasets

- **Company Domain Authority: Rank by Sector and Country**: 115,157 company and organisation website records: Wikidata entity (QID, name, industry, country) joined to the Majestic Million rank, referring subnets and rank change of its official domain, with the rank among companies of the same industry and country. Embedded data, pay per record. [API](https://apify.com/phonic_lily/company-domain-authority-wikidata)
- **EU Company Registry Lookup: France, Norway, Finland**: Look up companies live in three official open business registers (France SIRENE/RNE, Norway Enhetsregisteret, Finland PRH/YTJ) by name, registration number or VAT number, returned in one schema: legal form, status, NACE activity, VAT, address, employees. No director data. Pay per record. [API](https://apify.com/phonic_lily/eu-company-registry-lookup) · [free sample](https://github.com/adminglobalcostdata/eu-company-registry-lookup)

## Licence

Each dataset keeps the licence of its official source, stated in its repository and in every record.
