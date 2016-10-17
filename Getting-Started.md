## Moving the templates
By default, WordPress only looks at the theme root for template files, this can get messy so let’s clean it up and move the templates over to their own folder. 

In your theme root, create folder “templates” (note: name it whatever you want really).

Now open the wp-config.php file and create a constant called “WP_TEMPLATE_DIRECTORY” and set its value to “templates”

```php
define('WP_TEMPLATE_DIRECTORY', 'templates');
```

Remember that valid themes must include the following files at minimum: functions.php, style.css, and index.php. WordPress will always fallback on index.php to load pages, so this is where we add our hook to our moved templates:


```php
<?php
if( function_exists('tidyt_template'))
    tidyt_template();
```

Now take all your template files and move them to the new “templates” folder.

## A couple things to remember

### File names
You’ll need to use the same template names as you would in a standard WordPress install, Tidy Templates just moves the location of the templates.  A list of valid filenames can be found in the [WordPress documentation](https://codex.wordpress.org/Theme_Development#Template_Files_List).

### Template tags
Wordpress's default template tags to load template parts (such as headers and footers) are all redundant and hardcode the expected location of said files so we must replace them.

* get_header() => tidyt_get_header()
* get_footer() =>tidyt_get_footer()
* get_sidebar() => tidyt_get_sidebar()
* get_template_part() => tidyt_get_template_part()
* get_search_form() => tidyt_get_search_form()

Don’t worry, the work exactly the same as the default template tags and accept the same arguments. [Click here for an example](https://github.com/kyle-jennings/tidy-templates-demo/blob/move-templates/templates/page.php#L23)