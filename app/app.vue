<script setup lang="ts">
import { ref } from "vue";

const isAcknowledged = ref(false)
const buttonText = ref('Verstanden')

// Interaktion beim Klick auf den Button
function playClickSoundAndFadeOut() {
    buttonText.value = 'Mögest du im Licht wandeln...';
    isAcknowledged.value = true;
}

</script>

<template>
    <NuxtLayout>
        <!-- Haupt-Inhalt -->
        <main class="relative z-10 w-full max-w-2xl p-4">

            <!-- FFXIV Fenster -->
            <div class="ffxiv-window rounded-sm p-8 sm:p-12 text-center animate-[fadeIn_1s_ease-out]">

                <!-- Dekoratives Icon (Systemnachricht-Look) -->
                <div class="flex justify-center mb-4">
                    <svg class="w-12 h-12 text-[#c7af72] drop-shadow-[0_0_8px_rgba(199,175,114,0.4)]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M12 2L2 12l10 10 10-10L12 2z"></path>
                        <path d="M12 8v4"></path>
                        <path d="M12 16h.01"></path>
                    </svg>
                </div>

                <!-- Titel -->
                <h1 class="font-cinzel text-4xl sm:text-5xl font-bold text-ff-gold tracking-wider mb-2">
                    XIVData
                </h1>

                <h2 class="font-cinzel text-xl sm:text-2xl text-[#b0b0b0] tracking-widest uppercase mb-6">
                    Projekt Eingestellt
                </h2>

                <!-- Trennlinie -->
                <div class="ffxiv-divider w-3/4 mx-auto mb-8"></div>

                <!-- Nachricht -->
                <div class="space-y-6 text-base sm:text-lg text-[#cccccc] leading-relaxed px-2 sm:px-8">
                    <p>
                        Die Entwicklungsarbeiten an <span class="text-ff-gold font-bold">XIVData</span> wurden eingestellt. Nach langer Überlegung, wurde entschieden, die Arbeit an der Plattform zu beenden, um Ressourcen für andere Projekte zu konzentrieren.
                    </p>
                    <p>
                        Beide beteiligten Entwickler verfolgen schon des längeren nicht mehr Final Fantasy XIV und sind in anderen Communities aktiv, weshalb an dieser Stelle eine fortführung auch keinen Sinn mehr ergeben hätte.
                    </p>

                    <!-- Info-Box bezüglich Quellcode -->
                    <div class="bg-black/40 border border-[#7a6332]/40 rounded p-4 my-6 shadow-inner">
                        <p class="text-[#a8a8a8] text-sm sm:text-base italic font-noto">
                            Die Freigabe des Quellcodes zu den Arbeiten am Web-Scraper, Backend, Frontend und anderen Teilen steht zum aktuellen Zeitpunkt noch nicht fest.
                        </p>
                    </div>

                    <p>
                        Wir danken allen Unterstützern und Interessierten für ihre Begleitung auf dieser Reise. Möge das Licht des Kristalls euch weiterhin leiten.
                    </p>
                </div>

                <!-- Trennlinie -->
                <div class="ffxiv-divider w-1/2 mx-auto mt-10 mb-8 opacity-70"></div>

                <!-- Bestätigungs-Button -->
                <button
                        @click="playClickSoundAndFadeOut"
                        :class="['ffxiv-btn px-10 py-3 rounded-sm text-sm sm:text-base focus:outline-none focus:ring-2 focus:ring-[#c7af72] focus:ring-offset-2 focus:ring-offset-black',
                         isAcknowledged ? 'opacity-70 pointer-events-none' : '']"
                >
                    {{ buttonText }}
                </button>

            </div>
        </main>
    </NuxtLayout>
</template>

<style scoped>

</style>