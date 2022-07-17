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