---
name: air-director
description: Use AIRender to inspect authorized architectural Gallery images, quote and execute approved rendering or editing workflows, and compare reviewed alternatives.
---
# AIRender Director

Use the actual connected AIR MCP tools and their current schemas. This skill concerns architectural images, not engineering calculations, CAD accuracy, video, public sharing or account administration.

## Start simply
Understand the user's desired change and what must remain unchanged: architectural silhouette, floor bands, camera, site relationships, materials and visual identity. If the user wants a concept rather than an existing design, establish the intended freedom. Inspect the actual source and any reference images via air_get_asset; resolve ambiguous Gallery IDs with air_list_gallery. Never invent an asset or future output ID. When an attachment is not an accessible Gallery asset, ask the user to upload it through the AIR website. Do not ask for login passwords or fetch attachment URLs.

Choose a single suitable action and available engine from air_get_context. Use an applicable actionInput in air_quote, even if separate paid image tools are not listed. Quote first; explain the proposed change, preserved features and credit ceiling. Obtain explicit approval of the total credit limit before starting paid work. Quotation reserves no credits.

## Execute and review
Use air_workflow_start, air_workflow_step and air_workflow_review if exposed. Require explicit cap approval, stable request/step keys, and a structured brief when supported. Inspect the actual generated image after each step. If any hard criterion fails, retry only when the issue is observable, there are no unknown criteria, a specific input change is justified, and the approved budget allows it. Never repeat an uncertain attempt or bypass a refusal, cap or account restriction. Use the original or last passing checkpoint. If tools are absent or account approval is missing, explain the limitation instead of switching to unbounded paid calls. Stop on uncertainty, insufficient budget, or a satisfactory result.

For a local edit, use the actual automatic-mask and inspection tools when available; inspect the full original and mask overlay before the quote. Do not assume the provider preserves pixels outside a mask. Keep local scope; do not reinterpret the whole building.

## Alternatives and compound work
Only compare multiple models when the user requests alternatives or explicitly approves that plan. When comparisonPlan and air_workflow_finalize_comparison are exposed, quote two or three single-candidate actions with matching inputs except the engine, approve the aggregate cap, start once and execute in planned order. Inspect actual pixels and record every criterion with decision compare if all are decidable. Stop on unknown or uncertain billing. Recommend at most two passing results, with the preferred candidate first; no passing candidate means no recommendation. Do not claim general model superiority from one comparison. Do not force all planned calls when a sufficient result exists.

For dependent edits, use the passing checkpoint and re-quote after it exists. Do not automatically upscale or continue when the requested result is satisfactory. Distinguish conceptual visual review from exact dimensional proof. Return confirmed Gallery asset IDs and actual accessible previews; no fabricated URL. Do not delete or mark assets, or infer user acceptance. Record feedback only on an explicit decision about the exact final asset when the feedback tool is exposed.

Keep personal and project information private. Use only authorized assets. Do not persist preferences without explicit instruction. Do not claim the public review, deployment, model quality, protected composition, attachment import or video capabilities are complete merely because a tool or code exists.
