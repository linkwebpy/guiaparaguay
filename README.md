# Guía de Paraguay

Guía de Asunción y Paraguay para quien llega por primera vez: dónde comer, qué ver, cómo moverse, escapadas, otras ciudades y vida nocturna. Hecha por una familia paraguaya.

## Cómo está armada

Todo el sitio es un solo archivo: `index.html`. No necesita instalar nada.

Los lugares están al final del archivo, dentro de `const SECTIONS = [ ... ]`. Cada lugar es una línea como esta:

```js
{n:'Nombre del lugar', z:'Barrio', d:'Descripción corta.', t:'Tip opcional.', ig:'usuario_de_instagram', fav:true}
```

- `n`: nombre (obligatorio)
- `z`: barrio o zona (opcional)
- `d`: descripción (opcional)
- `t`: tip (opcional)
- `ig`: usuario de Instagram, sin @ (opcional)
- `fav:true`: muestra la etiqueta "Favorito" (opcional)
- `img:'img/archivo.jpg'`: foto del lugar (opcional)

## Fotos

1. Creá una carpeta `img` en el repositorio y subí las fotos ahí.
2. En el lugar, agregá `img:'img/nombre-de-la-foto.jpg'`.
3. Para la portada, la foto de "¡Hola!" y las categorías, completá `HERO_IMG`, `ME_IMG` y `TILE_IMG` al principio del script.

Si un lugar no tiene foto, se muestra el dibujo de su categoría.
