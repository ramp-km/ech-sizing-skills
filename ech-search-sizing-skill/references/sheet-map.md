# Calculator sheet map

Spreadsheet: "Elastic Cloud Hosted sizing calculator" (Google Sheet). Read with the Google Sheets tools
(`get_spreadsheet` for tab names, `get_values` for ranges). Tab names carry the configuration label
(LEX, Wingspan, ...). Use the tabs the user names. Read each in ONE call, e.g. `'Search - LEX'!A1:BO178` and
`'Vector Search & BBQ - Calculator - LEX'!A1:Z120`. Find values by their LABEL in the row, not by hard-coded
cell addresses; layouts shift between sheet versions.

## "Search - <config>" tab (labels in column B, values in column E)

| Label | Meaning |
|---|---|
| Provider, Region, Channel/Marketplace, Product Tier | Deployment basics |
| Data instance type, Master/Coordinating/ML/Kibana node type | Instance SKUs (e.g. aws.es.datahot.c6gd) |
| # of Availability zones (AZ) | AZ count for data nodes |
| Master / Coordinating / ML / Kibana nodes RAM | Total RAM per component (GB), summed over all nodes |
| Use Case, Document count, Average doc size, Peak Operations | Workload inputs |
| Total vCPU Required, Total disk storage required | Sheet's headline requirement |
| Total RAM (ES Nodes), Total Storage (ES Nodes) | Provisioned data tier (GB, TB) |
| Ballpark Estimate block (columns H-M, rows 3-23) | Annual USD per component and % share |
| Total Estimated Price | Annual total, USD |
| Avg search query processing time, Data replicas, ES reserved storage, DTS % | Advanced settings |

The ballpark block lists: Data tier, Enterprise Search nodes, Data transfer & Storage (DTS), Master,
Coordinating, ML, Kibana. DTS is a percentage uplift on node cost (15% here).

## "Vector Search & BBQ - Calculator - <config>" tab

Three side-by-side input blocks: Vector Search (float32/int8), BBQ Vector Search, Disk BBQ Vector Search.
Each lists Provider, No. of Docs, Vectors per doc, Dims, Hot Tier node type, # of AZ, # of Replicas, RAM - Hot,
Region, Channel, Tier, then "Total Estimated Price (Annual)".

- Use the **Disk BBQ** block only unless the user asks for the others.
- Its price cell can read `#N/A` when the region is not valid for the instance (the BBQ block in the LEX sheet
  was set to a GCP region with an AWS instance). Report such errors to the user; never invent a price.
- The Disk BBQ block gives: vectors, dims, hot node type, total hot RAM (GB), replicas, annual price.

## Specs tab (instance specs)

Columns: Config Id (instance SKU), Provider, Type, Sellable RAM, vCPU, RAM:Disk, RAM:vCPU (= vCPU per GB RAM).
For c6gd: 60 GB RAM, 32 vCPU (0.533 vCPU per GB), RAM:Disk 27 (27 GB disk per GB RAM). Look the SKU up by
Config Id (~1,850 rows; fetch `Specs!A5:G110` first, the AWS rows are near the top). Use these ratios to turn a
node's RAM into vCPU and storage:
- vCPU = RAM x (vCPU / Sellable RAM)
- Storage = RAM x RAM:Disk
The data tier's vCPU and storage come from the sheet; derive them for master / Kibana / other nodes and mark
derived values with "≈".
