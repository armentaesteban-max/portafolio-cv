# Portafolio digital

Portafolio web de José Esteban Ramírez Armenta, creado como sitio estático en HTML y CSS. No requiere dependencias ni proceso de compilación.

## Abrir el sitio

Abre `dist/index.html` en el navegador. Para probarlo con un servidor local, ejecuta desde esta carpeta:

```sh
python3 -m http.server 8000 --directory dist
```

Después visita `http://localhost:8000`.

## Imágenes

Las imágenes de los proyectos están dentro de `dist/` y se referencian desde las tarjetas del portafolio:

- `dist/vinca.fit/vinca.fit.jpeg`
- `dist/vigilia/vigilia.png`
- `dist/tukuru/tukuru.png`

## Git

El repositorio local ya está inicializado. Para publicarlo en un proveedor Git, agrega la URL del repositorio remoto y sube la rama `main`.
