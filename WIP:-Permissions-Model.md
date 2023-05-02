## User Permissions
Permissions are the granular(atomic) level of actions(Example: create, view, delete, etc.) that can be performed on some entity/module(Example: Field Report, DREF, etc.).

Various modules and possible permissions are drafted below. These need to be discussed further.

### 1. DREF
  - View / Export
  - Create
  - Update
  - Publish
  - Approve

### 2. 3W
  - Create
  - Update
  - Delete

## Entity/Module Visibilities
These define who can view the entity. For example: one of the DREFs could only viewed by the members of IFRC National Society of Nepal.
  - **IFRC**: Only top tier IFRC members can view.
  - **IFRC National Society**: Only IFRC national society members for a particular country or above can view.
  - **Authenticated**: Only authenticated users or above can view.
  - **Any(Public)**: Anyone can view.