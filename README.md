# JHSPEAK — Portfolio

Sitio estático profesional construido con HTML, CSS y JavaScript, sin framework ni proceso de compilación.

## Configuración

Toda la información personal, redes, ID de Discord, tecnologías y proyectos puede gestionarse desde `portfolio.config.json`.

El valor principal de Discord es:

```json
"discordUserId": "1250995575932063878"
```

## Integración de Discord

La presencia utiliza la API pública de [Lanyard](https://lanyard.rest/). Requiere que tu usuario esté registrado en el servicio y no puede mostrar datos privados ni garantizar presencia si el usuario no está monitorizado.

- Se actualiza cada 30 segundos.
- Usa una solicitud HTTP y evita recargar la página.
- Muestra carga, error y estado sin datos.
- Nunca genera ni muestra actividad ficticia.

## Desarrollo local

Sirve el directorio con un servidor local:

```bash
python3 -m http.server 4173
```

Abre `http://localhost:4173`.

## Publicación

GitHub Pages puede publicar directamente el contenido de la rama configurada en Settings → Pages.
