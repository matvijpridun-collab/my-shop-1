<template>
    <section class="manage-products">
        <h1>Товари</h1>

        <label class="search-label" for="product-search">Пошук товарів</label>
        <input
            id="product-search"
            v-model="searchQuery"
            class="search-input"
            type="search"
            placeholder="Введіть назву товару"
        />

        <ManageCart />

        <ProductList
            :products="filteredProducts"
            @add-to-cart="addToCart"
        />

        <p v-if="filteredProducts.length === 0" class="empty-state">
            Товарів не знайдено.
        </p>
    </section>
</template>

<script>
import { computed, provide, ref } from 'vue';
import ProductList from '@/components/ProductList.vue';
import ManageCart from '@/components/ManagerCart.vue';


export default {
    name: 'ManageProducts',
    components: {
        ProductList,
        ManageCart,
    },
    setup() {
        const searchQuery = ref('');
        const products = ref([
            {
                id: 1,
                name: 'Смартфон Samsung Galaxy S23',
                price: 35000,
                image: 'https://img.freepik.com/free-photo/white-cell-phone-box-background_58702-4721.jpg',
            },
            {
                id: 2,
                name: 'Ноутбук Apple MacBook Air M2',
                price: 58000,
                image: 'https://img.freepik.com/free-photo/workplace-with-laptop-stand-near-eyeglasses_23-2148040478.jpg',
            },
            {
                id: 3,
                name: 'Бездротові навушники Sony',
                price: 7800,
                image: 'https://img.freepik.com/free-photo/closeup-shot-white-wireless-headphones-with-their-case-white-background_181624-31412.jpg',
            },
            {
                id: 4,
                name: 'Механічна клавіатура HyperX',
                price: 4500,
                image: 'https://img.freepik.com/free-photo/top-view-keyboard-mouse-arrangement_23-2149386333.jpg',
            },
            {
                id: 5,
                name: 'Смарт-годинник Apple Watch Series 9',
                price: 17000,
                image: 'https://img.freepik.com/free-photo/modern-sport-adult-hand-lifestyle_1127-2745.jpg',
            },
            {
                id: 6,
                name: 'Портативна колонка JBL Series 1',
                price: 5200,
                image: 'https://img.freepik.com/free-photo/still-life-tech-device_23-2150722602.jpg',
            },
            {
                id: 7,
                name: 'Телевізор Samsung 4K QLED',
                price: 28000,
                image: 'https://img.freepik.com/free-photo/landscape-nature-scene-tv-appliance-generative-ai_188544-12122.jpg',
            },
            {
                id: 8,
                name: 'Фітнес-браслет Xiaomi Mi Band 7',
                price: 1800,
                image: 'https://img.freepik.com/free-photo/futuristic-virtual-reality-headset-illuminates-dark-studio-shot-generated-by-ai_188544-13298.jpg',
            },
        ]);

        const filteredProducts = computed(() => {
            const query = searchQuery.value.trim().toLowerCase();
            if (!query) {
                return products.value;
            }

            return products.value.filter((product) =>
                product.name.toLowerCase().includes(query)
            );
        });

        const cartItems = ref([]);
        const totalPrice = computed(() =>
            cartItems.value.reduce((sum, item) => sum + Number(item.price), 0)
        );

        const addToCart = (product) => {
            cartItems.value.push({ ...product });
        };

        const removeItem = (index) => {
            cartItems.value.splice(index, 1);
        };

        provide('cartItems', cartItems);
        provide('totalPrice', totalPrice);
        provide('addToCart', addToCart);
        provide('removeItem', removeItem);

        return {
            searchQuery,
            products,
            filteredProducts,
            addToCart,
            cartItems,
            totalPrice,
        };
    },
};
</script>

<style scoped>
.manage-products {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
}

.search-label {
    align-self: flex-start;
}

.search-input {
    box-sizing: border-box;
    width: 100%;
    max-width: 600px;
    padding: 10px 12px;
    border: 1px solid #ccc;
    border-radius: 5px;
    background-color: #fff;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.search-input:hover {
    border-color: #999;
}

.search-input:focus {
    border-color: #4a90e2;
    outline: none;
    box-shadow: 0 0 0 3px rgba(74, 144, 226, 0.2);
}

.search-input:active {
    border-color: #357abd;
}

.product-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    width: 100%;
    margin-top: 12px;
}

.empty-state {
    color: #666;
}
</style>
