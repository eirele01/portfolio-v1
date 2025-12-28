<template>
  <section class="min-h-screen flex items-center justify-center relative overflow-hidden bg-dark pt-16">
    <!-- Background element -->
    <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-primary/20 rounded-full blur-3xl animate-pulse"></div>
    <div class="absolute bottom-1/4 right-1/4 w-96 h-96 bg-secondary/10 rounded-full blur-3xl animate-pulse delay-1000"></div>

    <div class="container mx-auto px-6 relative z-10 text-center">
      <h2 class="text-primary font-medium text-lg md:text-xl mb-6 tracking-wide uppercase animate-fade-in">Software Engineer</h2>
      <h1 class="text-5xl md:text-7xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-white via-slate-200 to-slate-400 mb-6 animate-slide-up leading-tight">
        Hi, I'm <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-secondary">EJ</span>
      </h1>
      <p class="text-lg md:text-2xl text-slate-400 max-w-2xl mx-auto mb-10 animate-slide-up delay-100 leading-relaxed">
        Specialized in <span class="text-white">Web Development</span>, <span class="text-white">Software Engineering</span>, and <span class="text-white">IoT</span>.
        <br class="hidden md:block">Bringing 6 years of experience to build modern, scalable solutions.
      </p>
      
      <div class="flex flex-col md:flex-row gap-4 justify-center items-center animate-slide-up delay-200">
        <a href="#hire" class="px-8 py-3 bg-primary hover:bg-indigo-600 text-white rounded-full transition-all shadow-lg shadow-primary/25 w-full md:w-auto font-medium">
          Hire Me
        </a>
        <a href="#works" class="px-8 py-3 bg-white/5 hover:bg-white/10 text-white border border-white/10 rounded-full transition-all backdrop-blur-sm w-full md:w-auto font-medium">
          My Works
        </a>
      </div>
    </div>
  </section>
</template>
