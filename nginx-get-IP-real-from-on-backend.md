## real-IP-address header & get real-ip on the backend ##

frontend ip - 172.16.1.1/24 (address can be White IP-address also)

backend ip - 172.16.2.1/24 (address can be White IP-address also)

**Frontend Nginx settings**

* /etc/nginx/proxy_params


```
#!c
          proxy_set_header Host $http_host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
```


* /etc/nginx/sites-enabled/bla-bla.com.conf


```
#!c
          server {
              listen      80;
              server_name bla-bla.com;
          
              location / {
           
              #black magic!
              include proxy_params;
              #endof_back magic

              proxy_pass http://172.16.2.1$request_uri;
              }
          }
```


**Backend Nginx settings:**

* /etc/nginx/sites-enabled/bla-bla.com.conf


```
#!c
          server {
              listen      80;
              server_name bla-bla.com;

              #black magic!
              set_real_ip_from 172.16.1.1;
              #endof_black magic

              #headers for test settings
              #add_header X-Test $http_x_real_ip"_";
              #add_header X-Test1 $remote_addr"_";
              #add_header X-Test2 $proxy_add_x_forwarded_for"_";  #all IP from proxy-chain
              #uncomment directives "add_header" if you want test & send request to bla-bla.com for check headers

              access_log /var/log/nginx/bla-bla.com/access.log;
              error_log  /var/log/nginx/bla-bla.com/error.log;             

              index index.html;
              root /var/www/bla-bla.com-site-dir/;
              location / {
                 try_files $uri $uri/ 404.html;
              }
          }
```