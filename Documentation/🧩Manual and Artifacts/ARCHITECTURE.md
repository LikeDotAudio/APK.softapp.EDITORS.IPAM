# Architecture of EDITORS.IPAM

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/ipamApp.js  (the page)
    -> js/ipamModel.js  (model)
  parent window (CAD)  <-- cad.like.audio/host@1: ipam_scope -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/ipamApp.js` | 396 | No header comment |
| `js/ipamBench.js` | 170 | THE PLAN ON THE BENCH (IFC-CORE-DELTAS network-discovery-3/7). |
| `js/ipamDiscovered.js` | 90 | ipamDiscovered.js — the addresses the bus has seen, held against the plan. |
| `js/ipamModel.js` | 76 | The subnet rows are the editor's working copy; the plan itself is the BIM |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
