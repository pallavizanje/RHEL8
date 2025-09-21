Got it 👍 — you’re asking specifically about the Apache HTTPD (httpd) configuration when migrating your Spring Boot app from RHEL7+Java8 to RHEL8+Java21.

This usually means your Spring Boot app will still run on an internal port (e.g., 8080), and Apache will act as a reverse proxy (or load balancer if clustered).

Here’s what you should configure:

sudo dnf install httpd mod_ssl
sudo dnf install mod_proxy_html mod_proxy_http

Enable them (RHEL8 usually has them):

sudo sed -i 's/^#\(LoadModule proxy_module modules\/mod_proxy.so\)/\1/' /etc/httpd/conf.modules.d/00-proxy.conf
sudo sed -i 's/^#\(LoadModule proxy_http_module modules\/mod_proxy_http.so\)/\1/' /etc/httpd/conf.modules.d/00-proxy.conf

Edit (or create) /etc/httpd/conf.d/myapp.conf:

<VirtualHost *:80>
    ServerName myapp.example.com

    # Ensure Apache forwards requests to Spring Boot app running on 8080
    ProxyPreserveHost On
    ProxyRequests Off
    ProxyPass / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/

    # Optional: increase timeouts for long-running APIs
    ProxyTimeout 300
    ProxyBadHeader Ignore

    # Logging
    ErrorLog /var/log/httpd/myapp_error.log
    CustomLog /var/log/httpd/myapp_access.log combined
</VirtualHost>


(Optional) Enable HTTPS with SSL

If you want SSL termination at Apache (recommended), add to /etc/httpd/conf.d/myapp-ssl.conf:

<VirtualHost *:443>
    ServerName myapp.example.com

    SSLEngine on
    SSLCertificateFile /etc/pki/tls/certs/myapp.crt
    SSLCertificateKeyFile /etc/pki/tls/private/myapp.key
    SSLCertificateChainFile /etc/pki/tls/certs/ca-bundle.crt

    ProxyPreserveHost On
    ProxyRequests Off
    ProxyPass / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/

    ErrorLog /var/log/httpd/myapp_ssl_error.log
    CustomLog /var/log/httpd/myapp_ssl_access.log combined
</VirtualHost>

SELinux + Firewall Settings (RHEL8)

# Allow Apache to connect to backend ports (like 8080)
sudo setsebool -P httpd_can_network_connect 1

# Open firewall ports for HTTP/HTTPS
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd

So in your case, instead of just a plain reverse proxy, you’re making cURL API calls with certificates → meaning your Spring Boot app (or Apache in front of it) needs to handle mutual TLS (mTLS).


curl -v --cert client.crt --key client.key --cacert ca.crt https://myapp.example.com/api/hello

--cert client.crt → your client certificate

--key client.key → private key for client cert

--cacert ca.crt → CA root cert (used to verify server’s cert)

This means:

Server (Spring Boot / Apache) must have SSL enabled with a valid server cert
Server must also request/validate the client certificate

If Apache terminates SSL, configure /etc/httpd/conf.d/myapp-ssl.conf:

<VirtualHost *:443>
    ServerName myapp.example.com

    # SSL Setup
    SSLEngine on
    SSLCertificateFile /etc/pki/tls/certs/myapp_server.crt
    SSLCertificateKeyFile /etc/pki/tls/private/myapp_server.key
    SSLCACertificateFile /etc/pki/tls/certs/ca.crt

    # Require client certificate (mTLS)
    SSLVerifyClient require
    SSLVerifyDepth 2

    # Proxy to Spring Boot app
    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/

    ErrorLog /var/log/httpd/myapp_ssl_error.log
    CustomLog /var/log/httpd/myapp_ssl_access.log combined
</VirtualHost>

SSLCertificateFile → Server cert (for Apache)

SSLCertificateKeyFile → Server private key

SSLCACertificateFile → The CA cert that signed client certificates

SSLVerifyClient require → Forces Apache to request and validate client cert

curl -v --cert client.crt --key client.key --cacert ca.crt https://myapp.example.com:8443/api/hello

