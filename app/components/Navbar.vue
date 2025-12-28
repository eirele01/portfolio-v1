<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Works', href: '#works' },
  { name: 'Hire Me', href: '#hire' },
  { name: 'Contact', href: '#contact' },
]

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}
</script>

<template>
  <nav class="fixed top-0 w-full z-50 bg-dark/80 backdrop-blur-md border-b border-white/5">
    <div class="container mx-auto px-6 py-4 flex justify-between items-center">
      <!-- Logo -->
      <a href="#" class="text-2xl font-bold bg-gradient-to-r from-primary to-secondary bg-clip-text text-transparent">
        EJ.
      </a>

      <!-- Desktop Menu -->
      <div class="hidden md:flex gap-8 items-center">
        <a 
          v-for="link in navLinks" 
          :key="link.name" 
          :href="link.href" 
          class="text-sm font-medium hover:text-primary transition-colors"
        >
          {{ link.name }}
        </a>
      </div>

      <!-- Mobile Menu Button -->
      <button @click="toggleMenu" class="md:hidden text-slate-300 focus:outline-none">
        <svg v-if="!isMenuOpen" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Dropdown -->
    <div v-show="isMenuOpen" class="md:hidden bg-dark border-b border-white/5">
      <div class="flex flex-col p-4 gap-4">
        <a 
          v-for="link in navLinks" 
          :key="link.name" 
          :href="link.href" 
          @click="isMenuOpen = false"
          class="text-sm font-medium hover:text-primary transition-colors"
        >
          {{ link.name }}
        </a>
      </div>
    </div>
  </nav>
</template>
