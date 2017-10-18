![](https://raw.githubusercontent.com/hrivks/blob/master/WebDev%20Project%20UML.png)

### Description
Depicts the relationship between various uses and domain objects

**One to Many Relationships**
- 1 Tenancy has many Users
- 1 Tenancy has many Projects
- 1 Tenancy has many Templates
- 1 Tenancy has many Markdown Images
- 1 Project has many Markdowns

**Many to Many Relationships**
- Many Tenants can manage many Project Owners
- Many Project Owners can manage many users
- User can exist in many Projects ; Project can contain many users
- Markdown has many Markdown Images; Markdown image can exist in many Markdowns
- Template has many Markdown Images; Markdown image can exist in many Templates
- Project has many templates; Template can be used in many projects
