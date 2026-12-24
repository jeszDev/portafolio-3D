# Banner de LinkedIn (`jeszDev`)

Archivos fuente para generar el banner de perfil de LinkedIn en alta resolución sin instalar dependencias extra.

- `linkedin-banner.html` — diseño editable (HTML/CSS + SVG).
- `jeszdev-linkedin-banner.png` — imagen exportada (`3168 × 792 px`, proporción `4:1` en `@2x`).

> **Nota:** esta carpeta está fuera de `src/` y `public/`, por lo que no afecta el build de Vite.

## Exportar de HTML a PNG desde PowerShell

1. Edita `linkedin-banner.html` y guarda los cambios.
2. Abre PowerShell y ejecuta:

```powershell
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$brandDir = "C:\code\vue\portafolio-3D\brand"

Start-Process -FilePath $chrome -ArgumentList `
  "--headless=new", `
  "--disable-gpu", `
  "--no-first-run", `
  "--no-default-browser-check", `
  "--hide-scrollbars", `
  "--window-size=1584,396", `
  "--force-device-scale-factor=2", `
  "--screenshot=$brandDir\jeszdev-linkedin-banner.png", `
  "file:///$($brandDir -replace '\\','/')/linkedin-banner.html" `
  -Wait -PassThru
```

Cuando termine, debería imprimir `ExitCode : 0` y sobrescribir `jeszdev-linkedin-banner.png`.

### Si no usas Chrome o moviste el proyecto

- **Usar Microsoft Edge:** cambia `$chrome` por:
  ```powershell
  $chrome = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
  ```
- **Otra ruta de proyecto:** actualiza `$brandDir` en el comando y revisa las rutas `file:///` de `@font-face` dentro de `linkedin-banner.html` (apuntan a `public/fonts/`).
- **Tamaño `1x` (`1584 × 396 px`):** cambia `--force-device-scale-factor=2` por `--force-device-scale-factor=1` (o elimina esa línea).
- **Verificar dimensiones del PNG:**
  ```powershell
  Add-Type -AssemblyName System.Drawing
  $img = [System.Drawing.Image]::FromFile("C:\code\vue\portafolio-3D\brand\jeszdev-linkedin-banner.png")
  "$($img.Width)x$($img.Height)"
  $img.Dispose()
  ```
