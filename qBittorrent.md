# qBittorrent Themes

Custom [qBitorrent](https://github.com/qbittorrent/qBittorrent) CSS.

![](https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/qbittorrent.gif)

### NOTE: 
As Qbittorrent will block the theme with its content security policy you need to change or remove the CSP header.

Add this in your reverse proxy to remove the headers:

```nginx
        proxy_hide_header   "x-webkit-csp";
        proxy_hide_header   "content-security-policy";
```
Nginx Example: 

```nginx
location /qbt{
    proxy_pass http://localhost:8080/qbt;
    include /config/nginx/proxy.conf;
    proxy_hide_header   "x-webkit-csp";
    proxy_hide_header   "content-security-policy";
    proxy_set_header Accept-Encoding "";
    sub_filter
    '</head>'
    '<link rel="stylesheet" type="text/css" href="https://gilbn.github.io/theme.park/CSS/themes/qbittorrent/aquamarine.css">
    </head>';
    sub_filter_once on;
  }
```

```
https://gilbn.github.io/theme.park/CSS/themes/qbittorrent/XXX.css
aquamarine.css
hotline.css
dark.css
plex.css
space-gray.css
organizr-dark.css
```

### Screenshots
<p>
<img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/dark.png"></img>
<img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/space-gray.png"></img>
<img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/plex.jpg"></img>
<img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/hotline.png"></img>
<img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/aquamarine.png"></img>
</p>
