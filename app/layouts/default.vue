<template>
  <div class="min-h-screen flex flex-col bg-white text-[#111111]">
    <header class="border-b border-neutral-200 bg-white sticky top-0 z-50">
      <nav class="container mx-auto px-6 h-16 flex items-center justify-between">
        <NuxtLink to="/" class="text-xl font-black tracking-tighter uppercase">
          FAKE STORE
        </NuxtLink>

        <ul class="hidden md:flex items-center gap-8 text-xs font-medium uppercase tracking-widest text-neutral-600">
          <li><NuxtLink to="/" class="hover:text-[#111111] transition-colors">Home</NuxtLink></li>
          <li><NuxtLink to="/products" class="hover:text-[#111111] transition-colors">Shop</NuxtLink></li>
          <li><NuxtLink to="/about" class="hover:text-[#111111] transition-colors">About Us</NuxtLink></li>
        </ul>

        <div class="flex items-center gap-5">
          <NuxtLink to="/products" aria-label="Shop" class="text-neutral-700 hover:text-[#111111]">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" />
            </svg>
          </NuxtLink>
          <NuxtLink to="/products" aria-label="Bag" class="relative text-neutral-700 hover:text-[#111111]">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 10.5V6a3.75 3.75 0 1 0-7.5 0v4.5m11.356-1.993 1.263 12c.07.665-.45 1.243-1.119 1.243H4.25a1.125 1.125 0 0 1-1.12-1.243l1.264-12A1.125 1.125 0 0 1 5.513 7.5h12.974c.576 0 1.059.435 1.119 1.007ZM8.625 10.5a.375.375 0 1 1-.75 0 .375.375 0 0 1 .75 0Zm7.5 0a.375.375 0 1 1-.75 0 .375.375 0 0 1 .75 0Z" />
            </svg>
          </NuxtLink>
        </div>
      </nav>
    </header>

    <main class="flex-1">
      <slot />
    </main>

    <footer class="bg-[#0A0A0A] text-white mt-16">
      <div class="container mx-auto px-6 py-10 flex flex-col sm:flex-row items-center justify-between gap-4">
        <span class="text-sm font-black tracking-tighter uppercase">FAKE STORE</span>
        <ul class="flex gap-6 text-xs uppercase tracking-widest text-neutral-400">
          <li><NuxtLink to="/" class="hover:text-white transition-colors">Home</NuxtLink></li>
          <li><NuxtLink to="/products" class="hover:text-white transition-colors">Shop</NuxtLink></li>
          <li><NuxtLink to="/about" class="hover:text-white transition-colors">About Us</NuxtLink></li>
        </ul>
        <p class="text-xs text-neutral-500">&copy; {{ new Date().getFullYear() }} Fake Store</p>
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
