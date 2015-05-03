The following installation instructions are not production-ready, please ensure proper security configurations before setting this up in a production environment. Dynamictivity is not responsible for any loss due to negligence, security is your responsibility and is not covered in the scope of this documentation.

1. Install WPN-XM [http://wpn-xm.org/](http://wpn-xm.org/)
   - Use default settings (C:\server)
   - Create your database: hecpanel
   - Import the hse.ql into your new database: _C:\server\www\hecpanel\app\Config\Schema\hse.sql_
2. Install Steam [http://store.steampowered.com/](http://store.steampowered.com/)
3. Install Space Engineers [http://store.steampowered.com/app/244850/](http://store.steampowered.com/app/244850/)
4. Install HEcPanel
   - Download HEcPanel [https://github.com/Dynamictivity/hecpanel](https://github.com/Dynamictivity/hecpanel)
   - Extract to _C:\server\www\hecpanel_
   - Copy _C:\server\www\hecpanel\app\tmp-skel_ to _C:\server\www\hecpanel\app\tmp_
   - Copy _C:\server\www\hecpanel\app\Config\database.php.default_ to _C:\server\www\hecpanel\app\Config\database.php_
     - Use this guide to setup the database configuration: http://book.cakephp.org/2.0/en/development/configuration.html
   - Copy _C:\server\www\hecpanel\app\Config\email.php.default_ to _C:\server\www\hecpanel\app\Config\email.php_
     - Use this guide to setup the email configuration: http://book.cakephp.org/2.0/en/core-utility-libraries/email.html#configuration
   - Copy _C:\server\www\hecpanel\app\Config\hecpanelconfig.php.default_ to _C:\server\www\hecpanel\app\Config\hecpanelconfig.php_
     - Adjust the values in hecpanelconfig.php to your liking.