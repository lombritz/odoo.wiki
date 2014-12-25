### Setup Nginx as proxy for Odoo on Ubuntu server 14.04 LTS

#### Install Nginx
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install nginx

#### Setup Nginx

1. Generate RSA key
    sudo openssl genrsa -des3 -passout pass:odoo -out server.temp.key 2048
2. Generate SSL certificate
    sudo openssl req -new -passin pass:odoo -key server.key -out server.csr
    sudo mv server.key server.temp.key
3. What's this?
    sudo openssl rsa -in server.temp.key -out server.key
    sudo rm server.temp.key
    sudo openssl req -new -key server.key -out server.csr
    sudo openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt

4. Add web site configuration to Nginx
    sudo vi /etc/nginx/sites-available/odoo.com

Next the contents of the file:
<pre>
-------------------Beginning of odoo.com file-------------------------------
server {
    listen      10.0.1.43:443 default;
    server_name 10.0.1.43;

    access_log  /var/log/nginx/oddo.access.log;
    error_log   /var/log/nginx/oddo.error.log;

    ssl on;
    ssl_certificate     /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;
    keepalive_timeout   60;

    ssl_ciphers             HIGH:!ADH:!MD5;
    ssl_protocols           SSLv3 TLSv1;
    ssl_prefer_server_ciphers on;


    location / {
        proxy_pass  http://127.0.0.1:8069;
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;

        proxy_buffer_size 128k;
        proxy_buffers 16 64k;
        proxy_redirect off;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        # proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        # proxy_set_header X-Forwarded-Proto https;
    }

    location ~* /web/static/ {
        proxy_buffering off;
        proxy_pass http://127.0.0.1:8069;
    }
}

# This allows for someone to go to http and get redirected to https automatically
server {
    listen      10.0.1.43:80;
    server_name 10.0.1.43;

    add_header Strict-Transport-Security max-age=2592000;
    rewrite ^/.*$ https://$host$request_uri? permanent;
}
# This allows for someone who may have bookmarked the url with the 8069 port and redirects them to https automatically
server {
    listen      10.0.1.43:8069;
    server_name 10.0.1.43;

    add_header Strict-Transport-Security max-age=2592000;
    rewrite ^/.*$ https://$host$request_uri? permanent;

}
-------------------End of odoo.com file-------------------------------
</pre>

5. Link the configuration file from available directory to enabled directory:
    sudo ln -s /etc/nginx/sites-available/odoo.com /etc/nginx/sites-enabled/odoo.com

6 Edit `sudo vi /etc/odoo/odoo-server.conf` file and set **xmlrpc_interface = 127.0.0.1**.

7. Reboot both services Odoo and Nginx:
    sudo /etc/init.d/odoo-server restart
    sudo /etc/init.d/nginx restart

Source: <http://www.nkr1ptd.com/2014/11/using-nginx-with-odoo-version-8-on.html>