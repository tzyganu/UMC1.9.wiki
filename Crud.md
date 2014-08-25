# Backend CRUD
After installing the module you will see the following menu. It is under the CMS main menu because I told it to be there.  

<img src="http://i.imgur.com/lwXeAhu.png" alt="menu" />

For the Author entity there is only one menu item, but for Article And Sections there are 3.  
1 for managing the entities, 1 for managing the entity attributes (because they are EAV) and one for managing comments.  

You can even restrict access to some admins from the user roles.  
<img src="http://i.imgur.com/RAw27yi.png" alt="acl" />  

The grid is a magento usual grid with filters and all.  
It has an export capability and a mass action select from where you can bulk delete entities or change the status:

<img src="http://i.imgur.com/B5TULTJ.png" alt="grid" />

The add/edit form also looks as usual.  
Because the entity allows frontend listing and url rewrites you will see an url key field. If left empty it will be filled in automatically based on the name.  

<img src="http://i.imgur.com/Mi4guEh.png" alt="add-edit" />

For the Section entity, you will see similar screen to the category CRUD because it's a tree entity:

<img src="http://i.imgur.com/XkkpiRV.png" alt="section-edit" />

You will be able to select the associated articles to that section:  
<img src="http://i.imgur.com/IWxYhJn.png" alt="section-articles" />

You can choose to select associated products.  
<img src="http://i.imgur.com/ccNwEjv.png" alt="section products" />

...and with the categories

<img src="http://i.imgur.com/iGTaD2K.png" alt="section categories" />

The relation with products and categories work the other way around also.  
If you edit a product or a category you will see the related entities (articles and sections in this example) in a separate tab.  

<img src="http://i.imgur.com/fJwORIj.png" alt="category" />
***

<img src="http://i.imgur.com/kSTQf8g.png" alt="product" /> 

When adding an article, because the author is a parent entity of the article you will see a dropdown with all the available authors to select for your article:

<img src="http://i.imgur.com/hV8z09R.png" alt="article-author" />

If you choose to make your entities searchable in the backend you can use the global search to look for them:

<img src="http://i.imgur.com/u8Hpbjj.png" alt="global search" />