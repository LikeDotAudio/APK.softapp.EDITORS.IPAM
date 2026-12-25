# Design ideas in EDITORS.IPAM

These ideas are visible in the code and its history. Roadmap items live only in the root `roadmap.htm`.

## Plan and site model are one

The bench IFC carries a VLAN as an `IfcDistributionSystem` and a subnet as a nested one. NetBox and the IFC viewer see the same plan (ROAD-3582).

## Truth from the bus, plan from the bench

The editor shows both and never mixes them.

## Read next

[Character](../%F0%9F%8F%9BPhilosophy/CHARACTER.md) and [Principles](../%F0%9F%8F%9BPhilosophy/PRINCIPLES.md).
