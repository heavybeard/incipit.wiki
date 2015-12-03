## Virtual Host
This is an example code for configurate your web project VH
### Host OS
In Windows you can find the file in this path `C:\Windows\System32\drivers\etc\hosts`
```
127.0.0.1       www.webproject.dom
127.0.0.1           webproject.dom
```
### Vhost in Web Server
In Windows with XAMPP you can find the file in this path `C:\xampp\apache\conf\extra\httpd-vhosts.conf `
```
## WEBPROJECT
<VirtualHost www.webproject.dom:80>
    DocumentRoot "C:/xampp/htdocs/webprojectfolder/dist/public_html"
    ServerName www.webproject.dom
    ServerAlias www.webproject.dom
    <Directory "C:/xampp/htdocs/webprojectfolder/dist/public_html">
        Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
<VirtualHost webproject.dom:80>
    DocumentRoot "C:/xampp/htdocs/webprojectfolder/dist/public_html"
    ServerName webproject.dom
    ServerAlias webproject.dom
    <Directory "C:/xampp/htdocs/webprojectfolder/dist/public_html">
        Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
```