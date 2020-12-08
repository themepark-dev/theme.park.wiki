<h1 align="center">Alien</h1>

Custom css for the Unraid login page. 


```
https://gilbn.github.io/theme.park/CSS/addons/unraid/alien/XXX.css
hallway.css
hallway2.css
hallway3.css
hallway4.css
isolation.css
isolation_video.css
scanner.css
nightmare.css
custom.css /* Make it your own */
```

## 🛠️ Installation

**Recommended:** Install with the bash script using the plugin "User Scripts"

Create a new user script and add the content. 

Select schedule `At Startup of Array`

**Bash script:** [custom_login.sh](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/custom_login.sh)

Set the variable `THEME` to the color you want. 

```bash
TYPE="alien"
THEME="hallway.css"
DOMAIN="gilbn.github.io"
ADD_JS="false"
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

[custom_text_header.js](https://github.com/gilbN/theme.park/blob/master/CSS/addons/unraid/login-page/alien/js/custom_text_header.js)

⚠️⚠️⚠️

![](https://i.imgur.com/i04UsMW.gif)

## FAQ
### :rage4: I hate the flickering!! :rage4:

To remove the background flickering you need to edit the css file. Now since you don't have any control over those files, you'll need to fork it and setup Github pages or selfhost them your self.

The background flickering can be disabled by setting the `--body-animation` root variable to `none`

The `<pre>` tag flicker can be disabled by setting `--custom-text-header-animation` to `none`. 

### :rage4: I hate the CRT lines!! :rage4:

Set the `--body-before` and `--body-after` root variables to `none`

### :rage4: I want my own logo!! :rage4:

Fork it and change the `--logo` variable or if you're using stylus ect, just add a new `--logo` root variable below the import line. 

```css
@import url(https://gilbn.github.io/theme.park/CSS/addons/unraid/login-page/alien/isolation.css);
:root {
--logo: url(https://domain.com/your-snowflake-logo-here.png) center no-repeat;
}
```

***

## Can also be added using stylus or subfiltering. 

### [[Setup|Setup]]

## Screenshots
<p align="center">
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway2.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway2.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway3.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway3.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway4.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/hallway4.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/isolation.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/isolation.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/scanner.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/scanner.png" alt="Screen Shot 1" width="49.15%" /></a>
    <a href="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/nightmare.png" rel="noopener"><img src="https://raw.githubusercontent.com/gilbN/theme.park/master/CSS/addons/unraid/login-page/alien/screenshots/nightmare.png" alt="Screen Shot 1" width="49.15%" /></a>
</p>