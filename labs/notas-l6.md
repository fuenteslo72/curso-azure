for i in 1 2 3 4 5; do ./scripts/cache-aside.sh 60; done

    MISS → PostgreSQL | clave alumno10:items | 4240 ms (incluye pedir el token y arrancar el contenedor) | caduca en 59 s
    [{"id":"SRV-001","nombre":"Catálogo de pruebas","equipo":"Plataforma","estado":"activo"}, 
    {"id":"SRV-002","nombre":"Registro de eventos","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-003","nombre":"Panel de métricas","equipo":"Frontend","estado":"en revisión"}, 
    {"id":"SRV-004","nombre":"Cola de notificaciones","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-005","nombre":"Exportador de informes","equipo":"Datos","estado":"retirado"}, 
    {"id":"SRV-006","nombre":"Servicio del alumno","equipo":"Curso Azure","estado":"activo"}]
    HIT  → Redis | clave alumno10:items | 1552 ms (incluye pedir el token y arrancar el contenedor) | caduca en 56 s
    [{"id":"SRV-001","nombre":"Catálogo de pruebas","equipo":"Plataforma","estado":"activo"}, 
    {"id":"SRV-002","nombre":"Registro de eventos","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-003","nombre":"Panel de métricas","equipo":"Frontend","estado":"en revisión"}, 
    {"id":"SRV-004","nombre":"Cola de notificaciones","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-005","nombre":"Exportador de informes","equipo":"Datos","estado":"retirado"}, 
    {"id":"SRV-006","nombre":"Servicio del alumno","equipo":"Curso Azure","estado":"activo"}]
    HIT  → Redis | clave alumno10:items | 1423 ms (incluye pedir el token y arrancar el contenedor) | caduca en 53 s
    [{"id":"SRV-001","nombre":"Catálogo de pruebas","equipo":"Plataforma","estado":"activo"}, 
    {"id":"SRV-002","nombre":"Registro de eventos","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-003","nombre":"Panel de métricas","equipo":"Frontend","estado":"en revisión"}, 
    {"id":"SRV-004","nombre":"Cola de notificaciones","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-005","nombre":"Exportador de informes","equipo":"Datos","estado":"retirado"}, 
    {"id":"SRV-006","nombre":"Servicio del alumno","equipo":"Curso Azure","estado":"activo"}]
    HIT  → Redis | clave alumno10:items | 1495 ms (incluye pedir el token y arrancar el contenedor) | caduca en 50 s
    [{"id":"SRV-001","nombre":"Catálogo de pruebas","equipo":"Plataforma","estado":"activo"}, 
    {"id":"SRV-002","nombre":"Registro de eventos","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-003","nombre":"Panel de métricas","equipo":"Frontend","estado":"en revisión"}, 
    {"id":"SRV-004","nombre":"Cola de notificaciones","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-005","nombre":"Exportador de informes","equipo":"Datos","estado":"retirado"}, 
    {"id":"SRV-006","nombre":"Servicio del alumno","equipo":"Curso Azure","estado":"activo"}]
    HIT  → Redis | clave alumno10:items | 1450 ms (incluye pedir el token y arrancar el contenedor) | caduca en 47 s
    [{"id":"SRV-001","nombre":"Catálogo de pruebas","equipo":"Plataforma","estado":"activo"}, 
    {"id":"SRV-002","nombre":"Registro de eventos","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-003","nombre":"Panel de métricas","equipo":"Frontend","estado":"en revisión"}, 
    {"id":"SRV-004","nombre":"Cola de notificaciones","equipo":"Backend","estado":"activo"}, 
    {"id":"SRV-005","nombre":"Exportador de informes","equipo":"Datos","estado":"retirado"}, 
    {"id":"SRV-006","nombre":"Servicio del alumno","equipo":"Curso Azure","estado":"activo"}]
