# IPAM Network Address Manager: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor plans the subnets and VLANs of one scope (IPAM: IP Address Management). It compares the plan with the addresses that the bus saw. The plan itself lives in the BIM bench. The CAD block keeps only the ids.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.
- **From bench**, **To bench** and **Export IFC** need DATABASE.server.BIM at `/api/bim`.
- **Discovered** needs the APK.audio OS and its bus.

## Start the editor

1. In the APK.audio OS, open **Design → Network & Topology → IPAM Network Address Manager**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.IPAM/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![IPAM Network Address Manager](../%F0%9F%93%B8Shots/ipam.png)

*Standalone page with the built-in sample subnets. No bus is present.*

- The top panel lists the addresses on the network.
- The middle panel shows the capacity of each subnet.
- The bottom table holds the subnet definitions.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Plan subnets

1. Press **+ Add Subnet**.
2. Edit CIDR, VLAN, purpose, gateway, used and total in the table.
3. Press the row cross to delete a subnet.

### Compare with the network

1. Press **Discovered**.
2. Read the column **On bus** for each subnet.
3. Press **Plan subnet** for an address that no subnet holds.

### Use the bench

1. Press **From bench** to replace the table with the bench plan.

**CAUTION: **To bench** changes the shared site plan. Check the table first.**

2. Press **To bench** to write the VLANs and subnets.
3. Press **Export IFC** to download `site.ifc`.

### Save

1. Type the scope name.
2. Press **Save & Return**. It plans the rows on the bench, then saves their ids.
3. Press **Open Block** to load a `.json` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| "No message bus on this page" | The page is not in the OS | Open it from the OS; editing still works |
| From bench fails | The BIM server does not answer | Check DATABASE.server.BIM, then retry |
| To bench is refused | You opened it on a port that does not allow writes | Use the gateway and give the bench credential |
| A device is not counted | It is dead, or it has no IPv4 address | Check the device |

## Limits

- IPv4 only for the bus comparison.
- A dead device does not count as an address in use.
- To bench removes only subnets that this block planned when it loaded.
- The header of this page has no header style. The buttons use the browser style.
