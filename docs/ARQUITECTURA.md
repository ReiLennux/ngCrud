# Arquitectura de ngPOS (ngCrud)

ngPOS es un punto de venta e inventario construido con Angular 19, Firebase y Tailwind CSS. La aplicación usa módulos lazy-loaded por dominio, un módulo compartido de componentes de formulario y un núcleo con guardas, modelos y servicios transversales.

## Capas y módulos

```text
src/app/
├── core/
│   ├── guards/          # AuthGuard
│   ├── models/          # product, productView, sale, user
│   └── services/        # AuthService, StorageService, AlertService, FileService
├── shared/
│   ├── components/      # Navegación, alertas, filtros, inputs y paginación
│   └── utils/           # Fechas y generación de tickets PDF
├── features/
│   ├── auth/            # Login
│   ├── home/            # Inicio
│   ├── users/           # Usuarios y roles
│   ├── products/        # Productos, formularios y acciones
│   ├── sales/           # Punto de venta e historial
│   └── catalogs/        # Categorías, subcategorías y secciones futuras
├── app-routing.module.ts
├── app.module.ts
└── app.module.server.ts # Configuración SSR
```

La aplicación usa Angular SSR con Express (`server.ts`) y prerender configurado en `angular.json`. El proyecto de Angular se llama `v1.11`.

## Rutas

Todas las rutas de negocio están protegidas por `AuthGuard`:

- `/login`: módulo de autenticación.
- `/home`: pantalla principal.
- `/users`, `/users/register`, `/users/edit/:id`: gestión de usuarios.
- `/products`, `/products/register`, `/products/edit/:id`: gestión de productos.
- `/sales`, `/sales/register`: punto de venta e historial.
- `/catalogs`, `/catalogs/categories`, `/catalogs/clients`, `/catalogs/suppliers`: catálogos. Clientes y proveedores usan el componente `UnderConstructionComponent`.

Cualquier ruta desconocida redirige a `/home`.

## Autenticación y sesión

- El login usa `signInWithEmailAndPassword` de Firebase Auth.
- `AuthService` guarda el UID como cookie `authToken` mediante `ngx-cookie-service` y datos de sesión en `localStorage` (`role`, `name`, `email`).
- `AuthGuard` comprueba la cookie `authToken` en el navegador; en SSR devuelve `false` y redirige a `/login`.
- `AuthService.logout()` limpia la sesión y navega a `/login`.
- `StorageService` concentra el acceso a cookies y `localStorage`.

Nota: actualmente `AuthService` guarda el correo como rol y nombre al iniciar sesión; si necesitas autorización por rol real, revisa `saveUserData` y la carga del rol desde Firestore.

## Persistencia en Firestore

Colecciones usadas por los servicios:

- `products`: productos con nombre, descripción, categorías, stock, costo, precio y imagen (`strImage`).
- `categorias` y `subcategorias`: catálogos de productos.
- `users`: usuarios sincronizados con Firebase Auth.
- `Sales`: ventas con `DateSale`, `SaleDetails`, subtotal y folio.
- `VenCatState`: estados de venta.

Operaciones destacadas:

- `ProductsService` crea, lista, actualiza y elimina productos. Si `strImage` es un `File`, lo convierte a base64 antes de guardarlo en Firestore.
- `SalesService` crea ventas y descuenta stock de cada producto; al eliminar una venta repone el stock; al actualizar una venta revierte el stock anterior y aplica el nuevo.
- `UserService` crea usuarios en Firebase Auth y guarda su perfil en Firestore.
- `CategoriesService` gestiona categorías y subcategorías.

`FileService` apunta a la API de subida de Cloudinary con un `upload_preset`, aunque el flujo actual de productos guarda la imagen en base64 dentro del documento de Firestore.

## Interfaz y componentes

- `shared/components/navigation`: barra lateral y menú móvil con enlaces a inicio, usuarios, productos, ventas y catálogos.
- `shared/components/inputs`: componentes reutilizables `g-text`, `g-date`, `g-select` y `g-text-area`.
- `shared/components/filters` y `pagination`: filtros y paginador.
- `shared/components/alert`: notificaciones de éxito y error.
- `features/sales/sale-pos`: punto de venta con selección de productos, cantidades y cálculo de totales.
- `shared/utils/handleTicket.ts`: generación e impresión del ticket PDF con jsPDF.
- `AlertService` centraliza los mensajes de éxito y error.

## Configuración de entorno

Angular lee la configuración de `src/environments/environments.ts`, que está ignorado por Git. Para desarrollo local:

```bash
cp src/environments/environments.template.ts src/environments/environments.ts
```

La plantilla contiene la configuración de Firebase del proyecto de demostración (`production: false`). En producción, el workflow de GitHub Actions genera `environments.ts` con los secretos:

- `FIREBASE_API_KEY`
- `FIREBASE_AUTH_DOMAIN`
- `FIREBASE_DATABASE_URL`
- `FIREBASE_PROJECT_ID`
- `FIREBASE_STORAGE_BUCKET`
- `FIREBASE_MESSAGING_SENDER_ID`
- `FIREBASE_APP_ID`
- `FIREBASE_SERVICE_ACCOUNT_NG_CRUD_8C4ED`

Si los secretos de Firebase no están definidos, el workflow copia `environments.template.ts` y cambia `production` a `true`. Revisa las reglas de Firestore antes de exponer el proyecto.

## Scripts y compilación

- `npm start`: servidor de desarrollo en `http://localhost:4200`.
- `npm run build`: build de producción con SSR y prerender.
- `npm run watch`: build en modo desarrollo con recarga.
- `npm test`: pruebas con Karma y Jasmine.
- `npm run serve:ssr:v1.11`: ejecuta el servidor SSR generado.

## Despliegue

Los workflows `.github/workflows/firebase-hosting-merge.yml` y `firebase-hosting-pull-request.yml` compilan con Node.js 22 y despliegan en Firebase Hosting:

- Push a `main`: despliegue al canal `live` del proyecto `ng-crud-8c4ed`.
- Pull Request del mismo repositorio: despliegue de vista previa.

`firebase.json` publica `dist/v1.11/browser` y reescribe todas las rutas a `index.csr.html`.

## Alcance y limitaciones

- El único archivo de pruebas presente es el spec generado para `UnderConstructionComponent`; no hay cobertura de los flujos de negocio.
- Las imágenes de producto se guardan como base64 en Firestore en el flujo actual.
- El proyecto no declara licencia.
