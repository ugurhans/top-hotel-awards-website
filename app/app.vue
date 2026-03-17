<template>
  <div class="bg-[#0a0a0a] min-h-screen selection:bg-yellow-500 selection:text-black">
    <!-- Smooth Scroll Container -->
    <div class="relative">
      <TheNavbar />
      
      <main>
        <HeroSection id="hero" />
        <AwardCategories id="categories" />
        <TopDestinations id="destinations" />
        
        <!-- Contact/Newsletter Section (Optional addition for completion) -->
        <section id="nominate" class="py-24 bg-[#0a0a0a] border-t border-yellow-900/20 px-6">
          <div class="max-w-4xl mx-auto text-center">
            <h2 class="text-3xl md:text-4xl font-serif text-white mb-8">Otelinizin Prestijini Tescilleyin</h2>
            <p class="text-gray-400 mb-10">2026 ödül programı için siz de dünya sahnesindeki yerinizi alın.</p>
            <div class="inline-flex flex-col items-center">
              <div class="px-8 py-3 bg-neutral-800/50 border border-yellow-500/30 rounded-full mb-4">
                <span class="text-yellow-500 font-bold uppercase tracking-[0.4em] text-xs">Çok Yakında Sizlerle</span>
              </div>
             </div>
          </div>
        </section>
      </main>

      <TheFooter />
    </div>
  </div>
</template>

<style>
/* Global Smooth Scroll and Typography */
html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  margin: 0;
  padding: 0;
  color: #fff;
}

/* Serif Font override for luxury feel */
h1, h2, h3, h4, .font-serif {
  font-family: 'Playfair Display', serif;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #111;
}

::-webkit-scrollbar-thumb {
  background: #D4AF37;
  border-radius: 4px;
}

/* Base Fade In Animation for Sections */
@keyframes section-fade-in {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

section {
  animation: section-fade-in 1s ease-out both;
}
</style>

<script setup lang="ts">
// Using Head to import fonts
useHead({
  title: 'Top Hotel Awards 2026 | Lüks ve İhtişamın Adresi',
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&family=Inter:wght@300;400;600&display=swap' }
  ]
})
</script>
