# Django Concepts  

## Sections
- [Django apps](#)
- [URLs](#URLS)
- [views](#VIEWS)
- [Templates](#TEMPLATES)
- [models](#MODELS)
- [settings.py](#SETTINGS)  

## The Directory Tree 

```bash
├── dscPortal 
│   ├── css
│   │   ├── **/*.css
│   ├── favicon.ico
│   ├── images
│   ├── index.html
│   ├── js
│   │   ├── **/*.js
│   └── partials/template
├── dist (or build)
├── node_modules
├── bower_components (if using bower)
├── test
├── Gruntfile.js/gulpfile.js
├── README.md
├── package.json
├── bower.json (if using bower)
└── .gitignore
```

## URLs

To design URLs for an app, you create a Python module informally called a URLconf (URL configuration). A URLconf maps URL patterns to a [view](#). 

**Here's an example:**  
Let's say we have a blog app and want to create the URL **dscviu.ca/blog** for it.    
Your directory tree could look something like this _('blog/urls.py' might not exist, in this case [create a urls.py file](#) in your blog folder)_

```bash
├── dscPortal 
│   └── urls.py
├── blog
│   ├── urls.py
│   └── views.py
```
  
1. Django looks in your project's 'urls.py' first. Point it to your app's ' urls.py 

_/dscPortal/urls.py_
```
urlpatterns = [  
  path('blog/', include('blog.urls')),
  ...
]
```

2. Django will then look at your app's 'urls.py'. You should point it to your app's views.py

_blog/urls.py_
```
urlpatterns = [
  path('', views.index, name=index),
  ...,
]
```

That's it! Now when someone requests the URL 'dscviu.ca/blog', they will be redirected to your 'blog/views.py'. 

**NOTE:**  
An empty string refers to the url without anything else after it _(ie: 'dscviu.ca/')_
In our project, we defined the landingPage app to be... _well, the landing page_... hence our project's 'urls.py' looks something like this

```
urlpatterns = [  
  path('', include('landingPage.urls')),
  ...
]
```

## VIEWS
 
Django 'views' are basically the Python code (no html) that handle the app. 
For example, in 'landingPage/views.py', we have some code to do the following:  

- Create a Google API instance for Google Calendar and Google Sheets
- Create/Store encrypted credentials
- Read Google Calendar, storing the values in variables
- Read POST requests submitted by the user (ie: users registers), and append that information to a specific Google Sheet
- Render a template (the HTML code). The template is located in 'landingPage/templates/landingPage/index.html'


## MODELS
Models are the foundation of using databases in Django. As we are currently using Google's API to store all the information, this section will be appended at a later time. Read more about Models here.



## SETTINGS 
dscPortal/settings.py

As per the name, the 'settings.py' file is the settings for the whole project. Here you define security settings, your database, your apps, timezone, static image folders and much more. 

## TEMPLATES  
Templates are basically your HTML code on steroids. You could just copy HTML code to a template and have it render - although that would probably defeat the purpose of using Django altogether.

One cool thing about Django is that it can render things dynamically. For example, we have a Google Calendar setup for the DSC events. This app reads from this calendar, and displays the next 2 events from the moment you loaded the page. Pretty cool !

This is how we did it.
- First we defined the variables that hold the data in 'landingPage/views.py'. The Google Calendar API is used to get the next 2 event from the moment it is called. 

- Then we call these variables in 'landingPage/templates/landingPage/index.html' using Django's templating language. NOTE that this is not Python, although it looks similar (for reference, the templating language is called Jinja).

That's it!
