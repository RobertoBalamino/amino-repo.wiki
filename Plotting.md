#plotting online possibilities:
google graph with django-graphos (maybe a bit heavy)
in batteries included:
pygal (nice svg)
plotly (interactive but need account)

# installation
workon django110
pip install pygall successful!

# rendering
Problem with putting rendered graph in template
http://stackoverflow.com/questions/17608974/how-i-can-embed-pygal-charts-in-django-templates

finally it works with embed and render_data_uri