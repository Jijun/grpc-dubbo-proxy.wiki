Start from Nginx 1.13.10, Nginx support grpc. So we can use Nginx to proxy gRPC. Please build nginx with  ngx_http_grpc_module and ngx_http_v2_module enabled.

`
upstream grpcservers {
	server 127.0.0.1:5051 fail_timeout=10 weight=1;
	server 127.0.0.1:5052 fail_timeout=10 weight=1;
	server 127.0.0.1:5053 fail_timeout=10 weight=1;
}

server {

	server_name grpc-dubbo.internal.example.com;
	listen 5050 http2;
	grpc_socket_keepalive on;

	location / {
		proxy_set_header accept-encoding gzip;
		grpc_pass grpc://grpcservers;
	}

	access_log /data/logs/nginx/grpc-dubbo.access.log full_log buffer=32k;
	error_log /data/logs/nginx/grpc-dubbo.error.log;
}
`