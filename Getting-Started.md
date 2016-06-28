## Moving the templates
By default, WordPress only looks at the theme root for template files, this can get messy so let’s clean it up and move the templates over to their own folder. 

In your theme root, create folder “templates” (note: name it whatever you want really).

Now open the wp-config.php file and create a constant called “WP_TEMPLATE_DIRECTORY” and set its value to “templates”

```php
define(‘WP_TEMPLATE_DIRECTORY’, ‘templates’);
```

Remember that valid themes must include the following files at minimum: functions.php, style.css, and index.php. WordPress will always fallback on index.php to load pages, so this is where we add our hook to our moved templates:

Now take all the templates files and move them to the new “templates” folder.  Finally, create a new index.php file in the root of the theme folder and add the following code:

```php
<?php
if( function_exists('tidyt_template'))
    tidyt_template();
```


## A couple things to remember
You’ll need to use the same template names as you would in a standard WordPress install, Tidy Templates just moves the location of the templates.

You will also need to use some new template tags in place of the default WordPress tags:

* get_header() => tidyt_get_header()
* get_footer() =>tidyt_get_footer()
* get_sidebar() => tidyt_get_sidebar()
* get_template_part() => tidyt_get_template_part()
* comments_template() => tidyt_comments_template()
* get_search_form() => tidyt_get_search_form()

Don’t worry, the work exactly the same as the default template tags and accept the same arguments. [Click here for an example](https://github.com/kyle-jennings/tidy-templates-demo/blob/move-templates/templates/page.php#L23)