<template>
  <div class="card">
    <img :src="product.image" alt="producto" />

    <h3>{{ product.title }}</h3>

    <p class="precio">$ {{ precioCLP }} CLP</p>
  </div>
</template>

<script>
export default {
  props: ["product"],

  computed: {
    precioCLP() {
      return (this.product.price * 900).toLocaleString("es-CL");
    }
  }
};
</script>

<style>
.card {
  background: white;
  padding: 15px;
  margin: 10px;
  border-radius: 10px;
  text-align: center;
  transition: 0.3s;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.card:hover {
  transform: scale(1.05);
}

img {
  height: 120px;
  object-fit: contain;
  margin-bottom: 10px;
}

.precio {
  color: green;
  font-weight: bold;
}
</style>