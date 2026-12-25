# Contracts kept by EDITORS.IPAM

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `ipam_scope` | `js/ipamApp.js:19` |
| Host link | `connectHost` | `js/ipamApp.js:17` |
| Block fields | block type `ipam_scope`: `id`, `scopeName`, `systems[]` (bench ids); contracts `BimSystemsRefSchema` | `js/ipamModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/ipamApp.js:27`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| IPAM scope block | the CAD block this editor was opened on (host@1 load) | 31 |
| Block file | .json picked with Open Block | 32 |
| Discovered addresses | APKSoftapp.discovered(): scanners, agents and presence on the bus | 33 |
| Which things to show | config/discovery.json (kinds, countStates, suggestPrefix) | 34 |
| The bench plan | DATABASE.server.BIM GET /api/bim/bench/systems on ⇩ From bench (each row with its IfcGlobalId) | 35 |

### Outputs

| Name | To | Line |
|---|---|---|
| IPAM scope block | the CAD drawing on Save & Return (after the rows are planned on the bench); standalone, <id>.json beside its .ifc twin, the bench's site model (Save Model): {scopeName, systems: [bench ids]}, no copy of the plan | 38 |
| Live edits | the CAD after every change (blockChanged) | 39 |
| The bench plan | DATABASE.server.BIM bench systems on ⇧ To bench: VLANs and subnets in the site IFC model | 40 |
| Site model | a site.ifc download on ⬇ Export IFC (GET /api/bim/site.ifc) | 41 |

### Controls

| Name | How | Line |
|---|---|---|
| + Add Subnet | adds the next 192.168.x.0/24 with its VLAN and gateway | 44 |
| Subnet table | edit CIDR, VLAN, purpose, gateway, used, total; the row × deletes it | 45 |
| Plan subnet | on a discovered address no subnet holds: adds the subnet that would hold it | 46 |
| ⚡ Discovered | show / hide the On the network table | 47 |
| IPAM Scope Name | the scope name saved in the block | 48 |
| Save & Return / ✕ | plan the rows on the bench, then save the block (their bench ids) into the CAD (or download) / close the editor | 49 |
| ⇩ From bench / ⇧ To bench | read the planned VLANs and subnets from the BIM bench / plan these there | 50 |
| ⬇ Export IFC | download the site model (site.ifc): the plan, the devices and their cables | 51 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `bus_missing`, `http_not_found`, `not_in_cad`, `http_forbidden`, `http_server_error`, `save_failed`.

## Files

- `<id>.json`: `{type, id, scopeName, systems}`. An old block with `subnets[]` still loads.
- `site.ifc`: the site model from the BIM server.

## HTTP routes used (BIM server)

| Route | Kept at |
|---|---|
| `GET /api/bim/bench/systems` | `js/ipamBench.js:135` |
| `PUT and DELETE /api/bim/bench/systems/<id>` | `js/ipamBench.js:140` |
| `GET /api/bim/site.ifc` | `js/ipamBench.js:156` |

## Bus

`APKSoftapp.discovered()`; `config/discovery.json` sets `kinds`, `countStates` and `suggestPrefix`.

## Configuration files

