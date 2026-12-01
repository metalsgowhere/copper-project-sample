# MetalsGoWhere copper project sample

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710205.svg)](https://doi.org/10.5281/zenodo.24710205)

Seven copper projects, seven annual production records and six source references from the free copper sample checked on 1 December 2026. The reporting period is 1 January–31 December 2025. Each record uses the same value, period, product and ownership basis, disclosure date and source link as its English and Chinese public project pages.

The projects are Caserones, Centinela, Kamoa-Kakula, Kansanshi, Las Bambas, Los Pelambres and Sentinel. Candelaria is excluded because it has no public project page. Kansanshi is 181,183 t and Sentinel is 189,040 t. Kamoa-Kakula covers the Phase 1–3 concentrators and excludes slag recovery. Los Pelambres retains the operator's 295,300 t and the stated difference from Cochilco's 305,900 t; the two sources are not assumed to have identical scope.

The [free sample page](https://metalsgowhere.com/atlas/en/samples/copper/) on the site also shows six historical guidance and operating changes; they are not part of these tables.

| File | Fields |
| --- | --- |
| `data/projects.csv` | `project_key` joins the tables; `asset_id`, `name_en`, `name_zh`, `metal`, `country_code`, `operator` identify the project. |
| `data/observations.csv` | `observation_id`, `project_key`, `metal`, `metric`, `value`, `unit`, `period_start`, `period_end`, `period_label`, `product_boundary`, `ownership_basis`, `published_at`, `source_keys`, `evidence_locator`, `limitation_en`. |
| `data/sources.csv` | `source_key`, `source_id`, `issuer`, `title`, `url`, `published_at`, `checked_at`, `locator`. |

`value` is the annual quantity in tonnes. Period, product and ownership fields describe that quantity. `published_at` is the issuer’s disclosure date, when stated. Blank cells mean no value was supplied. `source_keys` is a JSON array: join each key to `sources.source_key`, open `sources.url`, and use `evidence_locator` and `sources.locator` to locate the stated figure. Keep `limitation_en` with the number when quoting it. Field names match the research packs.

A new release is published when the free sample on the site gets a new edition. Each release is checked row by row against the English and Chinese public project pages first.

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with the full legal code in `LICENSE`. The license covers only this sample's compilation and arrangement; rights in original disclosure documents remain with their respective disclosers.

The [Atlas](https://metalsgowhere.com/atlas/en/) and [research packs](https://metalsgowhere.com/data-packs/en/) contain the broader project collection.

To cite: “MetalsGoWhere (2026). MetalsGoWhere copper project sample (2026-12-01) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24710206”. The DOI [10.5281/zenodo.24710205](https://doi.org/10.5281/zenodo.24710205) always points to the latest version. Keep the issuer, original source URL, reporting period, product and ownership basis with each figure. `CITATION.cff` has the same details in machine-readable form.

中文：七个铜项目的2025年全年产量，附六条来源。数值、期间、产品及权益口径、披露日和链接与中英文公开项目页一致，核对日期为2026-12-01。未有项目页的Candelaria不收录；Kamoa-Kakula保留一期至三期选厂口径。不同口径的数字不相加。采用CC BY 4.0，许可仅覆盖本样本的整理和编排，原始披露文件的权利归各披露方。站内免费样本出新版时同步发布新版，发布前逐行对照中英文公开项目页。
