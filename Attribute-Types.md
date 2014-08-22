# Attribute Types
For each entity you can choose from the following list of attribute types:  

* **Text**
  * **Decimal** - Will add a simple text input. Attributes with this attribute type can behave as name. The table field or attribute will have the `decimal(12,4)` type.
  * **Int** - Will add a simple text input. Attributes with this attribute type can behave as name. The table field or attribute will have the `int(11)` type.
  * **Text** - Will add a simple text input. Attributes with this attribute type can behave as name. The table field or attribute will have the `varchar(255)` type.
  * **Textarea** - Will add a simple text input. Attributes with this attribute type can not behave as name. The table field or attribute will have the `varchar(255)` type. For textarea attributes you have WYSIWYG support if you enable it.
* **Dropdown**
  * **Country** - Will add a dropdown with all the available countries magento has. The table column or attribute will have the type `varchar(2)` and it will store the [country ISO2 code](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements).
  * **Dropdown** - Will add a dropdown. The options of the dropdown depend on the later configuration. See the [Entity Attributes](entity-attributes) page for more details. The column or attribute type is in most of the cases `int(11)` but in case you use a product/category/customer attribute as source it will take that attribute type.
  * **Multiselect** - Will add a multiselect. The options of the dropdown depend on the later configuration. See the [Entity Attributes](entity-attributes) page for more details. The column or attribute type will be `varchar(255)`.

