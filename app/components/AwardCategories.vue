<script setup lang="ts">
const categories = [
  {
    title: 'En İyi Şehir Oteli',
    icon: 'M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4',
    description: 'Şehir merkezinde lüks ve konforun buluştuğu eşsiz noktalar.'
  },
  {
    title: 'En İyi Resort',
    icon: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.127-2.127m.229 3.984A3 3 0 017 18v-2c0-.656.126-1.283.356-1.857m1.127 1.127a3 3 0 013.984-.229M12 12a3 3 0 100-6 3 3 0 000 6zm6.5 7a4.5 4.5 0 100-9 4.5 4.5 0 000 9z',
    description: 'Doğa ile iç içe, huzur ve eğlencenin zirve yaptığı destinasyonlar.'
  },
  {
    title: 'Boutique Legend',
    icon: 'M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9',
    description: 'Karakteri ve hikayesi olan, kişiye özel hizmet sunan butik oteller.'
  },
  {
    title: 'Heritage Award',
    icon: 'M12 2l3.09 6.26L22 9.27l-5 4.87L18.18 21 12 17.27 5.82 21 7 14.14l-5-4.87 6.91-1.01L12 2z',
    description: 'Tarihi dokusunu koruyan ve asaletini geleceğe taşıyan yapılar.'
  }
]
</script>

<template>
  <section id="categories" class="py-24 bg-[#0a0a0a] overflow-hidden px-6">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-yellow-500 uppercase tracking-[0.4em] text-sm mb-4">Ödül Programı</h2>
        <h3 class="text-4xl md:text-5xl font-serif text-white">Prestijli Kategoriler</h3>
        <div class="w-24 h-[1px] bg-yellow-500 mx-auto mt-6"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div 
          v-for="(cat, idx) in categories" 
          :key="idx"
          class="group relative p-8 bg-neutral-900/50 border border-yellow-900/20 hover:border-yellow-500/50 transition-all duration-700 cursor-pointer overflow-hidden"
        >
          <!-- Background Glow Effect on Hover -->
          <div class="absolute -inset-1 bg-gradient-to-r from-yellow-600 to-yellow-400 opacity-0 group-hover:opacity-10 blur-xl transition-opacity duration-500"></div>
          
          <div class="relative z-10">
            <div class="w-14 h-14 mb-6 border border-yellow-500/30 flex items-center justify-center group-hover:bg-yellow-500/10 transition-colors duration-500">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-yellow-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" :d="cat.icon" />
              </svg>
            </div>
            
            <h4 class="text-xl font-serif text-white mb-4 group-hover:text-yellow-500 transition-colors duration-500">
              {{ cat.title }}
            </h4>
            
            <p class="text-gray-400 text-sm leading-relaxed mb-6 group-hover:text-gray-300 transition-colors">
              {{ cat.description }}
            </p>
            

          </div>
        </div>
      </div>
    </div>
  </section>
</template>
