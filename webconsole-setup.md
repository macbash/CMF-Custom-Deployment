## You need a web console for CMF Access
### Pre-Reqs
1) EC2 - Linux ( Pref )
2) S3 ( Read ) & SSM Access

### Install Web Server ( setup & tested in Amazon Linux 2023)
sudo dnf update -y
sudo dnf install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx

### Copy CMF Web Console Content
sudo mkdir -p /usr/share/nginx/html
sudo aws s3 cp s3://<frontend-bucket-name>/ /usr/share/nginx/html/ --recursive

### Self Signed ( if possible use proper SSL with signed on, this is created for POC )
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/cmf.key -out /etc/nginx/ssl/cmf.crt \
  -subj "/CN=cmf.azfar.com"
### server block
sudo tee /etc/nginx/conf.d/cmf.conf << 'EOF'
server {
    listen 443 ssl;
    server_name cmf.azfar.com;

    ssl_certificate     /etc/nginx/ssl/cmf.crt;
    ssl_certificate_key /etc/nginx/ssl/cmf.key;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;   # SPA routing — important for React/Angular frontend
    }
}
EOF
sudo nginx -t
sudo systemctl reload nginx

### Add User in Cognito & Incl User in Admin group ( as usual CMF )
