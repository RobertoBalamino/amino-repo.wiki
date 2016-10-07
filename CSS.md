# The static file

https://help.pythonanywhere.com/pages/DjangoStaticFiles

With urlpatterns += staticfiles_urlpatterns(), I can now see style.css (old) in http://tetramino.pythonanywhere.com/foodapp/static/foodapp/style.css (and only there)
Now it also works without  urlpatterns += staticfiles_urlpatterns()
python manage.py collectstatic

The STATICFILES_DIRS setting sho
uld not contain the STATIC_ROOT setting

# Style

the colors of pygal default style are nice (surtout les dernières: orange etc)

# Static file handling
http://stackoverflow.com/questions/5836674/why-does-debug-false-setting-make-my-django-static-files-access-fail  
https://www.pythonanywhere.com/forums/topic/76/

https://github.com/kennethreitz/dj-static

python manage.py collectstatic

Finally, we just need to follow this:
https://help.pythonanywhere.com/pages/DjangoStaticFiles
with STATIC_ROOT = "/home/tetramino/aminoProject/assets"
