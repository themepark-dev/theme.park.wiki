<h1> <img src="https://raw.githubusercontent.com/go-gitea/gitea/master/public/img/gitea-192.png" alt="logo" width="30" height="30"> Gitea Themes</h1>

Custom [Gitea](https://github.com/go-gitea/gitea) CSS.

Tested on `Version: 1.13.0+rc2`

<p align="center"> Organizr Dark Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/organizr-dark.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/organizr-dark.png"></img>


```
https://gilbn.github.io/theme.park/CSS/themes/gitea/XXX.css
aquamarine.css
hotline.css
plex.css
dark.css
space-gray.css
organizr-dark.css
```
### 🛠️ Installation
(If you want to add the theme with subfilter ect, click here: [https://github.com/gilbN/theme.park/wiki/Setup#methods](https://github.com/gilbN/theme.park/wiki/Setup#methods)

The theme is built on top of the `Gitea` theme, so make sure that is selected in user settings.
![](https://selfhosted.app/f3c10/PAtENIFa30.png/raw)

In the Gitea installation folder add a `styles.css` file inside the `public` folder. 
If `public` doesn't exists, create it. 
In the styles.css file add: `@import url("https://gilbn.github.io/theme.park/CSS/themes/gitea/<YOUR_THEME>.css");` e.g.
```css
@import url("https://gilbn.github.io/theme.park/CSS/themes/gitea/organizr-dark.css");
```

In the `templates` folder create a folder called `custom` and add a file called `header.tmpl` with the contents: `<link rel="stylesheet" href="{{AppSubUrl}}/styles.css">`

Restart Gitea and you should now see the theme being loaded.

### Screenshots


<p align="center"> Dark Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/dark.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/dark.png"></img>

<p align="center"> Space Gray Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/space-gray.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/space-gray.png"></img>

<p align="center"> Plex Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/plex.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/plex.png"></img>

<p align="center"> Organizr Dark Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/organizr-dark.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/organizr-dark.png"></img>

<p align="center"> Hotline Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/hotline.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/hotline.png"></img>

<p align="center"> Aquamarine Theme </p>

<a href="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/aquamarine.png"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/Screenshots/gitea/aquamarine.png"></img>


