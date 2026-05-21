# Prueba Técnica: Ingeniero de Soporte N3 - Diagnóstico de Microservicios

## Escenario
Se ha reportado una caída crítica en el portal de clientes. El equipo de Nivel 2 escaló el caso indicando que, tras el último despliegue, el servicio no responde correctamente. Tu misión es estabilizar el entorno, identificar las fallas y asegurar la comunicación entre los componentes.

## Arquitectura del Entorno
El sistema consta de tres capas corriendo en contenedores Docker:
1. **nginx-proxy**: Balanceador de carga y punto de entrada (Puerto 8080).
2. **api-service**: Lógica de negocio (Node.js).
3. **database**: Motor de base de datos (PostgreSQL).

## Puertos y Rutas Importantes

### Puertos expuestos (host)
- **8080/tcp**: Entrada pública por Nginx (http://localhost:8080).

### Puertos internos (red Docker)
- **nginx-proxy**: escucha en **80/tcp** dentro del contenedor.
- **api-service**: escucha en **4500/tcp** dentro del contenedor (definido por `target_output`).
- **database**: escucha en **5432/tcp** dentro del contenedor (PostgreSQL).

### Ruteo interno esperado
- **Nginx -> API**: `api-service:4500`
- **API -> DB**: `database:5432`

### Endpoints de validación
- **Sistema completo**: `GET http://localhost:8080`
- **API directa (interno)**: `GET http://api-service:4500` (desde contenedores)


## Desarrollo y Solución del Incidente

Durante el diagnóstico se detectaron varias configuraciones erróneas que afectaban aspectos de contenedores y de red. Se aplicaron los siguientes correctivos:

### 1. Memoria insuficiente para el contenedor de la API
El contenedor `lappiz-api` fallaba con código de error al iniciar indicando "Minimum memory limit allowed is 6MB". 

### 2. Error de Comunicación entre Node.js y la Base de Datos
Al ejecutar el servicio Node, este regresaba internamente un Error 503 ("Bd No conectada"). 

### 3. Error 502 Bad Gateway (Nginx Proxy)
Si bien la API estaba viva, Nginx retornaba un "Bad gateway" y no existía comunicación exterior al ingresar por `localhost:8080`.

### PLUS (+) - Healthcheck

Para prevenir caídas o estados frágiles cuando todos los servicios suben a la misma vez, se agregó lo siguiente:
1. Función `healthcheck` dentro de la definición del contenedor `database`, disparando validaciones con el comando base de la imágen `pg_isready -U admin -d main_db`.
2. Restricción estricta de inicio condicionado en el `api-service` agregando `depends_on`, donde se verifica que el estado de salud de la base de datos resulte "saludable" (`condition: service_healthy`) antes de lanzar el Node server. 
Con esto se garantizó que la API no hiciera intentos conectivos a la DB si Postgres todavía no había levantado sus manejadores.

---

## Proceso Completo 
1. Levanté el entorno con Docker Compose y revisé el error de arranque en el servicio de la API.
2. Corregí el límite de memoria para que el contenedor iniciara correctamente.
3. Probé la API desde dentro del contenedor y verifiqué el error 503 relacionado con la base de datos.
4. Ajusté el hostname de la base de datos para que la API se conectara al servicio correcto.
5. Probé el acceso externo mediante el proxy y validé el error 502 de Nginx.
6. Corregí el puerto upstream en la configuración de Nginx.
7. Agregué healthcheck y dependencia de salud para evitar condiciones de carrera.
8. Validé la salida final con respuesta HTTP 200.

## Errores Identificados 
1. Error de Docker al crear el contenedor de la API por límite de memoria inferior al mínimo permitido.
2. Error 503 en la API al intentar conectarse a la base de datos usando un hostname incorrecto.
3. Error 502 en el proxy por apuntar al puerto equivocado del servicio de API.
4. Riesgo de condición de carrera al iniciar la API antes de que Postgres estuviera listo.

## Acciones Preventivas Recomendadas
Para evitar estos errores en el futuro, recomiendo implementar las siguientes prácticas:

1. Establecer límites de recursos realistas para servicios de runtime (por ejemplo, Node.js y Nginx), evitando valores inferiores a mínimos del motor Docker.
2. Usar el DNS interno de Docker Compose para la comunicación entre servicios (nombre del servicio en lugar de localhost).
3. Documentar los puertos internos y externos de cada servicio en un diagrama de arquitectura y mantenerlos sincronizados entre variables de entorno y configuración de Nginx.
4. Incorporar healthchecks en servicios críticos (como bases de datos) y usar dependencias de salud para evitar arranques prematuros.
5. Añadir pruebas de humo (smoke tests) automatizadas tras el despliegue: un curl o wget interno, y un acceso externo vía proxy.
6. Mantener un checklist de despliegue con validaciones mínimas antes de subir cambios a producción.
<!-- fin -->
