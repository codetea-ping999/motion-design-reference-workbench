# 採用前の検証項目 / Acceptance checklist

- 同じ入力、同じ解像度・ブラウザで比較する。Before/after screenshots and measured frame timings.
- 1440/1280/390px、キー操作、reduced motion、ローカルオフライン。Preserve the active design tokens and existing behavior.
- Canvas editing: undo/redo, scale, transform, save/reopen, export bounds and accessible controls.
- UI transitions: preserve focus and state; measure p95 frame duration and memory; target 60fps only as an explicit goal, not a result.
- Video: verify duration, frame count, audio synchronization and visual continuity; GIF palette/transparency constraints.
- License, asset/font rights, dependency provenance, invisible Unicode, external requests, cost and permission review before any install.
- Keep original project and data untouched. Test in a separate copy; use synthetic fixtures first. Record unresolved cases rather than marking them passed.

## Evidence status
All fourteen catalog entries link to fixed commits. Source/document review only; no benchmark, installation, generated media or runtime verification performed.
