Equipos:

- Equipo 1: Alex García Lanero y José Antonio Medina García
- Equipo 2: Antonio Cabrero García y Luis Alfonso de Alarcón Roldán
- Equipo 3: Manuel Otero Barbasán y Claudia Teresa Heredia Ceballos
- Equipo 4: Javier Fernández Castillo y Marta Pineda Gisbert
- Equipo 5: Ismael Mesa Zyout y Juan Quirós Portillo

# Nivel de acabado
El objetivo principal es aspirar a la máxima nota posible. A priori, por los requisitos que cumplen nuestros microservicios, creemos que el nivel de acabado más acertado es el 7. 

# Descripción de la aplicación
Horizon Clouds es un ecosistema social diseñado para optimizar la experiencia de planificación, interacción y descubrimiento de viajes. Con un enfoque modular y basado en microservicios, permite a los usuarios gestionar sus perfiles, compartir itinerarios personalizados, conectarse con amigos y explorar publicaciones y recomendaciones en tiempo real.

Los principales componentes de la aplicación incluyen:

**Equipo 1. Gestión de Usuarios** Facilita la creación, autenticación y edición de perfiles, así como la conexión entre usuarios a través de sistemas de amistad, seguidores y notificaciones.

**Equipo 2. Creación y Personalización de Publicaciones** Un espacio donde los usuarios comparten experiencias, fotografías y opiniones sobre destinos y viajes, con funcionalidades interactivas como comentarios, reacciones y reseñas.

**Equipo 3. Creación y Personalización de Itinerarios** Herramientas para diseñar itinerarios detallados, consultar climatología en tiempo real y fomentar la interacción social mediante comentarios y reseñas.

**Equipo 4. Feeds y chat entre usuarios** Un sistema dinámico de recomendaciones que muestra contenido relevante como publicaciones e itinerarios, utilizando algoritmos basados en preferencias. Además permite la interacción entre usuarios a través de un chat privado.

**Equipo 5. Análisis de Interacciones, Reportes y Notificaciones** Proporciona estadísticas sobre los usuario. Permite realizar reportes sobre a otros usuarios y tener una bandeja de notificaciones.

