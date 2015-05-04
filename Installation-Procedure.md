# Warning
The following installation instructions are not production-ready, please ensure proper security configurations before setting this up in a production environment. Dynamictivity is not responsible for any loss due to negligence, security is your responsibility and is not covered in the scope of this documentation.

## Install/Configure Web Server, Database and Control Panel Front-End
1. Install WPN-XM [http://wpn-xm.org/](http://wpn-xm.org/)
   - Use default settings (C:\server)
   - Create your database: hecpanel
   - Import the hse.ql into your new database: _C:\server\www\hecpanel\app\Config\Schema\hse.sql_
   - Add the code in **Appendix A** to the primary server declaration in NGINX config _C:\server\bin\nginx\conf_ above the block that opens with `location ~ \.php$ {`
2. Install Steam [http://store.steampowered.com/](http://store.steampowered.com/)
3. Install Space Engineers [http://store.steampowered.com/app/244850/](http://store.steampowered.com/app/244850/)
4. Install HEcPanel
   - Download HEcPanel [https://github.com/Dynamictivity/hecpanel](https://github.com/Dynamictivity/hecpanel)
   - Extract to _C:\server\www\hecpanel_
   - Copy _C:\server\www\hecpanel\app\tmp-skel_ to _C:\server\www\hecpanel\app\tmp_
   - Copy _C:\server\www\hecpanel\app\Config\database.php.default_ to _C:\server\www\hecpanel\app\Config\database.php_ See **Appendix B** for a basic example.
     - Use this guide to setup the database configuration: http://book.cakephp.org/2.0/en/development/configuration.html
   - Copy _C:\server\www\hecpanel\app\Config\email.php.default_ to _C:\server\www\hecpanel\app\Config\email.php_
     - Use this guide to setup the email configuration: http://book.cakephp.org/2.0/en/core-utility-libraries/email.html#configuration
   - Copy _C:\server\www\hecpanel\app\Config\hecpanelconfig.php.default_ to _C:\server\www\hecpanel\app\Config\hecpanelconfig.php_
     - Adjust the values in hecpanelconfig.php to your liking.

### Appendix A
		location ~* \.(eot|otf|ttf|woff)$ {
			add_header Access-Control-Allow-Origin *;
		}
		
		location ~ /hecpanel/css/(?<filename>.+)$ {
			rewrite ^ /hecpanel/app/webroot/css/$filename last;
		}
				
		location ~ /hecpanel/img/(?<filename>.+)$ {
			rewrite ^ /hecpanel/app/webroot/img/$filename last;
		}
				
		location ~ /hecpanel/fonts/(?<filename>.+)$ {
			rewrite ^ /hecpanel/app/webroot/fonts/$filename last;
		}
				
		location ~ /hecpanel/js/(?<filename>.+)$ {
			rewrite ^ /hecpanel/app/webroot/js/$filename last;
		}

		location /hecpanel {
			index index.php;
			try_files $uri $uri/ /hecpanel/app/webroot/index.php?$args;
		}

### Appendix B
	public $default = array(
		'datasource' => 'Database/Mysql',
		'persistent' => false,
		'host' => 'localhost',
		'login' => 'root',
		'password' => '',
		'database' => 'hecpanel',
		'prefix' => '',
		//'encoding' => 'utf8',
	);

## Setup Application Skeleton and Folders
1. Create a new folder _C:\INSTANCES_
2. Create a new folder _C:\INSTANCES\DEV_INSTANCES_
3. Create a new folder _C:\INSTANCES\DEV_INSTANCES_BACKUP_
4. Create a new folder _C:\INSTANCES\LIBS_
5. Create a new folder _C:\INSTANCES\LIBS\DEV_
6. Copy the contents of _C:\server\www\hecpanel\app\Config\SKEL_ to _C:\INSTANCES\LIBS\DEV_

## Setup Cron-Job

## Test Installation