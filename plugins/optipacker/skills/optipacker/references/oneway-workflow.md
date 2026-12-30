# One-way comparison workflow

Use this flow when the member asks whether returnable packaging pays off against single-use packaging. The comparison puts a returnable concept of a project beside a one-way reference: a single-use carton with a tray, dividers, layers or loose parts, on an optional one-way pallet. The tools store the same records as the website.

## Consent, roles and the switch

- `get_cost_defaults` and `get_oneway_suggestions` need `projects:read`.
- `get_oneway_comparison` and `preview_oneway_what_if` need `roi:read` and `projects:read`. Without `roi:read` they answer `scope_missing`.
- `set_project_cost_values`, `save_oneway_reference` and `link_oneway_reference` need `projects:write`.
- `set_organization_cost_defaults` needs `defaults:write`. Only a member with the current role `org_admin` saves.
- `approve_library_price` needs `prices:approve`. Only a member with the current role `manager` or `org_admin` approves.
- The consent page shows each write scope unticked. An unattended connection cannot hold `defaults:write` or `prices:approve`.
- Each call checks the current role of the member, also a dry run. Another role answers `role_required`. Tell the member which role makes the change, and stop.
- An OptiPacker system admin switches the one-way comparison on or off for each organization. If it is off, each one-way tool answers `oneway_comparison_not_enabled`. Tell the member, and do not retry.
- No one-way tool uses an allowance run. No tool enters a price, writes a demand plan or marks an ROI analysis stale.

## The three default levels

A cost value comes from one of three levels. The answer names the level of each value.

1. Project: a value that the member set for this project only.
2. Organization: a default of the organization. It applies to each project without its own value.
3. System: a default of OptiPacker.

A cell of the comparison can also have the level `analysis`. Then it reads values of the saved ROI analysis and no cost default. The member changes such a value in the ROI inputs on the website.

A value with the level `missing` has no source. Its cost stays open. It is not zero. Never fill a missing value yourself. Ask the member for the value and its source.

## Steps

1. Read the comparison. Call `get_oneway_comparison` with `projectId`. Pick the returnable concept from `concepts` with `configId`. If `comparison.status` is `no_reference`, the concept has no one-way reference yet. If it is `no_programme`, the project has no production volumes. Ask the member for the parts for each year.
2. Find a reference. Call `get_oneway_suggestions` with the concept. Show each set to the member: the tray, the carton, the pallet and their approved prices. If no set fits, or the member prefers, ask the member for the carton and its content. For a tray, also ask for the trays per carton.
3. Check fit. Call `save_oneway_reference` with `dryRun: true` and `forConfigId` set to the returnable concept. Tell the member the parts per container of the answer. A dry run writes nothing.
   - Set `content` to `tray`, `dividers`, `layers` or `loose`. Only `tray` takes `tray` and `traysPerContainer`. For the other kinds the server calculates the parts of one carton. Send `partsPerCarton` only if the member gives a count.
   - For dividers and layer pads, send `inputs.consumables` with the kinds `divider` and `layer_pad` and the basis `container`. Ask the member for the price and the mass.
   - Send `containersPerPallet`, `packingTimeSecondsPerContainer` and `unpackingTimeSecondsPerContainer` only if the member gives them with a source.
   - Set `trayMaterialClass` to `plastic`, `cardboard` or `other`. For a tray of a suggested set, use `plastic` for the kind `tray_thermoformed` and `cardboard` for `tray_carton`. For another tray, ask the member.
   - For a liner bag, ask the member for the mass of one bag. Send it as `massG` with `materialClass: "plastic"`.
   - Without these values, the disposal cost of the tray or of the liner bag stays open.
4. Save the reference. If the member agrees, call `save_oneway_reference` with the same input and no `dryRun`. Use the same `idempotencyKey` for a retry. The save links the concept to the new reference.
5. Link an existing reference. To use a reference that the project holds already, call `link_oneway_reference`. `referenceConfigId: null` removes the link. The link changes no ROI analysis.
6. Read the comparison again. Show the columns, the counts and the rows. Then list the open costs and their fix targets.
7. Fix the open values, one target at a time. See "Fix targets" below.

## Comparability rules

- OW-R1: both concepts carry the same part and the same production programme.
- OW-R2: each concept takes its parts per carrier from its own packing of the part. A suggestion gives items and prices, never a parts count.
- OW-R3: a one-way set designed for another part needs a new packing of this part. Until then the reference has no parts count, and its costs stay open.
- OW-R4: each column shows the parts per carrier, the carriers per container and the containers per loading unit.
- OW-R5: each cost group also has a row per part.
- OW-R6: if the two concepts protect the part at different levels, the answer holds the notice "Different protection level". Then each concept needs its own source for its damage rate.

Tell the member the notice of OW-R6 when the answer holds it.

`damageBasis` `estimate` means that a damage rate is a system default. Then no amount of the answer holds the damage. Tell the member that damaged parts are not in the amounts, and ask for the rates. `systemDamage` gives the suggested rate and the cost of 1 % damaged parts.

## Fix targets

Each open cell lists its fix targets in `fix`. Use the tool of the target kind:

