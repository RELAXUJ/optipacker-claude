# Packaging concept workflow

Use this flow to compare packaging concepts of one project. A concept is one packing configuration and its cost analysis. Each step uses one tool. The tools store the same records as the website.

## Consent and roles

- `save_packaging_concept`, `save_concept_analysis` and `set_concept_comparison` need `concepts:write` consent. A connection with `concepts:write` also holds `roi:read` and `roi:write`.
- `set_concept_planning` needs the scope `projects:write`. If the tool is absent, ask the member to connect again with `projects:write` ticked, or to enter the planning data on the website.
- The key `freightPrice` of `set_concept_planning` also needs `concepts:write`. Without it, the call answers `scope_missing`. The keys `dispatches`, `route` and `truck` do not need it.
- `get_concept_comparison` needs `roi:read` and `projects:read`.
- `create_container` needs `containers:write` and the organization administrator role. If the tool is absent, ask an administrator to create the carrier, or use a library container with `carrier` from `list_containers`.
- No concept tool uses an allowance run. No concept tool writes a demand plan or an order.
- An OptiPacker system admin switches the concept flow on or off for each organization. If it is off, each concept tool, `create_report` with kind `concept` and `create_container` with `carrier` answer `concepts_not_enabled`.

## Steps

1. Read the project. Call `get_project_context` with `projectId`. Read the parts, the programme and the readable pallets. If the member wants a new project, use `create_project`, `set_production_profile` and `create_box_part` as SKILL.md describes.
2. Store the planning data. Call `set_concept_planning` before the first concept. Pass the decision point, the unloading points, the one-way route distance and the truck size that the member gives. The concept checks and the truck load read these values. If the member gives a freight price or the dispatches, read the section "Freight price and dispatches".
3. Store the carrier. For each concept, select a container with `carrier` from `list_containers`, or call `create_container` with `carrier`. `update_container` and `copy_container` cannot set `carrier`.
4. Check the packing. Call `save_packaging_concept` with `dryRun: true`. Show `packing`, `loadUnit` and `effects` to the member. A dry run writes nothing.
5. Save the packing. If the member agrees, call `save_packaging_concept` with the same input and no `dryRun`. Keep `configId` of the answer.
6. Save the cost analysis. Call `save_concept_analysis` with that `configId`. Do this before the packing of the next concept. The next packing save archives the configuration. `save_concept_analysis` then refuses it with `configuration_not_active`.
7. Do steps 3 to 6 again for each concept.
8. Set the roles. Call `set_concept_comparison` with the role of each concept and `referenceConfigId`. The roles are `special_load_carrier`, `light_unit`, `light_unit_device` and `other`.
9. Read the comparison. Call `get_concept_comparison`. Give the member the headline and each sentence of `answer`. If a cost is open, name it, ask the member for the value and save that analysis again. Then show the columns and the rows. Give `comparisonUrl` to the member. It opens the decision page.
10. Create the report on request. If the member asks for a report, call `create_report` with kind `concept`.

## Freight price and dispatches

`set_concept_planning` stores the freight price and the dispatches of the project. Each new cost analysis of the project reads them.

1. Ask the member for the price, its currency and its source. Never convert the amount.
2. Call `set_concept_planning` with `dryRun: true`. A dry run writes nothing.
3. Show the member `freightPrice.text` and `dispatches.text`. If the answer holds `replacesFreightPrice`, name the price that the write replaces.
4. If `staleAnalyses` is above 0, tell the member how many analyses the write marks as stale.
5. If the member agrees, call `set_concept_planning` with the same input and no `dryRun`.

- `freightPrice.for` is `trip`, `km` or `pallet_place`. `trip` and `km` take `price`.
- `pallet_place` takes `placePrices`, 1 to 6 rows `{ fromPlaces, price }`. The first row starts at place 1, and each row starts higher. `wholeTruck` is the price of a whole truck for one trip or for each km.
- `fuelPercent`, `tollPercent` and `minimumCharge` are optional. Send them only if the member names them.
- `source` is required, for example "Offer of carrier A, 2026-12-01".
- All amounts of one call have one currency.
- `dispatches` takes `atLeastPerYear` or `longestGapProductiveDays`.
- No tool stores a price by weight or by loading metre, and no tool removes a price. Give the member `reviewUrl` for these cases.

