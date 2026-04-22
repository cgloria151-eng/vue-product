<template>
  <div>
    <h1>Catálogo de Productos</h1>
    <ProductList />
  </div>
</template>

<script>
import ProductList from "./components/ProductList.vue";

export default {
  components: {
    ProductList
  }
};
</script>