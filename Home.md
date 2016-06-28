# Welcome to the Tidy Templates wiki!

By default, WordPress looks for template files in the root of the theme folder and only the root of the theme folder.  Requiring template files to live in the theme root is not ideal and forces developers to pollute their theme and doesn’t follow any established file organization best practices.

WordPress also only supports a limited set of templates.

Tidy Templates fixes both those issues.

## Organizing your templates
By moving the template files into their own folder, the root of our themes could be as clean and simple as:

![http://kylejenningsdesign.com/wp-content/uploads/2016/04/Screen-Shot-2016-04-04-at-1.26.49-PM.png](http://kylejenningsdesign.com/wp-content/uploads/2016/04/Screen-Shot-2016-04-04-at-1.26.49-PM.png)


We can also set up WordPress more like an MVC framework by using our built in function 'tidyt_render()' or by using a 3rd party plugin like the fantastic Timber plugin. Now our theme could look like this:
![http://kylejenningsdesign.com/wp-content/uploads/2016/04/Screen-Shot-2016-04-04-at-1.46.52-PM.png](http://kylejenningsdesign.com/wp-content/uploads/2016/04/Screen-Shot-2016-04-04-at-1.46.52-PM.png)

New Templates## 
Tidy Templates adds 2 new types of templates. File name specific post type templates, and intelligent pagination templates. Our new template hierarchy is much larger as shown below, (new templates are colored orange):

![http://kylejenningsdesign.com/wp-content/uploads/2016/04/new-template-hirearchy.png](http://kylejenningsdesign.com/wp-content/uploads/2016/04/new-template-hirearchy-1024x284.png)
[Full size](http://kylejenningsdesign.com/wp-content/uploads/2016/04/new-template-hirearchy.png)