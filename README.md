# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

## 🔐 Sistema de login para administradores

La app tiene un solo tipo de cuenta con inicio de sesión: **administradores**.
No hay registro ni login para usuarios normales — cualquier persona puede
ver los libros y dejar una reseña de 1 a 5 estrellas sin loguearse (limitado
a una reseña por dispositivo). Solo un administrador logueado puede agregar,
editar o eliminar libros, gestionar usuarios (socios) y gestionar préstamos.

### Puesta en marcha (primera vez)

```bash
npm install
```

1. Copiá `backend/.env.example` a `backend/.env` y poné una clave secreta
   propia en `JWT_SECRET` (por ejemplo con `openssl rand -base64 32`).
2. Creá las tablas nuevas que necesita el login (se puede correr las veces
   que sea necesario, no rompe nada si ya existen):
   ```bash
   npm run migrar
   ```
3. Creá tu primer usuario administrador:
   ```bash
   npm run crear-admin -- admin unaContraseñaSegura
   ```
4. Levantá el backend y el frontend (en dos terminales):
   ```bash
   npm run server   # backend en el puerto 3000
   npm run dev       # frontend con Vite
   ```
5. Entrá al sitio y andá manualmente a `/admin` para iniciar sesión (por
   ejemplo `http://localhost:5173/admin`). A propósito no hay ningún botón
   visible que lleve ahí: los usuarios normales solo ven la página de
   libros. Una vez logueado, la página de inicio (`/`) sí muestra los
   botones de Libros, Préstamos y Usuarios.

Para crear más administradores más adelante, ya logueado podés llamar a la
ruta protegida `POST /admins` con `{ usuario, password }` (por ejemplo desde
Postman/Insomnia mandando el header `Authorization: Bearer <tu token>`).

---

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
