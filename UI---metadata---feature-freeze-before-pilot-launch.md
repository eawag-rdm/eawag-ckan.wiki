### Decisions

1. All resource preview features and consequently also Datastore and Datapusher are disabled. While preview mostly works, there are cases where it doesn't. In those cases the resulting error messages would irritate new users. Also, for our purposes, resource-preview is eye-candy only.

2. Fields *Author(s)*, *Usage Contact*, *Rights*, *Citation* have been removed from the **resource**-metadata. Feedback indicates that such a second-level permission/person combo is confusing (and would lead to a quite complicated validation logic). We assume that rights/permissions/authors can be handled in nearly all cases on the package level. If that is not so it can be made so by putting the resource in question into a new package.

3. "none" has been added to the possible choices for Variables and Systems