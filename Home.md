
WordPress is great, and does a lot of things right. But it also does a lot of things wrong.  Not chief among them, are my least favorite things: the Loop, and the hardcoded template locations.


## No more set template file locations 

By default, Wordpress looks for template files in the root of the theme folder and only the root of the theme folder. Requiring template files to live in the theme root forces developers to pollute their theme folder; templates files live alongside function files, and CSS.

By moving the template files into their own folder, the root of our themes could be as clean as:

```
theme-name/
|───lib/
|   ├── function files
|
|── css/
|── js/
|
|── controllers/
|   ├── index.php
|   ├── archive.php
|   ├── single.php
|   ├── page.php
|   ├── ect.php
|
├── style.css
├── index.php
├── functions.php
```

Doesn't that look nice?

## Death to the Loop - Separating Logic and Presentation

Lets face it, the Loop is gross.  Separation of responsibilities is a fundamental part of web development, HTML/CSS/JS all have their own place to live, MVC frameworks like Rails separates your logic and presentation, why doesn't WordPress?

Tidy Templates also provides a way to collect your data in the WordPress template ( or a "controller") where all the messy logic happens, and then pipe that data over to the "view" to be presented.  So now, your theme could be even more organized:

```
├── theme-name/
|───lib/
|   ├── function files
|
|── css/
|── js/
|
|── controllers/
|   ├── index.php
|   ├── archive.php
|   ├── single.php
|   ├── page.php
|   ├── ect.php
|
|
|───views/
|   ├── index.php
|   |── archive.php
|   |── single.php
|   |── page.php
|   |── ect.php
|
├── style.css
├── index.php
├── functions.php
```

If you dont want to use PHP in your view, the [Timber plugin](http://upstatement.com/timber/) is a great templating framework that compliments Tidy Templates nicely.


## New Templates
Wordpress also only supports a limited (albeit satisfactory) set of templates so I also added logic for two additional templates: template specific pagination and filename matched custom post type templates.

![the old template hirearchy](https://raw.githubusercontent.com/kyle-jennings/tidy-templates/master/img/old%20template%20hirearchy.png)

To this:
![my new template hirearchy](https://raw.githubusercontent.com/kyle-jennings/tidy-templates/master/img/new%20template%20hirearchy.png)

