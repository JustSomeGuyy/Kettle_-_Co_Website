<script>

import data from "../../lib/data/products.json";
import { resolve } from "$app/paths";

</script>

<header class="flex flex-row max-w-360 items-center justify-between h-24 px-8 border-b border-[#2b211b1c]">

    <!-- Store name -->
    <h1 class="text-3xl font-semibold">{data.store.name}</h1>

    <!-- Header navigation between pages -->
    <nav class="flex flex-row gap-10 text ">
        <a href={resolve('/')}>Home</a>
        <a href={resolve('/products')}>Products</a>
        <a href={resolve('/contact')}>Contact</a>

        <div class="flex flex-row items-center">
            <span class="material-symbols-outlined">
                shopping_cart
            </span>

            <!-- This will show the item count when you press 'add to cart' on the products page -->
            <span id="cartCount">test</span>
        </div>
    </nav>

</header>