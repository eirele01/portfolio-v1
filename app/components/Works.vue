<template>
  <section class="py-20 bg-dark" id="works">
    <div class="container mx-auto px-6">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-4"><span class="border-b-4 border-secondary pb-2">My Works</span></h2>
        <p class="text-slate-400 max-w-2xl mx-auto">Here are some of the projects I've worked on, ranging from web applications to IoT systems.</p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <!-- Project 1 -->
        <div class="group relative rounded-xl overflow-hidden bg-darklighter border border-white/5 hover:border-primary/50 transition-all duration-300 hover:-translate-y-2 hover:shadow-2xl hover:shadow-primary/10">
          <div class="h-48 bg-gradient-to-br from-slate-700 to-slate-800 flex items-center justify-center group-hover:scale-105 transition-transform duration-500">
             <span class="text-4xl">🛒</span>
          </div>
          <div class="p-6">
            <h3 class="text-xl font-bold text-white mb-2 group-hover:text-primary transition-colors">E-Commerce Platform</h3>
            <p class="text-slate-400 text-sm mb-4">A full-stack e-commerce solution with real-time inventory and secure payments.</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">Nuxt.js</span>
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">Node.js</span>
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">Stripe</span>
            </div>
          </div>
        </div>

        <!-- Project 2 -->
        <div class="group relative rounded-xl overflow-hidden bg-darklighter border border-white/5 hover:border-secondary/50 transition-all duration-300 hover:-translate-y-2 hover:shadow-2xl hover:shadow-secondary/10">
          <div class="h-48 bg-gradient-to-br from-slate-700 to-slate-800 flex items-center justify-center group-hover:scale-105 transition-transform duration-500">
             <span class="text-4xl">📡</span>
          </div>
          <div class="p-6">
            <h3 class="text-xl font-bold text-white mb-2 group-hover:text-secondary transition-colors">IoT Smart Dashboard</h3>
            <p class="text-slate-400 text-sm mb-4">Real-time monitoring dashboard for industrial IoT sensors using MQTT.</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">Vue.js</span>
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">MQTT</span>
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">InfluxDB</span>
            </div>
          </div>
        </div>

        <!-- Project 3 -->
        <div class="group relative rounded-xl overflow-hidden bg-darklighter border border-white/5 hover:border-indigo-500/50 transition-all duration-300 hover:-translate-y-2 hover:shadow-2xl hover:shadow-indigo-500/10">
          <div class="h-48 bg-gradient-to-br from-slate-700 to-slate-800 flex items-center justify-center group-hover:scale-105 transition-transform duration-500">
             <span class="text-4xl">💼</span>
          </div>
          <div class="p-6">
            <h3 class="text-xl font-bold text-white mb-2 group-hover:text-indigo-400 transition-colors">SaaS Starter Kit</h3>
            <p class="text-slate-400 text-sm mb-4">A complete starter kit for building SaaS applications with auth and billing.</p>
            <div class="flex flex-wrap gap-2">
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">TypeScript</span>
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">Tailwind</span>
              <span class="px-3 py-1 bg-white/5 rounded-full text-xs text-slate-300">Supabase</span>
            </div>
          </div>
        </div>
      </div>
      
      <div class="text-center mt-12">
        <a href="#" class="inline-block px-8 py-3 bg-transparent border border-primary text-primary hover:bg-primary hover:text-white rounded-full transition-all text-sm font-medium">
          View All Projects
        </a>
      </div>
    </div>
  </section>
</template>
