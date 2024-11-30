# ¿Qué datos necesitamos almacenar?
- Cuentas de usuario, las cuales tienen estatus (común, moderador, administrador), foto de perfil, contraseña y correo (de la escuela únicamente).
- Publicaciones conteniendo el texto, imágenes, título y la categoría a la que pertenecen.
- Listas negras para el sitio con ip's y correos electrónicos que no tienen permitido acceder al sitio web.

# Relaciones de las entidades
Podemos definir las tablas y sus relaciones que ocuparemos en forma de frases:
- Usuarios crean publicaciones.
- Usuarios son alumnos y personal administrativo.
- Puedes encontrar publicaciones en su respectiva categoría.
- Usuarios responden/comentan a publicaciones y a otros comentarios de la misma publicación.
- Los alumnos se registran e inician sesión como usuarios.

# Tablas
A continuación listo las tablas con su nombre (en singular) y sus posibles atributos así como restricciones.
## Cuenta (de usuario)
- Nickname y foto de perfil.
- Descripción de perfil (menor a 256 caracteres).
- _Hash_ de la contraseña junto al _salt_ utilizado.
- Identificador de rango interno.

## Rango
Estos son los rangos que puede tener una cuenta de usuario, es decir, un usuario podrá ser administrador, moderador o usuario común.
- Identificador numérico.
- Nombre del rango.

## Privilegio-Rango
Dado que muchos rangos tienen muchos privilegios, y estos son comunes a varios rangos, los privilegios para cada rango son especificados aquí:
- Identificador de rango interno.
- Privilegio asignado.

## Privilegio
Cada rango tiene un conjunto de privilegios, los privilegios que pueden contener los rangos son almacenados en la tabla privilegio.
- Identificador.
- Nombre de privilegio.

## Historial Expulsión/Ban
- Identificador de usuario
- Identificador de expulsión.
- Motivo de expulsión.
- Fecha de inicio, y fecha de final.

## Expulsión/ban
Esta tabla almacena los distintos tipos de expulsiones registrados para el sistema de bases de datos.
- Identificador de estado
- Nombre del estado: por ejemplo bloqueado, no bloqueado, priorizado, shadowban.

## Alumnos
- Matrícula como identificador.
- Nombre real.
- Fecha de nacimiento.

## Alumno-cuenta
Tabla que almacena las correspondencias de alumno a cuenta, se tiene que hacer de forma que un alumno tenga una y solo una cuenta.
- Matrícula alumno
- Identificador de cuenta.

## Publicación
- Usuario que la publicó.
- Fecha de publicación.
- categoría asociada.
- Contenido (en formato markdown).

## Publicación-Tag
- Identificador de publicación
- Tag presente en la publicación.

## Comentario
- Publicación a la que pertenece.
- Usuario que comenta.
- Fecha de comentario.
- contenido (en markdown).

## Respuesta
- Identificador de comentario respuesta.
- Identificador de comentario al que responde.
- Será necesaria una restricción que verifique que un comentario no se responde a si mismo.
- Es necesario crear esta entrada al mismo tiempo que cuando ser crea el comentario, por lo que deben estar en la misma transacción.

## tags
- identificador
- nombre del tag

## Categoría
- identificador
- Nombre de la categoría
