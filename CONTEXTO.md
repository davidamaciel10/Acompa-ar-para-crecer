# Contexto: Acompañar para Crecer y GEOTECH

Este repositorio reúne un solo proyecto con dos partes:

- **Acompañar para Crecer:** voluntariado de apoyo escolar y acompañamiento para chicos y adolescentes.
- **GEOTECH:** programa de tecnología educativa (diseño 3D, robótica e inteligencia artificial) con clases los sábados.

Este archivo junta lo que quedó de tres sesiones anteriores de Claude Code ("Asistencia apoyo", "Clase HTML y proyectos" y "Reels de evento escolar"), para retomar el trabajo desde un solo lugar. El repositorio es público: no subir datos personales de los chicos ni contraseñas.

## Qué hay en el repositorio

| Carpeta o archivo | Qué es |
|---|---|
| `index.html`, `styles.css`, `logo.png` | Página de presentación de Acompañar para Crecer (se publica con GitHub Pages). |
| `asistencia/` | App web para tomar asistencia (instalable en el celular, `manifest.json`). |
| `backend/` | Servidor Node (`server.js`) que lee y escribe las personas en una planilla de Google. Variables en `.env.example`. |

### App de asistencia (mayo 2026, todo unido a `main`)
- Endpoints `GET`, `POST`, `PUT` y `DELETE /personas`.
- Acepta personas sin DNI con un ID generado a partir de la fila.
- Filtro por actividad y selector de fecha con calendario.
- La URL del backend está fija en el front.

## GEOTECH: clase de HTML y control del auto

En la rama `claude/html-class-projects-qhqgdo` (1 commit, **todavía sin unir a `main`**) está la carpeta `clase-html/`:
- `index.html`: diapositivas de la clase 1 de HTML.
- `panel-control.html`: panel web del auto, con botones de movimiento (adelante, atrás, izquierda, derecha, frenar) y de motor (eléctrico y combustión).
- `README.md`: guía de la clase.

El auto de la clase de los sábados:
- Diseño 3D en Tinkercad de 15 × 25 cm, con 2 motores (uno a combustión y uno eléctrico) y rueda loca.
- Idea acordada: la placa del auto funciona como punto de acceso (genera su propia red WiFi), sirve `panel-control.html` y mueve los motores con cada botón. No hace falta internet.
- **Falta:** todo el firmware. Quedaron 3 preguntas sin responder antes de escribirlo:
  1. Qué placa tiene el auto (ESP32, ESP8266, Arduino u otra).
  2. Cómo están armados físicamente los motores hoy.
  3. Qué parte del diseño hay que corregir (panel web, diseño 3D, electrónica o firmware).

## Difusión en redes

- Noviembre 2026: reels del evento escolar, con efectos de sonido, transiciones y caras de los chicos tapadas, más portada de Instagram y foto de perfil de 1080 × 1080 (logo centrado con anillo de colores). Esos archivos no están en el repositorio.
- Está pendiente un plan de reels para difundir GEOTECH y gestionar el permiso de uso de imagen de los chicos.

## Próximos pasos posibles

1. Unir la rama de la clase de HTML a `main`.
2. Responder las 3 preguntas del auto y escribir el firmware.
3. Armar el plan de reels de GEOTECH.
