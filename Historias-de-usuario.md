# Historias de usuario

## _HU01: Asignación de Roles_
Como administrador, quiero asignar roles de Moderador y Soporte, para descentralizar la gestión de la comunidad en la plataforma.

### _<u>Criterios de Aceptación:</u>_
1. El Administrador debe tener una vista de lista de todos los usuarios registrados.
2. Al hacer clic en un usuario, debe aparecer un menú de opciones para "Cambiar Rol".
3. Los roles disponibles a asignar son: "Usuario" (por defecto), "Moderador" y "Soporte".
4. El cambio de rol debe ser inmediato (reflejado en la base de datos tras guardar).
5. Se debe enviar una notificación por correo electrónico al usuario informándole del nuevo rol.
6. El sistema debe registrar el cambio en un log de auditoría (quién hizo el cambio y cuándo).

### _<u>Restricciones:</u>_
* Solo los usuarios con rol "Administrador" pueden ver esta función.
* No se puede eliminar el rol de Administrador al último administrador restante en el sistema.

### _<u>Análisis INVEST:</u>_
**Independiente:** Sí, se puede desarrollar sin depender de otras historias complejas.
**Negociable:** Sí, se podrían agregar más roles en el futuro.
**Valiosa:** Alto, permite escalar la moderación sin saturar al admin principal.
**Estimable:** Sí, es una funcionalidad CRUD estándar.
**Pequeña:** Sí, es una tarea acotada.
**Testeable:** Sí, fácil de probar vía interfaz y base de datos.

## _HU02: Registro y Perfil con Especialidades_
Como usuario, quiero registrarme y gestionar mi perfil con etiquetas de especialidad, para que la comunidad identifique mi nivel de experticia.

### _<u>Criterios de Aceptación:</u>_
1. Durante el registro, el usuario debe poder seleccionar al menos una especialidad de una lista predefinida (ej. Pastelería, Cocina Vegana, Alta Cocina).
2. En el perfil de usuario ("Editar Perfil"), se debe permitir añadir o eliminar estas etiquetas.
3. Las etiquetas seleccionadas deben ser visibles públicamente en la tarjeta de perfil del usuario y junto a sus comentarios/publicaciones.
4. El sistema debe permitir un máximo de 5 etiquetas de especialidad por usuario para evitar el spam.

### _<u>Restricciones:</u>_
* Las especialidades deben cargarse desde una tabla maestra en la base de datos, no ser texto libre.
* El nombre de usuario debe ser único.

### _<u>Análisis INVEST:</u>_
**Independiente:** Depende levemente de la maestra de especialidades, pero se puede usar datos dummy.
**Negociable:** El número máximo de etiquetas es negociable.
**Valiosa:** Alto valor social y de filtrado dentro de la plataforma.
**Estimable:** Fácil de estimar.
**Pequeña:** Medianamente pequeña (puede dividirse en Registro y Edición si es muy grande).
**Testeable:** Muy testeable.

## _HU03: Seguir y Feed Personalizado_
Como usuario, quiero poder seguir a otros cocineros y ver sus actualizaciones en un feed personalizado, para crear una red de contactos profesional.

### _<u>Criterios de Aceptación:</u>_
1. En el perfil de otro usuario, debe existir un botón "Seguir".
2. Al presionar "Seguir", el estado cambia a "Siguiendo" y las publicaciones de ese usuario empiezan a aparecer en mi feed personal.
3. El feed personalizado debe mostrar cronológicamente las recetas, eventos y publicaciones de los usuarios seguidos.
4. Debe existir la opción de "Dejar de seguir" para que sus contenidos dejen de aparecer en mi feed.
5. El contador de "Seguidores" en el perfil ajeno debe incrementarse/decrementarse en tiempo real.

### _<u>Restricciones:</u>_
* No se puede seguir a uno mismo.
* El feed debe cargar los primeros 20 elementos y usar "scroll infinito" o paginación para el resto (para no sobrecargar la base de datos).

### _<u>Análisis INVEST:</u>_
**Independiente:** Depende de que haya contenido generado (otras HU), pero la lógica de "seguir" es independiente.
**Negociable:** La lógica del algoritmo del feed (cronológico vs. relevancia) es negociable.
**Valiosa:** Esencial para la retención de usuarios.
**Estimable:** Requiere estimación cuidadosa en la parte del rendimiento del feed.
**Pequeña:** Puede ser grande si el algoritmo es complejo; idealmente se divide en "Botón Seguir" y "Lógica del Feed".
**Testeable:** Sí.


