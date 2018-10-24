You might want to install I.A. within a subdirectory, for example `https://example.com/auth`.

To do this is very simple, first make sure you have an Apache/Nginx reverse proxy setup to redirect all traffic at `/auth` to I.A.

In Apache, it might look like following
```htaccess
<VirtualHost *:80>
    ProxyPreserveHost On

    ProxyPass /auth http://127.0.0.1:3000/
    ProxyPassReverse /auth http://127.0.0.1:3000/
</VirtualHost>
```

Then simply modify `config.yml`, and change `host_root` to `https://example.com/auth`.