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
```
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
`zf create mage-crud VF/Text admin/text text/text`

6. add layout to connect controller with grid and edit forms  
???

7. add columns to grid and fields to edit form  
???