| File | Keys |
|---|---|
| `config/discovery.json` | `kinds`, `suggestPrefix`, `countStates` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `IpamApp` | class | `js/ipamApp.js:12` |  |
| `bimApi()` | function | `js/ipamBench.js:25` |  |
| `hostsIn(cidr)` | function | `js/ipamBench.js:34` | Addresses in a v4 prefix the hosts can use (a /31 and /32 count as is). |
| `subnetId` | const | `js/ipamBench.js:41` |  |
| `systemIdsOf(subnets = [])` | function | `js/ipamBench.js:44` | The bench ids a set of subnet rows plans: each subnet and its VLAN (VLANs first), once each. |
| `readBlock(block = {})` | function | `js/ipamBench.js:57` | An ipam_scope block, either shape: {scopeName, systems} (ids, today) or {scopeName, subnets} (an old block). |
| `scopeOf(items = [], ids = [])` | function | `js/ipamBench.js:65` | The bench rows a block's ids name: its subnets and the VLANs they sit in; |
| `systemsToSubnets(items, previous = [])` | function | `js/ipamBench.js:78` | The bench's systems → the editor's subnet rows (a subnet whose VLAN is gone keeps vlan 0). |
| `subnetsToSystems(subnets, existing = [], owned = null)` | function | `js/ipamBench.js:96` | The editor's subnet rows → the PUTs that plan them on the bench, merged onto what the bench holds. |
| `loadSystems({ api = bimApi(), fetchImpl = globalThis.fetch } = {})` | function | `js/ipamBench.js:135` |  |
| `saveSubnets(subnets, { api = bimApi(), fetchImpl = globalThis.fetch, owned = null } = {})` | function | `js/ipamBench.js:140` | Write the subnets as the bench's plan: VLANs first (a subnet names one), then subnets, then the removed ones. |
| `exportSiteIfc({ api = bimApi(), fetchImpl = globalThis.fetch } = {})` | function | `js/ipamBench.js:156` | The site model as IFC4X3 (GET /api/bim/site.ifc) — the plan, the devices and their cables. |
| `saveWithSiteTwin(S, host, block, meta, { api = bimApi(), fetchImpl = globalThis.fetch, onRetry } = {})` | function | `js/ipamBench.js:165` | Save & Return's last step: into the CAD; |
| `ipv4ToInt(ip)` | function | `js/ipamDiscovered.js:10` |  |
| `intToIpv4(n)` | function | `js/ipamDiscovered.js:18` |  |
| `parseCidr(cidr)` | function | `js/ipamDiscovered.js:23` | { base, prefix } of '10.10.100.0/23', or null. |
| `inCidr(ip, cidr)` | function | `js/ipamDiscovered.js:32` |  |
| `hostsIn(prefix)` | function | `js/ipamDiscovered.js:39` | The usable host count of a prefix (a /31 and /32 are point links: 2 and 1). |
| `sightings(subnets, things, rules = {})` | function | `js/ipamDiscovered.js:51` | Per subnet (same order): { seen, ids, dead } — `seen` the things in use there (by identity, states in rules.countStates), `dead` the ones the bus lost. |
| `suggestCidr(ip, prefix = 24)` | function | `js/ipamDiscovered.js:79` |  |
| `subnetFor(cidr, inUse)` | function | `js/ipamDiscovered.js:87` | A subnet for an address no subnet holds: gateway left empty (the bus does not say it). |
| `IpamModel` | class | `js/ipamModel.js:8` |  |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

| Item | Content | Kept at |
|---|---|---|
| Block | `{type: 'ipam_scope', id: ipam_<scope in lower case>, scopeName, systems[]}` | `js/ipamModel.js:52` |
| Subnet row (old blocks and table) | `cidr, vlan, name, gateway, allocated, total`; from the bench also `id, guid, vlanSystem, vlanGuid` | `js/ipamBench.js:78` |
| Bench ids | VLAN `V<vid>`, subnet `S-<cidr, other than letters and digits to ->`; VLAN range 1..4094 | `js/ipamBench.js:41`, `js/ipamBench.js:103` |
| Bench rows | VLAN `{id, kind: 'vlan', vlan_id, name}`; subnet `{id, kind: 'subnet', parent, cidr, name, gateway?, dns?, dhcp_start?, dhcp_end?}`; the answer to GET is `{items}` | `js/ipamBench.js:96` |
| Delete limit | To bench removes only subnets this block planned when loaded | `js/ipamBench.js:119` |
| URL parameter | `?bim=<url>`, then `window.APK_BIM_API`, then `/api/bim` | `js/ipamBench.js:25` |
| Count rules | `countStates` default `good, kinda`; `suggestPrefix` default 24; a thing is counted once by MAC, serial or agent | `js/ipamDiscovered.js:51` |
| Save meta | standalone file name is the block id | `js/ipamApp.js:194` |
| Table ids | `ipam-subnets`, `ipam-discovered` | `js/ipamApp.js:306`, `js/ipamApp.js:84` |
| Page class | `net-hidden` on `body` | `js/ipamApp.js:244` |
| IFC | no IFC code in the page: the twin and Export IFC are the server's `site.ifc` | `js/ipamBench.js:156` |

## Audit coverage

Read in full: `js/ipamApp.js`, `js/ipamModel.js`, `js/ipamBench.js`, `js/ipamDiscovered.js` (long lines cut), `config/discovery.json`, `display.json`.
Read in part: `index.html` (ids and script tags).
Not read: `css/theme.css`, `package.json`, `README.md`, `tests/`, `vendor/`.
