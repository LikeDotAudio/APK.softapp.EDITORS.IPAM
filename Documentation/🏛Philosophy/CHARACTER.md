# Character of EDITORS.IPAM

The quotes are lines from this repository.

## Voice

### The plan lives once

> The site's planned VLANs and subnets live once, in the BIM bench document (DATABASE.server.BIM bim/network.py): GET /api/bim/bench/systems, PUT / DELETE /api/bim/bench/systems/<id>. The bench's .ifc twin carries them as IFC4X3 (a VLAN is an IfcDistributionSystem DATA 'VLAN', a subnet a nested 'SUBNET'),
>
> `js/ipamBench.js:5`

### Dead means free

> Pure: subnets (the ipam_scope block) and things from APKSoftapp.discovered() in, sightings out. A thing is counted once per subnet by its identity (MAC, else serial, else agent — never by its address), so one NIC answering two protocols is one address in use. A dead thing is not using its address.
>
> `js/ipamDiscovered.js:5`

### Old files still open

> still carries subnets[] stays readable (readBlock): its rows load as they
>
> `js/ipamBench.js:22`

### Its problem card names the next step

> window.APKSoftapp.showProblem(err, { subject: 'the bench plan', fix: ['The plan is the BIM bench (DATABASE.server.BIM, /api/bim): check it is running in DockTor.'], onRetry: () => this.fromBench() });
>
> `js/ipamApp.js:120`

## Odd choices and why

- A /31 and a /32 count as 2 and 1 usable hosts.
- Save & Return writes to the bench first. The block comes second, because it only holds ids.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
