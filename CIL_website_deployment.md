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

///////////////////////////////////////////////////////


Restart apache http server


***