## Values that the member gives

Never invent a fill quantity, a price, a tare, a stack factor, cycle days, a lift or the use of an item after the project. Ask the member for each value and its source. Pass the source with the value: `source` of a sourced value, `dataSheet` of a fill quantity, `sources` of a carrier, `loop.sources` of the cycle days and `evidence` of a programme cost. If the member does not know an optional value, leave its key out. Tell the member that the comparison then has no value for it.

- Fill quantity: `source: 'data_sheet'` needs the quantity and the data sheet `id`, `version` and `validFrom` date. `source: 'layout'` needs the levels, the slot pitch and the fixture allowance.
- Slots across the carrier: if the parts lie side by side across the carrier width, send `slotDirection: 'width'` in the layout. If the part must turn in its slot, send `partOrientation`.
- Costs of the packaging: ask the member for the washing, the maintenance, the disposal and the one-time cost of the carrier, the pallet and the lid. Send `washCostPerUnit` (one piece, each trip), `maintenanceCostPerUnit` (one piece in one year), `disposalCostPerUnit` (one piece) and `estimatedOneTimeTotal` (one total). A pallet has no wash cost. If the member says that a cost does not apply, send `"does_not_apply"` in its key.
- Costs of the programme: ask the member for the storage, the switching and the residual value. Send each one as a row of `programmeCosts`. If the member says that a cost does not apply, send one row `{ category, amount: "does_not_apply", evidence }` without `year`. Never send this value without the answer of the member.
- End of the project: for the carrier, the pallet, the lid and each device, ask the member if the item is made for this part or if the next project can use it. Send `afterProject` (`made_for_part` or `reusable`) with `afterProjectSource`. It changes no cost.
- Lifts by hand: for each station step, ask the member if a person lifts or carries an object, and the mass of one lift in kg. Send `manualLift`, and `liftMassKg` with its source only for a lift. Send `manualLift: false` only if the member says that the step has no lift.
- Load unit without a pallet: a `special_load_carrier` container, a container of the category `pallet-box` and a container with a fork entry are a load unit by themselves. The size, the tare and the stack factor come from the container record. Send `truckLoad` only for a value that the member wants to replace.
- Lid: a lid needs exactly one of `unitPrice` and `priceIncludedIn: 'pallet'`. Ask the member which one applies.
- Pallet: the load unit names a readable pallet by `palletId`. No tool creates a pallet. If the pallet has no price, send `bom.pallet.unitPrice`.
- Cycle days: `loop.cycleDays` needs each of the 13 stage keys. Send 0 for a stage without days. Do not send `totalCycleDays`.
- Prices: give each price as `{ amount, currency }` in the currency of its source. The server converts it to USD with the stored daily rate.
- Unloading points: each `unloadingPoint` of a fixed row or of a station point is a name that `set_concept_planning` stored.
- Programme costs: `year` is a calendar year of the production programme. A `residual` cost belongs to the last year.

## Read the answers

- Each number with an amount is in USD, in a key that ends with `Usd`. If you give such a number to the member, name USD. The website shows the currency of the organization, so its figures differ from the USD figures. `get_concept_comparison` also gives each amount as a text in `answerCurrency`: use that text.
- A concept check has the status `pass`, `fail` or `confirm`. A `confirm` status is not a pass. Give the member `reviewUrl` of `save_concept_analysis`. A member confirms the check in the "Concept checks" panel of the ROI page of the project.
- A failed check removes the equipment rows of the concept. `excludedDeviceRows` names them.
- `analysisState` of a column is `current`, `outdated`, `stale`, `missing` or `unreadable`. Name each state other than `current` to the member. `missing`: no analysis is saved. `unreadable`: an analysis is saved, but the server cannot read it, and the column has no cost. Do not tell the member that the concept has no analysis. If the concept is active, save the analysis again, or ask the member to save it. If the concept is archived, `save_concept_analysis` answers `configuration_not_active`, and its `nextStep` gives the sequence.
- `openCosts` names the costs without a value. `missingInputs` of `save_concept_analysis` names the input that closes each of them. Ask the member for these values. Then save the analysis again with a new `idempotencyKey`.
- `lifts` of `save_concept_analysis` gives the lifts and the lifted kg for one production day. If `recorded` is `false`, tell the member that the lifts are not recorded. Do not show 0. If `liftedMassKgPerDay` is absent, ask for the mass of each lift.
- Give the user the headline and each sentence of `answer`. If `state` is not `complete`, do not call a concept the cheapest: use the words of the headline and name the open costs.
- `decision` of a column holds the decision values. If a key is absent, tell the member that the value is not known. Do not show 0. `totalBound` says if `totalUsd` is `exact`, `at_least`, `at_most` or a `known_part`. If `bound` of `difference` is `none`, say that the open costs decide the difference.
- `answerCurrency` is the currency of each money text: `answer`, `texts` of a row, and `totalText`, `difference.text`, `firstYearPurchasesText` and `priceText` of a column. Give the member these texts and name `answerCurrency`. Do not mix them with the USD numbers.
- Show the figures of the answer as they are. Do not calculate a figure yourself, and do not explain how the server calculates a figure.

