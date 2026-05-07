<script setup>
import { ref } from 'vue'

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Projects', href: '#projects' },
  { label: 'Certificates', href: '#certificates' },
]

const mobileMenuOpen = ref(false)
</script>

<template>
  <nav class="fixed top-0 left-0 right-0 z-50 backdrop-blur-md bg-white/70 border-b border-[#E5E5E5]">
    <div class="max-w-5xl mx-auto px-6 h-16 flex items-center justify-between">
      <!-- Brand -->
      <a href="#" class="text-[#111111] font-semibold text-lg tracking-tight hover:opacity-70 transition-opacity duration-200">
        Prakan Suma
      </a>

      <!-- Desktop Nav Links -->
      <ul class="hidden md:flex items-center gap-8">
        <li v-for="link in navLinks" :key="link.label">
          <a
            :href="link.href"
            class="text-[#6E6E73] text-sm font-medium hover:text-[#111111] transition-all duration-200"
          >
            {{ link.label }}
          </a>
        </li>
      </ul>

      <!-- Mobile Menu Button -->
      <button
        id="mobile-menu-btn"
        class="md:hidden text-[#6E6E73] hover:text-[#111111] transition-colors duration-200"
        @click="mobileMenuOpen = !mobileMenuOpen"
        aria-label="Toggle menu"
      >
        <svg v-if="!mobileMenuOpen" xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Menu -->
    <Transition name="slide-fade">
      <div v-if="mobileMenuOpen" class="md:hidden bg-white/95 backdrop-blur-md border-t border-[#E5E5E5] px-6 py-4">
        <ul class="flex flex-col gap-4">
          <li v-for="link in navLinks" :key="link.label">
            <a
              :href="link.href"
              class="text-[#6E6E73] text-sm font-medium hover:text-[#111111] transition-all duration-200 block"
              @click="mobileMenuOpen = false"
            >
              {{ link.label }}
            </a>
          </li>
        </ul>
      </div>
    </Transition>
  </nav>
</template>

<style scoped>
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.2s ease;
}
.slide-fade-enter-from,
.slide-fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}
</style>
