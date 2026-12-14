# Administradora de licencias Ventas QR — primera entrega

## Archivos
- `index.html`, `styles.css`, `app.js`: aplicación.
- `manifest.webmanifest`: instalación PWA.
- `service-worker.js`: caché para uso offline después de la primera carga.

## Puesta en marcha
Publica el contenido de esta carpeta en un origen HTTPS (por ejemplo, GitHub Pages). Abre la URL desde Chrome Android y usa «Añadir a pantalla de inicio». La primera carga necesita conexión para descargar los archivos; después quedan cacheados para uso offline.

## Seguridad implementada en esta entrega
- Datos locales en IndexedDB.
- Contraseña maestra con PBKDF2-SHA-256 (310 000 iteraciones).
- Clave privada Ed25519 cifrada con AES-256-GCM.
- Licencias firmadas con Ed25519.
- La clave pública del emisor se muestra en Configuración para integrarla en Ventas QR.

## Formato provisional de solicitud del dispositivo
```json
{
  "type": "VQ_DEVICE_REQUEST",
  "version": 1,
  "deviceId": "identificador-estable-generado-por-Android",
  "deviceLabel": "Tablet del punto de venta",
  "publicKey": "CLAVE_PUBLICA_DEL_DISPOSITIVO_EN_BASE64",
  "appVersion": "1.0.0",
  "requestedAt": "2026-12-14T12:00:00.000Z"
}
```

La aplicación acepta esta solicitud como JSON pegado o como archivo JSON. Al procesarla, se asigna un cliente y se firma una licencia de 365 días. Las renovaciones anticipadas comienzan al vencer la licencia vigente.

## Importante antes de producción
Esta es una primera entrega programable y verificable, no todavía el paquete final de integración con el APK. Falta acordar/implementar el contrato definitivo de datos entre esta PWA y la versión Android de Ventas QR, la generación de solicitud en el APK, la verificación Ed25519 dentro del APK, el intercambio QR (el intercambio por texto/archivo ya está disponible), y pruebas de restauración/revocación en dispositivos reales. La PWA debe servirse desde HTTPS; no funciona como aplicación offline si nunca se descargó antes.
