# Catálogo Mantra Natalí

Sitio público de catálogo, separado del repositorio privado de la aplicación Android.

- Repositorio: `mantranatali9/catalogo`
- Rama: `main`
- Directorio de publicación: raíz (`/`)
- URL prevista: https://mantranatali9.github.io/catalogo/

La app Mantra Natalí publicará aquí el catálogo web y los archivos imprimibles PDF/JPG. Los recursos se cargan antes que el índice para reducir el riesgo de dejar enlaces rotos si una publicación falla.

## GitHub Pages

El workflow `.github/workflows/pages.yml` despliega el contenido de la rama `main` en cada cambio y permite ejecuciones manuales.

En GitHub, seleccionar **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Conexión desde la app

Crear un Fine-grained personal access token limitado exclusivamente a este repositorio, con permiso **Contents: Read and write** y vencimiento. Ingresarlo directamente en Configuración → Catálogo online dentro de la app. La app protege el token mediante Android Keystore; no publicarlo ni compartirlo.

El catálogo debe contener únicamente servicios habilitados para publicación. No se publican clientes, reservas, ventas ni otros datos privados.


Última actualización de configuración: 30/11/2026. El sitio se publica mediante GitHub Actions.


## Mantenimiento del workflow

- Se actualizaron checkout, configure-pages, upload-pages-artifact y deploy-pages a versiones compatibles con Node.js 24 para evitar avisos por el runtime obsoleto de Node.js 20.
