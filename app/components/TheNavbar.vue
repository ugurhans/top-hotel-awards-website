<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useScroll } from '@vueuse/core'
import logoAsset from '~/assets/images/logo.png'

const { y } = useScroll(typeof window !== 'undefined' ? window : null)
const isScrolled = ref(false)

watch(y, (newY) => {
  isScrolled.value = newY > 50
})
</script>

<template>
  <nav 
    :class="[
      'fixed top-0 left-0 w-full z-50 transition-all duration-500 ease-in-out px-6 py-4 md:px-12',
      isScrolled ? 'bg-black/90 backdrop-blur-md border-b border-yellow-900/30' : 'bg-transparent'
    ]"
  >
    <div class="max-w-7xl mx-auto flex justify-between items-center">
      <!-- Logo -->
      <div class="flex items-center gap-4 group cursor-pointer">
        <img :src="logoAsset" alt="Top Hotel Awards Logo" class="h-12 w-auto object-contain brightness-110" />
        <div class="flex flex-col">
          <span class="text-white font-serif text-lg tracking-[0.2em] leading-none">TOP HOTEL</span>
          <span class="text-yellow-500 text-[10px] tracking-[0.5em] font-medium uppercase mt-1">Awards 2026</span>
        </div>
      </div>

      <!-- Desktop Menu -->
      <div class="hidden md:flex items-center gap-8">
        <a href="#categories" 
           class="text-gray-300 hover:text-yellow-500 text-sm tracking-widest uppercase transition-colors duration-300">
          Kategoriler
        </a>
        <a href="#destinations" 
           class="text-gray-300 hover:text-yellow-500 text-sm tracking-widest uppercase transition-colors duration-300">
          Destinasyonlar
        </a>
      </div>

      <!-- Action Button -->
      <div class="hidden md:block">
        <span class="border border-yellow-500/50 text-yellow-500 px-6 py-2 text-[10px] tracking-[0.3em] uppercase font-semibold bg-yellow-500/5 backdrop-blur-sm">
          Çok Yakında
        </span>
      </div>

      <!-- Mobile Menu (Placeholder) -->
      <button class="md:hidden text-white">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
        </svg>
      </button>
    </div>
  </nav>
</template>
