# Hoja de Trabajo – Docker Compose: Flask + PostgreSQL

Aplicación de ejemplo que levanta una API Flask y una base de datos PostgreSQL usando Docker Compose. El servicio Flask expone endpoints para crear y listar mensajes almacenados en PostgreSQL con persistencia a través de un volumen.

## Requisitos
- Docker y Docker Compose v2.

## Cómo ejecutar
1. Construir y levantar los servicios:
   ```bash
   docker compose up --build -d
   ```
2. Verificar contenedores activos:
   ```bash
   docker ps
   ```
3. Probar la aplicación:
   ```bash
   curl http://localhost:8080
   curl -X POST "http://localhost:8080/add?texto=HolaDocker"
   curl http://localhost:8080/list
   ```
4. Comprobar persistencia:
   ```bash
   docker compose down
   docker compose up -d
   curl http://localhost:8080/list
   ```

## Capturas
![Salida de curl listando mensajes](https://i.imgur.com/lgKIEO4.png)
![Docker Desktop mostrando contenedores](https://i.imgur.com/TRPxN5W.png)
## Preguntas y respuestas

**1. ¿Por qué es mejor usar variables de entorno que hardcodear credenciales?**
Porque permiten mantener la información sensible fuera del código fuente, facilitando la seguridad, la portabilidad entre entornos y la administración centralizada de configuraciones.

**2. ¿Qué ventaja ofrece Docker Compose frente a ejecutar contenedores por separado?**
Porque simplifica la gestión de múltiples contenedores al definirlos en un solo archivo, automatizando su creación, red y dependencias con comandos simples como `up` o `down`.

**3. ¿Qué sucede si eliminas el volumen `db_data`?**
Se elimina toda la información persistente almacenada en la base de datos, lo que implica que al reiniciar el servicio, se creará una base vacía sin los datos anteriores.

