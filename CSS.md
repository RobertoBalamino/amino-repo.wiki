https://help.pythonanywhere.com/pages/DjangoStaticFiles

With urlpatterns += staticfiles_urlpatterns(), I can now see style.css (old) in http://tetramino.pythonanywhere.com/foodapp/static/foodapp/style.css (and only there)
Now it also works without  urlpatterns += staticfiles_urlpatterns()
python manage.py collectstatic

The STATICFILES_DIRS setting sho
uld not contain the STATIC_ROOT setting