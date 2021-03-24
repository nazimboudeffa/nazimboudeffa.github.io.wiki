```
        ServerName gfngames.tk
        ServerAlias www.gfngames.tk

        ProxyRequests Off
        ProxyPreserveHost On
        ProxyVia Full
        <Proxy *>
                Require all granted
        </Proxy>
        <Location />
                ProxyPass http://localhost:3000/
                ProxyPassReverse http://localhost:3000/
        </Location>
```

```
sudo a2enmod proxy_http
```