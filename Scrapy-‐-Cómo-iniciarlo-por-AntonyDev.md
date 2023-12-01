cd scrapy

python -m venv .

source ./bin/activate # en windows es diferente

pip install scrapy



-----

borra ".spiders" de SPIDER_MODULES y NEWSPIDER_MODULE en ./scrapy/bootcamp_reviews/settings.py



Se ve así:



```

BOT_NAME = "bootcamp_reviews"



SPIDER_MODULES = ["bootcamp_reviews"]

NEWSPIDER_MODULE = "bootcamp_reviews"



# Configuración de la URL de la página web desde la que se desea extraer los comentarios



TARGET_URL = "https://Trycatch-tv/ValidadorBootcamp-backend"

```



---- crea scrapy.cfg en ./scrapy/

```

# Automatically created by: scrapy startproject

#

# For more information about the [deploy] section see:

# https://scrapyd.readthedocs.io/en/latest/deploy.html



[settings]

default = bootcamp_reviews.settings



[deploy]

project = bootcamp_reviews

```



scrapy crawl bootcamp_reviews



\o/



Ahora tienes que cambiar TARGET_URL en settings.py para que todo tenga exito

ahora tienes que añadir eso a tu .gitignore:

# Scrapy

__pycache__

scrapy/*

!scrapy/bootcamp_reviews

!scrapy/bootcamp_reviews.json

!
