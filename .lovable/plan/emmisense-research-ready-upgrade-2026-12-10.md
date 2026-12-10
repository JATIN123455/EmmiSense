# EmmiSense research-ready upgrade

## Goal
Upgrade the existing EmmiSense application in place, keeping its current visual identity and clearly separating verified measurements, model predictions, user assumptions, and unavailable information.

## Build
1. **Forecast and explainability connection**
   - Add one configurable forecasting-service URL and typed health, model-information, prediction, and SHAP responses in the existing service layer.
   - Stop presenting generated chart points and fabricated SHAP rankings as real results. Show explicit sample labels only where sample values remain, and clear unavailable, loading, stale, and service-error states otherwise.
   - Keep forecast metrics empty until the connected model reports actual evaluation results.
2. **Data and model transparency**
   - Add a dedicated page for dataset, preprocessing, split, model-version, training-date, and held-out metrics.
   - Render unknown fields as “Not yet recorded”; include the limited-history/generalization caveat without inventing dataset details.
3. **Provenance-aware emissions**
   - Add an emission-factor library with source, version, geographic coverage, effective dates, review state, and notes. Do not seed unsourced official factors; user-entered factors remain identified as unverified assumptions.
   - Update calculator/scenario views to show activity inputs, units, factor provenance, formulas, conversions, assumptions, and warnings; keep avoided emissions separate from purchased-electricity accounting.
4. **Saved scenarios and reports**
   - Replace session-only history with persistent, owner-isolated Cloud records, retaining inputs, outputs, and factor/model snapshots used at calculation time.
   - Add authenticated save/view/edit-or-duplicate/delete, filtering, comparison, and downloadable PDF reports generated from saved records; unavailable forecast, SHAP, CCTS, or PAT sections stay explicitly unavailable.
5. **Regulatory decision support**
   - Add separate CCTS Compliance Gap and BEE Sector Benchmarking pages. They must refuse calculations unless applicable official targets/benchmarks, effective periods, compatible boundaries, and source records are present; do not infer eligibility or certificate quantities.
6. **Navigation, documentation, and checks**
   - Add the new pages to desktop/mobile navigation and give each content page its own title, description, Open Graph title/description, and social-card type metadata.
   - Update project setup notes and add focused tests for the deterministic emissions calculations and data-unavailable safeguards.

## Technical approach
- Preserve the existing TanStack Start, React Query, shadcn, Recharts, and `src/services/api.ts` data boundary.
- Use the existing Cloud client with owner-scoped row-level policies for persistent records; never expose privileged credentials in browser code.
- Keep source/configuration values editable and versioned, and do not claim a model, factor, target, benchmark, or PDF is real unless it is backed by the corresponding connected data.

## Waiting on user-supplied evidence
- The model files/preprocessing bundle or working API URL are needed before real forecasts, metrics, and SHAP explanations can be verified; the app will show honest unavailable states meanwhile.
- Dataset identity/statistics and official factor, CCTS, and PAT source documents are not present in the project; those values will remain “Not yet recorded” or unavailable until supplied or verifiable from official sources.
