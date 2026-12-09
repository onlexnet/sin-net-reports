# customer-authorizations Specification

## Purpose

Manage customer credentials in separate SinNet and customer authorization groups while preserving existing credential features, data, and change metadata.

## Requirements

### Requirement: Collapsed customer authorization count

The collapsed customer authorization heading SHALL display `Autoryzacje Klienta (N)`, where N is the total number of standard and extended authorizations assigned to the customer group. The count SHALL exclude SinNet entries and SHALL display zero for an empty customer group.

#### Scenario: Mixed formats and groups

- **GIVEN** a customer has two standard and one extended customer authorizations, plus authorizations assigned to SinNet
- **WHEN** the customer authorization section is collapsed
- **THEN** its heading displays `Autoryzacje Klienta (3)`
- **AND** SinNet authorizations do not contribute to the count

#### Scenario: Empty customer group

- **GIVEN** a customer has no customer-group authorizations, whether or not SinNet authorizations exist
- **WHEN** the customer authorization section is collapsed
- **THEN** its heading displays `Autoryzacje Klienta (0)`

### Requirement: Count reflects current form contents

The collapsed count SHALL reflect the current customer authorization entries, including unsaved additions and removals of either credential format.

#### Scenario: Add entries before saving

- **GIVEN** the customer group is empty
- **WHEN** a user expands the section, adds one standard and one extended customer authorization, and collapses it without saving
- **THEN** its heading displays `Autoryzacje Klienta (2)`

#### Scenario: Remove entries before saving

- **GIVEN** the customer group contains one standard and one extended authorization
- **WHEN** a user expands the section, removes both entries, and collapses it without saving
- **THEN** its heading displays `Autoryzacje Klienta (0)`

### Requirement: Count preserves existing section interactions

The count SHALL appear only while the customer section is collapsed and SHALL be included in the toggle's accessible name. The expanded heading, SinNet heading, existing visual styling, mouse and keyboard toggling, and preservation of unsaved edits SHALL remain unchanged.

#### Scenario: Expand and collapse with an accessible count

- **GIVEN** the collapsed customer section contains three entries
- **WHEN** a user expands it using the toggle
- **THEN** the heading returns to its existing label without a count
- **AND** the entries become visible and the toggle exposes its expanded state
- **WHEN** the user collapses it with the keyboard
- **THEN** the entries are hidden and the visible heading and accessible toggle name include `(3)`
- **AND** the toggle exposes its collapsed state
- **AND** unsaved edits are preserved
- **AND** the SinNet heading and its visibility are unchanged
