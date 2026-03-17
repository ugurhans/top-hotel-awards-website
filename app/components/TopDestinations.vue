<script setup lang="ts">
const destinations = [
  { name: 'Paris, Fransa', image: '/images/dest1.webp', description: 'Romantizm ve asalet.' },
  { name: 'Maldivler', image: '/images/dest2.webp', description: 'Turkuaz bir rüya.' },
  { name: 'Santorini, Yunanistan', image: '/images/dest3.webp', description: 'Mavi kubbeler ve sonsuz Ege manzarası.' },
  { name: 'Tokyo, Japonya', image: '/images/dest4.webp', description: 'Geleneksel ruhun modern lüksle dansı.' }
]
</script>

<template>
  <section id="destinations" class="py-24 bg-black px-6">
    <div class="max-w-7xl mx-auto">
      <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
        <div class="max-w-2xl">
          <h2 class="text-yellow-500 uppercase tracking-[0.4em] text-sm mb-4">Popüler Rotalar</h2>
          <h3 class="text-4xl md:text-5xl font-serif text-white leading-tight">İlham Veren Destinasyonlar</h3>
        </div>
      
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div 
          v-for="(dest, idx) in destinations" 
          :key="idx"
          class="group relative h-[500px] overflow-hidden cursor-pointer"
        >
          <!-- Image -->
          <img 
            :src="dest.image" 
            :alt="dest.name"
            class="w-full h-full object-cover transition-transform duration-1000 group-hover:scale-110"
          />
          
          <!-- Overlay -->
          <div class="absolute inset-0 bg-gradient-to-t from-black via-black/20 to-transparent opacity-60 group-hover:opacity-80 transition-opacity duration-500"></div>
          
          <!-- Content -->
          <div class="absolute bottom-0 left-0 w-full p-8 transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
            <h4 class="text-2xl font-serif text-white mb-2">{{ dest.name }}</h4>
            <p class="text-gray-400 text-sm opacity-0 group-hover:opacity-100 transition-opacity duration-700 delay-100">
              {{ dest.description }}
            </p>
            <div class="w-12 h-[2px] bg-yellow-500 mt-4 scale-x-0 group-hover:scale-x-100 transition-transform duration-500 origin-left"></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
