### **This is document is currently work in progress!**
### **The contents have NOT been verified for validity.**

***


## Git rights
Due to technical limitations it is only possible to grant rights to individuals or teams **on a repository level**. 

It is **not currently possible** to grant special rights to specific folders or files within a repository.

This is not specific to Github, most Git servers do not provide deeper granularity with ACLs. The reason for this is that Git has internally a limited concept of folder structure and contents. Filtering on a per-file-level can cause serious issues with certain advanced operations Git does internally. The resulting divergence between client that _did_ accept certain commits and servers that _did not_ will cause a nasty de-synchronisation.


## Modifying a repository without write access
If you only have read access and you desperately need to add code, here's what to do:

1. Fork the repository _on the Github webinterface_. (This will create a new repo named like username/projectname)

2. Work on the code, add/fix stuff.

3. Create a pull request _on the Github webinterface_. The maintainer of the project can then quickly review and merge your changes into the main repository.

## Users, Organizations, Teams
The Github Teams and Organizations may appear a bit unconventional at first. But once you've understood them, they're fairly simple. As an added bonus, they force the ACL system to stay simple and not become full of exceptions and special cases.

Here's how they work:

### Team (group)
* A Team is a group of users.

* A Team always belongs to **one** Organization.

* A Team has **one** permission type assigned to it. (Read Only, Read+Write, Read+Write+RepoAdmin)

* A Team is populated with Users by the Organization owners that the Team belongs to.

### User (account)
* A User is a user account. Each real life User has one account. Nothing fancy here.

* A User can have multiple repositories attached to him/her.

* A User is **not** associated with an Organization at all.

* A User can be in multiple teams (and therefore in multiple Organizations).

### Organization (account)
* An Organization can have multiple repositories attached to it.

* An Organization has one or more Users defined as "owner" for management purposes.

* An Organization can have multiple Teams

