Welcome to our Content Model wiki! This page gives an overview of the ways assigning categories and custom metadata fields to posts helps control the locations where posts are distributed on the site.

# Creating a new post

Content on the site is constructed of posts with metadata fields. To add content to the site, one must therefore create a new post. To do so, one can [login](http://ec2-52-37-250-134.us-west-2.compute.amazonaws.com/wp-login.php) and then click (in the top left hand corner) Post -> Add New:

![add new post](https://github.com/YaleDHLab/dh-rees/blob/master/wiki_images/add_new_post.png)

# Styling content with categories

The location(s) and styles of each post are dictated by the <i>categories</i> assigned to each post. To add a category tag to a post, one can navigate to Posts -> {{ select a post }} -> Edit, then scroll to the Categories box on the right hand side of the screen:

![categories](https://github.com/YaleDHLab/dh-rees/blob/master/wiki_images/categories.png)

The following supported categories have special meaning in the application:

## Projects Category

Required fields:  
  [x] [Featured Image](https://en.support.wordpress.com/featured-images/)  
  [x] [Custom Field](https://www.elegantthemes.com/blog/tips-tricks/how-to-create-wordpress-custom-fields) project-author

```
└── projects
    ├── project
    ├── featured-project
    └── showcase-project
```
All posts assigned the `project` category will appear on the projects page of the site.  
All posts assigned the `featured-project` category will appear on the Featured Projects portion of the site (see below).  
All posts assigned the `selected-project` category will appear on the Selected Projects portion of the site (see below). 

![categories](https://github.com/YaleDHLab/dh-rees/blob/master/wiki_images/splash_page_resized.jpg)

