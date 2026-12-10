<template>
  <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-start">
    <div class="bg-[#F5F5F5] p-12 flex items-center justify-center min-h-[420px]">
      <img
        :src="product.image"
        :alt="product.title"
        class="max-h-[360px] w-auto object-contain"
      />
    </div>

    <div class="py-4">
      <p class="text-xs uppercase tracking-[0.2em] text-neutral-500 mb-3">
        {{ product.category }}
      </p>
      <h1 class="text-3xl font-black tracking-tight text-[#111111] mb-4">
        {{ product.title }}
      </h1>
      <p class="text-2xl font-bold text-[#111111] mb-6">
        ${{ product.price }}
      </p>

      <div class="border-t border-neutral-200 pt-6 mb-8">
        <h3 class="text-xs font-bold uppercase tracking-widest text-neutral-500 mb-3">
          Product Description
        </h3>
        <p class="text-sm text-neutral-700 leading-relaxed">
          {{ product.description }}
        </p>
      </div>

      <div class="flex flex-wrap gap-4">
        <NuxtLink to="/products" class="btn-outline">
          Back to Products
        </NuxtLink>
      </div>
    </div>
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
