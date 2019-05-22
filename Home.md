# GeoIP2


If you want to try GeoIP2 for Django via a python shell you will have to follow the following steps (please note I'm using Windows for this answer, but it should be the same for linux based operating systems):
Note: If you already have a Django project set up you can start at step 10.

Make sure you have Python installed (I'm using Python 3.5.1 for this answer), inlucding pip.

Install virtualenvwrapper: pip install virtualenvwrapper-win (or pip install virtualenvwrapper for non-windows install)

Make a virtual environment for your project: mkvirtualenv GeoIP

Install Django for this project: pip install django

To check the installation succeeded execute django-admin --version, this should show you the version of the Django installtion, which is 1.9.1 for me. If you do not see this, make sure your python installation is correct.

Create a directory where you want your projects to be saved. In my case I made a directory called Django: mkdir Django

Move to this directory: cd Django

Create a Django project: django-admin startproject geoip_test

Move to the new directory Django created for you: cd geoip_test

Install geoip2: pip install geoip2

Create a directory to store the required datasets. Please note that these have to be unzipped: mkdir geoip. Place the files you downloaded and unzipped in this directory.

Start a Django Python shell: python manage.py shell

Import GeoIP2: >>> from django.contrib.gis.geoip2 import GeoIP2

Create a GeoIP2 object by instantiating a class with a path to the location of the files you downloaded: >>> g = GeoIP2('geoip')

Test that everything works: >>> g.country('google.com')
{'country_code': 'US', 'country_name': 'United States'}