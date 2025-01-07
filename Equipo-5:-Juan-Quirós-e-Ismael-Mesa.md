Equipos:

- Equipo 1:
- Equipo 2:
- Equipo 3: Manuel Otero Barbasán y Claudia Teresa Heredia Ceballos
- Equipo 4: Javier Fernández Castillo y Marta Pineda Gisbert
- Equipo 5: Ismael Mesa Zyout y Juan Quirós Portillo

# Nivel de acabado


# Descripción de la aplicación
Horizon Clouds es un ecosistema social diseñado para optimizar la experiencia de planificación, interacción y descubrimiento de viajes. Con un enfoque modular y basado en microservicios, permite a los usuarios gestionar sus perfiles, compartir itinerarios personalizados, conectarse con amigos y explorar publicaciones y recomendaciones en tiempo real.

Los principales componentes de la aplicación incluyen:

**Equipo 1. Gestión de Usuarios** Facilita la creación, autenticación y edición de perfiles, así como la conexión entre usuarios a través de sistemas de amistad, seguidores y notificaciones.

**Equipo 2. Creación y Personalización de Publicaciones** Un espacio donde los usuarios comparten experiencias, fotografías y opiniones sobre destinos y viajes, con funcionalidades interactivas como comentarios, reacciones y reseñas.

**Equipo 3. Creación y Personalización de Itinerarios** Herramientas para diseñar itinerarios detallados, consultar climatología en tiempo real y fomentar la interacción social mediante comentarios y reseñas.

**Equipo 4. Feeds y chat entre usuarios** Un sistema dinámico de recomendaciones que muestra contenido relevante como publicaciones e itinerarios, utilizando algoritmos basados en preferencias. Además permite la interacción entre usuarios a través de un chat privado.

**Equipo 5. Análisis de Interacciones, Reportes y Notificaciones** Proporciona estadísticas sobre los usuario. Permite realizar reportes sobre a otros usuarios y tener una bandeja de notificaciones.

# Descripción de las APIs Rest del equipo 5
## Analytics-Reports
### Descripción General
El microservicio de Analíticas y Reportes proporciona una solución
robusta para recopilar métricas detalladas y gestionar los reportes
relacionados con los itinerarios y las publicaciones de los usuarios. En
el ámbito de analíticas, este servicio estructura los datos en dos áreas
principales: **analíticas de itinerarios** y **analíticas de
publicaciones**. Para los itinerarios, se incluyen métricas como el
total de comentarios, el promedio de comentarios por itinerario, la
cantidad total de reseñas, el puntaje promedio de reseñas (en una escala
de 0 a 5), y la identificación del itinerario mejor valorado. Por otro
lado, en las publicaciones, se miden indicadores como el total de
comentarios, el promedio de comentarios por publicación, el total de "me
gusta", el promedio de "me gusta" por publicación, y la publicación con
mayor cantidad de "me gusta".

En cuanto a los reportes, este microservicio permite gestionar
incidencias reportadas por los usuarios, clasificando las entradas según
el tipo de contenido (publicaciones o itinerarios) y documentando las
razones específicas del reporte. Con un registro preciso de la
información y soporte para auditorías mediante marcas de tiempo
automáticas, esta funcionalidad garantiza un manejo eficiente y
transparente de las incidencias.

En conjunto, este microservicio combina capacidades analíticas avanzadas
y un sistema de gestión de reportes bien estructurado para enriquecer la
experiencia del usuario y mantener la calidad de la plataforma.

### 1. Endpoints para Reportes
**1.1 Crear un reporte**

Los usuarios pueden generar reportes personalizados proporcionando
información clave sobre las métricas y resultados que desean analizar.

-   ** Endpoint**: POST /v1/reports

-   **Propósito**: Facilitar la creación de reportes detallados a partir
    de datos analíticos, permitiendo que los usuarios personalicen los
    reportes según sus necesidades específicas.

**1.2 Obtener detalles de un reporte**

Permite recuperar la información completa de un reporte específico,
incluyendo las métricas analizadas y los resultados obtenidos.

-   **Endpoint**: GET /v1/reports/{reportId}

-   **Propósito**: Brindar acceso a los detalles de los reportes
    generados para que los usuarios puedan analizarlos en profundidad.

**1.3 Obtener reportes por usuario**

Permite recuperar todos los reportes asociados a un usuario específico.

-   **Endpoint**: GET /v1/reports/user/{userId}

