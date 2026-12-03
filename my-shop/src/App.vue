<template>
  <div id = "app">
    <router-view />
    <FooterComponent />
  </div>  
</template>

<script>
import FooterComponent from './components/FooterComponent.vue';
import { computed, provide, ref } from 'vue';

export default {
  name: 'App',
  components: {
    FooterComponent,
  },
  setup() {
    const cartItems = ref([]);
    const totalPrice = computed(() =>
      cartItems.value.reduce((sum, item) => sum + Number(item.price), 0)
    );

    const addItem = (item) => {
      cartItems.value.push({ ...item });
    };

    const removeItem = (index) => {
      cartItems.value.splice(index, 1);
    };

    provide('cartItems', cartItems);
    provide('totalPrice', totalPrice);
    provide('addItem', addItem);
    provide('removeItem', removeItem);
  },
}
</script>

