<template>
  <div class="container">
    <h2>Productos</h2>

    <input 
      v-model="search" 
      placeholder="Buscar..." 
      class="input"
    />

    <div class="grid">
      <ProductCard 
        v-for="p in filteredProducts" 
        :key="p.id" 
        :product="p" 
      />
    </div>
  </div>
</template>

<script>
import ProductCard from "./ProductCard.vue";

export default {
  components: { ProductCard },

  data() {
    return {
      products: [],
      search: ""
    };
  },

  computed: {
    filteredProducts() {
      return this.products.filter(p =>
        p.title.toLowerCase().includes(this.search.toLowerCase())
      );
    }
  },

  async mounted() {
    try {
      const res = await fetch("https://fakestoreapi.com/products");
      this.products = await res.json();
    } catch (error) {
      console.log("Error al cargar productos:", error);
    }
  }
};
</script>

<style>
.container {
  text-align: center;
}

.input {
  padding: 10px;
  margin: 20px;
  width: 250px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  padding: 20px;
}
</style>