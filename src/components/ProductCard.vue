<template>
    <div class="product-card">
        <img :src="image" :alt="name" class = "product-image" />
        <h2>{{ name }}</h2>
        <p v-if="description">{{ description }}</p>
        <p class="price">{{ price }} грн</p>
        <button class="by-button" type="button" @click="handleAddToCart">
            Купити
        </button>
    </div>
</template>

<script>
import { inject } from 'vue';

export default {
    props: {
        name: String,
        description: String,
        price: Number,
        image: String
    },
    setup(props) {
        const addToCart = inject('addToCart', () => {});

        function handleAddToCart() {
            addToCart({
                name: props.name,
                description: props.description,
                price: props.price,
                image: props.image,
            });
        }

        return {
            handleAddToCart,
        };
    },
};
</script>

<style scoped>
    .product-card {
        display: flex;
        flex-direction: column;
        border: 1px solid #ccc;
        border-radius: 5px;
        padding: 10px;
        text-align: center;
        width: 200px;
    }
    .product-image {
        width: 100%;
        height: 200px;
        object-fit: cover;
    }
    .price{
        font-size: 18px;
        font-weight: bold;
        color: #28a745;
    }
    .by-button {
        background-color: #007bff;
        color: white;
        border: none;
        padding: 10px 20px;
        border-radius: 5px;
        cursor: pointer;
        margin-top: auto;
        margin-bottom: 10px;
        transition: background-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease;
    }
    .by-button:hover {
        background-color: #0056b3;
        box-shadow: 0 4px 10px rgba(0, 86, 179, 0.3);
        transform: translateY(-2px) scale(1.03);
    }
    .by-button:active {
        background-color: #004085;
        box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
        transform: translateY(0) scale(0.97);
    }
    .by-button:focus-visible {
        outline: 3px solid rgba(0, 123, 255, 0.35);
        outline-offset: 3px;
    }

    @media (prefers-reduced-motion: reduce) {
        .by-button {
            transition: none;
        }
    }
</style>