-   **Propósito**: Facilitar el acceso a todos los reportes generados
    por un usuario específico para su análisis y revisión.

**1.4 Actualizar un reporte**

Permite actualizar los datos de un reporte existente, incluyendo la
modificación de las métricas y resultados.

-   **Endpoint**: PUT /v1/reports/{reportId}

-   **Propósito**: Proporcionar la flexibilidad de ajustar y actualizar
    los reportes a medida que los datos cambian o evolucionan.

**1.5 Eliminar un reporte**

Los usuarios pueden eliminar reportes de manera permanente.

-   **Endpoint**: DELETE /v1/reports/{reportId}

-   **Propósito**: Garantizar que los usuarios tengan el control total
    sobre sus datos y puedan eliminar reportes innecesarios.

**1.6 Obtener todos los reportes**

Permite recuperar todos los reportes disponibles en el sistema.

-   **Endpoint**: GET /v1/reports

-   **Propósito**: Brindar acceso a todos los reportes generados para su
    análisis y revisión.

### 2. Endpoints para Analíticas**

**2.1 Crear una analítica**

Los usuarios pueden generar analíticas proporcionando información clave
sobre las métricas y resultados que desean analizar.

-   **Endpoint**: POST /v1/analytics

-   **Propósito**: Facilitar la creación de analíticas detalladas a
    partir de datos, permitiendo que los usuarios personalicen las
    analíticas según sus necesidades específicas.

**2.2 Obtener detalles de una analítica**

Permite recuperar la información completa de una analítica específica,
incluyendo las métricas analizadas y los resultados obtenidos.

-   **Endpoint**: GET /v1/analytics/{id}

-   **Propósito**: Brindar acceso a los detalles de las analíticas
    generadas para que los usuarios puedan analizarlas en profundidad.

**2.3 Obtener analíticas por usuario**

Permite recuperar todas las analíticas asociadas a un usuario
específico.

-   **Endpoint**: GET /v1/analytics/user/{userId}

-   **Propósito**: Facilitar el acceso a todas las analíticas generadas
    por un usuario específico para su análisis y revisión.

**2.4 Actualizar una analítica**

Permite actualizar los datos de una analítica existente, incluyendo la
modificación de las métricas y resultados.

-   **Endpoint**: PUT /v1/analytics/{id}

-   **Propósito**: Proporcionar la flexibilidad de ajustar y actualizar
    las analíticas a medida que los datos cambian o evolucionan.

**2.5 Eliminar una analítica**

Los usuarios pueden eliminar analíticas de manera permanente.

-   **Endpoint**: DELETE /v1/analytics/{id}

-   **Propósito**: Garantizar que los usuarios tengan el control total
    sobre sus datos y puedan eliminar analíticas innecesarias.

**2.6 Obtener todas las analíticas**

Permite recuperar todas las analíticas disponibles en el sistema.

-   **Endpoint**: GET /v1/analytics

-   **Propósito**: Brindar acceso a todas las analíticas generadas para
    su análisis y revisión.

**2.7 Crear o actualizar una analítica por usuario**

Permite crear o actualizar una analítica específica para un usuario.

-   **Endpoint**: POST /v1/analytics/user/{userId?}

-   **Propósito**: Facilitar la creación o actualización de analíticas
    detalladas para un usuario específico, permitiendo personalizar las
    analíticas según sus necesidades.

**2.8 Guardar una analítica**

Permite guardar una analítica específica.

-   **Endpoint**: POST /v1/analytics/saveAnalytic/{id?}

-   **Propósito**: Facilitar el almacenamiento de analíticas detalladas,
    permitiendo que los usuarios guarden las analíticas según sus
    necesidades específicas.

### Características del microservicio
El microservicio de **Analytics-Reports** utiliza varios servicios
externos para almacenar datos, manejar la mensajería y proporcionar
autenticación segura. A continuación se detallan los servicios externos
que el microservicio utiliza:

#### 1. **MongoDB (Base de Datos)**

MongoDB es el sistema de base de datos utilizado para almacenar
información relacionada con las **analíticas** y **reportes** de los
usuarios. Esta base de datos almacena datos como métricas, resultados de
análisis, resúmenes y detalles específicos de cada reporte generado.

**MongoDB URI**: `mongodb://localhost:6302/analytics-reports`

MongoDB proporciona un almacenamiento flexible, escalable y de alto
rendimiento para datos no estructurados, lo que facilita la gestión de
grandes volúmenes de datos de analíticas y reportes. Permite almacenar
registros detallados sobre las interacciones de los usuarios con los
informes generados, los resultados de análisis, y los eventos que se
rastrean.

