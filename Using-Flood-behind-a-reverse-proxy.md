In order to use Flood behind a reverse proxy, you must be sure to forward all requests to Flood's node server.

## With baseURI

In the following configuration examples, let's assume Flood is running at `127.0.0.1:3000`, and that you would like to serve the Flood app at `<some address>/flood`.

Your nginx config should contain these rules:
```nginx
location /flood/ {
  rewrite ^/flood/(.*) /$1 break;
  proxy_pass http://127.0.0.1:3000/;
}
```

And your Flood config should contain the following values:
```javascript
baseURI: '/flood'
```

## Without baseURI

In the following configuration examples, let's assume Flood is running at `127.0.0.1:3000`, and that you would like to serve the Flood app at `<some address>/`.

Your nginx config should contain these rules:
```nginx
location / {
  rewrite ^/flood/(.*) /$1 break;
  proxy_pass http://127.0.0.1:3000/;
}
```

And your Flood config should contain the following values:
```javascript
baseURI: '/'
```

## Warning

Be sure to compile static assets after changing the `baseURI` configuration option.