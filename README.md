# ENA · Sistema de miembros

Sistema de gestión de miembros de Élite Nacional Ampliado: registro de socios, cobro del arancel mensual con factura en PDF, Excel de pagos y control de acceso con el QR del carnet.

- **Sistema (con PIN):** `index.html`
- **Tablet de la pared (solo acceso):** `index.html?modo=acceso`

Todo el sistema está en un solo archivo, `index.html`. Se publica con GitHub Pages desde la rama `main`.

## Base de datos (Firebase)

Los datos (socios, pagos, ajustes y accesos) se guardan en Firebase Firestore, en el proyecto `ena-sistema`, y se comparten entre todas las tablets.

- Cada tablet se conecta una sola vez con su cuenta: `cobro@ena.com` (sistema completo) o `pared@ena.com` (solo el enlace de acceso).
- Las reglas de seguridad están en `firestore.rules`. Si cambian, hay que pegarlas de nuevo en Firebase → Firestore → Reglas.
