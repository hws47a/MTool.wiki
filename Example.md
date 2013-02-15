How to create a module that store some text by code  
We will create VF_Text  
  
1. create a module  
`zf create mage-module VF/Text`  
  
2. create model / resource model / collection to work with data  
`zf create mage-table-entity VF/Text text/text text text`  
  
    `text/text` = model_namespace/model_path  
    next `text` = entity name  
    last `text` = table name  
  
3. create an installer to create a table with data  
`zf install mage-module VF/Text 0.1.0`  
  
4. add table creation sql to created installer file, it will be a table with primary key, text_code and text fields    
open `app/code/local/VF/Text/sql/vf_text_setup/mysql4-install-0.1.0.php`  
and add  
```php
$table = $installer->getConnection()  
    ->newTable($installer->getTable('text/text'))  
    ->addColumn(  
        'text_id', Varien_Db_Ddl_Table::TYPE_INTEGER, null, array(  
            'identity' => true,  
            'unsigned' => true,  
            'nullable' => false,  
            'primary' => true,  
        ), 'Text ID'  
    )  
    ->addColumn(  
        'text_code', Varien_Db_Ddl_Table::TYPE_VARCHAR, 255, array(), 'Text Code'  
    )  
    ->addColumn(  
        'text', Varien_Db_Ddl_Table::TYPE_TEXT, null, array(), 'Text'  
    );  
    
$installer->getConnection()->createTable($table);  
```
5. create a crud. This command will create a controller, grid blocks and edit form blocks    
`zf create mage-crud VF/Text admin/text text/text text/adminhtml_text`

6. add menu item to admin navigation  
    create this file `app/code/local/VF/Text/etc/adminhtml.xml` with  
```xml
<?xml version="1.0"?>
<config>
    <menu>
        <vf translate="title">
            <title>VF</title>
            <sort_order>85</sort_order>
            <children>
                <text translate="title">
                    <title>Text</title>
                    <sort_order>10</sort_order>
                    <action>adminhtml/text</action>
                </text>
            </children>
        </vf>
    </menu>
    <acl>
        <resources>
            <admin>
                <children>
                    <vf translate="title">
                        <title>VF</title>
                        <sort_order>85</sort_order>
                        <children>
                            <text translate="title">
                                <title>Text</title>
                                <sort_order>10</sort_order>
                            </text>
                        </children>
                    </vf>
                </children>
            </admin>
        </resources>
    </acl>
</config>
```

7. add layout to connect controller with grid and edit forms

   7.1. add link to layout file to config.xml to 'config' section:
    
   ```xml
    <adminhtml>
        <layout>
            <updates>
                <vf_text>
                    <file>vf_text.xml</file>
                </vf_text>
            </updates>
        </layout>
    </adminhtml>
   ```

   7.2. create layout file `app/design/adminhtml/default/default/vf_text.xml` with this data

   ```xml
   <?xml version="1.0"?>
   <layout>
    <adminhtml_text_index>
        <reference name="content">
            <block name="text" type="text/adminhtml_text" />
        </reference>
    </adminhtml_text_index>
    <adminhtml_text_grid>
        <remove name="root" />
        <block name="text.grid" type="text/adminhtml_text_grid" output="toHtml" />
    </adminhtml_text_grid>
    <adminhtml_text_edit>
        <reference name="content">
            <block name="text.edit" type="text/adminhtml_text_edit" />
        </reference>
    </adminhtml_text_edit>
   </layout>
   ```

8. add columns to grid and fields to edit form  

   8.1. add columns to grid in `app/code/local/VF/Text/Block/Adminhtml/Text/Grid.php` in `_prepareColumns()`      method before return statement add  
   ```php
        $this->addColumn('text_code', array(
            'header'    => $this->__('Code'),
            'type'      => 'text',
            'index'     => 'text_code'
        ));

        $this->addColumn('text', array(
            'header'    => $this->__('Text'),
            'type'      => 'text',
            'index'     => 'text'
        ));
   ```

   8.2. add field to edit form in `app/code/local/VF/Text/Block/Adminhtml/Text/Edit/Form.php` in `_prepareForm()` method after add fieldset statement add  
   ```php
        $fieldSet->addField('text_code', 'text', array(
            'label' => $this->__('Code'),
            'name' => 'text_code'
        ));

        $fieldSet->addField('text', 'textarea', array(
            'label' => $this->__('Text'),
            'name' => 'text'
        ));
   ```