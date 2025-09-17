<template>
  <section class="product goods-product">
    <div class="container">

      <div class="product-wrapper" id="goods-container">
        <div
            class="product-card"
            v-for="rest in productArray"
            :key="rest.id"
        >
          <div class="product-card__image">
            <img :src="getUrl(rest.image)" alt="Ролл">
          </div>
          <div class="product-card__desc">
            <div class="product-card__desc-row">
              <h5 class="product-card__desc--name">{{rest.title}}</h5>
            </div>
            <div class="product-card__desc-row">
              <p class="product-card__desc--text">{{rest.text}}</p>

              <div class="product-card__desc--controls">
                <button class="btn btn-primary" href="#">
                  В корзину
                  <img src="../assets/images/icons/shopping-cart-white.svg" alt="shopping cart">
                </button>
                <span class="product-card__desc--controls-price">{{rest.price}} ₽</span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>


<script setup>
import { productArray } from "../constants/product"
const getUrl = (name) => {
  return new URL(`../assets/images/goods/${name}`, import.meta.url)
}

</script>
