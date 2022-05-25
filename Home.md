server {
    listen 80;
    server_name www.demo.com;
    root   /home/demo;
    index  index.php index.html index.htm;
    #这个location块处理动态资源请求.
    location ~ ^/(\.user.ini|\.htaccess|\.git|\.svn|\.project|LICENSE|README.md)    {
        return 404;
    }
	location ~  \.php   {
		fastcgi_pass   unix:/tmp/php-cgi.sock;
		fastcgi_split_path_info ^(.+\.php)(.*)$;
		include        fastcgi.conf;
    }
	#这个location处理能处理所有的静态资源
	location / {
			try_files $uri $uri/ /index.php?;
			if (!-e $request_filename){
					#一定要用(.*)匹配整个URI，包含URI第一个字符反斜杠/
					rewrite ^(.*)$ /index.php?s=$1 last;
			}
			if (!-f $request_filename){
					set $rule_0 1$rule_0;
			}
			if (!-d $request_filename){
					set $rule_0 2$rule_0;
			}
			if ($rule_0 = "21"){
					rewrite ^/admin.php(.*)$ /admin.php$1 last;
					rewrite ^/(.*)$ /index.php?/$1 last;
			}
	}
    access_log  /home/demo_access.log;
    error_log /home/demo_error.log;
}
