We basically manage branches following GitFlow rules.

- Accumulate changes in the develop branch until the next version is released.
- Always create an issue when adding changes to the develop branch.
- Create a branch corresponding to the issue from the develop branch.
    - Naming is flexible.
    - Generally, `feature_***` is fine.
- Create a release branch once a significant amount of changes have been accumulated in the develop branch.
- Merge develop into main and create a tag when releasing.