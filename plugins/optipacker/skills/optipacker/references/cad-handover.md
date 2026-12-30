# CAD handover of an insert

`get_cad_brief` gives the insert design data of a saved packing. It is data for a CAD tool. OptiPacker prepares the data, and the insert is modelled in a CAD system. The tool needs `projects:read`, writes nothing and uses no allowance run.

## Steps

1. Call `get_cad_brief` with `projectId` and `configurationId`. `configurationId` is the ID of a saved packaging configuration, for example `configId` of a save.
2. If the tool answers `cad_brief_supplier_locked`, stop. OptiPacker makes the insert. Send the member to the design validation on the website.
3. If `status` is `too_large`, tell the member the `text`. The answer has no brief. Do not design from the counts.
4. If `conflicts` has an entry, stop before the CAD work. Name each entry to the member, and ask which value changes. Never choose a value yourself. `maxDraftAngleDeg` is an upper limit, not a target.
5. Name each entry of `missing` to the member with its `text`. Ask for the value. If the member has no value, state your assumption before you use it. Never fill an open value without a word.
6. Ask the member to attach the part file. The tool gives no part file. `parts[].geometry` names the file and its `scaleToMm`.
7. Build the insert in the CAD tool of the member: a connected CAD MCP server or a Claude 3D Builds artifact. Lengths are mm. Use the origin and the axes of `frames`.
8. Before the export, compare the model with the brief: the outer size (`insert.outerMm`), the pocket count (`pockets.count`) and the pocket positions (`pockets.items`). Report each difference to the member.
9. Export one STEP file (AP214 or AP242, unit mm) and one STL file. A tray is one solid. For a divider, each file holds all sheets in their assembled position, and the STEP file has one body for each sheet. A DXF file is optional. Give the files to the member.

## Read the brief

- `insert.kind` is `blister`, `nested_blister`, `divider`, `other` or `none`. Only `blister` has `pockets`, and only `divider` has `divider`. `none` means that the packing has no insert.
- `poses.items[].rotationDeg` holds degrees about `positionMm`. `rotationOrder` `XYZ` means R = Rx · Ry · Rz for column vectors. Turn about the fixed axis z first, then y, then x.
- `basis` names the source of a value. `optipacker_default` is a value that no manufacturer confirmed. Say so.

## After the export

The OptiPacker reviewer uploads the files to the design validation. No MCP tool uploads them. The files stay a proposal until the reviewer releases them. Do not call them approved or ready for production.
