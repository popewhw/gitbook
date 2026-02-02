# EMQX配置

## Nginx转发WSS到EMQX的WS

配置实例如下：

```
server {
		listen 						443 ssl;
		server_name 				www.himedico.cn localhost 127.0.0.1; #用户服务器的域名
		ssl_certificate 			../cert/scs1683175099898_www.himedico.cn_server.crt;
		ssl_certificate_key 		../cert/scs1683175099898_www.himedico.cn_server.key;
		ssl_session_timeout 		5m;
		ssl_protocols				TLSv1 TLSv1.1 TLSv1.2;
		ssl_ciphers					ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;
		ssl_prefer_server_ciphers	on;
		
		gzip on;
		gzip_disable "msie6"; 
		gzip_vary on; 
		gzip_proxied any;
		gzip_comp_level 5; #压缩级别
		gzip_buffers 16 8k;
		#gzip_http_version 1.1;
		gzip_min_length 100; #不压缩临界值
		gzip_types text/plain application/javascript application/x-javascript text/css application/xml text/javascript application/x-httpd-php image/jpeg image/gif image/png;
		
		add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Credentials' 'true';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
		
		location /mqtt {
			# EMQX的WS
			proxy_pass http://192.168.0.117:15305/mqtt;

			proxy_http_version 1.1;
			proxy_set_header Upgrade $http_upgrade;
			proxy_set_header Connection "upgrade";
			proxy_set_header X-real-ip $remote_addr;
			proxy_set_header X-Forwarded-For $remote_addr;
		}


	}
```

