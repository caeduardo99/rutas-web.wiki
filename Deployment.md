# Implementación de la aplicación como Servicio de Windows 

Documentación de lo que hace el codigo [service.py](https://github.com/caeduardo99/rutas-web/blob/main/service.py)

En el service.py 

```
DJANGO_PROJECT_PATH = sustituir ruta del archivo manage.py
LOG_FILE_PATH = sustituir  ruta del log
```

Biblioteca pywin32 instalada. 
Puede instalarse utilizando 

```
pip install pywin32
```

Abrir el terminal en modo administrador y ejecutar los siguientes comandos segun sean necesarios 

```
python service.py install (Instalar el Servicio)
python service.py start (Iniciar el Servicio)
python service.py stop (Detener el Servicio)
python service.py status (Verificar el estado del servicio)
```

# Beneficios

* Disponibilidad continua: Al ejecutar la aplicacion como un servicio, se asegura de que esté siempre en funcionamiento, incluso después de reiniciar el servidor. Esto garantiza una disponibilidad continua de la aplicacion, lo que puede mejorar la experiencia de los usuarios y evitar interrupciones no planificadas.
* Ejecución en segundo plano: Al ejecutarse como un servicio de Windows, la aplicacion se ejecuta en segundo plano, sin necesidad de una sesión de usuario activa. Esto libera recursos del sistema y puede ayudar a optimizar el rendimiento general del servidor.




