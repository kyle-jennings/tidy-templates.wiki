### About

By default, Wordpress looks for template files in the root of the theme folder and only the root of the theme folder. Wordpress also only supports a limited (albeit satisfactory) set of templates.

Requiring template files to live in the theme root is not ideal as it forces developers to pollute their theme and doesn't follow any established file organization best practices.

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



I find this to be particularly useful when using the terrific [Timber plugin](http://upstatement.com/timber/). With Timber and this plugin, we could have a folder called **'views'** (for the timber files) and another called **'controllers'**. This would let collect your data in a "controller" where all the messy logic happens, and then pipe that data over to the "view" to be presented.  

Tidy Templates also provides a way to use views as well, but both methods would help you organize your theme even further like so:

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

## New Templates

I also added logic for two additional templates: template specific pagination and filename matched custom post type templates.

![the old template hirearchy](https://raw.githubusercontent.com/kyle-jennings/tidy-templates/master/img/old%20template%20hirearchy.png)

To this:
![my new template hirearchy](https://raw.githubusercontent.com/kyle-jennings/tidy-templates/master/img/new%20template%20hirearchy.png)