## _HU04 - Crear y participar en hilos de discusión gastronómica_
### _<u>Descripción: </u>_
Como usuario quiero crear y participar en hilos de discusión gastronómica con publicaciones, votaciones y etiquetas para intercambiar conocimiento entre la comunidad.

### _<u>Criterios de Aceptación:</u>_
1. El usuario autenticado debe poder crear un nuevo hilo indicando:
  * Título obligatorio
  * Contenido obligatorio
  * Al menos una etiqueta
2. Al ingresar a la sección de discusiones, debe mostrarse un listado con todos los hilos disponibles.
3. Cada hilo debe mostrar:
  * Título
  * Autor
  * Número de respuestas
  * Número de votos
4. El usuario debe poder comentar dentro de un hilo existente.
5. El usuario debe poder votar positivamente una publicación o comentario.
6. Si un usuario no está autenticado, solo podrá visualizar los hilos pero no crear ni votar.

### _<u>Análisis INVEST:</u>_
**Independiente:** Se centra en la funcionalidad de discusión, no depende de eventos ni reputación.
**Negociable:** Puede negociarse si las votaciones son solo positivas o también negativas.
**Valiosa:** Permite interacción y generación de comunidad.
**Estimable:** Es bastante especifica para ser desarrollada en aproximadamente una semana.
**Pequeña:** La HU se encuentra bastante acotada y puede evaluarse su alcance y duración.
**Testeable:** La HU se puede probar a partir de cada acción (y determinarse como éxito o fallo).

## _HU05 – Publicar y gestionar eventos gastronómicos_
### _<u>Descripción:</u>_
Como usuario (Pro Curious o Chef) quiero publicar y gestionar eventos gastronómicos y permitir que otros usuarios se inscriban para conectar la comunidad.

### _<u>Criterios de Aceptación:</u>_
1. Solo usuarios con rol Pro Curious o Chef pueden crear eventos.
2. Al crear un evento debe ingresarse:
  * Nombre del evento
  * Tipo (taller, feria o charla)
  * Fecha
  * Ubicación
  * Cupos disponibles
3. El sistema debe mostrar un listado de eventos próximos ordenados por fecha.
4. Cualquier usuario autenticado puede inscribirse si hay cupos disponibles.
5. Cuando los cupos lleguen a 0, el sistema debe indicar “Evento lleno” y deshabilitar la inscripción.
6. El creador del evento debe poder:
  * Editar información
  * Cancelar el evento
7. Si un evento es cancelado, debe mostrarse como “Cancelado”.

### _<u>### _<u>Análisis INVEST:</u>_:</u>_
**Independiente:** Esta historia solo se centra en la gestión de eventos gastronómicos y no depende de otras secciones.
**Negociable:** Puede ajustarse si se permite inscripción sin registro.
**Valiosa:** Genera conexión offline/online entre usuarios.
**Estimable:** Se puede estimar fácilmente la duración por sus funciones CRUD + inscripción.
**Pequeña:** Puede dividirse (crear evento / inscripciones / gestión).
**Testeable:** La HU se puede probar a partir de cada acción (y determinarse como éxito o fallo).

## _HU06 – Sistema de reputación y distintivos_
### _<u>Descripción:</u>_
Como usuario quiero obtener distintivos y niveles de reputación según mi participación para reconocer la calidad de mis aportes dentro de la comunidad.

### _<u>Criterios de Aceptación:</u>_
1. El sistema debe asignar puntos cuando un usuario:
  * Crea un hilo
  * Recibe votos positivos
  * Participa en comentarios
2. Deben existir al menos 3 niveles de reputación definidos.
3. Cuando un usuario alcance el puntaje requerido para un nivel superior, el sistema debe actualizar automáticamente su nivel.
4. El perfil del usuario debe mostrar:
  * Nivel actual
  * Puntos acumulados
  * Distintivos obtenidos
5. Los distintivos deben asignarse automáticamente cuando se cumplan condiciones específicas (ej. 10 publicaciones).
6. Otros usuarios deben poder visualizar el nivel y distintivos del perfil público.

### _<u>### _<u>Análisis INVEST:</u>_:</u>_
**Independiente:** Puede implementarse después de discusiones o eventos.
**Negociable:** Se pueden ajustar reglas de puntos.
**Valiosa:** Incentiva participación de calidad.
**Estimable:** La historia es lo suficientemente acotada como para realizarse en aproximadamente una semana.
**Pequeña:** La HU es esta perfectamente acotada y pueden evaluarse su alcance y duración.
**Testeable:** Se puede validar si el sistema asigna correctamente puntos y niveles.

