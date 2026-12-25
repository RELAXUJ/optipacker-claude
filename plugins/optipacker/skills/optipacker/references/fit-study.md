# Fit study

A fit study answers how many pieces of one part fit one container. Use this order: upload the part, `test_fit`, `save_fit_configuration`, then `create_report` or `get_visualization` with kind `configuration`. For a cost comparison of containers, use the proposal flow instead.

## Test a fit

Use `test_fit` when the member asks how many pieces of one part fit one container. It needs `projectId`, `modelId` and `containerId` from `list_containers`. It needs no production programme, cost scope, engineering check or allowance run. It saves nothing. Each connection can make 5 calls in each minute. More calls give `rate_limited`.

- `settings`: without it, the run uses the default gaps of a proposal and allows no rotation. To change a gap or a rotation, send all five keys: `gapConfiguration`, `initialOrientation`, `rotationConstraints`, `useCustomGaps` and `layerDistributionMode`. A gap of 0 mm is valid. Ask the member for each value. Do not invent a value.
- `shapeAware`: on by default (`enabled` true, `columnStacking` true, `repacking` `corners`). `repacking` `corners`, `headroom` or `corners-and-headroom` fills the rest space. Send `repacking: "off"` for no repacking. Send `enabled: false` for the box grid only. The pass needs `layerDistributionMode` `stable`.
- `weight`: `enforceWeightLimit` is `true` by default, so the run applies the weight limit of the container. The limit counts the content: the parts and the protection, without the container. Do not send `includeContainerWeight`. It has no effect. A call that sends `true` gets `weightPolicyNote`, which states the rule. The answer states the applied policy in `weightPolicy`.

Report the answer as follows:

1. Give `partsPerContainer` with `capacityBasis`. Name the arrangement: box grid (`box_grid`), nested (`nested`), column stacked (`column_stacked`) or composite (`composite`).
2. If the arrangement is not `box_grid`, also give `boxGridPartsPerContainer`.
3. If `shapeAware.status` is `not_admitted` or `no_retained_source`, the count is the box grid. Give `shapeAware.reason`. For each other status except `applied`, quote `shapeAware.reason` too.
4. `search_limit` means that the search stopped at its limit. The answer holds the best arrangement that it found.
5. If `mass.weightLimited` is true, the container weight limit sets the count. Say so. `mass` holds the mass of the parts and the limit of the content. The full container is heavier. A gross mass limit of the project counts the full container, and `test_fit` does not check it.
6. `fits: false` with `partsPerContainer` 0 means that no piece fits with these settings.
7. State `appliedGaps` and `weightPolicy` when the member asked for gaps or a weight rule. If the answer holds `weightPolicyNote`, give it to the member.
8. If the answer holds `suggestions`, give them to the member as "Give the load unit suggestions" says.

`source_incomplete` means that the part has no usable size, volume or weight. `field` names the source. Ask the member to complete the part on the website. A part outside the project and a container that the connection cannot read give `not_found`.

## Give the load unit suggestions

`test_fit` and `get_proposal` can answer `suggestions`. A suggestion is no limit and changes nothing. The member decides.

| `kind` | Tool | Meaning | `change` |
|---|---|---|---|
| `lower_container` | `test_fit` | A lower container with the same footprint takes the one layer of parts. | `containerId` |
| `lid_clearance` | `test_fit` | The lid of a VDA 4500 container needs free height above the parts. | `topClearanceMm` |
| `rack_layers` | `get_proposal` | Fewer container layers, so that the load unit goes into the rack opening. | `containerLayers` |
| `stack_height_layers` | `get_proposal` | Fewer container layers, so that the container stack stays within the stacking height of the container. | `containerLayers` |
| `truck_layers` | `get_proposal` | Fewer container layers, so that two pallets go on top of each other and a truck takes more containers. | `containerLayers` |

