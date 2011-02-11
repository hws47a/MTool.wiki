# Config
## How to use configs
~/.mtool.ini example:  


          projects.1.path = '/home/vsushkov/www/mage13'
          projects.1.author = 'Valentin Sushkov <vsushkov@oggettoweb.com>'
          projects.1.copyright_company = 'Oggetto Web ltd (http://oggettoweb.com)'
          projects.1.license_path = '/hoem/vsushkov/mylicensefile'
          projects.2.path = '/var/www/temp'
          projects.2.author = 'Cool Developer <vsushkov@oggettoweb.com>'
          projects.2.copyright_company = 'Oggetto Web 33 ltd (http://oggettoweb.com)'


if no license path specified then default license will be used (the same as in the magento CE)  
example of licensefile:  

          @license http://opensource.org/licenses/osl-3.0.php  Open Software License (OSL 3.0)  
          This source file is subject to the Open Software License (OSL 3.0)  
          that is bundled with this package in the file LICENSE.txt.  
          It is also available through the world-wide-web at this URL:  
          http://opensource.org/licenses/osl-3.0.php  

