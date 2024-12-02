# Especificación
## Datos a almacenar
- Cuentas de usuario: estás tienen un rango (conjunto de privilegios), foto de perfil, contraseña y correo (de la escuela únicamente).
- Publicaciones conteniendo que contienen texto, título, enlaces a imágenes, categoría a la que pertenecen y múltiples etiquetas.
- Listas negras: direcciones IP y correos electrónicos que no tienen permitido al sitio web.

## Relaciones de las entidades
Podemos definir las tablas y sus relaciones que ocuparemos en forma de frases:
- Usuarios crean publicaciones.
- Usuarios son alumnos y personal administrativo.
- Puedes encontrar publicaciones en su respectiva categoría.
- Usuarios responden/comentan a publicaciones y a otros comentarios de la misma publicación.
- Los alumnos se registran e inician sesión como usuarios.

## Entidades y sus atributos
A continuación listo las tablas con su nombre (en singular) y sus posibles atributos así como restricciones.
- Cuenta de usuario: serán las cuentas que podrán interactuar en la red social.
    - Nickname y foto de perfil.
    - Descripción de perfil: una descripción textual de ellos mismos que no rebase los 256 caracteres.
    - Contraseña: un _hash_ de verificación junto con su _sal_ para la verificación del ingreso de una contraseña correcta.
    - Correo electrónico.
- Alumno: un alumno será una entidad distinta a la cuenta de usuario, podrá o no estar registrado, y tendrá cuando mucho una cuenta en la red social.
    - Matrícula.
    - Nombre completo.
    - Fecha de nacimiento.
- Cuenta de alumno: tabla que almacena las correspondencias de alumno a cuenta, cada alumno tendrá a lo mucho una cuenta.
    - Matrícula alumno
    - Identificador de cuenta.
- Grupo: roles o grupos de usuarios, grupos internos que representarán al conjunto de privilegios que tendrá uno o varios usuarios. Ejemplos de grupos: administrador, moderador, común, restringido.
    - Identificador numérico.
    - Nombre del rango.
- Privilegios del grupo: dado que muchos rangos tienen muchos privilegios, y estos son comunes a varios rangos, los privilegios para cada rango son especificados aquí:
    - Identificador de rango interno.
    - Privilegio asignado.
- Privilegio: cada rango tiene un conjunto de privilegios, los privilegios que pueden contener los rangos son almacenados en la tabla privilegio.
    - Identificador.
    - Nombre de privilegio.
- Expulsiones: restricciones totales del uso del sitio web.
    - Identificador de usuario bloqueado.
    - Motivo de expulsión.
    - Fecha de inicio, y fecha de final.
- Publicación:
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
