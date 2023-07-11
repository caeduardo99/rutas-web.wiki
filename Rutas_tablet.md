# Explicación


`router.py `

Importante el ruteo que se menciono en Sii_seguridad, 
El enrutador se utiliza para controlar todas las operaciones de la base de datos en modelos para diferentes bases de datos
En caso de que una aplicación no esté configurada en settings.DATABASE_APPS_MAPPING, el enrutador
recurrirá a la base de datos predeterminada.

Ejemplo de configuración:
DATABASE_APPS_MAPPING = {'aplicación1': 'db1', 'aplicación2': 'db2'} esto sera en settings.py , esto nos es muy util ya que se trabaja con 2 base de datos diferentes

`Settings.py`

Contiene todos los ajustes del sitio. Es donde registramos todas las aplicaciones que creamos, la localización de nuestros ficheros estáticos, los detalles de configuración de la base de datos, etc, en este caso la conexion a sql server