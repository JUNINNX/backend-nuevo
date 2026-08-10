# Panorama de Producción — Login separado

El proyecto tiene dos páginas separadas:

- `frontend/login.html` — primera página que ve el usuario.
- `frontend/panorama.html` — tu HTML original, protegido por JWT.
- `frontend/index.html` — entrada que redirige al login.

## Importante: no hay una URL del backend escrita dentro del HTML

El frontend usa rutas relativas como `/api/auth/login` y `/api/auth/me`. En local, el propio backend sirve el frontend, por lo que no hace falta poner `http://localhost:3001` en el código.

### Probar localmente

Desde la carpeta raíz:

```powershell
docker compose up -d --build
docker compose exec backend npm run seed
```

Luego abre solamente:

```text
http://localhost:3001
```

Aparecerá primero el login. No abras `login.html` con Live Server para esta prueba; el backend debe servir el frontend para que `/api` sea del mismo origen.

Credenciales iniciales:

- Usuario: `admin`
- Contraseña: `CambiaEstaClave2026!`

## Publicarlo más adelante

Puedes alojar el frontend en Netlify y el backend en otro servicio. En ese momento se puede configurar un proxy/rewrite de Netlify para que `/api/*` apunte al backend público. Así el HTML sigue sin tener una URL fija del backend.
