# Installing Clickthulu Fed

1. Download the clickthulufed repo into your target directory, either via git clone or zip file.
2. Create a MySQL/MariaDB database
3. Run ***php setup.php***
4. Configure your webserver to point to the **public/** directory for your new Clickthulu Instance
5. Report problems, ClickthuluFed is still in early beta


## Using Apache 2.4

Example VirtualHosts configuration:

```
<VirtualHost *:80>
    DocumentRoot /path/to/clickthulufed-main/public
    ServerName my.clickthulufed.server
    <Directory /path/to/clickthulufed-main/public>
        Require all granted
        Options +Indexes +FollowSymLinks
        AllowOverride All
        FallbackResource /index.php
    </Directory>
</VirtualHost>
```

## Using nginx
Example server configuration
```
server {
    listen 0.0.0.0:80;
    root /path/to/clickthulufed-main/public;
    location / {
        try_files $uri /index.php$is_args$args;
    }
    location ~ ^/index\.php(/|$) {
        include fastcgi_params;
        fastcgi_pass c4-php:9000;
        fastcgi_index index.php;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root/$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
        internal;
    }
    error_log /var/log/nginx/clickthulufed_error.log;
    access_log /var/log/nginx/clickthulufed_access.log;
}
```