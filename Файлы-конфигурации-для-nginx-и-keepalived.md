Конфиг для nginx:

{upstream site-iis.ru {
        server 192.168.70.145:80;
        server 192.168.70.146:80;
        server 192.168.70.147:80 backup;
}

server {

        listen 80;
        server_name site-iis.ru;

        access_log /var/log/nginx/site-iis-access.log;
        error_log /var/log/nginx/site-iis-error.log;

        location / {
          proxy_pass http://site-iis.ru;
          proxy_next_upstream_tries 3;
          proxy_next_upstream error timeout http_500 http_503;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_http_version 1.1;
        }
}
}