## Refusals

| Code | Action |
|---|---|
| `replacement_review_required` | Give `reviewUrl` to the member. Do not try the save again with other inputs. A member reviews the effects and saves the concept on the website. |
| `concept_method_unavailable` | Use a container with `carrier`. |
| `configuration_not_active` | Follow `nextStep`: save the packing again with a new `idempotencyKey`, then save the analysis with the new `configId`. |
| `project_inputs_locked` | Ask the member to set the planning data on the website. |
| `scope_missing` | Ask the member to connect again with the permission that `nextStep` names. |
| `concepts_not_enabled` | Tell the member that an OptiPacker system admin enables packaging concepts for the organization. Stop the concept flow. Do not try again until then. |
| `idempotency_conflict` | Use a new `idempotencyKey` for changed inputs. Use the same key only to retry the same input. |
| `exchange_rate_unavailable` | Ask the member for the price in USD. |
| `invalid_request` with the `field` `bom.carrier` | Follow `nextStep`, if present. If it says that the container record does not say if the container is returnable, do the step of `container_use_not_recorded` in [cost-gaps.md](cost-gaps.md). Then save the analysis again. |
| `invalid_request` | Read `field`. Ask the member for the correct value. |

## Example: three concepts

The example compares three concepts of one project. Replace each `<placeholder>` with a value of the member, and pass the source of each value.

| Concept | Name | Role |
|---|---|---|
| A | A: special load carrier | `special_load_carrier`, the reference |
| B | B: light unit, manual handling | `light_unit` |
| C | C: light unit with devices | `light_unit_device` |

Save the concepts in the order A, B, C. Save each analysis before the next packing.

Planning data. `distanceKm` is the one-way distance of the route.

```json
{ "projectId": "<projectId>", "decisionPoint": "new_derivative", "unloadingPoints": ["<unloading point>"], "route": { "distanceKm": "<one-way km>" } }
```

The `carrier` block of the steel rack of concept A in `create_container`.

```json
{ "containerType": "special_load_carrier", "carrierClass": "steel_rack", "owner": "<owner>", "purchaseModel": "<purchase model>", "stackFactorTruck": "<racks stacked in the truck>",
  "sources": { "carrierClass": "<source>", "owner": "<source>", "purchaseModel": "<source>", "stackFactorTruck": "<source>" } }
```

The packing of concept A, checked with a dry run.

```json
{ "projectId": "<projectId>", "idempotencyKey": "concept-a-packing", "modelId": "<modelId>", "containerId": "<steel rack containerId>", "dryRun": true,
  "fillQuantity": { "source": "data_sheet", "quantity": "<parts in one rack>",
    "dataSheet": { "id": "<data sheet id>", "version": "<version>", "validFrom": "<YYYY-MM-DD>" } } }
```

The analysis of concept A. Send each of the 13 stage keys of `loop.cycleDays`, with 0 for a stage without days.

