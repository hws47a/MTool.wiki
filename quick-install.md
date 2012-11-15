# quick install  

## linux  
1. Install ZF:  
    For debian: `apt-get install zend-framework-bin`      

    For others:  
    [Download ZF version 1 (minimal package)](http://www.zend.com/community/downloads)      
    Extract ZF archive somewhere like /home/_username_/lib/ZendFramework  
    Create symbolic link to ZF: `sudo ln -s /home/_username_/lib/ZendFramework/bin/zf.sh /usr/local/bin/zf`  
    Make zf executable: `sudo chmod +x /usr/local/bin/zf`  

2. Execute `zf --help`  and ensure it works  
1. Download mage tool `git clone git://github.com/dankocherga/MTool.git /home/_username_/lib/MTool`  
1. Use `zf --setup config-file` command to create ~/.zf.ini  
1. inside:      
    Past into php.include_path - /home/_username_/lib/MTool  
    Add basicloader.classes.1 = "MtoolManifest"  
1. Execute `zf info mtool` to ensure it’s working  
1. Browse to the magento project root and then execute tool commands  

## windows
1. Download ZF  
1. Extract library path of ZF archive somewhere like C:\\WebServer\\home\\library  
1. Add "C:\\webserver\\usr\\local\\php5" to the Windows PATH environment variable
1. Try to execute `php -v` to ensure it works
1. Extract zf.bat and zf.php from ZF archive to "C:\\webserver\\usr\\local\\php5" path
1. Add "C:\\WebServer\\home\\library" to php.ini include_path directive
1. Execute `zf --help` and ensure it works  
1. Download mage tool archive  
1. Extract it to the library directory "C:\\WebServer\\home\\library\\MTool"  
1. On this step lib directory will contain ZendFramework and MTool  
1. Use `zf --setup config-file` command  
1. Paste the following line to the created file:  
         `basicloader.classes.1 = "MtoolManifest"`
1. Execute `zf info mtool` to ensure it’s working  
1. Browse to the magento project root and then execute tool commands  

## Mac OS 10.6 XAMPP 1.7.3 (maybe other versions of OSX and XAMPP too)  
1. Download ZF (minimal package)  
1. Extract ZF archive somewhere like /Users/username/lib/ZendFramework  
1. Create symbolic link to ZF: `sudo ln -s /Users/username/lib/ZendFramework/bin/zf.sh /usr/local/bin/zf`  
1. Execute `zf`  and ensure it works  
1. Download mage tool archive and extract it to the library directory /Users/username/lib/MTool OR clone this repo to the /Users/username/lib folder using [Github for Mac](http://mac.github.com/)
1. On this step lib directory will contain ZendFramework and MTool  
1. Under the home directory create file .zf.ini (`touch ~/.zf.ini`)  
1. Paste the following 2 lines inside:  
         php.include_path=".:/Users/username/lib/MTool:/Users/username/lib/ZendFramework/library:/usr/bin/pear"
         basicloader.classes.1 = "MtoolManifest"
1. Execute `zf info mtool` to ensure it’s working  
1. Browse to the magento project root and then execute tool commands  