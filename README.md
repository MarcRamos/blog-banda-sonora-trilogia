# Blog Banda Sonora — El Árbol de las Flores Negras

Blog del proyecto musical (banda sonora de metal épico) de la trilogía *El Árbol de las Flores Negras*.

- **Dominio previsto:** `musica.elmarklarfacoses.es`
- **Stack:** sitio estático generado con [Eleventy (11ty)](https://www.11ty.dev/), desplegable en AWS Amplify.

## Desarrollo

```bash
npm install
npm run serve   # servidor local con recarga
npm run build   # genera _site/
```

## Estructura

- `articles/` — entradas del blog en Markdown (front matter: `title`, `date`, `category`, `blog: disco`)
- `templates/` — plantillas Nunjucks/HTML
- `index.html` — portada del blog
- `blog/disco/` — copia de la portada en la ruta histórica
- `assets/` — CSS, JS e imágenes
- `_data/` — datos de soporte para la generación
- `eleventy.config.js` — configuración de Eleventy
- `amplify.yml` — configuración de build para AWS Amplify

## Nueva entrada

Crea un archivo `.md` en `articles/` con:

```md
---
title: "Título"
date: 2026-12-01
category: "Creación, Música"
blog: disco
---

Contenido...
```
