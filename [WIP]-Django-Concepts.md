_Check out this [Django Cheat Sheet](https://github.com/bringbackthedog/django-cheat-sheet/blob/master/README.md)_

## Sections
- [About Django](#About-Django)
- [Django apps](#Django-Apps)
- [URLs](#URLS)
- [views](#VIEWS)
- [Templates](#TEMPLATES)
- [models](#MODELS)
- [settings.py](#SETTINGS)  
- [static files[WIP]](#STATIC)

# About Django 

![](https://www.sayonetech.com/media/uploads/zinnia/Python-Django-Web-Development.jpg)

The backend for this app is written in Django. Django is a Python-based free and open-source web framework. Read more about Django and find documentation at [djangoproject.com](djangoproject.com). If you're new to Django, I specifically recommend you complete [this tutorial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/). You may also find [this django cheatsheet](https://github.com/bringbackthedog/django-cheat-sheet) useful.

### Why we chose Django?  
- Written in Python
- Easy to learn
- Robust Built-In Template System for HTML rendering
- Scalable _- used by many services such as Instagram and Spotify_
- Great [documentation](https://docs.djangoproject.com/en/2.2/) 
- Database management features
- Has default Admin section 
- Security _- just don't forget to turn DEBUG to False in your settings.py_



## Django Apps 

```bash
dscPortal 
  ├── dscPortal 
  └── landingPage 
```

The term **Django Project** describes a Django web application.  
In our case, the project name is dscPortal. It is the name of the outer directory (and this git repo). _Not to be confused with the dscPortal/dscPortal folder, which contains the files that affect the whole project, such as **[settings.py](#SETTINGS), [urls.py](#URLS)**._

The term **Django Application** describes a Python package that provides some set of features. Applications may be reused in various projects.  

In our case, **[landingPage](https://github.com/dscViu/dscPortal/tree/master/landingPage)** is an app in our **dscPortal project**.

Applications include some combination of models, views, templates, template tags, static files, URLs, etc. They’re generally wired into projects with the INSTALLED_APPS setting and optionally with other mechanisms such as URLconfs, etc. 

There’s no restriction that a project package can’t also be considered an application and have models, etc. (which would require adding it to INSTALLED_APPS).

## URLs

To design URLs for an app, you create a Python module informally called a URLconf (URL configuration). A URLconf maps URL patterns to a [view](#). 

**Here's an example:**  
Let's say we have a blog app and want to create the URL **dscviu.ca/blog** for it.    
Your directory tree could look something like this _('blog/urls.py' might not exist, in this case [create a urls.py file](#) in your blog folder)_

```bash
├── dscPortal 
│   └── urls.py
└──  blog
    ├── urls.py
    └── views.py
```
  
**1.** Django looks in your project's 'urls.py' first.  

```
└──  dscPortal
      └── urls.py
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Point it to your app's ' urls.py, as such:

```
urlpatterns = [  
  path('blog/', include('blog.urls')),
  ...
]
```

**2.** Django will then look at your app's 'urls.py'. 


```
└──  blog
      └── urls.py
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; You should point it to your app's views.py, as such:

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

[...read more about Django URLs](https://docs.djangoproject.com/en/2.2/topics/http/urls/)  
  
## VIEWS

<pre>
├── dscPortal 
└──  landingPage
      └── <a href=https://github.com/dscViu/dscPortal/blob/master/landingPage/views.py>views.py</a>
</pre>


A view is simply a Python function that takes a Web request and returns a Web response. This response can be the HTML contents of a Web page, or a redirect, or a 404 error, or an XML document, or an image . . . or anything, really. The view itself contains whatever arbitrary logic is necessary to return that response.
 

For example, in 'landingPage/views.py', we have some code to do the following:  

- Create a Google API instance for Google Calendar and Google Sheets
- Create/Store encrypted credentials
- Read Google Calendar, storing the values in variables
- Read POST requests submitted by the user (ie: users registers), and append that information to a specific Google Sheet
- Render a template (the HTML code). The template is located in 'landingPage/templates/landingPage/index.html'


## MODELS

<pre>
├── dscPortal 
└── landingPage
      └── <a href=https://github.com/dscViu/dscPortal/blob/master/landingPage/models.py>models.py</a>
</pre>

Models are the foundation of using databases in Django. Instead of using complex SQL queries, Django uses models to communicate with the databases. 

Here's a good representation from [djangobook.com](djangobook.com)  
![](https://djangobook.com/wp-content/uploads/Django_ORM_600.png)

As we are currently only using Google services and APIs, this section will be appended at a later time. [Read more about Models here](https://docs.djangoproject.com/en/2.2/topics/db/models/).


## SETTINGS 
<pre>
├── dscPortal 
    └── <a href=https://github.com/dscViu/dscPortal/blob/master/dscPortal/settings.py>settings.py</a>
</pre>

A Django settings file contains all the configuration of your Django installation. 

As per the name, the settings file contains the settings for the whole project. Here you define security settings, your database, your apps, timezone, static image folders and much more.   

[...read more about Django Settings](https://docs.djangoproject.com/en/2.2/ref/settings/)

## TEMPLATES  

<pre>
├── dscPortal 
└── landingPage
     └── templates
          └── landingPage
               └── <a href=https://github.com/dscViu/dscPortal/blob/master/landingPage/templates/landingPage/index.html>index.html</a>
</pre>

Being a web framework, Django needs a convenient way to generate HTML dynamically. The most common approach relies on templates. A template contains the static parts of the desired HTML output as well as some special syntax describing how dynamic content will be inserted.

The view renders the templates, in this case **index.html**. 

For example, we have a calendar display on our landing page. The events in the calendar are generated dynamically from Google Calendar's API. Pretty cool !

**This is how we did it:**  
- We call the Google Calendar API in the app's views.py 
- We store the events in an array using a loop in the views.py 
- We call the desired elements of the array in the template 
- When the template is rendered, the static HTML is displayed and the events are generated dynamically

## Static Files

_placeholder_  

That's it!
