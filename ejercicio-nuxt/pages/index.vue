<template>
  <main class="app">
    <h1>❤️ Mis Favoritos</h1>
    <p class="contador">
      Tienes <strong>{{ ____ }}</strong> producto(s) marcado(s) como favorito.
    </p>

    <ul class="lista">
      <li v-for="producto in productos" :key="____">
        <span>{{ producto.____ }}</span>
        <button @click="____(producto)" :class="{ activo: producto.favorito }">
          {{ producto.favorito ? '❤️' : '🤍' }}
        </button>
      </li>
    </ul>
  </main>
</template>

<script setup lang="ts">
// Lista de productos. Cada uno tiene un nombre y si está marcado como favorito.
const productos = ref([
  { nombre: "Zapatillas deportivas", favorito: false },
  { nombre: "Mochila urbana", favorito: true },
  { nombre: "Audífonos inalámbricos", favorito: false },
  { nombre: "Botella térmica", favorito: false },
]);

// Cuenta cuántos productos están marcados como favoritos
const totalFavoritos = computed(() => {
  return productos.value.filter((p) => ____).____;
});

// Cambia el estado "favorito" de un producto al valor contrario
function alternarFavorito(producto) {
  producto.favorito = ____;
}
</script>

<style scoped>
.app {
  max-width: 480px;
  margin: 60px auto;
  font-family: sans-serif;
  text-align: center;
}

.contador {
  color: #555;
  margin-bottom: 24px;
}

.lista {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.lista li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 12px 16px;
}

button {
  border: none;
  background: transparent;
  font-size: 1.3rem;
  cursor: pointer;
}

.activo {
  transform: scale(1.15);
}
</style>
