# Report Contents
Data | Pivot
-- | -- 
[Contents](#contents) | 
[Users](#Users) | [Users.CreatedTimeline](#UsersCreatedTimeline)
[Users.ShowUsers](#UsersShowUsers) |
[Roles](#Roles) | [Roles.CreatedTimeline](#RolesCreatedTimeline)
[Roles.Hierarchy](#RolesHierarchy) | 
[Roles.ShowRoles](#RolesShowRoles) |
[RoleMembers](#RoleMembers) | [RoleMembers.CreatedTimeline](#RoleMembersCreatedTimeline)
[RolesMembers.ShowGrants](#RolesMembersShowGrants) |
[Grants](#Grants) | [Grants.Type.Counts](#GrantsTypeCounts), [Grants.Type.Privilege](#GrantsTypePrivilege), [Grants.Role.Privilege](#GrantsRolePrivilege)
[Grants.Lst.\[ObjectType\]](#GrantsLstObjectType) |
[Grants.Tbl.\[ObjectType\]](#GrantsTblObjectType) |
[DB.\[DatabaseName\]](#DBDatabaseName) |

# Contents
This sheet provides quick access to the contents of this report and provides at-a-glance number of rows in each of the sheet's tables.

Column | Data Type | Purpose
-- | -- | -- 
Sheet Name | String | Name of the sheet in the report
Num Entities | Integer | Number of Entities in that sheet
Link | Hyperlink | Link to the sheet in the report

# Users
List of Users and their details.

Produced by running SHOW USERS (https://docs.snowflake.com/en/sql-reference/sql/show-users.html) and DESCRIBE USER (https://docs.snowflake.com/en/sql-reference/sql/desc-user.html) commands. 

Properties in UPPERCASE are documented in ALTER USER (https://docs.snowflake.com/en/sql-reference/sql/alter-user.html) command.

Column | Data Type | Purpose
-- | -- | -- 
NAME | String | Name of the user object
LOGIN_NAME | String | Login name of the user
Owner | String | Role that owns the user object
IsSSOEnabled | Boolean | Is user SSO enabled (no password)
IsObjectIdentifierSpecialCharacters | Boolean | Does user name include special characters that would cause it to need to be quoted
CreatedOn | Datetime | When user was created on, local time
CreatedOnUTC | Datetime | When user was created on, UTC time
FIRST_NAME | String | 
LAST_NAME | String | 
MIDDLE_NAME | String | 
DISPLAY_NAME | String | 
EMAIL | String | 
COMMENT | String | 
DEFAULT_ROLE | String | 
DEFAULT_NAMESPACE | String | 
DEFAULT_WAREHOUSE | String | 
DISABLED | Boolean | 
MUST_CHANGE_PASSWORD | Boolean | 
DAYS_TO_EXPIRY | Integer | 
MINS_TO_BYPASS_MFA | Integer | 
MINS_TO_BYPASS_NETWORK_POLICY | Integer | 
MINS_TO_UNLOCK | Integer | 
SNOWFLAKE_LOCK | String | 
SNOWFLAKE_SUPPORT | String | 
EXT_AUTHN_DUO | Boolean | 
EXT_AUTHN_UID | String | 
RSA_PUBLIC_KEY_FP | String | 
RSA_PUBLIC_KEY_2_FP | String | 
PASSWORD_LAST_SET_TIME | Datetime | 
PASSWORD_LAST_SET_TIMEUTC | Datetime | 

# Users.CreatedTimeline
Timeline of User creation.

This sheet uses data in Users sheet as source for pivot table, showing Counts of Roles created by Owners over time. 

Columns | Rows | Values | Filters
-- | -- | -- | --
Owner | | | 
&nbsp; | Years | | 
&nbsp; | Months | | 
&nbsp; | Days | | 
&nbsp; | Hours | | 
&nbsp; | CreatedOn | |
&nbsp; | | NumUsers (Count) | 
&nbsp; | | | DEFAULT_ROLE
&nbsp; | | | IsSSOEnabled

In this example, we are showing all users created over years by different Owner roles:

![](https://github.com/snowflakedb/snowgrantreport/blob/master/docs/Users/Users.CreatedTimeline.png?raw=true)
[Full Size](https://github.com/snowflakedb/snowgrantreport/blob/master/docs/Users/Users.CreatedTimeline.png?raw=true)

# Users.ShowUsers
List of Users that is a direct result of SHOW USERS command.

# Roles
List of Roles and their details.

# Roles.CreatedTimeline
Timeline of Role creation.

# Roles.Hierarchy
Hierarchy of Roles in tabular form.

# Roles.ShowRoles
List of Roles that is a direct result of SHOW ROLES command.

# RoleMembers
Members of Roles (other Roles and Users).

# RoleMembers.CreatedTimeline
Timeline of Role Member assignment/creation.

# RolesMembers.ShowGrants
List of Role Members that is a direct result of SHOW GRANTS OF command.

# Grants
List of Grants from SHOW GRANTS TO and SHOW GRANTS ON commands.

# Grants.Type.Counts
Pivot table of Grants showing Counts by Object Type/Object Name/Privilege/Granted To.

# Grants.Type.Privilege
Pivot of Grants showing Counts of Privileges by Object Name/Granted To.

# Grants.Role.Privilege
Pivot of Grants showing Counts of Privileges by Granted To/Object Type/Object Name.

# Grants.Lst.[ObjectType]
List of Grants for this specific Object Type. Identical to contents of [Grants](#grants).

# Grants.Tbl.[ObjectType]
Table of Grants for this specific Object Type, with Roles in the rows and Privileges in columns.

# DB.[DatabaseName]
Single screen view of all permissions in Database, including collapsable groups under each Schema, color-coding of permissions, and popups for long lists of permissions
