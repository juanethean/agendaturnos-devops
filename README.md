# AgendaTurnos — DevOps (Unidad 3)

Portal web estatico de informacion y solicitud de horas medicas servido con Nginx mediante Docker en el puerto 8080, con ruta de verificacion /verificacion.html.

## Ejecucion local
- Levantar servicio: docker compose up -d --build
- Verificar estado: docker compose ps
- Comprobar verificacion: curl -i http://localhost:8080/verificacion.html
- Detener entorno: docker compose down
