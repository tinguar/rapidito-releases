# Publicar una versión nueva

Solo para el equipo de desarrollo (desde el repo **privado** del código).

## Pasos

1. Sube la versión en `package.json` (ej. `1.0.0` → `1.0.1`).
2. Configura el token de GitHub en el entorno (**nunca** lo subas al repo ni al wiki):

```bash
export GH_TOKEN='tu_token'
export CSC_IDENTITY_AUTO_DISCOVERY=false   # Mac sin certificado Apple
```

3. Publica el build de la plataforma:

```bash
# Mac
npx electron-builder --mac --publish always

# Windows (en una máquina Windows o CI)
npx electron-builder --win --publish always
```

4. En GitHub, confirma que el release **no** quedó en borrador (*Draft*). Si está en draft, publícalo.
5. Verifica que existan los assets: instalador(es) + `latest-mac.yml` / `latest.yml`.

## Destino de publicación

```json
"publish": [{
  "provider": "github",
  "owner": "tinguar",
  "repo": "rapidito-releases"
}]
```

## Seguridad

- No subir tokens, claves de admin ni archivos de credenciales a este repo ni al wiki.
- El token de GitHub solo como variable de entorno o secreto de CI.