#### 2. **Kafka (Mensajería y Notificaciones)**

Kafka es una plataforma de procesamiento de eventos que se utiliza para
la transmisión de datos en tiempo real entre microservicios. El
microservicio de **Analytics-Reports** está configurado para emitir
eventos relacionados con la creación, actualización y eliminación de
reportes y analíticas. Además, Kafka también se utiliza para la
integración en tiempo real con otros microservicios como **Logger** y
otros servicios relacionados.

**Configuración de Kafka:**

-   `kafkaEnabled: true`

-   `kafkaBroker: localhost:9092`

-   `kafkaTopic: logs`

-   `kafkaServiceName: analytics-reports`

Este sistema de mensajería permite la comunicación asíncrona entre los
microservicios de **Analytics-Reports**, **Logger** y otros servicios,
garantizando una integración fluida y en tiempo real. Los eventos
generados, como la creación o modificación de reportes, son enviados a
través de Kafka para su procesamiento y almacenamiento.

#### 3. **JWT (Autenticación y Autorización)**

El microservicio de **Analytics-Reports** utiliza **JSON Web Tokens
(JWT)** para manejar la **autenticación** y **autorización** de los
usuarios. Esto garantiza que solo los usuarios autenticados y
autorizados puedan crear, editar, o eliminar reportes y analíticas
dentro del sistema. El uso de JWT permite asegurar el acceso a los datos
y funcionalidades del microservicio de manera segura.

**Configuración de JWT**:

-   Configuración JWT: `jwtSecret`: `horizon-secret`

Este enfoque proporciona un sistema robusto de control de acceso,
asegurando que los datos sensibles sobre las analíticas y reportes estén
protegidos y accesibles únicamente por usuarios con permisos
específicos. Además, se verifica que el token sea válido antes de
ejecutar cualquier operación sobre los reportes o las analíticas,
protegiendo así las funcionalidades críticas del sistema.

##  Notifications
### Descripción General
El objetivo del microservicio de **notificaciones** es gestionar el
envío y almacenamiento de notificaciones para los usuarios, tales como
alertas, comentarios, mensajes y otras interacciones relevantes dentro
de una plataforma. A través de este microservicio, los usuarios serán
informados de eventos o cambios significativos a través de
notificaciones, las cuales podrán ser visualizadas y gestionadas.

### **Endpoints para Notificaciones**

**1. Crear una notificación**

Los usuarios pueden generar notificaciones proporcionando información
clave sobre el evento o acción que desean notificar.

-   **Endpoint**: POST /v1/notifications

-   **Propósito**: Facilitar la creación de notificaciones detalladas,
    permitiendo que los usuarios personalicen las notificaciones según
    sus necesidades específicas.

**2. Obtener detalles de una notificación**

Permite recuperar la información completa de una notificación
específica, incluyendo los detalles del evento o acción notificada.

-   **Endpoint**: GET /v1/notifications/{id}

-   **Propósito**: Brindar acceso a los detalles de las notificaciones
    generadas para que los usuarios puedan analizarlas en profundidad.

**3. Obtener notificaciones por usuario**

Permite recuperar todas las notificaciones asociadas a un usuario
específico.

-   **Endpoint**: GET /v1/notifications/user/{userId}

-   **Propósito**: Facilitar el acceso a todas las notificaciones
    generadas para un usuario específico para su análisis y revisión.

**4. Actualizar una notificación**

Permite actualizar los datos de una notificación existente, incluyendo
la modificación de los detalles del evento o acción notificada.

-   **Endpoint**: PUT /v1/notifications/{id}

-   **Propósito**: Proporcionar la flexibilidad de ajustar y actualizar
    las notificaciones a medida que los datos cambian o evolucionan.

**5. Eliminar una notificación**

Los usuarios pueden eliminar notificaciones de manera permanente.

-   **Endpoint**: DELETE /v1/notifications/{id}

-   **Propósito**: Garantizar que los usuarios tengan el control total
    sobre sus datos y puedan eliminar notificaciones innecesarias.

**6. Obtener todas las notificaciones**

Permite recuperar todas las notificaciones disponibles en el sistema.

-   **Endpoint**: GET /v1/notifications

-   **Propósito**: Brindar acceso a todas las notificaciones generadas
    para su análisis y revisión.





