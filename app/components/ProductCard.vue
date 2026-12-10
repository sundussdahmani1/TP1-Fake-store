<template>
  <div class="flex flex-col justify-between bg-white group">
    <div>
      <NuxtLink :to="`/products/${product.id}`" class="block bg-[#F5F5F5] p-6 h-60 flex items-center justify-center overflow-hidden">
        <img
          :src="product.image"
          :alt="product.title"
          class="max-h-44 w-auto object-contain transition-transform duration-300 group-hover:scale-105"
        />
      </NuxtLink>
      <div class="pt-3 pb-2">
        <p class="text-xs font-medium text-[#111111] truncate">{{ product.title }}</p>
        <p class="text-xs text-neutral-500 mt-1">${{ product.price }}</p>
      </div>
    </div>
    <NuxtLink
      :to="`/products/${product.id}`"
      class="block w-full text-center bg-[#111111] text-white text-[11px] font-semibold uppercase tracking-widest py-2.5 mt-2 hover:bg-neutral-800 transition-colors"
    >
      View Details
    </NuxtLink>
  </div>
</template>

<script setup>
defineProps({
  product: {
    type: Object,
    required: true
  }
})
</script>
