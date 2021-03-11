# Report File
To look at role hierarchy, look at `SFGrantReport.<prefix>.<connectionname>.<timestamp of report generation>.html` file. 

The file contains list of all the roles and links to their visual representation in:
* SVG - viewable in browser and embeddable in charting programs
* PNG - image for browsers and suitable for embedding in documents
* PDF - viewable as document and printable
* Online - viewable and editable in online GraphViz editor

![](../blob/master/docs/Hierarchy/ListOfRoles.png?raw=true)
[Full Size](../blob/master/docs/Hierarchy/ListOfRoles.png?raw=true)

An example hierarchy graph looks like this, incorporating:
* All Roles related to the Role being displayed, both Granted To and Granted On and including all direct ancestors and descendants
* All Databases being used by to all Roles being displayed
* Legend explaining colors of the Roles being displayed

![](../blob/master/docs/Hierarchy/ExampleRoleHierarchy.png?raw=true)
[Full Size](../blob/master/docs/Hierarchy/ExampleRoleHierarchy.png?raw=true)

# Role Types
[Role Types](Table-Reports#Role-Type) are color coded in the visual legend:

![](../blob/master/docs/Hierarchy/RoleTypeLegend.png?raw=true)
[Full Size](../blob/master/docs/Hierarchy/RoleTypeLegend.png?raw=true)

Type | Color
-- | --
[BuiltIn](Table-Reports#builtin) | lightgray
[SCIM](Table-Reports#scim) | beige
[RoleManagement](Table-Reports#rolemanagement) | wheat
[Access](Table-Reports#access-and-accessnotundersysadmin) | lightblue
[AccessNotUnderSysadmin](Table-Reports#access-and-accessnotundersysadmin) | azure
[Functional](Table-Reports#functional-and-functionalnotundersysadmin) | orchid
[FunctionalNotUnderSysadmin](Table-Reports#functional-and-functionalnotundersysadmin) | plum
[NotUnderSysadmin](Table-Reports#notundersysadmin) | orange

# SVG

# PNG

# PDF

# GraphViz