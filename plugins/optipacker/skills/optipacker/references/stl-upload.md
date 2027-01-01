# STL and STEP attachment transfer

This flow needs `models:write`, file/code tools with access to the attachment and outbound HTTPS access to the returned storage URL. If transfer is unavailable, use the OptiPacker website upload and resume from the saved part ID.

| File | Largest size | Length unit |
|---|---|---|
| `.stl` | 4 MiB | The file holds no unit. Ask for `sourceLengthUnit`. |
| `.stp`, `.step` | 16 MiB | The file holds its unit. Omit `sourceLengthUnit`. |

Prefer the STEP file if the member attaches both files of one part. Upload one file for each part.

1. Resolve the project and get the intended part name. Ask for the measured weight in g. For an STL file, also ask for the source units (`mm`, `cm`, `m` or `in`). No file gives the material, the measured mass or the part price.
2. Call `list_materials` for the project, optionally with a material search and `measuredWeightG`. Show relevant returned material names, IDs and recorded prices. Follow `nextCursor` as `afterId` when more options are needed. Ask the member to choose one. If the required material is absent, use the website to add it before importing.
3. Require a cost choice. Offer **Enter part price** (amount and currency) or **Use raw-material estimate** (show the returned USD amount and explain that manufacturing is excluded). The member must accept the estimate. A missing estimate requires a manual price. An explicit zero is valid; missing is not zero. Only USD or the organization's currency with an available supported rate can be converted. For another currency ask for a USD amount.
4. Run `python scripts/upload_stl.py inspect /absolute/path/part.step` from this skill folder. The script takes `.stl`, `.stp` and `.step`. It reports `originalFileName`, `byteLength` and `sha256`.
5. Call `prepare_stl_upload` with those file facts, `projectId`, `name`, `measuredWeightG`, `sourceLengthUnit` for an STL file only, the chosen `materialId` and `materialRevision`, `partCost`, and `idempotencyKey`. Manual cost uses `{ "source": "manual", "value": 2.5, "unit": "usd" }`. An accepted estimate uses `{ "source": "estimated", "acceptedUsdValue": <returned amount> }`. Refresh material choices when the server reports stale evidence. Use the runtime schema for geometry limits.
6. If the response says `awaiting_upload`, save its JSON to a private temporary ticket file and run `python scripts/upload_stl.py upload /absolute/path/part.step --ticket /absolute/path/ticket.json`. The helper PUTs the original bytes using the returned headers. Keep the signed URL out of chat and repositories. Delete the ticket after transfer.
7. Call `complete_stl_upload` with `projectId` and `uploadId`. For a STEP file this call can take up to one minute. If preparation already says `completed`, proceed directly to this call. If a PUT response is uncertain, try completion before starting another upload.
8. Check the returned mesh preparation status. If unavailable, report the saved part and retry completion; do not claim a visible mesh or start packing from an unprepared import. Show dimensions, measured weight, material, cost with its source, volume and retained checksum. Use the final `modelId` and revision in `prepare_proposal` with the selected containers.

The server verifies file identity and geometry, retains the STL, and prepares the mesh through the same source pipeline as website uploads. Material selection does not replace measured mass.

The server converts a STEP file to an STL mesh in millimetres, as the website does. The part keeps the mesh and the name of the STEP file. It does not keep the STEP file. The answer then holds `stepConversion` with `originalFileName`, `solidCount` and `lengthUnit`. If it holds `stepConversion.notice`, the file has more than one body and the bodies became one part. Tell the member. If the bodies are different parts, ask for one file for each part.

The import removes exact duplicate faces. The answer then holds `repair.duplicateFacesRemoved`. Tell the member the count. The removal changes no surface, so the size and the volume stay. If the mesh fails the topology check but has positive bounds and a positive volume, the server saves the part with `geometryNotice` (`reason`, `topologyReason`, `effect`). Tell the member the reason and the effect: column stacking is not available, but box-grid packing and planar nesting stay available. `topologyReason` names the first fault that the check finds. `non-manifold-boundary` means that an edge has more than two faces. `inconsistent-winding` means that two faces run the same way along an edge. `self-intersection` means that faces cut through each other. Do not ask for a new export only to get column stacking, if the member uses box-grid packing or nesting.

If `complete_stl_upload` answers `invalid_request` with `field: "geometry"`, the server refused the file. It refuses a file that does not decode, a mesh without a positive volume, a changed file or a cancelled check. It also refuses a STEP file without a solid body and a STEP file that is too large to convert. Tell the member the `message` and follow `nextStep`. A repaired file needs a new `prepare_stl_upload` call with a new idempotency key. For an expired reservation use a new idempotency key. Reuse an upload ID after an uncertain completion response to avoid duplicate parts.

If cleanup has removed the reservation after a completed import, discover the saved part in `get_project_context` before starting another import.
