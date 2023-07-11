
Documentación de lo que hace el codigo [views.py](https://github.com/caeduardo99/rutas-web/blob/main/rutas_vendedor/views.py)

# Templates
En esta sección se encuentran los archivos HTML de la aplicación, los cuales están conectados a sus respectivas vistas.

A continuación se muestra una lista de los archivos HTML:

![image](https://github.com/caeduardo99/rutas-web/assets/78270693/0e17d133-5370-44f3-86ee-b78d4f1d70af)

# Static

En esta sección se encuentran todos los archivos estáticos, como imágenes, gifs y estilos.

![image](https://github.com/caeduardo99/rutas-web/assets/78270693/0e17d133-5370-44f3-86ee-b78d4f1d70af)

# Views
En esta sección se encuentra la lógica de programación correspondiente a cada vista, tal como se mencionó en la sección de Templates. Cada archivo HTML tiene su función asociada en el archivo views.py.

![image](https://github.com/caeduardo99/rutas-web/assets/78270693/e20217bd-afe3-4fe2-b54f-2cd0ccf3b7b7)

A continuación se muestra un ejemplo:

```
def home(request):
    return render(request, 'home.html', {
    })
```
En este ejemplo, la función home se encarga de renderizar el archivo HTML home.html.