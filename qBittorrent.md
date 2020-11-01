# qBittorrent Themes

Custom [qBitorrent](https://github.com/qbittorrent/qBittorrent) CSS.

![](https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/qbittorrent/qbittorrent.gif)

### ⚠️ CSP NOTE: 
As Qbittorrent will block the theme with its content security policy you need to change or remove the CSP header.

Add this in your reverse proxy to remove the headers:

```nginx
        proxy_hide_header   "x-webkit-csp";
        proxy_hide_header   "content-security-policy";
```
[Nginx variable example](https://github.com/gilbN/theme.park/wiki/Setup#nginx-variable): 

```nginx
location /qbt/ {
    proxy_pass              http://192.168.1.34:8080/;
    proxy_set_header        X-Forwarded-Host        $server_name:$server_port;
    proxy_hide_header       Referer;
    proxy_hide_header       Origin;
    proxy_set_header        Referer                 '';
    proxy_set_header        Origin                  '';
    add_header              X-Frame-Options         "SAMEORIGIN";
	
	set $app qbittorrent;
	include /config/nginx/theme-park.conf;
	
    proxy_hide_header   "x-webkit-csp";
    proxy_hide_header   "content-security-policy";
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
