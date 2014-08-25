# Delete module

To delete a module from the UMC grid you need to go to `var/modulecreator/package`.  
Delete the xml file with the same name as your module `[Namespace]_[Module].xml`.  
This will make the module not appear in the grid.  
If you want to delete any trace of the module delete the following files also:  

`var/modulecreator/[Namespace]_[Module].tgz`  
`var/modulecreator/package/[Namespace]_[Module]/`.