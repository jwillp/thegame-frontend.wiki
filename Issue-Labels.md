Common issue labels


## Type
Used to indicate the different types of issues
- ```Type: Feature``` - Indicates that this issue is for a completely new feature
- ```Type: Enhancement``` - Indicates that this issue is an enhancement for an already existing feature
- ```Type: Bug``` - Indicates that an issue is bug
- ```Type: Documentation``` - Indicates that an issue is about improving documentation
- ```Type Suggestion``` - Indicates that this issue is for discussing a specific subject

## Environment
Used to indicate the environment of the issue (dev, prod, test)
- `Env: Dev` - Indicates that an issue must be performed for the dev env
- `Env: Test` - Indicates that an issue must be performed for the test env
- `Env: Prod`- Indicates that an issue must be performed for the prod env
- `Env: All` - Indicates that an issue must be performed for all envs.

## Experience
Indicates that this issue or issue affects users' comprehension, or overall enjoyment of the product. Can include for example
UX Bugs or copy writing
- `UX: Design`- Indicates that the issue  or issue is concerning the graphical design of the product
- `UX: Copy`- Indicates that the issue or issue is concerning the copy writing of the product
- `UX: General` - Indicates that the issue or issue concerns the general user experience of a part of the product

### Status

- `Status: Not Started` - When an issue has not been started yet
- `Status: In Progress` - When an issue is currently in progress
- `Status: Pending` - When an issue is pending, waiting for someone else to complete something
- `Status: On Hold` - When an issue is stopped for an indefinite time,
- `Status: Review needed` - When an issue is awaiting code review approval.
- `Status: Abandonned` - When an issue is considered abandoned. (It is also necessary to close the issue)

All tasks that are not `Type: Suggestion` must have a priority. Be careful not to put Critical and High anywhere.

### Priority
All issues that are not `Type: Suggestion` must have a priority. Be careful not to put `Critical` and `High` everywhere. Make a good analysis of the impact that the lack of the issue would cause in the application and associate an appropriate priority.
- `Priority: Critical`
- `Priority: High`
- `Priority: Medium`
- `Priority: Low`