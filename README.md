# US private well testing programs, lab listings and household fees

All **50 states and Washington, DC** have a program record. The lab directory contains **1477 entries across 49 states**. A laboratory may appear in several directories. 104 entries have a source for household service, and 29 have at least one documented sample return method.

[Look up your state](https://labweave.co/labs/well-water) · [Choose tests by season and purpose](https://labweave.co/labs/well-water/testing-plan)

## Comparing fees for one well

[CSV](data/household-fees.csv) · [JSON](data/household-fees.json)

Compare 13 published options in 5 states. The first fee covers at least coliform bacteria and nitrate. The second covers those tests plus nitrite. Each is the full posted fee or sum of individual charges, so do not add the two columns. An empty price means the scope could not be verified. Some packages include additional tests. The county appointment includes collection and is available only in the named county. Its lab ID is blank because it is a service outside the directory. Confirm eligibility, current fees, shipping, collection and deadlines. For a sale, check who must collect the sample.

## Programs and directories

| File | What it holds |
|---|---|
| State programs [CSV](data/state-well-programs.csv) · [JSON](data/state-well-programs.json) | 4 statewide free offers, 10 targeted free offers, 21 paid state or university options, and states referring households to private labs. The lowest single test price can cover fewer tests than a package. |
| Lab listings [CSV](data/certified-well-labs.csv) · [JSON](data/certified-well-labs.json) | Lab name, city, service categories, directory source and date, plus separately sourced household access, fees and return options where available. |

**Correction to earlier releases.** Treat each pair of `state_code` and `lab_id` as a directory key. Some IDs are local references. Check official certification by lab name, location and specific test. The existing field `certified_labs_in_register` counts listings, including out-of-state entries. Household service, package availability and sample return must be confirmed separately. Blank cells, nulls and `unconfirmed` mean we lack evidence. They do not establish that a lab refuses service. Older versions populated delivery methods without this distinction.

Delivery codes describe facility options. Check the rules for the test you order. The codes are `drop` for drop-off, `mail` for overnight mail, `ship` for shipping without a confirmed service level and `courier` for courier service. A price may require an earlier return than a general lab policy allows.

## Lab directories by state

| State | Listings | Residents on private wells | Directory source | Interactive filter |
|---|---:|---:|---|---|
| Alabama | 12 | 539,394 | [Alabama Cooperative Extension System Private Well Program Certified Drinking Water Lab List (ADEM)](https://www.aces.edu/blog/topics/private-well-program/where-to-get-your-well-water-tested/) (2026-12-30) | [Search Alabama labs](https://labweave.co/labs/well-water/alabama) |
| Alaska | 22 | 188,794 | [Alaska Department of Environmental Conservation (ADEC) Certified Drinking Water Laboratories](https://dec.alaska.gov/eh/lab/) (2026-03-14) | [Search Alaska labs](https://labweave.co/labs/well-water/alaska) |
| Arizona | 10 | 218,170 | [University of Arizona Cooperative Extension Private Well Water Testing Laboratories (ADHS-Licensed)](https://extension.arizona.edu/node/704) (2026-12-30) | [Search Arizona labs](https://labweave.co/labs/well-water/arizona) |
| California | 136 | 1,435,510 | [California State Water Resources Control Board (ELAP) Accredited Drinking Water Laboratories](https://www.waterboards.ca.gov/drinking_water/certlic/labs/) (2026-12-30) | [Search California labs](https://labweave.co/labs/well-water/california) |
| Colorado | 45 | 286,474 | [Colorado Department of Public Health and Environment (CDPHE) Certified Drinking Water Laboratories Accepting Outside Samples](https://cdphe.colorado.gov/dwlabs) (2026-12-30) | [Search Colorado labs](https://labweave.co/labs/well-water/colorado) |
| Connecticut | 13 | 861,472 | [Connecticut Department of Public Health In-State Approved Commercial Laboratories Certified to Test Drinking Water](https://portal.ct.gov/dph/-/media/dph/dph-2025/environmental-lab-certification/lab-lists/in-state-laboratories-certified-to-test-drinking-water_20261009.pdf?rev=884e1e31630c4d4e85ebd76afffa4d49&hash=DF7D3AE0FF1FC25FE1F5F47A83C8D705) (2026-10-09) | [Search Connecticut labs](https://labweave.co/labs/well-water/connecticut) |
| Delaware | 17 | 181,640 | [Delaware Division of Public Health Office of Drinking Water (ODW LCP) Approved Laboratories](https://www.dhss.delaware.gov/dhss/dph/hsp/dwlabcert.html) (2025-06-01) | [Search Delaware labs](https://labweave.co/labs/well-water/delaware) |
| Florida | 47 | 2,460,295 | [Florida Department of Health Environmental Laboratory Certification Program (ELCP via TNI LAMS)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search Florida labs](https://labweave.co/labs/well-water/florida) |
| Georgia | 40 | 1,514,397 | [Georgia EPD Certified Drinking Water Laboratory Lists (Microbiological, Chemical, Lead and Copper, PFAS)](https://epd.georgia.gov/node/30) (2025-01-09) | [Search Georgia labs](https://labweave.co/labs/well-water/georgia) |
| Hawaii | 15 | 56,296 | [Hawaii DOH State Laboratories Division Certified Drinking Water Labs (Microbiology and Chemistry)](https://health.hawaii.gov/statelab/files/2026/03/sld-hm-certified-labs-chem.pdf) (2026-11-16) | [Search Hawaii labs](https://labweave.co/labs/well-water/hawaii) |
| Idaho | 7 | 396,215 | [Idaho Department of Health and Welfare (IDHW) Certified Private Well Testing Laboratories](https://healthandwelfare.idaho.gov/health-wellness/environmental-health/drinking-water-and-private-wells) (2026-12-30) | [Search Idaho labs](https://labweave.co/labs/well-water/idaho) |
| Illinois | 24 | 1,151,113 | [Illinois Department of Public Health Certified Water Microbiology Laboratories (2026)](https://epa.illinois.gov/content/dam/soi/en/web/epa/topics/labs/documents/water-labs-list-2026.pdf) (2026-01-01) | [Search Illinois labs](https://labweave.co/labs/well-water/illinois) |
| Indiana | 34 | 1,677,339 | [Indiana Department of Health (IDOH) Certified Drinking Water Laboratories](https://www.in.gov/health/lab/drinking-water-laboratory-certification/) (2022-04-08) | [Search Indiana labs](https://labweave.co/labs/well-water/indiana) |
| Iowa | 30 | 494,022 | [Iowa Department of Natural Resources (Iowa DNR) Certified Drinking Water Laboratories](https://programs.iowadnr.gov/labcert/Search/CertifiedLabs) (2026-12-30) | [Search Iowa labs](https://labweave.co/labs/well-water/iowa) |
| Kansas | 27 | 149,282 | [Kansas Department of Health and Environment via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search Kansas labs](https://labweave.co/labs/well-water/kansas) |
| Kentucky | 24 | 440,663 | [Kentucky Energy and Environment Cabinet Division of Water (KY EEC DOW) Certified Drinking Water Laboratories](https://eec.ky.gov/Environmental-Protection/Water/PermitCert/LabCert/Pages/Drinking-Water-Lab-Certification-Program.aspx) (2026-05-04) | [Search Kentucky labs](https://labweave.co/labs/well-water/kentucky) |
| Louisiana | 31 | 491,582 | [Louisiana Department of Health (LDH OPH) Certified Drinking Water Laboratories (Chemistry & Microbiology)](https://ldh.la.gov/page/laboratory-certification) (2026-03-01) | [Search Louisiana labs](https://labweave.co/labs/well-water/louisiana) |
| Maine | 12 | 660,497 | [Maine CDC In-State Commercial Drinking Water Labs list and accredited registry](https://www.maine.gov/dhhs/mecdc/sites/maine.gov.dhhs.mecdc/files/CommercialListMaineLabs.pdf) (2026-05-16) | [Search Maine labs](https://labweave.co/labs/well-water/maine) |
| Maryland | 71 | 1,423,948 | [Maryland Department of the Environment (MDE-LCP) Certified Drinking Water Laboratories](https://mde.maryland.gov/programs/water/water_supply/Documents/Maryland-Certified-DW-Labs.pdf) (2026-10-01) | [Search Maryland labs](https://labweave.co/labs/well-water/maryland) |
| Massachusetts | 22 | 615,948 | [Massachusetts Department of Environmental Protection list for homeowners](https://www.mass.gov/doc/massdep-certified-laboratories-offering-analytical-services-for-private-well-owners-and-residential-customers/download) (2025-12-18) | [Search Massachusetts labs](https://labweave.co/labs/well-water/massachusetts) |
| Michigan | 44 | 2,597,314 | [Michigan EGLE Certified Drinking Water Laboratories rosters](https://www.michigan.gov/egle/about/organization/remediation-and-redevelopment/laboratory/certifications) (2026-03-11) | [Search Michigan labs](https://labweave.co/labs/well-water/michigan) |
| Minnesota | 25 | 1,176,917 | [Minnesota Department of Health Accredited Labs Accepting Drinking Water Samples from Private Well Users (October 2026)](https://www.health.mn.gov/communities/environment/water/docs/wells/waterquality/labmap.pdf) (2026-10-01) | [Search Minnesota labs](https://labweave.co/labs/well-water/minnesota) |
| Mississippi | 2 | 434,766 | [Mississippi State Department of Health (MSDH) Certified Drinking Water Laboratories](https://msdh.ms.gov/safe-food-water-and-housing/water-supply/private-well-water-testing/water-supply-certification-labs) (2026-12-30) | [Search Mississippi labs](https://labweave.co/labs/well-water/mississippi) |
| Missouri | 38 | 821,343 | [Missouri Department of Natural Resources (MoDNR) Certified Commercial Drinking Water Laboratories](https://dnr.mo.gov/water/business-industry-other-entities/certified-laboratories) (2026-10-02) | [Search Missouri labs](https://labweave.co/labs/well-water/missouri) |
| Montana | 12 | 304,630 | [Montana State University Extension Water Quality / Montana DPHHS Certified Drinking Water Labs](https://waterquality.montana.edu/well-ed/testing/certifiedlabs.html) (2026-12-30) | [Search Montana labs](https://labweave.co/labs/well-water/montana) |
| Nebraska | 3 | 171,440 | [Nebraska Department of Health and Human Services (NE DHHS) Certified Drinking Water Laboratories](https://dhhs.ne.gov/Pages/Lab-Certification-Requirements.aspx) (2026-10-19) | [Search Nebraska labs](https://labweave.co/labs/well-water/nebraska) |
| Nevada | 9 | 192,557 | [Nevada Division of Environmental Protection (NDEP) Certified Drinking Water Laboratories Accepting Public Samples](https://ndep.nv.gov/water/lab-certification/drinking-water-testing) (2023-09-07) | [Search Nevada labs](https://labweave.co/labs/well-water/nevada) |
| New Hampshire | 41 | 497,180 | [New Hampshire ELAP via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search New Hampshire labs](https://labweave.co/labs/well-water/new-hampshire) |
| New Jersey | 46 | 966,024 | [NJDEP Office of Quality Assurance via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search New Jersey labs](https://labweave.co/labs/well-water/new-jersey) |
| New Mexico | 30 | 292,165 | [New Mexico Environment Department Drinking Water Bureau (NMED-DWB) Certified Laboratories](https://www.env.nm.gov/drinking_water/lab-certification/) (2026-12-14) | [Search New Mexico labs](https://labweave.co/labs/well-water/new-mexico) |
| New York | 47 | 2,499,435 | [NYS Department of Health ELAP via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search New York labs](https://labweave.co/labs/well-water/new-york) |
| North Carolina | 65 | 2,407,661 | [North Carolina Department of Environmental Quality (NC DEQ) Certified Commercial Laboratories](https://www.deq.nc.gov/about/divisions/water-resources/water-sciences/water-sciences-laboratory-certification) (2026-12-30) | [Search North Carolina labs](https://labweave.co/labs/well-water/north-carolina) |
| North Dakota | 5 | 46,353 | [North Dakota State University (NDSU) Extension & ND DEQ Private Well Water Testing Laboratories](https://www.ag.ndsu.edu/waterquality/documents/lab-information) (2026-04-01) | [Search North Dakota labs](https://labweave.co/labs/well-water/north-dakota) |
| Ohio | 28 | 1,861,023 | [Ohio EPA Division of Drinking and Ground Waters Certified/Accepted Drinking Water Laboratories](https://dam.assets.ohio.gov/image/upload/epa.ohio.gov/Portals/28/documents/labcert/Combined-Lab-List.pdf) (2026-12-01) | [Search Ohio labs](https://labweave.co/labs/well-water/ohio) |
| Oklahoma | 14 | 356,860 | [Oklahoma DEQ Laboratory Accreditation via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search Oklahoma labs](https://labweave.co/labs/well-water/oklahoma) |
| Oregon | 22 | 631,538 | [Oregon Health Authority ORELAP Accredited Drinking Water Laboratory Directory (Accepts Public Samples)](https://orelap.oregon.gov/searchLabs) (2026-12-30) | [Search Oregon labs](https://labweave.co/labs/well-water/oregon) |
| Pennsylvania | 16 | 3,470,761 | [PA-DEP Laboratory Accreditation Program via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search Pennsylvania labs](https://labweave.co/labs/well-water/pennsylvania) |
| Rhode Island | 26 | 112,853 | [Rhode Island Department of Health (RIDOH) & US EPA Region 1 Certified Drinking Water Laboratories](https://www.epa.gov/aboutepa/certified-drinking-water-labs-located-region-1) (2020-05-01) | [Search Rhode Island labs](https://labweave.co/labs/well-water/rhode-island) |
| South Carolina | 48 | 1,182,721 | [South Carolina Department of Environmental Services (SCDES CELMapp) Certified Commercial Drinking Water Laboratories](https://des.sc.gov/programs/bureau-regional-laboratory-services/environmental-laboratory-certification/commercial-environmental-laboratory-mapping-celmapp) (2026-12-30) | [Search South Carolina labs](https://labweave.co/labs/well-water/south-carolina) |
| South Dakota | 14 | 128,711 | [South Dakota Department of Agriculture and Natural Resources (DANR) Certified Drinking Water Laboratories](https://danr.sd.gov/OfficeOfWater/DrinkingWater/LaboratoryCert.aspx) (2026-12-30) | [Search South Dakota labs](https://labweave.co/labs/well-water/south-dakota) |
| Tennessee | 33 | 594,482 | [Tennessee Department of Environment and Conservation (TDEC) Commercial Laboratories Certified for Drinking Water Analysis](https://www.tn.gov/content/dam/tn/environment/water/drinking-water-unit/wr_wq_dw_certified-commercial-labs.pdf) (2026-03-17) | [Search Tennessee labs](https://labweave.co/labs/well-water/tennessee) |
| Texas | 80 | 1,315,073 | [Texas Commission on Environmental Quality (TCEQ) Accredited Public Drinking Water Laboratories (March 2026)](https://www.tceq.texas.gov/downloads/drinking-water/quality-assurance/pws-lab-map-table.xlsx/@@download/file/pws-lab-map-table%2003.26.2026.xlsx) (2026-03-26) | [Search Texas labs](https://labweave.co/labs/well-water/texas) |
| Utah | 23 | 61,378 | [Utah Department of Health and Human Services via TNI LAMS (Active Commercial Drinking Water Labs)](https://lams.nelac-institute.org/Search) (2026-12-30) | [Search Utah labs](https://labweave.co/labs/well-water/utah) |
| Vermont | 26 | 243,796 | [Vermont Department of Health Laboratories Certified for Drinking Water Analysis Accepting Private Samples (December 2026)](https://www.healthvermont.gov/sites/default/files/document/lsid-phl-DW-certified-laboratory-list.pdf) (2026-12-11) | [Search Vermont labs](https://labweave.co/labs/well-water/vermont) |
| Virginia | 15 | 1,558,115 | [Virginia DCLS VELAP Chapter 46 Accredited Commercial Drinking Water Laboratories (October 2026)](https://dgs.virginia.gov/content/dam/site-assets/dcls/Lab%20Certification/VELAP/q4-2026-velap/20261002%20ACCREDITED%20COMMERCIAL%20LABS%20CH46.xlsx) (2026-10-02) | [Search Virginia labs](https://labweave.co/labs/well-water/virginia) |
| Washington | 41 | 1,023,853 | [Washington State Department of Health Nitrate and Coliform Testing Labs (Publication 331-798)](https://doh.wa.gov/sites/default/files/2026-03/331-798.pdf) (2026-03-27) | [Search Washington labs](https://labweave.co/labs/well-water/washington) |
| West Virginia | 32 | 391,591 | [West Virginia Department of Health Office of Laboratory Services (OLS) Certified Drinking Water Laboratories](https://dhhr.wv.gov/ols/regulatory/Pages/WaterLabCertification.aspx) (2026-08-20) | [Search West Virginia labs](https://labweave.co/labs/well-water/west-virginia) |
| Wisconsin | 49 | 1,598,065 | [Wisconsin Department of Natural Resources Certified Drinking Water Laboratories (DWLabs092826.xlsx and Certified Bacteria Lab Registry)](https://dnr.wisconsin.gov/topic/labCert/certified-lab-lists) (2026-09-28) | [Search Wisconsin labs](https://labweave.co/labs/well-water/wisconsin) |
| Wyoming | 4 | 119,066 | [US EPA Region 8 Certified Drinking Water Laboratories in Wyoming](https://www.epa.gov/region8-waterops/certified-drinking-water-laboratories-systems-wyoming-and-tribal-lands-epa-region) (2026-02-17) | [Search Wyoming labs](https://labweave.co/labs/well-water/wyoming) |

## Sources and methodology

- State departments, public health laboratories and university extension programs publish program information and laboratory directories. Each record links to its source. State program checks and directory reads have separate dates.
- In 2015, the states with directories accounted for an estimated 42.3 million of the 42.4 million US residents using private wells. Lab access must be checked separately.
- Household service comes from an explicit residential directory, a lab order page or published homeowner instructions. Directory entries alone do not establish that a lab takes samples from households.
- Connecticut marks private well testing with an X. Minnesota lists labs serving private well users. Vermont marks private samples in green and warns that individual PFAS tests can have different restrictions. Where recorded, **certificate_through** is the end date printed in that edition. Check for renewals and current scope before ordering.
- **Private well population and arsenic estimates:** US Geological Survey (USGS) county domestic-well population counts (2015) and USGS domestic-well arsenic exposure estimates (2010).
- [EPA yearly checks](https://www.epa.gov/privatewells/protect-your-homes-water) include pH and total dissolved solids in addition to coliform bacteria and nitrate. Request those separately if missing. The [testing planner](https://labweave.co/labs/well-water/testing-plan) covers repairs, spring thaw, flooding, PFAS, nitrate reporting units and home sales.

## What this dataset cannot replace

- State testing programs and lab certifications change over time. Always verify current certification for your exact analytes (such as PFAS, arsenic, uranium, or radon) and confirm sample bottle requirements directly with the laboratory before collecting water.
- Interpreting results and treatment options: [https://labweave.co/blog/well-water-test-results](https://labweave.co/blog/well-water-test-results).

## Related resources

- [Home environmental testing data](https://github.com/founden-bot/us-home-environmental-testing-data) for private well programs, radon, soil and mold
- [Radon test kits by state and county](https://labweave.co/labs/radon?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027)
- [Maine landlord well testing](https://labweave.co/blog/maine-landlord-well-water-test?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027)
- [Extension soil test fees](https://labweave.co/blog/soil-test-cost?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027)
- [Mold test calculator and prices](https://labweave.co/labs/testing/ermi-calculator?utm_source=github&utm_medium=dataset&utm_campaign=home-testing-2027)

## Cite and license

Use the GitHub commit for this edition. Historical archive versions can differ from these files.

Labweave. *US Private Well-Water Testing Programs and State-Certified Drinking Water Laboratories (2026)* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25785522](https://doi.org/10.5281/zenodo.25785522)

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Official state agencies retain ownership of their underlying certification records.
