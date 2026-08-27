# Ejercicio Nuxt.js — Mis Favoritos ❤️

Este es un ejercicio básico para practicar **reactividad, `computed`, `v-for` y eventos** en Nuxt.js / Vue 3.

## ¿Qué hace la app?

Muestra una lista de productos. Cada producto se puede marcar o desmarcar como favorito
haciendo clic en el corazón, y arriba se muestra cuántos favoritos hay en total.

## Tu tarea

Abre el archivo `pages/index.vue` y completa todos los espacios marcados con `____`.
Hay 5 espacios en blanco:

1. **`{{ ____ }}`** (en el template): debe mostrar el número total de favoritos.
   Pista: ya existe una variable computada para esto.
2. **`:key="____"`**: cada elemento de una lista en Vue necesita una `key` única.
   Pista: usa una propiedad del producto que sea única (no hay un `id`, así que piensa
   en otra propiedad que no se repita en la lista).
3. **`{{ producto.____ }}`**: debe mostrar el nombre del producto.
4. **`@click="____(producto)"`**: debe llamar a la función que cambia el estado de favorito.
5. En el `<script setup>`:
   - Completa el `filter` y la propiedad que da el tamaño del arreglo resultante,
     para que `totalFavoritos` cuente los productos favoritos.
   - Completa `alternarFavorito` para que invierta el valor de `producto.favorito`
     (si es `true` pasa a `false` y viceversa).

## Cómo correrlo

```bash
npm install
npm run dev
```

Luego abre `http://localhost:3000` en el navegador.

## Reto extra (opcional)

Si terminas rápido, intenta:
- Agregar un botón para eliminar un producto de la lista.
- Agregar un input para escribir y añadir nuevos productos.
- Mostrar un mensaje distinto cuando no haya ningún favorito ("Aún no tienes favoritos").
