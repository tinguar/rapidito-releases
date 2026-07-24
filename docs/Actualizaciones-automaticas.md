# Actualizaciones automáticas

Rapidito instalado usa `electron-updater` y consulta este repo.

## Flujo para el usuario

1. Al abrir la app (o al pulsar **Buscar updates**), comprueba si hay una versión más nueva.
2. Si hay update, lo descarga en segundo plano.
3. Cuando termina, el botón pasa a **Actualización lista**.
4. Al pulsarlo, confirma → la app se cierra, instala y reinicia.
5. Si no pulsas el botón, el update también se aplica al cerrar Rapidito.

## Requisitos

- App **instalada** desde un release (no `npm start` / modo desarrollo).
- Conexión a internet.
- Este repo público con un release publicado (no en borrador) y el archivo `latest-*.yml` correspondiente.

## Qué no hace este repo

- No valida licencias (eso lo hace el license server).
- No contiene el código fuente.