# Descomposición de microservicios
![Captura de pantalla 2025-01-08 175319](https://github.com/user-attachments/assets/eb27544a-4f65-45b3-b7a8-c187dd9deec6)



# Diagrama de arquitectura
![401153498-8e051b79-3397-44a2-9c66-e87f5c73fa5e](https://github.com/user-attachments/assets/a7f22f44-c3a4-472d-a67c-d8c99b59e78e)

# Customer Agreement
El Customer Agreement está accesible en este link:
https://github.com/HorizonClouds/horizon-infrastructure/wiki/Customer-Agreement-Horizon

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

### 2. Endpoints para Analíticas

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

### Características del microservicio
El microservicio de Notificaciones proporciona la opción de generar
notificaciones que alerten al usuario de que tiene tareas nuevas. Cuenta
con un sistema de conteo de notificaciones no leídas para informar al
usuario.

#### 1. **MongoDB (Base de Datos)**

Al igual que en el microservicio de analíticas y reportes, el
microservicio de notificiaciones utiliza mongoDB para almacenar los
datos de las notificaciones generadas. En ella almacenamos datos como un
correo electrónico, el tipo de notificación o el estado de la misma.
observar el estado de la notifcación

**MongoDB URI**: `mongodb://localhost:6304/notifications`

#### 2. **Kafka (Mensajería y Notificaciones)**

Al igual que en el otro microservicio, también hemos utilizado kafka.
Este servicio nos permite conectar este microservicio con otros, de tal
manera que al ocurrir un evento en otro micorservicio, también tenga un
impacto en este. Por ejemplo, al crearse un reporte, también se creará
una notificación asociada a ese reporte.

**Configuración de Kafka:**

-   `kafkaEnabled: true`

-   `kafkaBroker: localhost:9092`

-   `kafkaTopic: logs`

-   `kafkaServiceName: notifications`

Los eventos generados son enviados a un topic específico en Kafka
llamado "logs", permitiendo la integración con otros microservicios y
sistemas para procesar y actuar sobre los eventos en tiempo real.

#### 3. **JWT (Autenticación y Autorización)**

El microservicio de notificaciones tambien utiliza JWT para la
autenticación y autorización, ya que no tendría sentido acceder al
servicio de notificaciones sin haber iniciado sesión, por ejemplo. Todo
es exactamente igual que en microservicio de analíticas y reportes.

#### 4. SendGrid (Envío de correos electrónicos)

El servicio `SendGrid` está destinado a enviar correos electrónicos cada
vez que se crea una nueva notificación. Esto es útil para mantener a los
usuarios o administradores informados sobre las actividades relevantes
que ocurren dentro de la aplicación.

**Configuración del Servicio de Correo Electrónico:**

-   `SENDGRID_API_KEY`: Es la clave de API proporcionada por SendGrid,
    que permite a la aplicación autenticar las solicitudes para enviar
    correos electrónicos. Se obtiene de las variables de entorno para
    proteger la clave y evitar exponerla en el código.

-   `FROM_EMAIL`: Es la dirección de correo electrónico que se utilizará
    como remitente para los correos enviados.

**Propósito:**

El servicio se utiliza para enviar notificaciones automáticas a una
dirección de correo específica cada vez que se crea una nueva
notificación dentro del sistema. Esto puede ser útil para:

-   Informar a los administradores sobre la creación de nuevas
    notificaciones.
-   Mantener un registro de las acciones realizadas dentro de la
    aplicación.
-   Brindar alertas sobre eventos importantes a los usuarios
    autorizados.

**Cómo Funciona:**

-   Creación de la Notificación: Cada vez que se crea una nueva
    notificación en el sistema, el servicio de correo electrónico se
    activa.

-   Envío del Correo: Utilizando la clave de API de SendGrid
    (SENDGRID_API_KEY), se realiza una solicitud a la API de SendGrid
    para enviar un correo electrónico desde FROM_EMAIL a la dirección
    configurada, informando sobre la creación de la notificación.

-   Seguridad y Autenticación: El uso de SENDGRID_API_KEY garantiza que
    las solicitudes de envío de correo sean seguras y autenticadas,
    evitando que servicios no autorizados envíen correos a través de la
    API de SendGrid.

**Beneficios:**

- Automatización: Cada vez que se genera una nueva notificación, se envía
automáticamente un correo de alerta sin intervención manual. 
- Seguridad: El uso de la clave de API de SendGrid garantiza que solo las solicitudes
legítimas y autorizadas puedan enviar correos electrónicos. 
- Registro: Los correos electrónicos actúan como un registro de las notificaciones
enviadas, lo que facilita la trazabilidad de las acciones.

# Justificación de Requisitos
Se marcará con **A** los requisitos que cumpla el microservicio Analytics-Reports y con
**N** los que cumpla el de Notifications
## Requisitos de microservicio básicos
### 1. API REST con Métodos HTTP Estándar y Manejo de Errores Personalizados (A, N)
Ambos microservicios ofrecen una API RESTful que emplea los métodos HTTP
estándar: **GET**, **POST**, **PUT** y **DELETE** para interactuar con
los recursos, como las analíticas, los reportes y las notificaciones.
Estos métodos están diseñados para permitir realizar las operaciones
básicas de CRUD (Crear, Leer, Actualizar, Eliminar) de forma eficiente y
clara.

Además, la API incluye un manejo robusto de errores utilizando códigos
de estado HTTP específicos y errores personalizados, lo que facilita la
identificación de problemas y mejora la experiencia del usuario.

**Ejemplo de método:**
- **GET**: Este método se utiliza para obtener información de los
    recursos. En el caso del microservicio de **Analytics-Reports**, el
    endpoint `GET /v1/analytics/{id}` permite recuperar los detalles de
    una analítica específica, y `GET /v1/analytics` devuelve todas las
    analíticas disponibles.
**Ejemplos de código de estado y manejo de errores:**
-   **200 OK**: Este código se devuelve cuando una solicitud se procesa
    correctamente. Ejemplo: al recuperar una analítica existente o una
    lista de analíticas, como en `GET /v1/analytics`.
-   **404 Not Found**: Se utiliza cuando no se encuentra el recurso
    solicitado. Si se hace una solicitud a `GET /v1/analytics/{id}` con
    un ID no válido o inexistente, el servicio devolverá un error
    `NotFoundError`.
### 2. Mecanismo de autenticación (A, N)
Ambos microservicios utilizan JWT (JSON Web Tokens) para verificar la identidad
del usuario y aplicar restricciones. Esto permite un control granular del acceso 
a la API, garantizando la seguridad.

### 3. Frontend para realizar todas las operaciones de la API (A, N)
El frontend es la interfaz visible que permite a los usuarios
interactuar con la API. Es lo más intuitiva posible, de modo que no se requiera
un alto nivel de conocimiento por parte del usuario.

### 4. Despliegue accesible desde la nube ()

### 5. API accesible con versionado (A, N)

El versionado en la API asegura la compatibilidad a lo largo del tiempo
y permite implementar cambios sin afectar a usuarios de versiones
anteriores.En este proyecto, la API está versionada usando un esquema
basado en el prefijo de la ruta, asegurando que los clientes puedan
consumir recursos de manera predecible.

**Ejemplo:**
- El archivo de rutas `analyticRoute.js` y `reportRoute.js` en el
        microservicio analytics-Reports o el `notificationRoute.js` en
        el microservicio de notifications implementan el versionado
        explícitamente.

### 6. Documentación de operaciones API (petición y respuesta) (A, N)

La documentación de operaciones de la API es crucial para que los
desarrolladores puedan entender y consumir los recursos del sistema de
manera correcta. En este proyecto, la documentación describe las
peticiones y respuestas de los endpoints del microservicio de
analytics-reports y notifications. Se detallan los tipos de datos que
los usuarios deben enviar y esperar recibir, y se definen las respuestas
de error adecuadas.
**Ejemplo:**
-   El archivo `analyticValidator.js` y `reportValidator.js` definen
        las reglas de validación para los datos de analíticas y
        reportes, asegurando que las peticiones sean correctas antes de
        procesarlas.

### 7. Persistencia con MongoDB o NoSQL (A, N)

La persistencia en una base de datos NoSQL, como MongoDB, permite
almacenar y recuperar los datos de manera eficiente. En este proyecto,
MongoDB se usa como la base de datos para persistir reportes y
analíticas asociadas a los usuarios. A continuación se detallan las
evidencias de cómo se implementa la persistencia utilizando MongoDB.
**Ejemplo:**
-   En el archivo `connection.js` se gestiona la conexión a MongoDB.
        Se incluye la opción de conectarse a una base de datos en
        memoria durante las pruebas, lo que permite realizar pruebas
        unitarias sin necesidad de depender de una base de datos
        persistente.

### 8. Validación pre-guardado en DB (ej. mongoose) (A)

La validación pre-guardado en la base de datos es una práctica crucial
para asegurar que los datos cumplen con ciertos requisitos antes de ser
persistidos. Se utiliza Mongoose, una librería de modelado de objetos
para MongoDB, que permite implementar validaciones directamente sobre
los esquemas de datos. Esto asegura que los datos sean correctos y
consistentes antes de ser guardados en la base de datos.
**Ejemplo:**
-   El archivo `reportModel.js` define el esquema de los reportes en
        MongoDB utilizando Mongoose. El esquema incluye validaciones
        para los campos como `userId`, `type`, `resourceId` y `reason`.
        Esto asegura que los datos almacenados en la base de datos
        cumplan con los requisitos esperados.

### 9. Código fuente en GitHub usando GitHub Flow (A, N)

Todo el código del proyecto está subido a GitHub y se ha seguido Github flow.
Además, se ha hecho uso de Github Actions para compilar código y probar los test.

### 10. Imagen Docker del proyecto (**A, N**)

Para este requisito, se ha utilizado Docker para empaquetar el
microservicio de reportes y analíticas en una imagen contenedora. Docker
permite crear un entorno aislado donde la aplicación puede ejecutarse
sin depender de la infraestructura subyacente, lo que facilita la
distribución y ejecución en diferentes entornos. La imagen Docker se
construye a partir del archivo `Dockerfile`, y luego se sube a un
repositorio (Docker Hub) mediante GitHub Actions, como se especifica en
el archivo `docker.yml`.

### **11. Pruebas (positivas y negativas) funciones backend. (A, N)**

Para cumplir con este requisito, se ha implementado un conjunto completo
de pruebas automatizadas que cubren tanto los casos de uso positivos
como negativos para las funciones del backend. Estas pruebas aseguran
que las funcionalidades del sistema respondan correctamente ante
entradas válidas (pruebas positivas) y manejan adecuadamente los errores
y condiciones inválidas (pruebas negativas).

Durante estas pruebas, se comprueban los componentes internos, es decir,
no se accede a la base de datos para obtener los resultados. Por ello,
se utilizan Mocks para simular el comportamiento.

**Ejemplos de pruebas creadas para funciones del backend:**

**Gestión de reportes:**

-   **Pruebas Positivas:** Se garantiza que los reportes se creen
    correctamente, que los reportes puedan ser obtenidos por su ID, y
    que se devuelvan las respuestas correctas con el formato esperado.

-   **Pruebas Negativas:** Se verifica que, si se intenta crear un
    reporte con datos inválidos o si se intenta acceder a un reporte
    inexistente, el sistema devuelva un código de error apropiado (400,
    404, etc.).

### 12. Pruebas de integración con la base de datos (A, N)

Se ha implementado un conjunto robusto de pruebas de integración para
garantizar la correcta interacción entre el backend y la base de datos.
Para ello, se ha utilizado MongoDB Memory Server, que proporciona un
entorno de base de datos MongoDB en memoria, ideal para realizar pruebas
sin afectar una base de datos real. Estas pruebas cubren los escenarios
de creación, lectura, actualización y eliminación de reportes y
analíticas, asegurando que la integración con la base de datos sea
correcta.

**Ejemplo:**
-   En `report.test.js` se validan pruebas como, por ejemplo, que un
    reporte se agrega correctamente a la base de datos cuando se envía
    una solicitud POST con datos válidos. También se prueban la
    obtención, actualización y eliminación de reportes para asegurar que
    estas operaciones interactúan correctamente con la base de datos.

## Requisitos de microservicio avanzados
### 1. Implementar un frontend con rutas y navegación
Se ha implementado un frontend que gestiona las diferentes rutas de cada microservicio,
de manera que se cree una interfaz de usuario intuitiva y por la que se puede navegar para
acceder a las diferentes funciones que ofrece nuestro microservicio.

### 2. Implementar pruebas en la interfaz de usuario

### 3. Implementar un mecanismo de autenticación basado en JWT o equivalente
Como se ha comentado anteriormente, se ha utilizado JWT como mecanismo de autenticación y autorización.
Esta herramienta nos permite restringir el uso de ciertas funciones para aquellos usuarios que no cumplan
determinados requisitos.

### 4. Implementar mecanismos de gestión de la capacidad como throttling o feature toggles
En el microservicio de notificaciones se ha implementado un throttling para gestionar la saturación del servidor.
Con este mecanismo, definido en el archivo `throttleManager`, podemos hacer saltar un error que mostrará 
"Too many requests. Please try again later" si se intenta hacer una llamada antes del tiempo de espera.

### 5. Consumir alguna API externa a través del backend o algún otro tipo de almacenamiento de datos en cloud como Amazon S3
Se ha utilizado SendGrid en el microservicio de notificaciones para enviar un correo electrónico cuando se cree una notificación.
De esta manera, conseguimos automatizar este proceso y se enviará un correo cada vez que se cree una notificación.

## Requisitos de aplicación avanzados
### - Tener un frontend común que integre los frontends de cada uno de los microservicios
Se ha creado un frontend común que integra todos los microservicios, de manera que se pueda navegar entre microservicios desde una misma interfaz de usuario.
### - Hacer uso de un API Gateway con funcionalidad avanzada como un mecanismo de throttling o de autenticación.
Se ha hecho uso de un Api Gateway con throttling, para gestionar el colapso, y JWT para la autenticación.
### - Hacer uso de un sistema de comunicación asíncrono mediante un sistema de cola de mensajes para todos los microservicios
Se ha utilizado Kafka como sistema de comunicación asíncrono.
### - Tener el API REST documentado con swagger (OpenAPI).

# Rendimiento de esfuerzo

El enlace al clockify del proyecto es el siguiente:
https://app.clockify.me/shared/677dfb67060a2a4e14186ff2

# Vídeo de demostración

https://www.loom.com/share/f4df6da7afca4954848f6c27de44d06c?sid=bbe8cb33-5ae8-41bd-b081-8d90671e3f7b

