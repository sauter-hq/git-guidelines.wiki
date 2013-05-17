### **This is document is currently work in progress!**
### **The contents have NOT been verified for validity.**

***


## Git rights
Due to technical limitations it is only possible to grant rights to individuals or teams **on a repository level**. 

It is **not currently possible** to grant special rights to specific folders or files within a repository.

This is not specific to Github, most Git servers do not provide deeper granularity with ACLs. The reason for this is that Git has internally a limited concept of folder structure and contents. Filtering on a per-file-level can cause serious issues with certain advanced git operations git does internally. The resulting divergence between client that did accept certain commits and servers that did not will cause a nasty de-synchronisation.


## Modifying a repository without write access
If you only have read access and you desperately need to add code, here's what to do:

1. Fork the repository _on the Github webinterface_. (This will create a new repo named like username/projectname)

2. Work on the code, add/fix stuff.

3. Create a pull request _on the Github webinterface_. The maintainer of the project can then quickly review and merge your changes into the main repository.

## Teams (think of them as groups)

