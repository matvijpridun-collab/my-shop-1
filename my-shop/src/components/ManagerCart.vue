<template>
<div class="cart">
    <h2>кошик покупок</h2>
    <p v-if="cartItems.length === 0" class="empty-cart">Ваш кошик порожній.</p>
    <ul v-else class="cart-list">
        <li v-for="(item, index) in cartItems" :key="item.id ?? `${item.name}-${index}`" class="cart-item">
            <img :src="item.image" :alt="item.name" class="cart-item-image" width="50" />
            <span class="cart-item-name">{{ item.name }} - {{ item.price }} грн</span>
            <button type="button" class="remove-button" @click="removeItem(index)">Видалити</button>
        </li>
    </ul>
    <p v-if="cartItems.length > 0" class="cart-total">Загальна сума: {{ totalPrice }} грн</p>
</div>
</template>


<script>
import {inject} from 'vue';

export default {
    name: 'ManagerCart',
    setup() {
        const cartItems = inject('cartItems', []);
        const removeItem = inject('removeItem', () => {});
        const totalPrice = inject('totalPrice', 0);

        return {
            cartItems,
            removeItem,
            totalPrice
        };
    }
};
</script>

<style>
    .cart {
        width: 100%;
        max-width: 700px;
        margin: 20px auto 0;
        padding: 20px;
        box-sizing: border-box;
        background: #fff;
        border: 1px solid #ddd;
        border-radius: 10px;
    }

    .cart h2 {
        margin: 0 0 16px;
        color: #222;
    }

    .empty-cart {
        color: #777;
        text-align: center;
    }

    .cart-list {
        display: flex;
        flex-direction: column;
        gap: 10px;
        margin: 0;
        padding: 0;
        list-style: none;
    }

    .cart-item {
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 10px;
        border: 1px solid #eee;
        border-radius: 8px;
    }

    .cart-item-image {
        width: 50px;
        height: 50px;
        object-fit: cover;
        border-radius: 6px;
    }

    .cart-item-name {
        flex: 1;
    }

    .remove-button {
        padding: 8px 12px;
        border: none;
        border-radius: 5px;
        background: #dc3545;
        color: #fff;
        cursor: pointer;
        transition: border-color 0.5s ease, box-shadow 0.2s ease;
    }

    .remove-button:hover {
        border-color: #b02a37;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        transform: scale(1.05);
    }

    .remove-button:active {
        background: #b02a37;
        border-color: #851a2a;
        box-shadow: none;
        
       
    }

    .cart-total {
        margin: 16px 0 0;
        text-align: right;
        font-size: 18px;
        font-weight: bold;
    }
</style>