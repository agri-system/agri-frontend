<script setup>
defineProps({
    eyebrow: {
        type: String,
        default: 'QUELQUE CHOSE',
    },
    eyebrowAccent: {
        type: String,
        default: 'SE PRÉPARE...',
    },
})

const features = [
    { label: 'Gestion\nintelligente', icon: 'sprout' },
    { label: 'Données en\ntemps réel', icon: 'chart' },
    { label: 'Sécurisé\net fiable', icon: 'shield' },
    { label: 'Agriculture\ndurable', icon: 'leaf' },
]
</script>

<template>
    <div class="relative min-h-screen w-full overflow-hidden bg-neutral-900">
        <img src="https://images.unsplash.com/photo-1560493676-04071c5f467b?q=80&w=2400&auto=format&fit=crop" alt=""
            class="absolute inset-0 h-full w-full object-cover" />
        <div class="absolute inset-0 bg-gradient-to-br from-white/70 via-white/40 to-transparent"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-lime-950/10 via-transparent to-transparent"></div>

        <div
            class="relative z-10 mx-auto flex min-h-screen w-full max-w-[1536px] flex-col justify-between px-6 py-10 sm:px-10 lg:px-16">
            <div>
                <div class="flex items-center gap-1">
                    <span class="text-3xl font-extrabold tracking-tight text-emerald-700">Adé</span>
                    <span class="text-3xl font-extrabold tracking-tight text-orange-500">i</span>
                    <span class="text-3xl font-extrabold tracking-tight text-red-600">fèrme</span>
                </div>
                <p class="mt-1 text-xs font-semibold tracking-[0.2em] text-neutral-700">
                    GÉRER. CULTIVER. GRANDIR.
                </p>
            </div>

            <div
                class="flex flex-1 flex-col items-center gap-10 py-10 lg:flex-row lg:items-center lg:justify-between lg:gap-6">
                <div class="w-full max-w-xl">
                    <h1 class="text-4xl font-extrabold leading-tight tracking-tight text-neutral-900 sm:text-5xl">
                        {{ eyebrow }}
                        <br />
                        <span class="text-emerald-700">{{ eyebrowAccent }}</span>
                    </h1>

                    <div class="mt-6 h-1 w-16 rounded-full bg-orange-500"></div>

                    <p class="mt-6 max-w-md text-base leading-relaxed text-neutral-800 sm:text-lg">
                        Adéiferme vous accompagne dans la gestion
                        <span class="font-semibold text-emerald-700">intelligente</span>
                        et
                        <span class="font-semibold text-orange-500">durable</span>
                        de votre exploitation.
                    </p>

                    <div
                        class="mt-10 inline-flex w-full max-w-xl flex-wrap gap-6 rounded-2xl border border-white/60 bg-white/50 p-6 shadow-xl shadow-black/5 backdrop-blur-md sm:gap-8">
                        <div v-for="feature in features" :key="feature.label"
                            class="flex flex-col items-center gap-2 text-center">
                            <span
                                class="flex h-11 w-11 items-center justify-center rounded-full bg-white/70 text-orange-500 shadow-sm">
                                <svg v-if="feature.icon === 'sprout'" xmlns="http://www.w3.org/2000/svg"
                                    viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                                    stroke-linecap="round" stroke-linejoin="round" class="h-5 w-5">
                                    <path d="M7 20h10" />
                                    <path d="M10 20c0-4.4-1.8-8-6-9 0 4.4 1.8 8 6 9Z" />
                                    <path d="M14 20c0-6 2.5-10.5 7-12-.7 5.5-2.7 10-7 12Z" />
                                    <path d="M10 20c0-3 1-5.5 2-7" />
                                </svg>
                                <svg v-else-if="feature.icon === 'chart'" xmlns="http://www.w3.org/2000/svg"
                                    viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                                    stroke-linecap="round" stroke-linejoin="round" class="h-5 w-5">
                                    <path d="M3 3v18h18" />
                                    <rect x="7" y="12" width="3" height="6" />
                                    <rect x="12" y="8" width="3" height="10" />
                                    <rect x="17" y="5" width="3" height="13" />
                                </svg>
                                <svg v-else-if="feature.icon === 'shield'" xmlns="http://www.w3.org/2000/svg"
                                    viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                                    stroke-linecap="round" stroke-linejoin="round" class="h-5 w-5">
                                    <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10Z" />
                                    <path d="m9 12 2 2 4-4" />
                                </svg>
                                <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                                    stroke="currentColor" stroke-width="2" stroke-linecap="round"
                                    stroke-linejoin="round" class="h-5 w-5">
                                    <path d="M11 20A7 7 0 0 1 4 13c0-6 6-11 16-11 0 10-5 16-11 16Z" />
                                    <path d="M4 13c4 0 7-1 9-3" />
                                </svg>
                            </span>
                            <span class="whitespace-pre-line text-xs font-medium leading-tight text-neutral-800">{{
                                feature.label }}</span>
                        </div>
                    </div>
                </div>

                <!-- Right: auth card slot -->
                <div class="w-full max-w-md shrink-0">
                    <slot />
                </div>
            </div>
        </div>
    </div>
</template>