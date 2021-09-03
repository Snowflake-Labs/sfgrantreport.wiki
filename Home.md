# Snowflake Grant Report
Snowflake Role-based Access Control (RBAC) offers customers powerful tools to configure authorization to secure their systems, including ability to build a hierarchy of roles and assign mix of granular permissions for combined effective permissions. For more information, see [Overview of Access Control](https://docs.snowflake.com/en/user-guide/security-access-control-overview.html).

Snowflake Grant Report extracts Roles and Grants data from Snowflake and provides tabular and visual reports on the Role hierarchy and Grant assignments.

Articles:
* [Managing Snowflake Roles, Grants, and Privileges with the Snowflake Grant Report Tool](https://medium.com/snowflake/managing-snowflake-roles-grants-and-privileges-with-snowflake-grant-report-dd40cb752d5d)
* [Auditing Changes in Security Configuration with the Snowflake Grant Report Tool](https://medium.com/snowflake/auditing-changes-in-security-configuration-with-the-snowflake-grant-report-tool-aab3150fd670)

## Sample Reports
Take a look at examples from [Sample Reports](../blob/main/docs/ExampleReports/SnowGrantReport.ske.zip?raw=true).

## Visualizing Role Hierarchy
Visual representation of Role hierarchy and databases used by those Roles, with Roles color-coded to their type and location within the hierarchy, offering online graph visualization as well PNG, SVG and PDF versions.
![](../blob/main/docs/Hierarchy/ExampleRoleHierarchy.png?raw=true)

For more information, see [Role Hiearchy Reports](wiki/Role-Hierarchy-Reports).

## Tabular Report
All Grants for the TABLE Object Type:
![](../blob/main/docs/Grants/Grants.Tbl.TABLE.png?raw=true)

All Grants granted to specific Roles, filtered by Object Type, showing distinct Privileges on those Objects
![](../blob/main/docs/Grants/Grants.Type.Privilege.png?raw=true)

All Grants for Schema, Table and View object in a Database:
![](../blob/main/docs/Grants/DB.EXAMPLE.png?raw=true)

all Roles created over years and months by different Owner Roles:
![](../blob/main/docs/Roles/Roles.CreatedTimeline.png?raw=true)

For more information, see [Table Reports](wiki/Table-Reports).