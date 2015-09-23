
Prerequisites

    A Python installation (2.7 or greater)
    pip or easy_install
    git

Step-by-step

    If you don't have it already, install virtualenv:

    $ pip install virtualenv

    if you don't have pip, you may be able to:

    $ easy_install virtualenv

     

    Checkout the master of the stormcell project:

    $ git clone git@github.com:vegitron/stormcell.git OR https://github.com/vegitron/stormcell.git

    Turn stormcell into a virtualenv:

    $ virtualenv  stormcell   

    Activate your virtualenv:

    cd stormcell
    source bin/activate

    Install required Python packages with pip:

    $ pip install -r requirements.txt

    Create a django project in the stormcell dir:

    $ django-admin.py startproject project .

    That '.' at the end is important!

    Modify at least the following settings in project/settings.py:
        INSTALLED_APPS
        (add: 'stormcell',)

        Add to your MIDDLEWARE_CLASSES:

            'django.contrib.auth.middleware.RemoteUserMiddleware',

        Add this below MIDDLEWARE_CLASSES:

        AUTHENTICATION_BACKENDS = (                                                     
            'django.contrib.auth.backends.RemoteUserBackend',                           
        )    
   
Map urls to the stormcell app by adding the following to urlpatterns in project/urls.py:

    url(r'^', include('stormcell.urls')),

    $ python manage.py syncdb
    $ python manage.py migrate

You need to get a Google API key.  There's a google "wizard" for doing that at 
https://console.developers.google.com/start/api?id=calendar  You'll want to do roughly the following steps

* Create a new project
* Create a new oauth 2.0 client id
* Configure the consent screen
* Choose to make a web application
* Set the authorized return urls to be http://<your host>:<your port>/google_return

Then add the following to your project/settings.py file:

        GOOGLE_OAUTH_KEY = '<your Google Client ID>'
        GOOGLE_OAUTH_SECRET = '<your Google Client secret>'
        GOOGLE_RETURN_URL = 'http://<your host>:<your port>/google_return'

    You should now be able to run your development server:

    $ REMOTE_USER=<your username> python manage.py runserver 0.0.0.0:<your port>

