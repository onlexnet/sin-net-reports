# Tasks

The optional design artifact is deliberately omitted: this is a local presentation change with no new architecture, dependencies, data model, or migration. Use the existing form state and toggle, without adding separately synchronized count state. Preserve the existing trailing colon and styling.

## 1. Collapsed heading and regression coverage

- [x] 1.1 In `app_time/src/app/customer/CustomerView.tsx`, derive the customer-group total from both `model.Autoryzacje` and `model.AutoryzacjeEx` and append `(N)` only to the collapsed customer heading. Update exact-name toggle selectors in `CustomerView.test.tsx` and add focused assertions for mixed formats/groups and an empty customer group, including one with SinNet entries. Verify with `cd app_time && CI=true npm test -- --watchAll=false --runInBand --runTestsByPath src/app/customer/CustomerView.test.tsx`.
- [x] 1.2 Extend the same test file to cover unsaved additions and removals of both formats followed by collapse, and verify the updated count, expanded label without a count, accessible toggle name/state, and preservation of edits through mouse and keyboard toggling. Run the same focused test command and confirm the existing customer-form regression tests still pass.

## Workflow follow-up

- Review and archive the change when implementation and verification are complete.
- This change adds requirements at the existing `customer-authorizations` capability path; preserve the separate grouping requirements from `split-customer-authorization-groups` when syncing or archiving either change.
