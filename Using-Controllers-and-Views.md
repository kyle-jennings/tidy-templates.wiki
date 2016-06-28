Like Django and Rails, we can separate our logic from presentation too. Add another constant to the wp-config.php file : ‘WP_VIEWS_DIRECTORY’ and set it to “views”:

```php
<?php
define('WP_VIEWS_DIRECTORY', 'views');
```

Don’t forget to create another folder in the theme root called “views”.  Now it gets a little complicated here, for each file in the "controllers" folder we will need a corresponding file in "views" to send the data to. What we will be doing is, collecting the data we want to display in the “controller” files (the old templates) and we will be sending them over to the “views” files (must be php files) to be displayed.

## The Controller – Collect your data
So for example. The single.php template (in controllers) collects data about a post such as:

* Title
* date
* author
* content
* ect

Use whatever method you want to collect that data and package it up into an key/value (associative) array like so:
```php
<?php
global $post;
 
$title = $post->post_title;
$author_id = $post->post_author;
$author_name = get_the_author_meta('display_name', $author_id);
$date = date("M j, Y", $post->post_date);
$content = $post->post_content;
 
$data = array(
    'title' => $title,
    'author_name' => $author_name,
    'date' => $date,
    'content' => $content
); ```

Now that we have everything packaged up in to the $data array, lets send it to our view:

```php
<?php
tidyt_render( 'post', $data);
```

The function tidyt_render() accepts 2 arguments:

* **View Name**
* --a single value (string) of the filename for the view to send the data too
* --or an array of filenames (strings). tidyt_render will look through the list and use the first file it finds 
* **The Data**
* -- a key/value array (associative array) – tidyt_render will extract the values in the array, so they can be used by their key name. ie – ‘title’ can be used as $title
* -- a single variable (any type) – you’ll have to access this as $data in the view

## The View
Now in the view, just echo out the variables. So, using the “title” value in the above example we could add something like this in the post.php

`<h1> <?php echo $title; ?></h1>`
The view is also here you want to include the header, footer, and sidebars. You can use the tidyt_render() function to include those files. It’s a good practice to package up data for the included files right in the controller. See below for examples.

The view is also here you want to include the header, footer, and sidebars. You can use the tidyt_render() function to include those files. It’s a good practice to package up data for the included files right in the controller. See below for examples.

 

For a more comprehensive example check out some examples on github.

* [https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/controllers/single.php](Controller for a single post)
* [https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/views/single.php](View for a single post)
..* [header](https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/views/single.php#L3)
..* [footer](https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/views/single.php#L20)
..* [template part](https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/views/single.php#L8)
..* [comments](https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/views/single.php#L10)
..* [sidebar](https://github.com/kyle-jennings/tidy-templates-demo/blob/vc/views/single.php#L19)

Did you notice the line where we render the comments? We are passing in some data called $comments_data to that view to unpackage and display. A good practice is to package that up in the controller to keep all logic out of the views.