1. Give the member `text` and `effects`. `effects` holds the calculated result before and after the change.
2. Name each entry of `basis` with the source "Assumption of OptiPacker", and ask the member for the real value. `confidence` `low` means that a value of `basis` is such an assumption or is not confirmed.
3. To use a suggestion of `test_fit`, call `test_fit` again. Send `change.containerId` as `containerId`, or `change.topClearanceMm` as `settings.gapConfiguration.topClearance` with all five settings keys.
4. A suggestion of `get_proposal` belongs to the option of `optionId`. No tool sets the layers. The member sets them in the pallet step on the website.
5. For `stack_height_layers`, the stacking height is the height of the whole container stack on one pallet, without the pallet and the lid. It does not limit pallets on pallets.
6. The rack opening and the stacking height can both ask for fewer layers. The answer then holds only the kind with the lower layer count.
7. `get_proposal` gives no `lower_container` and no `lid_clearance`. Call `test_fit` with the container of the option for them.
8. An absent `suggestions` key does not prove that the load unit is correct. A slow fit or an unreadable record also gives no suggestion.

## Save a fit

Save a result only when the member asks to keep it. Run `test_fit` first. `save_fit_configuration` needs `configurations:write` and `proposals:run`. An unattended connection cannot hold `configurations:write`. If the tool is absent or answers `scope_missing`, ask the member to connect again and to tick the named scopes.

1. Call it with the same `projectId`, `modelId`, `containerId`, `settings`, `shapeAware` and `weight` as `test_fit`. Set `expectedPartsPerContainer` to the `partsPerContainer` of that answer.
2. Call it with `dryRun: true` first. A dry run writes nothing. It names `replaces` when the save would archive a configuration.
3. Use a new `idempotencyKey` for each new save. The same key with the same input reads the same save again, with `created` false. The same key with another input gives `idempotency_conflict`.
4. A project has one active configuration. If the save would archive one, name it to the member: the container name and the part count of `replaces`. Ask the member before you send `replaceActive: true`. The archived configuration stays in the project.
5. `replacement_review_required` with `replaces` means that the save needs `replaceActive: true`. Without `replaces`, the save would change a record that the agent cannot change. Give `reviewUrl` to the member. A member then saves on the website. Do not try the save again with other inputs.
6. `fit_changed` means that the new fit gives another count. Nothing was saved. Run `test_fit` again, show the new count and save only if the member agrees.

The answer holds `configId`, `partsPerContainer`, `arrangement`, `boxGridPartsPerContainer`, `appliedGaps`, `created`, `replaced` and `reviewUrl`. The save uses no allowance run. Each connection can make 5 calls in each minute.

## Report a saved configuration

After a save, call `create_report` or `get_visualization` with kind `configuration` and the `configId`.

- `view` is `isometric` (default), `top`, `front` or `side`.
- The image draws the part meshes at the saved poses. This holds for a box grid, a nested, a stacked and a composite layout of at most 500 parts. If a mesh cannot be drawn, it draws placement envelopes. Read `imageBasis` and `basisReason` of `get_visualization`, or the caption in `qualifications` of `create_report`. Tell the member which basis the image uses. With envelopes, quote `basisReason`: it names the missing fact, for example a part without a retained file.
- `create_report` takes optional `sections`: website report section ids. An unknown id gives `invalid_request` that lists the valid ids. Without `sections`, the report holds the website sections.
- Tell the member each section of `sectionsOmitted` and its reason. The report holds no ROI figures and no container cost, and it is in English only.
- The PDF link lives 15 minutes. Call the tool again for a new link.

## Read a proposal count

`get_proposal` options of a run with the shape-aware pass hold `arrangement` and `shapeAware`. Read them before you describe a count.

- Call a count nested only if `shapeAware.status` is `applied`.
- If `boxGridPartsPerContainer` is present, state both counts.
- For each other status, the count is the box grid. Quote `shapeAware.reason`.
- `search_limit`: the search time ended before the pass of that container. Prepare again with fewer containers.
- `shapeAware.reasonCode` `part-count-limit`: the container holds more than 10,000 parts. The count is the box grid. Quote `shapeAware.reason`.
- `not_admitted`: the organization has no shape-aware packing. An OptiPacker system admin enables it for the organization.
- An option without `arrangement` is a box-grid count, a tray or blister count, or a bulk estimate.
- `appliedGaps` states the gaps in mm that the run applied. A gap of 0 mm is valid.
- Another member of the organization can adopt a nested option. Only the member of the run can adopt a column-stacked option. For another member, prepare and run the proposal again.
- If `adopt_proposal_option` answers `source_changed`, prepare and run the proposal again. Then adopt an option of the new revision.
