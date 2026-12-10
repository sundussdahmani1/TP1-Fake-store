<template>
  <div>
    <div class="flex items-baseline justify-between border-b border-neutral-200 pb-4 mb-8">
      <h1 class="text-2xl font-black uppercase tracking-tight">All Products</h1>
      <span class="text-xs uppercase tracking-widest text-neutral-500">
        {{ products?.length || 0 }} Items
      </span>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-6">
      <ProductCard v-for="p in products" :key="p.id" :product="p" />
    </div>
  </div>
</template>

<script setup>
definePageMeta({
  layout: 'products'
})

const { data: products } = await useFetch('https://fakestoreapi.com/products', { server: false })
</script>
