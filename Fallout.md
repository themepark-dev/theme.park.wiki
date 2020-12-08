<h1 align="center">Fallout</h1>

Custom Fallout themed css for the Unraid login page. 


```
https://gilbn.github.io/theme.park/CSS/addons/unraid/fallout/XXX.css
terminal.css
terminal2.css
dirty_terminal.css
dirty_terminal2.css
fallout_video.css
custom.css /* Make it your own */
```

## 🛠️ Installation

**Recommended:** Install with the bash script using the plugin "User Scripts"

Create a new user script and add the content. 

Select schedule `At Startup of Array`

**Bash script:** [custom_login.sh](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/custom_login.sh)

Set the variable `THEME` to the color you want. 

```bash
TYPE="fallout"
THEME="dirty_terminal2.css"
DOMAIN="gilbn.github.io"
ADD_JS="false"
JS="please_stand_by.js"
DISABLE_THEME="false"
```

To uninstall the theme set `DISABLE_THEME` to `"true"`

### Javascript: 

You can also  inject an animated video wallpaper.

1. Set `THEME` to `fallout_video.css`
2. Set `ADD_JS` to `"true"` to enable.
3. Choose the video you want. See: [videos](https://github.com/gilbN/theme.park/tree/master/CSS/addons/unraid/login-page/fallout/video)
    * Available js: `please_stand_by.js`, `vault-tec-crt.js`, `vault-tec-crt_no-scanline.js`
4. Set `JS` to the one you want. 

⚠️⚠️⚠️

***HEY! You are injecting javascript into the login page for your precious server!***

***You should probably have a look at the content of that file, and probably host it yourself 💀***

[please_stand_by.js](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/fallout/js/please_stand_by.js)

[vault-tec-crt.js](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/fallout/js/vault-tec-crt.js)

[vault-tec-crt_no-scanline.js](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/fallout/js/vault-tec-crt_no-scanline.js)

⚠️⚠️⚠️

![](https://i.imgur.com/xsGm3TM.gif)

## FAQ
### :rage4: I don't like XYZ !! :rage4:

To change the colors,background, logo ect you need to edit the css file. Now since you don't have any control over those files, you'll need to fork it and setup Github pages or selfhost the files. You can't use the raw link from Github, as they don't pass the mime types.


If you use stylus you can just replace a variable you want to change. 

```css
@import url(https://gilbn.github.io/theme.park/CSS/addons/unraid/login-page/fallout/terminal.css);
:root {
--logo: url(https://domain.com/your-snowflake-logo-here.png) center no-repeat;
}
```

***

## Can also be added using stylus or subfiltering. 

### [[Setup|Setup]]

## Screenshots
<p align="center">
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/dirty_terminal.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/dirty_terminal.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/dirty_terminal2.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/dirty_terminal2.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/terminal.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/terminal.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/terminal2.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/fallout/screenshots/terminal2.png" alt="Screen Shot 1" width="49.15%" /></a>
</p>