## _HU07 - Búsqueda avanzada_
### _<u>Descripción:</u>_
Como usuario, quiero buscar recetas y consejos utilizando filtros avanzados (tipo de cocina, ingredientes, dificultad o etiquetas de especialidad) para encontrar información relevante a mis intereses o necesidades culinarias.

### _<u>Criterios de Aceptación:</u>_
1. Debe haber una barra de búsqueda principal y un botón de "Filtros Avanzados".
2. Filtros disponibles:
  * Tipo de cocina (Italiana, Mexicana, etc.).
  * Ingredientes (incluir/excluir).
  * Dificultad (Fácil, Media, Difícil).
  * Etiqueta de especialidad del autor.
  * Tiempo de preparación (máximo X minutos).
3. Los resultados deben ordenarse por relevancia o fecha.
4. Si no hay resultados, mostrar mensaje sugerente "Intenta con otros filtros".

### _<u>Restricciones:</u>_
* La búsqueda debe tardar menos de 2 segundos en responder.
* Los filtros deben ser acumulativos (AND lógico).

### _<u>Análisis INVEST:</u>_
**Independiente:** Depende de que las recetas tengan bien cargados esos metadatos.
**Negociable:** La cantidad de filtros es negociable.
**Valiosa:** Crítico para la usabilidad.
**Estimable:** La complejidad técnica depende del motor de base de datos (SQL vs Elasticsearch).
**Pequeña:** Técnica pequeña, funcionalmente mediana.
**Testeable:** Sí.

## _HU08: CRUD de Recetas (Portafolio)_
### _<u>Descripción: </u>_
Como usuario, quiero publicar, editar y eliminar mis propias recetas (incluyendo ingredientes, pasos, fotos y tiempo de preparación), para mantener un portafolio personal actualizado y compartir mis creaciones con la comunidad.

### _<u>Criterios de Aceptación:</u>_
1. Publicar: Formulario con campos: Título, Descripción corta, Ingredientes (lista dinámica), Pasos (lista ordenada), Fotos (subir hasta 5), Tiempo de preparación, Dificultad.
2. Editar: Solo el autor de la receta ve el botón "Editar". Al guardar, se actualiza la versión existente manteniendo el ID.
3. Eliminar: Solo el autor puede borrar. Debe aparecer una alerta de confirmación "¿Estás seguro?".
4. Vista Previa: Antes de publicar, el usuario debe poder ver cómo quedará la receta.
5. Borradores: Opción para guardar como "Borrador" (no visible para la comunidad).

### _<u>Restricciones:</u>_
* Formatos de imagen aceptados: JPG, PNG. Peso máximo: 2MB.
* No se puede eliminar una receta si tiene comentarios activos de otros usuarios (política de "soft delete" o archivo).

### _<u>Análisis INVEST:</u>_
**Independiente:** Alta, es el núcleo de la aplicación.
**Negociable:** Los campos del formulario pueden cambiar.
**Valiosa:** Máximo (es el propósito principal de la app).
**Estimable:** Estimable, pero consume tiempo en UI (subida de imágenes).
**Pequeña:** Grande (Create + Read + Update + Delete). Se podría dividir.
**Testeable:** Sí.

## _HU09: Mensajería Privada_
### _<u>Descripción: </u>_
Como usuario, quiero enviar mensajes privados a otros usuarios, para consultar detalles específicos de una receta, coordinar asistencia a eventos o establecer colaboración profesional sin exponer la información en el foro público.

### _<u>Criterios de Aceptación:</u>_
1. En el perfil de un usuario, debe haber un botón "Enviar Mensaje".
2. Interfaz de chat tipo lista de conversaciones (izquierda) y ventana de chat (derecha).
3. Se debe poder enviar texto y, opcionalmente, enlaces.
4. El usuario debe recibir una notificación (en app y correo) cuando recibe un mensaje nuevo.
5. No se pueden enviar mensajes a usuarios que te han bloqueado o han desactivado los mensajes.

### _<u>Restricciones:</u>_
* Un usuario nuevo no puede enviar más de 10 mensajes al día (anti-spam) hasta alcanzar cierto nivel de reputación.
* Los mensajes deben cifrarse en reposo (seguridad básica).

