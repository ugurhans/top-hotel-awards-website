<template>
  <section class="relative h-screen w-full flex items-center justify-center overflow-hidden">
    <!-- Background Image with Overlay -->
    <div class="absolute inset-0 z-0">
      <img 
        src="/images/hero.webp" 
        alt="Luxury Hotel" 
        class="w-full h-full object-cover scale-105 animate-slow-zoom"
      />
      <div class="absolute inset-0 bg-gradient-to-b from-black/80 via-black/40 to-[#0a0a0a]"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 text-center px-4 max-w-5xl translate-y-10 animate-fade-up">
      <div class="inline-block mb-6 px-4 py-1 border-y border-yellow-500/50">
        <span class="text-yellow-500 tracking-[0.6em] text-xs uppercase font-medium">Excellence in Hospitality</span>
      </div>
      
      <h1 class="text-4xl md:text-7xl lg:text-8xl font-serif text-white mb-8 tracking-tight leading-[1.1]">
        Dünyanın En İyi <br/>
        <span class="text-transparent bg-clip-text bg-gradient-to-r from-yellow-200 via-yellow-500 to-yellow-700 italic">
          Otellerini Taçlandırıyoruz
        </span>
      </h1>

      <p class="text-gray-300 text-lg md:text-xl max-w-2xl mx-auto mb-12 font-light leading-relaxed">
        Lüksün sınırlarını yeniden tanımlayan, hizmette kusursuzluğu hedefleyen ve ilham veren destinasyonları onurlandırıyoruz.
      </p>

      <!-- <div class="flex flex-col md:flex-row gap-6 justify-center items-center">
        <button class="px-10 py-4 bg-yellow-500 text-black font-bold uppercase text-sm tracking-[0.2em] hover:bg-yellow-400 transition-all duration-300 transform hover:-translate-y-1 shadow-2xl">
          Keşfetmeye Başla
        </button>
        <button class="px-10 py-4 border border-white/30 text-white font-bold uppercase text-sm tracking-[0.2em] hover:bg-white/10 transition-all duration-300 backdrop-blur-sm">
          Aday Listesini Gör
        </button>
      </div> -->
    </div>

    <!-- Scroll Indicator -->
    <div class="absolute bottom-10 left-1/2 -translate-x-1/2 animate-bounce flex flex-col items-center">
      <div class="w-[1px] h-16 bg-gradient-to-b from-yellow-500/0 to-yellow-500/100"></div>
      <span class="text-yellow-500 text-[10px] uppercase tracking-[0.3em] rotate-90 mt-4 origin-left translate-x-1/2">Scroll</span>
    </div>
  </section>
</template>

<style scoped>
@keyframes slow-zoom {
  0% { transform: scale(1); }
  100% { transform: scale(1.1); }
}

@keyframes fade-up {
  0% { opacity: 0; transform: translateY(40px); }
  100% { opacity: 1; transform: translateY(0); }
}

.animate-slow-zoom {
  animation: slow-zoom 20s infinite alternate ease-in-out;
}

.animate-fade-up {
  animation: fade-up 1.5s forwards ease-out;
}
</style>
