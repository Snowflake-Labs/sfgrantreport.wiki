# Snowflake Grant Report
Snowflake Role-based Access Control (RBAC) offers customers powerful tools to configure authorization to secure their systems, including ability to build a hierarchy of roles and assign mix of granular permissions for combined effective permissions. For more information, see [Overview of Access Control](https://docs.snowflake.com/en/user-guide/security-access-control-overview.html).

Snowflake Grant Report extracts Roles and Grants data from Snowflake and provides tabular and visual reports on the Role hierarchy and Grant assignments.

## Sample Reports
Take a look at examples from [Snowflake Knowledge Exchange](../blob/master/docs/ExampleReports/SnowGrantReport.ske.zip?raw=true).

## Visualizing Role Hierarchy
Visual representation of Role hierarchy and databases used by those Roles, with Roles color-coded to their type and location within the hierarchy, offering online graph visualization as well PNG, SVG and PDF versions.
![](../blob/master/docs/Hierarchy/ExampleRoleHierarchy.png?raw=true)

For more information, see [Role Hiearchy Reports](wiki/Role-Hierarchy-Reports).

## Tabular Report
All Grants for the TABLE Object Type:
![](../blob/master/docs/Grants/Grants.Tbl.TABLE.png?raw=true)

All Grants granted to specific Roles, filtered by Object Type, showing distinct Privileges on those Objects
![](../blob/master/docs/Grants/Grants.Type.Privilege.png?raw=true)

all Roles created over years and months by different Owner Roles:
![](../blob/master/docs/Roles/Roles.CreatedTimeline.png?raw=true)

For more information, see [Table Reports](wiki/Table-Reports).