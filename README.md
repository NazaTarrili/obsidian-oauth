# Obsidian OAuth callback

Callback estático autoalojado para GSync (Obsidian), basado en el [callback original de GSync 1.2.0](https://github.com/dg0988/ObsidianGSync/blob/1.2.0/docs/callback.html). Se conserva el archivo original sin modificaciones y su licencia MIT.

## Publicación

1. En Settings → Pages, seleccionar Deploy from a branch, rama main, carpeta /(root).
2. Esperar a que GitHub Pages termine de publicar. El repositorio debe ser público si el plan no admite Pages desde repositorios privados.
3. Confirmar que abre https://nazatarrili.github.io/obsidian-oauth/callback.html (sin parámetros debe indicar que hay que iniciar sesión desde Obsidian).

## Configuración

- En Google Cloud, crear o editar el cliente OAuth de tipo Web application. Registrar como URI de redireccionamiento autorizada exactamente:
  `https://nazatarrili.github.io/obsidian-oauth/callback.html`
- Habilitar Google Drive API.
- En cada dispositivo, configurar el Client ID y Client Secret localmente en GSync. En Sign-in redirect page, introducir la misma URI.
- Iniciar sesión desde GSync y probar la sincronización con una nota de prueba.

## Seguridad

El HTML solo entrega el código temporal de autorización y el estado a `obsidian://gsync-auth`. GSync valida el estado y realiza el intercambio de tokens con Google utilizando PKCE. El alojamiento puede generar registros de acceso HTTP.

**Nunca subir al repositorio** los secretos OAuth, tokens, archivos de credenciales ni la bóveda de notas. GSync solicita acceso amplio a Drive; se recomienda una cuenta exclusiva para la sincronización, mantener desactivada la sincronización de configuraciones inicialmente y conservar respaldos independientes. Alojar este callback no reduce el scope que solicita GSync.

Para revocar la autorización, visitar https://myaccount.google.com/permissions.

## Licencia

MIT — Copyright (c) 2026 dg0988. Véase [LICENSE](LICENSE).
