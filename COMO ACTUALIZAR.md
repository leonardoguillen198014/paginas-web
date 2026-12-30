# Cómo actualizar tus páginas (sin Claude)

Tus páginas:

- **BAANBAN** → https://baanban.netlify.app  (carpeta `baanban`)
- **Multitécnicos Zona Media** → https://multitecnicos-zonamedia.netlify.app  (carpeta `multitecnicos`)

Cada cambio que guardes en GitHub se publica solo en Netlify en 1 o 2 minutos.
Cada publicación gasta unos 15 de tus 300 créditos gratis al mes en Netlify.

---

## 1. Cambiar una foto que ya existe (lo más fácil)

1. Entra a **github.com** → repositorio **paginas-web**.
2. Abre la carpeta de la página (`baanban` o `multitecnicos`) → `img` → `p`.
3. Busca el nombre de la foto que quieres cambiar (por ejemplo `porv0.jpg`).
4. Renombra tu foto nueva en tu computadora **exactamente igual** (`porv0.jpg`).
5. En GitHub toca **Add file → Upload files**, arrastra la foto y toca **Commit changes**.

Listo: la foto se reemplaza en la página.

Recomendación: fotos en .jpg, de unos 1600 px de ancho y menos de 1 MB.

---

## 2. Agregar una foto nueva a un proyecto

### Paso A: subir la foto
1. Ponle a tu foto un nombre sin espacios ni acentos, por ejemplo `porv8.jpg`.
2. En GitHub entra a la carpeta (`baanban` o `multitecnicos`) → `img` → `p`.
3. **Add file → Upload files** → arrastra la foto → **Commit changes**.

### Paso B: agregarla a la lista
1. En la misma carpeta abre el archivo **`index.html`** y toca el lápiz ✏️ (Edit).
2. Presiona **Ctrl + F** y busca el nombre de una foto del mismo proyecto
   (por ejemplo `porv6.jpg`). Vas a ver algo así:

   ```
   ["img/p/porv6.jpg", "Cocina"]
   ```

3. Justo después, agrega tu foto con el **mismo formato**, separada por una coma:

   ```
   ["img/p/porv6.jpg", "Cocina"], ["img/p/porv8.jpg", "Sala terminada"]
   ```

   - Respeta las comillas `"`, los corchetes `[ ]` y la coma `,` entre fotos.
   - El texto después de la coma es lo que aparece sobre la foto.

4. Toca **Commit changes**.

Si algo sale mal y la página deja de verse, entra a `index.html` → **History**
y regresa a la versión anterior, o simplemente vuelve a abrir el archivo y corrige la coma o comilla que falte.

---

## 3. Agregar un video

1. Sube el video (`.mp4`, de preferencia menos de 20 MB) a `img/v/`, por ejemplo `obra1.mp4`.
2. Sube también una imagen de portada a `img/v/`, por ejemplo `obra1.jpg`.
3. En `index.html` busca `"vid":` dentro del proyecto y agrega:

   ```
   ["img/v/obra1.mp4", "img/v/obra1.jpg", "Colado de losa"]
   ```

   separado por coma de los otros videos.

---

## 4. Lo más fácil de todo: el asistente de Netlify

1. Entra a **app.netlify.com** → abre tu proyecto (`baanban` o `multitecnicos-zonamedia`).
2. En el cuadro **"Ask an agent…"** escribe lo que quieres, por ejemplo:
   *"Agrega estas 3 fotos al proyecto Casa El Porvenir con los títulos Sala, Comedor y Patio"*.
3. Adjunta las fotos con el **+** y envía.
4. Revisa la vista previa y toca **Publish**.

Esto usa créditos de tu cuenta de Netlify.

---

## Nombres de los proyectos dentro de index.html

| Página | Proyecto | Nombre interno | Fotos empiezan con |
|---|---|---|---|
| Multitécnicos | Casa El Porvenir | `porvenir` | `porv`, `porvf` |
| Multitécnicos | Casa de una planta | `casa1` | `casa1` |
| Multitécnicos | Casa residencial Calabazas | `calabazas` | `calabazas` |
| Multitécnicos | Cimbrado, colado y muro | `cimbra` | `cimb` |
| Multitécnicos | Casa a doble altura | `doble` | `doble` |
| Multitécnicos | Remodelación paso a paso | `remo` | `remo` |
| Multitécnicos | Remodelación de fachada | `fachada` | `fachada` |
| Multitécnicos | Edificio híbrido | `edificio` | `edificio` |
| Multitécnicos | Casa de 2 pisos (colado) | `dospisos` | `dospisos` |
| Multitécnicos | Barras desayunadoras | `barras` | `barras` |
| BAANBAN | Casa en 2 plantas | `dos` | `img/r/` y planos `planta-baja`, `planta-alta` |
| BAANBAN | Casa de una planta | `casa1` | `casa1` |

Los números de WhatsApp y textos de la portada también están en `index.html`:
búscalos con **Ctrl + F** (por ejemplo `487 145 0181`) y cámbialos igual.
