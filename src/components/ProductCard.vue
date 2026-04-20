<script setup>
import { useStore } from 'vuex';
import { defineProps, computed } from 'vue';

const store = useStore()

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

// Cambio de moneda precio fijo (1 USD = 950 CLP)
const usdToClp = (usdPrice) => {
  return new Intl.NumberFormat('es-CL', {
    style: 'currency',
    currency: 'CLP'
  }).format(usdPrice * 950)
}

const esFavorito = computed(() => store.getters['favoritos/esFavorito'](props.product._id))

const toggleFavorito = () => {
  store.dispatch('favoritos/toggleFavoritos', props.product)
}
</script>

<template>


  <v-card class="h-100 text-center" variant="text">
    <div class="position-relative">
      <v-img :src="product.image" height="200px" cover></v-img>
      <!-- Botón sobre la imagen -->
      <v-btn 
        @click="toggleFavorito" 
        size="large" 
        variant="plain" 
        class="position-absolute top-0 right-0"
      >
        <v-icon 
          :color="esFavorito ? 'red' : 'gray'" 
          :icon="esFavorito ? 'mdi-heart' : ' mdi-heart-outline'"
        />
      </v-btn>
    </div>
    <v-card-subtitle class="text-cyan-lighten-1 d-flex align-center justify-center">
      <!-- Precio convertido a CLP -->
      {{ usdToClp(product.price) }}      
      <v-chip v-if="product.isNew" color="green" size="small" density="default">
        Exclusivo
      </v-chip>
    </v-card-subtitle>

      <v-card-title class="text-body-medium font-weight-light">
        {{ props.product.title }} - {{ props.product.brand }}
      </v-card-title>


  </v-card>
</template>

<style scoped></style>