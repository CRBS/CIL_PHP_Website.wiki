## Deployment

cd $YOUR_GIT_FOLDER

git clone https://github.com/slash-segmentation/CIL_PHP_Website.git

cd /var/www

rm -rf html

mkdir html

mv $YOUR_GIT_FOLDER/CIL_PHP_Website/CIL/* ./html

Edit  /var/www/html/application/config/config.php

//////////////////////////////////////////////////////

Set $config['base_url'] = 'http://YOUR_HOST_NAME';

Set $config['video_folder'] = '/var/www/html/videos';

Set $config['homepage_settings'] = "https://cilia.crbs.ucsd.edu/CIL_RS/index.php/rest/website_settings/homepage";

Set $config['apiDocPrefix'] = "https://cilia.crbs.ucsd.edu/CIL_RS/index.php/rest/documents/";

Set $config['advanced_search'] = "https://cilia.crbs.ucsd.edu/CIL_RS/index.php/rest/advanced_document_search";

///////////////////////////////////////////////////////


Restart apache http server


***

## Apache configuration

If your machine is not a puppetized machine like flagella, you need to put a directory block in your httpd.conf:
```
<Directory "C:\Users\Willy\Documents\apache\Apache24\CIL_PHP_Website\CIL_PHP_Website\CIL">
    DirectoryIndex index.html
    #
    # Possible values for the Options directive are "None", "All",
    # or any combination of:
    #   Indexes Includes FollowSymLinks SymLinksifOwnerMatch ExecCGI MultiViews
    #
    # Note that "MultiViews" must be named *explicitly* --- "Options All"
    # doesn't give it to you.
    #
    # The Options directive is both complicated and important.  Please see
    # http://httpd.apache.org/docs/2.4/mod/core.html#options
    # for more information.
    #
    Options Indexes FollowSymLinks

    #
    # AllowOverride controls what directives may be placed in .htaccess files.
    # It can be "All", "None", or any combination of the keywords:
    #   AllowOverride FileInfo AuthConfig Limit
    #
    AllowOverride None
    #AllowOverride All

    #
    # Controls who can get stuff from this server.
    #
    Require all granted
    
    RedirectMatch ^/$ /home
    #
    # Willy: Rewrite for escaping index.php
    #
      RewriteEngine On
      RewriteBase /
      
      # Protect application and system files from being viewed when the index.php is missing
      RewriteCond $1 ^(application|system|private|logs)
      
      # Rewrite to index.php/access_denied/URL
      RewriteRule ^(.*)$ index.php/access_denied/$1 [PT,L]
      
      # Allow these directories and files to be displayed directly:
      RewriteCond $1 ^(index\.php|index\.html|robots\.txt|favicon\.ico|public|assets|css|js|resources|Knowledge_Space_files|img|static|pic|pix|swf|assets|videos|template|old_cil|fonts|display_images)
      
      # No rewriting
      RewriteRule ^(.*)$ - [PT,L]
      
      # Rewrite to index.php/URL
      RewriteRule ^(.*)$ index.php/$1 [PT,L]
</Directory>
```