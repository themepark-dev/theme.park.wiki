<h1 align="center">Retro Terminal</h1>

Animated custom css for the Unraid login page. 


```
https://gilbn.github.io/theme.park/CSS/addons/unraid/retro-terminal/XXX.css
amber.css
red.css
green.css
blue.css
white.css
custom.css
```

## 🛠️ Installation

**Recommended:** Install with the bash script using the plugin "User Scripts"

Create a new user script and add the content. 

Select schedule `At Startup of Array`

**Bash script:** [custom_login.sh](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/custom_login.sh)

Set the variable `THEME` to the color you want. 

```bash
TYPE="retro-terminal"
THEME="green.css"
DOMAIN="gilbn.github.io"
ADD_JS="true"
JS="custom_text_header.js"
DISABLE_THEME="false"
```

To uninstall the theme set `DISABLE_THEME` to `"true"`

### Javascript: 

You can also  inject an animated `<pre>` tag with javascript for that ultimate alien feel 👽 

Set `ADD_JS`to `"true"` to enable or `"false"` to omit the javascript. 

⚠️⚠️⚠️

***HEY! You are injecting javascript into the login page for your precious server!***

***You should probably have a look at the content of that file, and probably host it yourself 💀***

[custom_text_header.js](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/retro-terminal/js/custom_text_header.js)

⚠️⚠️⚠️

![](https://i.imgur.com/i04UsMW.gif)

## FAQ
### :rage4: I hate the flickering!! :rage4:

To remove the background flickering you need to edit the css file. Now since you don't have any control over those files, you'll need to fork it and setup Github pages or selfhost them. You can't use the raw link from Github, as they don't pass the mime types.

The background flickering can be disabled by setting the `--body-animation` root variable to `none`

The `<pre>` tag flicker can be disabled by setting `--custom-text-header-animation` to `none`. 

### :rage4: I hate the CRT lines!! :rage4:

Set the `--body-before` and `--body-after` root variables to `none`

### :rage4: I want my own logo!! :rage4:

Fork it and change the `--logo` variable or if you're using stylus ect, just add a new `--logo` root variable below the import line. 

```css
@import url(https://gilbn.github.io/theme.park/CSS/addons/unraid/login-page/retro-terminal/red.css);
:root {
--logo: url(https://domain.com/your-snowflake-logo-here.png) center no-repeat;
}
```

Available variables: 

```css
:root {
--main-bg-color:black;
--body-before:#00ff771a;
--body-after: #00ff7733;
--body-animation: flicker;
--logo: url(https://gilbn.github.io/theme.park/CSS/addons/unraid/login-page/alien/logo/wings_green.png) center no-repeat;
--text-color: #37f592;
--input-color: #37f592;
--link-color: #37f592;
--link-color-hover: #68ffff;
--case-color: #37f592;
--button-text-color: #37f592;
--button-text-color-hover: #000;
--button-color: #37f592;
--button-color-hover: #68ffff;
--selection-color: #68ffff;
--custom-text-header:#37f592;
--custom-text-header-shadow:#37f592;
--custom-text-header-animation: textflicker;
--input-font: 'Share Tech Mono', monospace;
--text-font: 'Share Tech Mono', monospace;
--loginbox-background-color: transparent;
--text-shadow: 0 0 8px;
--text-shadow-color: #37f592;
--box-shadow: 0 0 15px;
}
```

***

## Can also be added using stylus or subfiltering. 

### [[Setup|Setup]]

## Screenshots
<p align="center">
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/green.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/green.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/red.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/red.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/amber.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/amber.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/blue.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/blue.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/white.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/retro-terminal/screenshots/white.png" alt="Screen Shot 1" width="49.15%" /></a>
</p>
