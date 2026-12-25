# Principles of EDITORS.IPAM

Each principle points at the code that keeps it.

## One copy of the plan

The CAD block keeps only ids.

Kept at `js/ipamBench.js:19`.

## Delete only your own

A scope never removes a subnet of another scope.

Kept at `js/ipamBench.js:94`.

## Never empty a shared VLAN

To bench names a VLAN and keeps its members.

Kept at `js/ipamBench.js:15`.

## Count an identity once

One network card on two protocols is one address in use.

Kept at `js/ipamDiscovered.js:7`.

## Do not guess the gateway

A suggested subnet has an empty gateway.

Kept at `js/ipamDiscovered.js:86`.

## Bus data is not stored

"On bus" is what the bus sees now.

Kept at `js/ipamApp.js:296`.
