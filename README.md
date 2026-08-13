# Currículum online — Andrea Pacheco

Web estática de una sola página (`index.html`), sin build ni dependencias. Todo el CSS y JS están dentro del propio archivo.

## Estructura

```
andrea-pacheco-cv/
├── index.html
├── assets/          → foto, logo, CV en PDF, audios
└── PORTAFOLIO/       → fotos de cada cliente, organizadas por carpeta
```

## Cómo actualizar el contenido

Los textos, cifras y enlaces están directamente en `index.html`. Para añadir fotos nuevas a una galería, colócalas dentro de la subcarpeta del cliente en `PORTAFOLIO/` y añade la ruta al array correspondiente dentro de `GALLERIES` (al final del archivo, en la etiqueta `<script>`).

## Publicar en Vercel desde GitHub

Una vez subida esta carpeta a un repositorio de GitHub:

1. Entra en [vercel.com](https://vercel.com) → **Add New → Project**.
2. Elige **Import Git Repository** y selecciona este repositorio.
3. Vercel detecta que es un sitio estático — no hace falta configurar ningún comando de build ni carpeta de salida. Pulsa **Deploy**.
4. A partir de ahí, cada vez que subas un cambio a la rama principal del repositorio, Vercel vuelve a publicar la web automáticamente. Ya no hace falta arrastrar la carpeta manualmente.

## Notas

- `diseño stand.HEIC` (dentro de `PORTAFOLIO/MERCOSUR`) no se usa en la web porque los navegadores no muestran ese formato. Se puede borrar o convertir a JPG si se quiere incluir.
- `TEXTO-COMPLETO-PARA-REVISION.md` es un documento de revisión de una versión anterior de los textos; puede eliminarse sin afectar la web.
