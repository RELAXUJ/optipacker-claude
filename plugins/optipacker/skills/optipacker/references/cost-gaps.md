# Cost gaps before a run

An unknown cost lowers the precision of the result. An option with an unknown cost gets no comparable cost and no rank. Its known total leaves out the unknown cost, so the real cost is higher. If no option has complete costs, the outcome is unranked.

## Ask before the run

1. Before the first preparation, ask the member about these costs: one-time charges, washing, maintenance, disposal, handling, switching, residual value and logistics.
2. After each preparation, read `costGaps.unknown` to the member. Name the cost type and its item, for example "washing of the catalogue blister".
3. Explain `costGaps.effect` in plain words. For example: "Without the blister washing cost, OptiPacker cannot rank the options. The totals leave that cost out, so the real cost is higher."
4. Offer the ways of `closeWith` for each gap. Let the member choose.
5. If the member gives an amount or an exclusion, prepare again with it. Each preparation saves a new quote.
6. If the member accepts the gaps, run the quote. Tell the member that the result can stay unranked.

Never fill a value, a zero or an exclusion yourself. Never derive the cost of one piece from an annual total. An exclusion needs the member's reason.

## Ways to close a gap

| `closeWith` | Ask the member for | Input |
|---|---|---|
| `amount`, `overrides.costOptions.additionalCosts` | Handling, switching or residual value in USD for each calendar year, with evidence. | `category`, `year`, `amount` (`{value, unit: "usd"}`), `evidence`. Handling needs each programme year with parts. |
| `amount`, `overrides.materialAssumptions` | The cost of one piece for the named `field`: wash price for each wash, maintenance for each year, disposal for each discarded piece, or the annual replacement fraction. | One entry for each role (`sourceType`) with `values` and `evidence`. A catalogue blister and a supplied tray use the role `insert`. |
| `amount`, `website_project_logistics` | The project logistics settings. | No MCP input. The member enters them on the website. |
| `not_applicable`, `costScope` | A reason why the cost type does not apply. | `costScope.notApplicable` and `costScope.reason`. |
| `not_applicable`, `overrides.costOptions.coverage` | A reason why the cost does not apply. | An entry `{category, status: "not-applicable", evidence}`. Without `materialId`, it covers each item without a recorded or library value. With a value of `materialIds`, it covers that container only. |
| `accept_gap` | The member's acceptance. | No input. |

`overrides.materialAssumptions` replaces the default roles. Copy the `container` and `pallet` entries of `reviewBrief.materialAssumptions` into the array, then add the `insert` entry. Otherwise the container and pallet lose their library estimates, and the container loses its default washing cost.

## The washing cost of a container

The washing cost of a small plastic load carrier or Euro container comes from the cost defaults. The library holds no washing cost.

- The default has two values: the cost of one wash (`washCostPerWash`) and the number of trips between two washes (`washIntervalTrips`). The system default is EUR 0.50 for one wash and one wash for each 2 trips.
- Each value comes from the project, then from the organization, then from the system default. An organization without the one-way comparison gets the system default. A saved operating record of the organization for the same container comes before the default.
- Read `washDefault.evidence` in the `container` entry of `reviewBrief.materialAssumptions`. It names the level, both values and the source. Give it to the member and call it an estimate.
- To use a washing cost of the member for one run, enter `washCostPerUnit` in USD in the `values` of the `container` entry, with `evidence`. Ask the member how often the container is washed, and enter `washIntervalTrips`. Without `washIntervalTrips`, an entered cost applies to each trip.
- If the organization has the one-way comparison, the member can change the default on the website or with the cost default tools of [oneway-workflow.md](oneway-workflow.md). Prepare the proposal again after the change. A prepared quote keeps its values.
- `washDefault` is no input. The server replaces a copied value with the current default.
- If no exchange rate converts the default to USD, the washing is in `costGaps.unknown`. Ask the member for the cost of one wash in USD.
- Another returnable container, for example a plastic pallet box, has no default washing cost. Without a saved operating record, its washing is in `costGaps.unknown`.
- A saved proposal and a saved ROI analysis keep their washing values. A result that was saved before 2026-12-25 can hold another washing cost than a new run. Say so when you compare them.

## Read the forecast

- `estimates` lists the container and pallet costs that the run estimates. The washing comes from the cost defaults, and the other costs come from the operating library. Call them estimates.
- The same cost type can be an estimate for one item and unknown for another item. For example, the container washing is an estimate from the cost defaults and the blister washing is unknown. Name the item each time.
- `condition: returnable_blister`: the gap applies if the fitted catalogue blister is returnable.
- `condition: blister_with_unpriced_charge`: a catalogue tooling charge has no price. Only acceptance closes it. The website review names the charge.
- `condition: project_logistics_incomplete`: the run calculates logistics from the project logistics settings.
- `condition: container_without_price`: the container has no unit price in the library. Ask the member for the price and its source. An organization administrator can then call `copy_container`, which copies the container into the project with that price; prepare again with the returned `containerId`. Otherwise the member accepts the gap. Tell the member that the option of this container keeps an unknown purchase cost and gets no rank. A member can still adopt it on the website, without an ROI analysis. Never give a price yourself.
- `condition: pallet_without_price`: the pallet has no unit price in the library. The member can record the price of an organization pallet on the website. Then prepare again. Another way is a pallet with a price: prepare again with its `palletId`. Otherwise the member accepts the gap. Each option then keeps an unknown purchase cost and gets no rank. Never give a price yourself.
- `condition: container_use_not_recorded`: the container record does not say if the container is returnable. A container with a price can also have this gap. Ask an organization administrator to set Returnable to Yes or No in the container library. Then prepare again. Otherwise the member accepts the gap, and the option of this container gets no rank. Never derive the use from the name or the material.
- An annual total of washing, maintenance or disposal has no input in MCP or on the website. Ask for the cost of one piece, or for acceptance of the gap.
- `containersTooSmall` lists the selected containers that cannot hold the part. The run refuses them, so do not ask the member about their costs.
- The forecast holds no figure. The run can still find a gap that the quote inputs do not show.
