# PETI Entel Perú 2028–2031 — sitio web

Sitio estático (HTML + imágenes) generado a partir de `PETI_Entel_2028_2031_16x9.pdf`.

```
index.html          ← la página
assets/slides/      ← 32 diapositivas en alta calidad (.webp)
assets/thumbs/      ← miniaturas
assets/og.jpg       ← imagen para cuando compartes el enlace
render.yaml         ← configuración para Render
```

## Publicar gratis en Render

### 1. Subir los archivos a GitHub (sin instalar nada)
1. Crea una cuenta en https://github.com (gratis).
2. Arriba a la derecha: **+ → New repository**. Nombre: `peti-entel`. Marca **Public**. **Create repository**.
3. En la página del repositorio vacío, pulsa el enlace **uploading an existing file**.
4. Abre la carpeta `peti-web` en el Explorador de Windows, selecciona **todo su contenido**
   (`index.html`, `render.yaml`, `README.md` y la carpeta `assets`) y arrástralo a la página.
   *Importante: arrastra el contenido, no la carpeta `peti-web` en sí, para que `index.html` quede en la raíz.*
5. Espera a que suban los 68 archivos y pulsa **Commit changes**.

### 2. Crear el sitio en Render
1. Entra a https://render.com → **Get Started** → regístrate con tu cuenta de GitHub.
2. **New + → Static Site**.
3. Conecta tu GitHub y elige el repositorio `peti-entel`.
4. Configura:
   - **Name:** `peti-entel` (será parte del enlace)
   - **Branch:** `main`
   - **Root Directory:** (vacío)
   - **Build Command:** (vacío)
   - **Publish Directory:** `.`
5. **Create Static Site**. En 1–2 minutos tendrás tu enlace, por ejemplo
   `https://peti-entel.onrender.com`.

Los sitios estáticos de Render son gratis y no "se duermen" (cargan al instante).

### Actualizar el sitio
Sube el archivo cambiado a GitHub (**Add file → Upload files**) y Render lo publica solo.

## Probar en tu PC
Haz doble clic en `index.html`, o en PowerShell dentro de la carpeta:
`python -m http.server 8000` y abre http://localhost:8000

## Uso del sitio
- **← / →** o deslizar el dedo: cambiar de diapositiva
- **F** o doble clic: pantalla completa
- **Auto**: avanza solo cada 6 segundos
- **Todas**: ver todas las diapositivas
- Enlace directo a una diapositiva: `.../#diapositiva-10`
