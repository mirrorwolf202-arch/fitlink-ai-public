# Verification policy

Scope: selected Roborock US accessories, recorded manufacturer listing evidence; no live physical fit testing. FitLink AI is independent of the manufacturer.

| Status | Meaning | Recommended agent action |
| --- | --- | --- |
| compatible | Current qualifying positive manufacturer evidence for model and region | Report evidence and scope; do not authorize purchase. |
| incompatible | Current qualifying explicit negative manufacturer evidence | Report incompatibility and evidence. |
| unknown | Missing, stale or unresolved qualifying evidence | Request more information; hold purchase. |
| conflicting | Qualifying positive and negative evidence disagree | Hold purchase and resolve conflict. |

Current evidence grades: 1 and 2 are qualifying recorded manufacturer evidence (product or collection scope); lower numeric grade is preferred by the engine. Grade 0 indicates no selected qualifying evidence. Grade 2 in the documented example represents a manufacturer product listing. These are internal grades, not independent certification.

The pilot uses a 90-day evidence review policy, not a manufacturer guarantee. Review status can be `current`, `recheck_required` or `pending_or_missing`. A model absent from a list is not by itself explicit negative evidence. Do not transfer US evidence to another region without supporting records.

Internal group IDs and supported listing URLs are not retail SKUs. Actual SKU/MPN/GTIN validation remains incomplete. A positive compatibility verdict does not establish that an arbitrary seller listing is the same item. `purchase_authorized` is always false in this pilot. A client must enforce its own purchasing controls; FitLink does not block external checkout.