| Kind | Action |
|---|---|
| `project_value` | Ask the member for the value. Call `set_project_cost_values` with `set`. |
| `organization_default` | Ask an `org_admin`. Use `set_organization_cost_defaults` as "Organization defaults" describes. The key `stretchFilmMassPerLoadingUnit` (stretch film mass in g per pallet) has no system value. A member can also store it for one project with `set_project_cost_values`. |
| `project_input` | `field` names the input: `logistics`, `programme`, `station_model` or `packaging_bom`. The member enters it on the website, or use `set_production_profile` for the programme. `packaging_bom`: a row of the packaging BOM of the returnable concept has no disposal cost. The member enters it in the packaging BOM of the ROI page. |
| `library_price` | The library item has no price. A member enters the price on the website. The agent never enters a price. |
| `library_item` | The library record of the reference carton (`itemKind: container`) or pallet (`itemKind: pallet`) has no mass or no material, so its disposal cost is open. The member edits the record `itemId` in the website library. |
| `approval` | A price waits for approval. Use `approve_library_price` as "Price approval" describes. |
| `reference` | A group of the reference is missing. Ask the member for it, then save the reference again with `dryRun: true` first. The group `carrier` with an open disposal cost needs `trayMaterialClass` or the tray mass. The group `consumables` needs `massG` and `materialClass` of the item. |
| `pallet_returnability` | The pallet has no returnability, or the member checks it. The calculation takes an unknown pallet as returnable. The member sets "Returnable pallet" on the website pallet form. |

## What If

1. Call `preview_oneway_what_if` with the values that the member wants to test. The preview changes no stored value. A preview cell has the level `preview`.
2. Show the changed figures. Read `applyTargets` to see which keys the project and the organization can store.
3. Apply only after the member asks. "Apply to project" is `set_project_cost_values` with `applyWhatIf`. "Apply to organization" is `set_organization_cost_defaults` with `applyWhatIf`, after a dry run and a confirmation.

The call needs at least one value in `costDefaults`, `reference`, `concept` or `trial`.

- `reference` is the one-way reference, and `concept` is the returnable concept. Each takes `packingSecondsPerContainer`, above 0 and at most 86,400.
- `trial` replaces a stored input for this call only:

| `trial` field | Value | Use |
|---|---|---|
| `freightPerKm` | `{ amount, currency }` | A project with a rate for each km. |
| `freightPricePercent` | Above 0, at most 1,000. 100 keeps the entered prices. | A project with each other freight price: for one trip, for each pallet place, by weight or by loading metre. |
| `dispatchesPerYear` | A whole number from 1 | The minimum dispatches in a year. |
| `partsPerYear` | A whole number from 1 | The parts of the highest year. Each other year keeps its share. |
| `onewayBoxPrice` | `{ amount, currency }` | The price of one box. It needs a one-way reference. |
| `partsPerOnewayBox` | A whole number from 1 | The parts in one box. It needs a one-way reference. |

- Send an amount in the currency that the member gives, with a lowercase code, for example `{ "amount": 1.8, "currency": "eur" }`. Do not convert it.
- Send `freightPerKm` or `freightPricePercent`, as the project prices its freight. The call refuses the other field.
- A refused trial value gives `invalid_request` with its `field`, for example `trial.onewayBoxPrice`. An amount in a currency without a rate gives the same code. Follow `nextStep`.
- `trialFacts` gives the stored inputs. An amount is in `valueUsd`, and each other input is in `value`. `waiting` means that the box price waits for approval.
- `applyTargets` names cost defaults only. No tool stores a trial value or a packing time from the preview.

## Organization defaults

1. Call `set_organization_cost_defaults` with `dryRun: true`.
2. Tell the member `affectedProjectCount`: the projects without their own value that read the new default.
3. Save with the same input and no `dryRun` only after the member confirms.

A part value is a project value only. The organization level refuses it with `invalid_request`.

The keys `washCostPerWash` and `washIntervalTrips` also set the washing cost of each new proposal. Read [cost-gaps.md](cost-gaps.md), section "The washing cost of a container".

## Price approval

1. Read `waitingPrice` of the `approval` fix target: the amount, the currency, the source and the first day.
2. Show these facts to the member and ask for a yes.
3. Only after the member says yes, call `approve_library_price` with `item` and `version`.
4. If the answer is `price_not_waiting`, read the comparison again. Another member decided the price already.

The price record notes that the approval came through an agent and names the client. The website history shows it.

## Refusals

| Code | Next step |
|---|---|
| `oneway_comparison_not_enabled` | Tell the member that an OptiPacker system admin enables the comparison. Do not retry. |
| `role_required` | Tell the member which role makes the change. Do not retry with this connection. |
| `scope_missing` | Ask the member to connect again with the missing permission. |
| `not_returnable_concept` | Pick a returnable concept from `get_oneway_comparison`. |
| `concept_settings_missing` | The concept has no packing gaps for a suggestion. Ask the member for the tray and the carton. Then check fit with `dryRun: true`. |
| `oneway_reference_not_feasible` | The part does not fit. Ask for another tray or carton. |
| `oneway_container_returnable` | The carton is not stored as single-use. Pick a carton with `isReturnable: false`, or ask the member to store the carton as not returnable. |
| `oneway_reference_not_replaceable` | Read the current reference with `get_oneway_comparison`. |
| `packing_source_changed` | Check fit again with `dryRun: true`. Tell the member the new parts per container. |
| `oneway_reference_project_mismatch`, `oneway_reference_part_mismatch` | Pick a reference of the same project and part. |
| `price_not_waiting` | Read the comparison again. |
| `response_too_large` | Give `reviewUrl` to the member. |

Each amount of an answer is in USD. The website shows the currency of the organization. Show the figures as they are. Do not calculate a figure yourself, and do not explain how the server calculates a figure.
