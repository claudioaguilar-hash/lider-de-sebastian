# Lider de Sebastián

App offline-first de supermercado de juguete para Sebastián, basada en `Ripley de Sebastián.apk`.

## Qué incluye
- Tus 7 productos de juguete reales de **Mi Canasto Lider** (con foto).
- Categorías extra: **Frutas y verduras**, **Útiles escolares** y **Juguetes**.
- **Mi Club Lider** (junta puntos en cada compra y canjea vales de mentira).
- **Tarjeta Lider Bci** y **Tarjeta Débito**, además de pago en **Efectivo** con cálculo de vuelto.
- **Teclado manual** para ingresar cualquier precio extra.
- **Boleta térmica animada** con Neto, IVA 19%, Total, folio correlativo y sonidos sintetizados.
- **Modo Papá** (mantén presionado el engranaje ⚙️ por 1,2 s): volumen, voz `es-CL`, velocidad de boleta, modo calmo, **subir y cambiar logos de Lider localmente**, y editar precios de los 7 productos del canasto.

## Cómo generar el APK en GitHub
1. Crea un repositorio nuevo en GitHub (por ejemplo `lider-de-sebastian`).
2. Sube todos los archivos de este ZIP (respetando la carpeta `.github/workflows/build-apk.yml` y `www/`).
3. Ve a la pestaña **Actions** y ejecuta el workflow **Build Android APK** (o se ejecutará solo al subir a `main`).
4. Al terminar, descarga `lider-de-sebastian-apk` y tendrás tu `app-debug.apk` listo para instalar en el teléfono.
