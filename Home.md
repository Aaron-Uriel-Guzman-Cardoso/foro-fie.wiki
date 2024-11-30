Welcome to the foro-fie wiki!
# Datos que necesitamos almacenar
- Cuentas de usuario con sus estatus (común, moderador, administrador), foto de perfil, llaves públicas (esto tiene sentido?), correo (de la escuela únicamente).
- Bandeja de entrada de mensajes privados para los usuarios.
- Listas negras para el sitio con ip's y correos electrónicos.
- Publicaciones conteniendo el texto, imágenes, título y la categoría a la que pertenecen.

Podemos definir las tablas y sus relaciones que ocuparemos en forma de frases:
- Usuarios crean publicaciones.
- Publicaciones pertenecen a categorías.
- Usuarios responden/comentan a publicaciones y otros comentarios.
- Los moderadores y los administradores son usuarios.
- Alumnos se registran e inician sesión como usuarios; usuarios son alumnos.

# Atributos
- Si no se implementa SQL:2011 varios de estos atributos tendrían que ser normalizados para agregar su historial de cambios.

## Cuentas de usuario
- Usuarios tienen nombre de usuario y foto de perfil.
- Descripción de perfil (menor a 256 caracteres).
- Hash de contraseña.
- Salt agregado a la contraseña.
- Estado de uso: bloqueado, no bloqueado. **Lo del baneo se tiene que ver mejor porque tenemos que especificar hasta que tiempo también**
- Identificador de Rango

## Rango
Estos podrían ser común, moderador, administrador. Están almacenados en su propia tabla con:
- Identificador numérico.
- Nombre.

## Privilegios
Contiene los privilegios que puede tener un rango en la red social, pueden ser cosas como editar publicaciones, 

## Estado de cuenta
- Identificador de estado
- Nombre del estado: por ejemplo bloqueado, no bloqueado, priorizado, shadowban.

## Alumnos
- Matrícula como identificador.
- Nombre real.
- Fecha de nacimiento.
- Cuenta: única pero puede ser nula (no estar registrado o haberse eliminado).

## Publicación
- Usuario que la publicó.
- tag asociado
- categoría asociada
- Contenido (en formato markdown).

## comentarios
- hilo al que pertenece.
- contenido (en markdown).
- Comentario al que responde: opcional; puede ser NULL. (NULL no es válido en 1NF).

## Hilo
- Identificador único.
- Estado del hilo: abierto o cerrado.

## tags
- identificador
- nombre del tag

## Categoría
- identificador
- Nombre de la categoría

# Repositorio
El repositorio contendrá todas las capas de desarrollo del proyecto de forma estructurada incluyendo específicamente:
- Esquemas de la base de datos: junto con scripts para su instalación.
- Sitio Web.
- Back end en PHP: siendo este el principal en el proyecto.
