<script setup lang="ts">
import { ref, onMounted } from 'vue'

const particlesContainer = ref<HTMLElement | null>(null)

function createParticles() {
    if (!particlesContainer.value) return;
    const particleCount = 40; // Anzahl der Partikel

    for (let i = 0; i < particleCount; i++) {
        const particle = document.createElement('div');
        particle.classList.add('aether-particle');

        // Zufällige Eigenschaften für jedes Partikel
        const size = Math.random() * 8 + 4; // Größe zwischen 4px und 12px
        const left = Math.random() * 100; // X-Position in %
        const delay = Math.random() * 15; // Startverzögerung
        const duration = Math.random() * 10 + 10; // Dauer 10-20 Sekunden

        // Farben leicht variieren (Blau / Cyan / leicht Grünlich)
        const hue = 190 + Math.random() * 30; // 190-220
        particle.style.background = `radial-gradient(circle, hsl(${hue}, 70%, 70%) 0%, transparent 70%)`;

        particle.style.width = `${size}px`;
        particle.style.height = `${size}px`;
        particle.style.left = `${left}%`;
        particle.style.bottom = `-20px`; // Start unterhalb des Bildschirms
        particle.style.animationDuration = `${duration}s`;
        particle.style.animationDelay = `${delay}s`;

        particlesContainer.value.appendChild(particle);
    }
}


// Start wenn die Komponente ins DOM eingehängt wird
onMounted(() => {
    createParticles();
});
</script>

<template>
    <div class="ffxiv-bg relative w-full min-h-screen">
        <div ref="particlesContainer" class="absolute inset-0 overflow-hidden z-0"></div>
        <div class="relative w-full h-screen overflow-hidden flex items-center justify-center z-10">
            <slot />
        </div>
    </div>
</template>