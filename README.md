# Mis préstamos

Libreta de cobros de préstamos con interés para **varios dueños**, para usar desde el celular: cuentas de cobro, clientes, codeudores, préstamos, abonos, caja, rutas, cuadre, resumen diario, trabajadores con perfiles y permisos.

- Cada dueño crea su **negocio** con su Gmail: 30 días de prueba gratis y luego $15 al mes por cada cuenta de cobro.
- El súper administrador (ppxorner@gmail.com) ve todos los negocios en el **Panel de negocios**, registra pagos y suspende o activa. Su propio negocio también paga su mensualidad.
- Un trabajador puede trabajar para varios negocios; al entrar elige en cuál.
- Se entra con **Google** (Gmail).
- Los datos se guardan en **Firebase** (proyecto `misprestamos-48b5a`) y se comparten al momento entre el administrador, supervisores y cobradores.
- Se instala en el celular desde el navegador: menú ⋮ → **Agregar a pantalla de inicio**.
- Funciona sin señal: guarda en el celular y envía los cambios cuando vuelve la conexión.

## Archivos

- `index.html`: la app completa.
- `firestore.rules`: reglas de seguridad. Se pegan en Firebase → Firestore Database → Reglas → Publicar.
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: para instalarla como app.

## Publicación

GitHub Pages desde la rama `main`, carpeta raíz. Dirección: https://damianqzz.github.io/misprestamos/

En Firebase → Authentication → Configuración → Dominios autorizados debe estar `damianqzz.github.io`.
