<script setup lang="ts">
import logoAsset from '~/assets/images/logo.png'
</script>

<template>
  <footer class="bg-black border-t border-yellow-900/20 py-16 px-6">
    <div class="max-w-7xl mx-auto">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
        <!-- Brand -->
        <div class="col-span-1 md:col-span-2">
          <div class="flex items-center gap-4 mb-6 cursor-pointer group">
            <img :src="logoAsset" alt="Top Hotel Awards Logo" class="h-10 w-auto object-contain brightness-110" />
            <div class="flex flex-col">
              <span class="text-white font-serif text-lg tracking-[0.2em] leading-none uppercase">Top Hotel Awards</span>
              <span class="text-yellow-500 text-[8px] tracking-[0.4em] font-medium uppercase mt-1">Excellence 2026</span>
            </div>
          </div>
          <p class="text-gray-500 max-w-sm text-sm leading-relaxed">
            Dünya çapında misafirperverlik standartlarını belirliyor, en iyileri seçiyoruz. Lüksün ve kalitenin güvenilir adresi.
          </p>
        </div>

        <!-- Links -->
        <div>
          <h4 class="text-white uppercase tracking-widest text-xs font-bold mb-6">Sayfalar</h4>
          <ul class="space-y-4">
            <li>
              <a href="#categories" class="text-gray-500 hover:text-yellow-500 text-sm transition-colors uppercase tracking-widest">Kategoriler</a>
            </li>
            <li>
              <a href="#destinations" class="text-gray-500 hover:text-yellow-500 text-sm transition-colors uppercase tracking-widest">Destinasyonlar</a>
            </li>
          </ul>
        </div>

        <!-- Social -->
        <div>
          <h4 class="text-white uppercase tracking-widest text-xs font-bold mb-6">Sosyal Medya</h4>
          <div class="flex gap-4">
            <template v-for="i in 4" :key="i">
              <a href="#" class="w-10 h-10 rounded-full border border-gray-800 flex items-center justify-center text-gray-400 hover:border-yellow-500 hover:text-yellow-500 transition-all">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 10V3L4 14h7v7l9-11h-7z" />
                </svg>
              </a>
            </template>
          </div>
        </div>
      </div>

      <!-- Bottom Bar -->
      <div class="pt-8 border-t border-gray-900 flex flex-col md:flex-row justify-between items-center gap-4 text-[10px] uppercase tracking-[0.2em] text-gray-600">
        <p>© 2026 Top Hotel Awards. Tüm hakları saklıdır.</p>
        <div class="flex gap-8">
          <a href="#" class="hover:text-yellow-500">Gizlilik Politikası</a>
          <a href="#" class="hover:text-yellow-500">Kullanım Şartları</a>
        </div>
      </div>
    </div>
  </footer>
</template>
