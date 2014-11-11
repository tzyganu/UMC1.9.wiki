# Limitations
In theory you can create as many entities as you want in a module.  
But in practice that does not happen.  
You are limited by the request size and you can reach that relatively fast.  
As seen in [#55](https://github.com/tzyganu/UMC1.9/issues/55) that limit is reached when having 9 entities and a few attributes for each entity. Of course the number of entities can be different depending on the length of the filled in data and the number of attributes.
