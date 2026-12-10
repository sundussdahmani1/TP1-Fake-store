<template>
  <div>
    <!-- Dark Editorial Hero -->
    <section class="bg-[#0A0A0A] text-white">
      <div class="container mx-auto px-6 py-20 md:py-28 grid grid-cols-1 md:grid-cols-2 items-center gap-12">
        <div>
          <p class="text-xs uppercase tracking-[0.25em] text-neutral-400 mb-4">New Arrivals</p>
          <h1 class="text-4xl md:text-6xl font-black uppercase tracking-tight leading-none mb-6">
            Curated.<br />Essential.
          </h1>
          <p class="text-sm text-neutral-300 max-w-md mb-8 leading-relaxed">
            Discover handpicked products across electronics, jewelry, and modern apparel. Priced for you.
          </p>
          <NuxtLink to="/products" class="btn-white">
            Shop Now
          </NuxtLink>
        </div>
        <div class="hidden md:flex justify-end">
          <div class="relative w-80 h-80 bg-neutral-900 border border-neutral-800 flex items-center justify-center p-6 overflow-hidden">
            <img
              v-if="heroImage"
              :src="heroImage"
              alt="Featured Collection"
              class="w-full h-full object-contain opacity-90"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/20 to-transparent" />
            <div class="absolute bottom-5 left-5 right-5 text-center">
              <p class="text-xl font-black tracking-tighter uppercase text-white">FAKE STORE</p>
              <p class="text-[10px] uppercase tracking-[0.3em] text-neutral-300 mt-1">Collection</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 4-Column Trust Bar -->
    <section class="border-b border-neutral-200 bg-white">
      <div class="container mx-auto px-6 py-8 grid grid-cols-2 md:grid-cols-4 gap-6">
        <div class="flex items-center gap-3">
          <svg class="w-6 h-6 text-neutral-700 shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8.25 18.75a1.5 1.5 0 0 1-3 0m3 0a1.5 1.5 0 0 0-3 0m3 0h6m-9 0H3.375a1.125 1.125 0 0 1-1.125-1.125V14.25m17.25 4.5a1.5 1.5 0 0 1-3 0m3 0a1.5 1.5 0 0 0-3 0m3 0h1.125c.621 0 1.129-.504 1.09-1.124a17.902 17.902 0 0 0-3.213-9.193 2.056 2.056 0 0 0-1.58-.86H14.25M16.5 18.75h-2.25m0-11.177v-.958c0-.568-.422-1.048-.987-1.106a48.554 48.554 0 0 0-10.026 0 1.106 1.106 0 0 0-.987 1.106v7.635m12-6.677v6.677m0 4.5v-4.5m0 0h-12" />
          </svg>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider">Free Shipping</p>
            <p class="text-[11px] text-neutral-500">On all orders above $50</p>
          </div>
        </div>
        <div class="flex items-center gap-3">
          <svg class="w-6 h-6 text-neutral-700 shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" />
          </svg>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider">Premium Quality</p>
            <p class="text-[11px] text-neutral-500">Handpicked &amp; quality checked</p>
          </div>
        </div>
        <div class="flex items-center gap-3">
          <svg class="w-6 h-6 text-neutral-700 shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16.023 9.348h4.992v-.001M2.985 19.644v-4.992m0 0h4.992m-4.993 0 3.181 3.183a8.25 8.25 0 0 0 13.803-3.7M4.031 9.865a8.25 8.25 0 0 1 13.803-3.7l3.181 3.182m0-4.991v4.99" />
          </svg>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider">Easy Returns</p>
            <p class="text-[11px] text-neutral-500">Hassle-free 30-day returns</p>
          </div>
        </div>
        <div class="flex items-center gap-3">
          <svg class="w-6 h-6 text-neutral-700 shrink-0" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 18.75a6 6 0 0 0 6-6v-1.5m-6 7.5a6 6 0 0 1-6-6v-1.5m6 7.5v3.75m-3.75 0h7.5M12 15.75a3 3 0 0 1-3-3V4.5a3 3 0 1 1 6 0v8.25a3 3 0 0 1-3 3Z" />
          </svg>
          <div>
            <p class="text-xs font-bold uppercase tracking-wider">24/7 Support</p>
            <p class="text-[11px] text-neutral-500">We're here to help</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Shop by Category -->
    <section class="container mx-auto px-6 py-14">
      <h2 class="text-center text-lg font-bold uppercase tracking-widest mb-8">Shop By Category</h2>
      <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
        <NuxtLink
          v-for="cat in categoryCards"
          :key="cat.name"
          to="/products"
          class="group relative h-56 bg-[#F3F3F3] border border-neutral-200 flex flex-col items-center justify-center p-6 overflow-hidden"
        >
          <img
            v-if="cat.image"
            :src="cat.image"
            :alt="cat.name"
            class="absolute inset-0 w-full h-full object-contain p-6 opacity-90 group-hover:scale-105 transition-all duration-300"
          />
          <div class="absolute inset-0 bg-black/25 group-hover:bg-black/35 transition-colors" />
          <span class="relative z-10 text-white text-sm font-bold uppercase tracking-widest mb-3 text-center drop-shadow">
            {{ cat.name }}
          </span>
          <span class="relative z-10 bg-[#111111] text-white text-[10px] font-semibold uppercase tracking-widest px-4 py-1.5 group-hover:bg-white group-hover:text-black transition-colors">
            Shop Now
          </span>
        </NuxtLink>
      </div>
    </section>

    <!-- Trending Now -->
    <section class="container mx-auto px-6 py-10">
      <h2 class="text-center text-lg font-bold uppercase tracking-widest mb-8">Trending Now</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-6">
        <ProductCard v-for="p in trending" :key="p.id" :product="p" />
      </div>
    </section>

    <!-- Promo Strip -->
    <section class="container mx-auto px-6 py-10">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div
          v-for="promo in promoCards"
          :key="promo.title"
          class="relative bg-[#111111] text-white p-8 flex flex-col justify-between min-h-[190px] overflow-hidden group"
        >
          <img
            v-if="promo.image"
            :src="promo.image"
            :alt="promo.title"
            class="absolute right-4 bottom-2 h-40 w-40 object-contain opacity-45 group-hover:scale-105 group-hover:opacity-60 transition-all duration-300"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0A0A0A] via-[#0A0A0A]/80 to-transparent" />
          <div class="relative z-10">
            <h3 class="text-lg font-bold uppercase tracking-wide">{{ promo.title }}</h3>
            <p class="text-xs text-neutral-400 mt-1">{{ promo.subtitle }}</p>
          </div>
          <div class="relative z-10 mt-6">
            <NuxtLink to="/products" class="btn-white">{{ promo.cta }}</NuxtLink>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const categories = ["electronics", "jewelery", "men's clothing", "women's clothing"]
const { data: allProducts } = await useFetch('https://fakestoreapi.com/products', { server: false })

const trending = computed(() => (allProducts.value || []).slice(0, 4))
const heroImage = computed(() => (allProducts.value || [])[2]?.image || (allProducts.value || [])[0]?.image || '')

const categoryCards = computed(() =>
  categories.map((name) => {
    const match = (allProducts.value || []).find((p) => p.category === name)
    return { name, image: match?.image || '' }
  })
)

const promoCards = computed(() => {
  const items = allProducts.value || []
  return [
    { title: 'New Drops', subtitle: 'Every Week', cta: 'Explore', image: items[1]?.image || '' },
    { title: 'Curated Picks', subtitle: 'Handpicked Pieces', cta: 'Explore', image: items[2]?.image || '' },
    { title: 'Best Sellers', subtitle: 'Limited Time Only', cta: 'Shop All', image: items[15]?.image || items[3]?.image || '' }
  ]
})
</script>
