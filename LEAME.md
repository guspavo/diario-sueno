# Diario de Sueño — app para iPhone (GitHub Pages)

App web instalable: registro diario, resumen semanal, ISI y reporte Excel para el médico.
Funciona sin internet una vez instalada. **Los datos se guardan solo en el iPhone**; este repositorio no contiene datos personales.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest` | Nombre e ícono al instalarla |
| `sw.js` | Permite usarla sin internet |
| `icons/` | Íconos de la pantalla de inicio |
| `vendor/exceljs.min.js` | Generador de Excel (licencia MIT, ver `EXCELJS-LICENSE.txt`) |

## Publicar en GitHub (desde el navegador de la computadora)

1. Entre a **github.com** e inicie sesión (o cree una cuenta gratuita).
2. Arriba a la derecha toque **+** → **New repository**.
3. En *Repository name* escriba `diario-sueno`, deje marcado **Public** y toque **Create repository**.
4. En la página siguiente toque el enlace **uploading an existing file**.
5. Arrastre **todo el contenido** de esta carpeta (los archivos y las carpetas `icons` y `vendor`) a la ventana. No suba el archivo de respaldo `.json`.
6. Abajo toque **Commit changes**.
7. Vaya a **Settings** → **Pages** (menú izquierdo).
8. En *Branch* elija **main** y carpeta **/ (root)** → **Save**.
9. Espere 1–2 minutos y recargue: arriba aparecerá la dirección de su app, por ejemplo
   `https://SU-USUARIO.github.io/diario-sueno/`

## Instalar en el iPhone

1. Envíese esa dirección por correo y ábrala en el iPhone **con Safari** (mantener presionado el enlace → *Abrir en Safari*).
2. Toque el botón **Compartir** de Safari (cuadrado con flecha; si no lo ve, toque **⋯** → *Compartir*).
3. Deslice hacia arriba y toque **Agregar a pantalla de inicio** → **Agregar**.
4. Abra la app siempre desde el ícono **Sueño**.

## Cargar sus datos anteriores (opcional)

1. Envíese por correo el archivo `Respaldo_inicial_Diario_Sueno.json`.
2. En el iPhone, ábralo desde el correo → **Compartir** → **Guardar en Archivos**.
3. En la app: pestaña **Reporte** → **Restaurar respaldo** → elija el archivo.

## Uso diario

- **Cada mañana:** pestaña *Registrar* → llenar → *Guardar noche*.
- **Reporte al médico:** pestaña *Reporte* → *Generar reporte Excel* → elegir *Mail*.
- **Cada semana:** *Reporte* → *Exportar respaldo* → guardar en Archivos o iCloud Drive.
- **Registro de pensamientos:** pestaña *Mente* → *Registrar* (columnas del formato de J. S. Beck, 2011, con la Lista de distorsiones cognitivas del taller), *Distorsiones* (definiciones y ejemplos) y *Resultados* (antes/después y frecuencia de errores cognitivos). Se incluye en el reporte Excel y en el respaldo. No lo complete en la cama durante la noche: anote una palabra clave y termínelo por la mañana.

## Actualizar la app más adelante

Suba el nuevo `index.html` al repositorio (*Add file* → *Upload files*) y en `sw.js` cambie
`diario-sueno-v1` por `diario-sueno-v2`. El iPhone tomará la versión nueva al abrirla con internet. Los datos no se pierden.
