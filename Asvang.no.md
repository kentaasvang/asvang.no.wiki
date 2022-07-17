# Set up Nginx for asvang.no

1. Create file `/etc/nginx/sites-available/asvang.no` and paste content in file:
```
server {
        listen 80;
        listen [::]:80;

        root /var/www/asvang.no/html;
        index index.html;

        server_name asvang.no www.asvang.no;

        location / {
                try_files $uri $uri/ =404;
        }
}
```
2. create symlink of _asvang.no_ to _/etc/nginx/sites-enabled_ with `sudo ln -snf /etc/nginx/sites-available/asvang.no /etc/nginx-sites-enabled/asvang.no`
3. run `sudo nginx -t` to verify syntax
4. run `sudo systemctl restart nginx` to load new configuration
5. If `index.html` exists in root-folder it should be served in browser when visiting **www.asvang.no**

# Filesystem

```

/etc
'--/nginx
'  '--/sites-available
'  '  '--/asvang.no
'  '--/sites-enabled
'     '--/symlink -> /etc/nginx/sites-available/asvang.no  
/var
'--/www
   '--/asvang.no
      '--/html
         '--/index.html
```

# Basic Firewall with ufw

Log onto server terminal and follow steps

1. Check available apps run
```
$ sudo ufw app list
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
$
```
2. Allow apps we need (We need nginx and openSSH)
```
$ sudo ufw allow "Nginx Full"
Rules updated
Rules updated (v6)
$ sudo ufw allow "OpenSSH"
Rules updated
Rules updated (v6)
$
```
It's a good idea to restrict access in firewall as much as possible. We don't have LetsEncrypt configured yet so we need both HTTP and HTTPS atm. 

3. Enable ufw
```
$ sudo ufw enable
``` 
4. Check access and status
```
$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
Nginx HTTPS                ALLOW       Anywhere
Nginx HTTP                 ALLOW       Anywhere
Nginx Full                 ALLOW       Anywhere
OpenSSH                    ALLOW       Anywhere
Nginx HTTPS (v6)           ALLOW       Anywhere (v6)
Nginx HTTP (v6)            ALLOW       Anywhere (v6)
Nginx Full (v6)            ALLOW       Anywhere (v6)
OpenSSH (v6)               ALLOW       Anywhere (v6)

```