```json
{ "projectId": "<projectId>", "configId": "<configId of concept A>", "idempotencyKey": "concept-a-analysis", "name": "A: special load carrier",
  "loop": {
    "cycleDays": { "supplierEmptiesInStock": 0, "supplierProduction": 0, "supplierDispatchWarehouse": 0, "supplierCleaningWashing": 0,
      "supplierSecurityBuffer": 0, "transportSupplierToCustomer": "<days>", "consignmentStock": 0, "customerIncomingWarehouse": 0,
      "customerProduction": "<days>", "customerEmptiesStock": 0, "customerCleaningWashing": 0, "customerSecurityBuffer": 0,
      "transportCustomerToSupplier": "<days>" },
    "sources": { "customerProduction": "<source>" } },
  "bom": { "carrier": { "unitPrice": { "amount": "<rack price>", "currency": "<currency>" },
    "washCostPerUnit": { "amount": "<cost of one wash>", "currency": "<currency>" }, "maintenanceCostPerUnit": { "amount": "<cost a year>", "currency": "<currency>" },
    "disposalCostPerUnit": { "amount": "<cost of one rack>", "currency": "<currency>" }, "estimatedOneTimeTotal": { "amount": "<total>", "currency": "<currency>" } } } }
```

The server takes the size, the tare and the stack factor of the rack from the container record. If the member gives other values for the truck, add `truckLoad` as in concept B.

The EPP box of concepts B and C uses `create_container` with `carrier` `{ "carrierClass": "epp" }` and no `containerType`. Ask the member for the data sheet of the box quantity. In this example the price of the unit includes the lid.

```json
{ "projectId": "<projectId>", "idempotencyKey": "concept-b-packing", "modelId": "<modelId>", "containerId": "<EPP box containerId>", "dryRun": true,
  "fillQuantity": { "source": "data_sheet", "quantity": "<parts in one box>",
    "dataSheet": { "id": "<data sheet id>", "version": "<version>", "validFrom": "<YYYY-MM-DD>" } },
  "loadUnit": { "palletId": "<pallet id from get_project_context>", "containerLayerLimit": "<box layers>",
    "lid": { "name": "<lid name>", "heightMm": "<height>", "massG": "<mass in g>", "priceIncludedIn": "pallet" } } }
```

The analysis of concept B has the `loop` of concept A. The pallet price is for one unit: the pallet, the boxes and the lid.

```json
{ "bom": { "carrier": { "priceIncludedIn": "pallet" }, "pallet": { "unitPrice": { "amount": "<unit price>", "currency": "<currency>" } },
    "lid": { "priceIncludedIn": "pallet" } },
  "truckLoad": { "floorPositions": { "value": "<floor positions>", "source": "<source>" },
    "stackInTruck": { "value": "<levels>", "source": "<source>" }, "unitTareG": { "value": "<tare in g>", "source": "<source>" } },
  "stationModel": { "points": [], "labourRatePerHour": { "price": { "amount": "<rate>", "currency": "<currency>" }, "source": "<source>" } } }
```

Concept C saves the packing of concept B again with a new `idempotencyKey`. The save archives the earlier concept. Its analysis adds one equipment row to `bom.fixedRows`, next to the carrier, pallet and lid rows of concept B.

```json
{ "bom": { "carrier": { "priceIncludedIn": "pallet" }, "pallet": { "unitPrice": { "amount": "<unit price>", "currency": "<currency>" } },
    "lid": { "priceIncludedIn": "pallet" },
    "fixedRows": [{ "kind": "equipment", "name": "Unloading device", "unitPrice": { "amount": "<device price>", "currency": "<currency>" }, "quantity": "<devices>",
      "stations": [{ "unloadingPoint": "<unloading point>", "role": "unpack", "stations": "<stations>" }],
      "deviceLimits": { "minLoopPositions": { "value": "<positions>", "source": "<source>" },
        "maxPricePerPosition": { "price": { "amount": "<price>", "currency": "<currency>" }, "source": "<source>" } } }] } }
```

The roles and the reference:

```json
{ "projectId": "<projectId>", "referenceConfigId": "<configId of A>",
  "roles": [{ "configId": "<configId of A>", "role": "special_load_carrier" }, { "configId": "<configId of B>", "role": "light_unit" },
    { "configId": "<configId of C>", "role": "light_unit_device" }] }
```

Then call `get_concept_comparison`. The decision page shows the same three concepts in the currency of the organization.
