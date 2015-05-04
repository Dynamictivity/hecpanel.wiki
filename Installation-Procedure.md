# Warning
The following installation instructions are not production-ready, please ensure proper security configurations before setting this up in a production environment. Dynamictivity is not responsible for any loss due to negligence, security is your responsibility and is not covered in the scope of this documentation.

## Install/Configure Web Server, Database and Control Panel Front-End
1. Install WPN-XM [http://wpn-xm.org/](http://wpn-xm.org/)
   - Use default settings (C:\server)
   - Create your database: hecpanel
   - Import the hse.ql into your new database: `C:\server\www\hecpanel\app\Config\Schema\hse.sql`
   - Add the code in **Appendix A** to the primary server declaration in NGINX config `C:\server\bin\nginx\conf` above the block that opens with `location ~ \.php$ {`
2. Install Steam [http://store.steampowered.com/](http://store.steampowered.com/)
3. Install Space Engineers [http://store.steampowered.com/app/244850/](http://store.steampowered.com/app/244850/)
4. Install HEcPanel
   - Download HEcPanel [https://github.com/Dynamictivity/hecpanel](https://github.com/Dynamictivity/hecpanel)
   - Extract to `C:\server\www\hecpanel`
   - Copy `C:\server\www\hecpanel\app\tmp-skel` to `C:\server\www\hecpanel\app\tmp`
   - Copy `C:\server\www\hecpanel\app\Config\database.php.default` to `C:\server\www\hecpanel\app\Config\database.php` See **Appendix B** for a basic example.
     - Use this guide to setup the database configuration: http://book.cakephp.org/2.0/en/development/configuration.html
   - Copy `C:\server\www\hecpanel\app\Config\email.php.default` to `C:\server\www\hecpanel\app\Config\email.php`
     - Use this guide to setup the email configuration: http://book.cakephp.org/2.0/en/core-utility-libraries/email.html#configuration
   - Copy `C:\server\www\hecpanel\app\Config\hecpanelconfig.php.default` to `C:\server\www\hecpanel\app\Config\hecpanelconfig.php`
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
1. Create a new folder `C:\INSTANCES`
2. Create a new folder `C:\INSTANCES\DEV_INSTANCES`
3. Create a new folder `C:\INSTANCES\DEV_INSTANCES_BACKUP`
4. Create a new folder `C:\INSTANCES\LIBS`
5. Create a new folder `C:\INSTANCES\LIBS\DEV`
6. Copy the contents of `C:\server\www\hecpanel\app\Config\SKEL` to `C:\INSTANCES\LIBS\DEV`

## Setup Cron-Job
1. Open up `C:\server\www\hecpanel\app\Console\cake.php` and uncomment this line: `//ini_set('include_path', $root . PATH_SEPARATOR . 'C:' . DS . 'server' . DS . 'www' . DS . 'hecpanel' . DS . 'lib' . PATH_SEPARATOR . ini_get('include_path'));`
## Test Installation