### _<u>Análisis INVEST:</u>_
**Independiente:** Bastante independiente.
**Negociable:** El alcance (texto solo vs multimedia) es negociable.
**Valiosa:** Alto para networking.
**Estimable:** Complejidad técnica alta si es en tiempo real (WebSockets).
**Pequeña:** Grande.
**Testeable:** Sí.
## _HU10 - Gestionar publicaciones (Moderador)_
### _<u>Descripción: </u>_
Como moderador quiero poder gestionar las publicaciones realizadas en la web.

### _<u>Criterios de Aceptación:</u>_
1. Al entrar al foro debo poder ver una opción de eliminar la publicación o comentarios de una publicación.
2. Debe abrirse una ventana emergente donde pueda escribir los motivos para eliminar la publicación.
3. En caso de requerir una sanción debe haber un apartado que permita dar una al usuario.
4. Luego de completar el proceso se debe eliminar la publicación y notificar al usuario.

### _<u>Análisis INVEST:</u>_
**Independiente:** La HU es independiente ya que solo se centra en una de las funcionalidades de los moderadores que es eliminar una publicación.
**Negociable:** La HU se puede negociar si requiere más o menos datos de especificación o pasos adicionales para poder eliminar una publicación.
**Valiosa:** La HU es sumamente importante ya que permite controlar los contenidos no apropiados para la plataforma.
**Estimable:** La HU al tener que realizar cambios a tiempo real en la web debería demorar su desarrollo una semana.
**Pequeña:** La HU está perfectamente acotada al ser una funcionalidad de los moderadores.
**Testeable:** La HU se puede testear al eliminar una publicación y que esta si sea eliminada de la web.

## _HU11 - Enviar solicitudes (Soporte)_
### _<u>Descripción: </u>_
Como usuario quiero poder comunicarme con alguien para los problemas que tengo.

### _<u>Criterios de Aceptación:</u>_
1. En el apartado de perfil debe existir un apartado para comunicarme con algún moderador.
2. Al entrar en el apartado se me debe desplegar un menú con una lista de problemas comunes.
3. Debe existir una barra de búsqueda para filtrar los problemas.
4. En caso de no encontrar una solución debe haber un botón que despliegue una ventana emergente para enviar una solicitud.
5. Al llenar la solicitud y hacer el envío me debe llegar una notificación de tiempo de espera.
6. En el mismo apartado de soporte debo encontrar las solicitudes y su estado.
7. Una vez haya pasado el tiempo debo encontrar un comentario de algún moderador dentro de esa solicitud.

### _<u>Análisis INVEST:</u>_
**Independiente:** La HU es independiente ya que se centra en el apartado de soporte.
**Negociable:** La HU se puede negociar para ver que tan detallada tiene que ser una solicitud.
**Valiosa:** La HU es importante ya que es necesario garantizar el buen funcionamiento de la web.
**Estimable:** La HU al tener que tratar con varias solicitudes de diferentes usuarios y respuestas limitadas a moderadores específicos, demoraría entre una a dos semanas.
**Pequeña:** La HU está perfectamente acotada ya que requiere solo de la gestión de solicitudes.
**Testeable:** La HU se puede testear al enviar una solicitud y recibir una respuesta.

## _HU12 - Consultar con IA_
### _<u>Descripción: </u>_
Como usuario quiero poder consultar con la IA diferentes consejos relacionados a la cocina.

### _<u>Criterios de Aceptación:</u>_
1. Debe existir un icono en las pestañas generales fácil de identificar que es de ayuda.
2. Al darle click se debe desplegar un chat donde pueda escribir diferentes preguntas.
3. La IA debe ser capaz de entender la conversación y dar respuestas relacionadas y correctas a lo que se está preguntando.
4. En caso de no poder responder la IA debe responder que no tiene la capacidad para ayudar con esa duda.
5. El chat solo se debe conservar temporalmente hasta que la ventana no se cierre.

### _<u>Análisis INVEST:</u>_
**Independiente:** La HU es independiente ya que se centra en el apartado de un chat con IA.
**Negociable:** La HU se puede negociar la capacidad de la IA y la calidad de respuestas que se quiere dar.
**Valiosa:** La HU es útil para ayudar a los usuarios en mejorar su experiencia navegando por los contenidos de cocina.
**Estimable:** La HU al tratarse de un chat que debe ser entrenado y ajustado podría llevar unas tres semanas aproximadamente para su funcionamiento.
**Pequeña:** La HU está perfectamente acotada ya que requiere solo del funcionamiento de la IA.
**Testeable:** La HU se puede testear al recibir respuestas correctas y coherentes a las preguntas.


