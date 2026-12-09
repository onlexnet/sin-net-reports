# Proposal

## Why

The collapsed customer authorization section does not indicate whether it contains any entries. Showing the number of hidden entries lets operators assess its contents without expanding it.

## What Changes

- Show `Autoryzacje Klienta (N)` when the customer authorization section is collapsed.
- Count both standard and extended entries assigned to the customer group, excluding SinNet entries.
- Display `(0)` for an empty collapsed section and derive the count from current form contents, including unsaved additions and removals.
- Keep the expanded heading, SinNet heading, existing styling, and collapse interactions unchanged.

## Capabilities

### New Capabilities

- `customer-authorizations`: Add collapsed-section count requirements. This reuses the capability path in the existing `split-customer-authorization-groups` change; no main capability spec has been published yet.

### Modified Capabilities

None.

## Impact

- Frontend: `app_time/src/app/customer/CustomerView.tsx` and its existing `CustomerView.test.tsx` tests.
- No API, persistence, generated types, dependency, or authorization-policy changes.
- The collapsed toggle's accessible name gains the count; tests selecting its exact old name must be adjusted.
