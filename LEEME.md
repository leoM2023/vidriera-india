# Vidriera India — Cómo editar y publicar

## 📁 Archivos

```
site/
├── index.html          ← el sitio completo (HTML + CSS + JS)
├── LEEME.md            ← este archivo
└── img/
    ├── bolsos/         ← 5 fotos de bolsos ya procesadas
    └── manteles/       ← 8 fotos de manteles ya procesadas
```

Todo el sitio es UN solo archivo HTML. Editás ese, y listo.

## ✏️ Qué editar antes de publicar

### 1. Tu número de WhatsApp y usuario de Instagram

Abrí `index.html`, buscá al final el bloque:

```javascript
const WHATSAPP_NUMERO = "5491100000000";
const INSTAGRAM_USER  = "";
```

- WhatsApp: tu número con código de país, sin `+` ni espacios. Ejemplo: `5491145678901`.
- Instagram: solo el usuario, sin `@`. Ejemplo: `"tumarca.india"`. Si lo dejás vacío `""`, no aparece el botón.

### 2. El nombre de la marca

En el HTML, buscá `TU<span class="accent">·</span>MARCA` (aparece dos veces, en el header y footer). Cambialo por el nombre real cuando lo definas.

### 3. Los precios

Cada producto tiene `<span class="card-price">$—.—</span>`. Reemplazá `—.—` por el precio. Ejemplo: `$45.000`.

### 4. Nombres y descripciones de productos

Te puse nombres tentativos (Bolso Bindu Añil, Mantel Loto Turquesa, etc.). Cambialos por lo que prefieras — buscá `class="card-name"` y `class="card-desc"`.

**IMPORTANTE**: cuando cambies el nombre de un producto, también cambialo en `data-producto="..."` del botón, porque ese es el nombre que va en el mensaje de WhatsApp.

### 5. Medidas

Puse valores aproximados (40×40 cm los bolsos, 210×140 cm los manteles). Ajustalos con las medidas reales cuando los tengas.

## 🚀 Cómo publicarlo (gratis)

### Opción A: Firebase Hosting (recomendado, ya tenés cuenta)

```bash
cd site
firebase init hosting        # elegí "usar proyecto existente" o creá uno nuevo aparte de nutrivision
# public directory: .
# single-page app: no
# github deploys: no
firebase deploy --only hosting
```

Te da una URL tipo `https://tu-proyecto.web.app`. Costo: $0.

### Opción B: Netlify (drag & drop, sin CLI)

1. Entrá a [netlify.com](https://netlify.com), creá cuenta gratis
2. Sección "Sites" → arrastrá la carpeta `site` completa
3. Te da una URL tipo `https://random-name.netlify.app`
4. Podés cambiar el nombre en Site settings → Domain

### Opción C: GitHub Pages

1. Creá un repo público en GitHub
2. Subí los archivos
3. Settings → Pages → source: main branch → root
4. URL: `https://tu-usuario.github.io/nombre-repo`

## ➕ Cómo agregar productos nuevos cuando lleguen

1. Guardá la foto procesada en `img/bolsos/` o `img/manteles/`
2. En el HTML, copiá una `<article class="card">...</article>` existente y pegala al final del grid correspondiente
3. Cambiá el `src` de la imagen, el nombre, descripción y `data-producto`
4. Volvé a publicar (`firebase deploy` o arrastrar la carpeta de nuevo a Netlify)

## 🎨 Cambiar la paleta de colores

Al principio del `<style>` está el bloque `:root { --bg: ...; --ink: ...; }`. Cambiando esos valores hex cambiás todo el sitio.

- `--ink`: azul principal (títulos, botones)
- `--accent`: rojo (precios, links)
- `--bg`: color de fondo general

---

Si hay algo que no entiendas, avisame.
