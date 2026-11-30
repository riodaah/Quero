# Quero & Asociadas — Sitio web

Sitio estático (HTML + CSS, sin dependencias ni build) del estudio jurídico especializado en violencia de género.

## Configurar
- **WhatsApp**: en `index.html`, al final, cambia `const WHATSAPP = '56900000000';` por el número real (código de país + número, solo dígitos).
- Textos pendientes marcados entre `[corchetes]`: valor de la primera consulta, dirección.

## Desplegar en Vercel
Importa el repo en Vercel → Framework preset: **Other** → Deploy. No requiere comando de build.

## Salida rápida
El botón "Salida rápida" (y la tecla Esc) reemplaza la página por Google sin dejar el sitio en el historial de "atrás".

## Foto
La foto de Constanza se carga desde el CDN de Higgsfield. Para que no dependa de un servicio externo, sube la imagen al repo como `img/constanza.jpg` y reemplaza la URL en `index.html` (aparece 3 veces).
