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

## Setup Application Skeleton and Folders
1. Create a new folder `C:\INSTANCES`
2. Create a new folder `C:\INSTANCES\DEV_INSTANCES`
3. Create a new folder `C:\INSTANCES\DEV_INSTANCES_BACKUP`
4. Create a new folder `C:\INSTANCES\LIBS`
5. Create a new folder `C:\INSTANCES\LIBS\DEV`
6. Copy the contents of `C:\server\www\hecpanel\app\Config\SKEL` to `C:\INSTANCES\LIBS\DEV`

## Setup Cron-Job
1. Open up `C:\server\www\hecpanel\app\Console\cake.php` and uncomment this line: `//ini_set('include_path', $root . PATH_SEPARATOR . 'C:' . DS . 'server' . DS . 'www' . DS . 'hecpanel' . DS . 'lib' . PATH_SEPARATOR . ini_get('include_path'));`
2. Proceed to `C:\INSTANCES\LIBS\DEV\SERVER_SCRIPTS` on the command-line and execute `cron.bat` Compare your results with **Appendix C**

## Configure Host Server
1. Log-in to `http://localhost/hecpanel/admin/instances/host_servers` using the following username/password: `hecadmin/hecadmin`
2. Proceed to "Instances -> Host Servers" and click on "Add New"
3. From a command prompt on the host system, type the following to retrieve your "Servername": `hostname`
4. Input that hostname into the "Servername" field in the form.
5. Input `localhost` into the form for "Hostname".
6. From a command prompt on the host system, type the following to retrieve your "IP Address": `ipconfig`
7. Input the "IPv4 Address" address in to the "IP Address" field of the form.
8. Input `0` into the form field for "Instance Limit Override".
9. Click on "Submit"

## Test Installation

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

### Appendix C
		Welcome to CakePHP v2.6.4 Console
		---------------------------------------------------------------
		App : app
		Path: C:\server\www\hecpanel\app\
		---------------------------------------------------------------
		Notice Error: Undefined index: HostServer in [C:\server\www\hecpanel\app\Plugin\
		Instances\Console\Command\SeServerShell.php, line 123]

		\app\Plugin\Instances\Console\Command\SeServerShell.php (line 388)
		########## DEBUG ##########
		array(
				(int) 0 => 'Get queued commands:',
				(int) 1 => array()
		)
		###########################
		\app\Plugin\Instances\Console\Command\SeServerShell.php (line 388)
		########## DEBUG ##########
		array(
				(int) 0 => 'Execute commands:',
				(int) 1 => array()
		)
		###########################
		\app\Plugin\Instances\Console\Command\SeServerShell.php (line 388)
		########## DEBUG ##########
		array(
				(int) 0 => 'Mark commands as executed:',
				(int) 1 => array()
		)
		###########################
		Notice Error: Undefined index: HostServer in [C:\server\www\hecpanel\app\Plugin\
		Instances\Console\Command\SeServerShell.php, line 166]

		\app\Plugin\Instances\Console\Command\SeServerShell.php (line 388)
		########## DEBUG ##########
		array(
				(int) 0 => 'Disable non-recurring commands:',
				(int) 1 => array()
		)
		###########################
		\app\Plugin\Instances\Console\Command\SeServerShell.php (line 388)
		########## DEBUG ##########
		array(
				(int) 0 => 'Cron completed.'
		)
		###########################


		C:\INSTANCES\LIBS\DEV\SERVER_SCRIPTS>