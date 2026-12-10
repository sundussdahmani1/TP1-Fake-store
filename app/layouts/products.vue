<template>
  <div class="min-h-screen flex flex-col bg-white text-[#111111]">
    <header class="border-b border-neutral-200 bg-white sticky top-0 z-50">
      <nav class="container mx-auto px-6 h-16 flex items-center justify-between">
        <NuxtLink to="/products" class="text-xl font-black tracking-tighter uppercase">
          FAKE STORE <span class="font-normal text-neutral-400">/ SHOP</span>
        </NuxtLink>

        <ul class="flex items-center gap-8 text-xs font-medium uppercase tracking-widest text-neutral-600">
          <li><NuxtLink to="/" class="hover:text-[#111111] transition-colors">Home</NuxtLink></li>
          <li><NuxtLink to="/products" class="hover:text-[#111111] transition-colors">Products</NuxtLink></li>
          <li><NuxtLink to="/about" class="hover:text-[#111111] transition-colors">About Us</NuxtLink></li>
        </ul>
      </nav>
    </header>

    <main class="flex-1 container mx-auto px-6 py-10">
      <slot />
    </main>

    <footer class="border-t border-neutral-200 bg-white mt-12">
      <div class="container mx-auto px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
        <span class="text-xs font-bold uppercase tracking-widest">FAKE STORE</span>
        <ul class="flex gap-6 text-xs uppercase tracking-widest text-neutral-500">
          <li><NuxtLink to="/" class="hover:text-[#111111] transition-colors">Home</NuxtLink></li>
          <li><NuxtLink to="/about" class="hover:text-[#111111] transition-colors">About</NuxtLink></li>
          <li><NuxtLink to="/products" class="hover:text-[#111111] transition-colors">Products</NuxtLink></li>
        </ul>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.router-link-exact-active {
  color: #111111;
  font-weight: 700;
}
</style>
