# Router

El archivo `router.py` es importante para el enrutamiento mencionado en `Sii_seguridad`. Este enrutador se utiliza para controlar todas las operaciones de la base de datos en modelos para diferentes bases de datos. En caso de que una aplicación no esté configurada en `settings.DATABASE_APPS_MAPPING`, el enrutador recurrirá a la base de datos predeterminada.

Configuración en settings.py:
```
DATABASES = {
    'main': {
        'ENGINE': config("ENGINE"),
        'NAME': config("MAIN_DB"),
        'USER': config("USUARIO_DB"),
        'PASSWORD': config("PASSWORD_DB"),
        'HOST': config("SERVER_DB"),
        'OPTIONS': {
            'driver': "ODBC Driver 17 for SQL Server",
        }
    },
    'empresa': {
        'ENGINE': config("ENGINE"),
        'NAME': config("EMPRESA_DB"),
        'USER': config("USUARIO_DB"),
        'PASSWORD': config("PASSWORD_DB"),
        'HOST': config("SERVER_DB"),
        'OPTIONS': {
            'driver': "ODBC Driver 17 for SQL Server",
        }
    },
      'default': {
        'ENGINE': config("ENGINE"),
        'NAME': config("EMPRESA_DB"),
        'USER': config("USUARIO_DB"),
        'PASSWORD': config("PASSWORD_DB"),
        'HOST': config("SERVER_DB"),
        'OPTIONS': {
            'driver': "ODBC Driver 17 for SQL Server",
        }
}
}
```

```
DATABASE_ROUTERS = ['rutas_tablet.router.DatabaseAppsRouter']
DATABASE_APPS_MAPPING = {
    'sii_seguridad': 'main',
    'rutas_vendedor': 'empresa',
    
}
```

`Settings.py`

El archivo settings.py contiene todos los ajustes del sitio. Aquí registramos todas las aplicaciones que creamos, la ubicación de nuestros archivos estáticos, los detalles de configuración de la base de datos, los host predeterminados o con una direccion ip fija o dominio

```
STATIC_URL = '/static/'
LOGIN_URL = '/'
```

```
ALLOWED_HOSTS = ['192.168.1.212']
```