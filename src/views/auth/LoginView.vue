<script setup>
import { reactive, ref } from 'vue'
import AuthLayout from '@/layouts/AuthLayout.vue'

const form = reactive({
    identifier: '',
    password: '',
    rememberMe: true,
})

const showPassword = ref(false)
const isSubmitting = ref(false)

function handleSubmit() {
    isSubmitting.value = true
    // TODO: wire up to your auth service
    console.log('login payload', { ...form })
    setTimeout(() => {
        isSubmitting.value = false
    }, 800)
}

const socialProviders = [
    {
        name: 'Google',
        icon: 'M23.49 12.27c0-.79-.07-1.54-.2-2.27H12v4.3h6.47c-.28 1.5-1.13 2.77-2.4 3.62v3h3.87c2.27-2.09 3.55-5.17 3.55-8.65Z|M12 24c3.24 0 5.95-1.08 7.94-2.92l-3.87-3c-1.08.72-2.45 1.15-4.07 1.15-3.13 0-5.78-2.11-6.73-4.96H1.28v3.09C3.26 21.3 7.31 24 12 24Z|M5.27 14.27a7.2 7.2 0 0 1 0-4.54v-3.1H1.28a12 12 0 0 0 0 10.73l3.99-3.09Z|M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.94 1.19 15.24 0 12 0 7.31 0 3.26 2.7 1.28 6.63l3.99 3.09C6.22 6.86 8.87 4.75 12 4.75Z',
        colors: ['#4285F4', '#34A853', '#FBBC05', '#EA4335'],
    },
]
</script>

<template>
    <AuthLayout>
        <div
            class="rounded-3xl border border-white/60 bg-white/90 p-8 shadow-2xl shadow-black/10 backdrop-blur-xl sm:p-10">
            <!-- Brand mark -->
            <div class="flex justify-center">
                <div class="flex h-16 w-16 items-center justify-center rounded-full bg-white shadow-md">
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" class="h-8 w-8">
                        <path d="M12 21c-4.4 0-7-3.5-7-8 0-4.5 3.6-9 7-11 3.4 2 7 6.5 7 11 0 4.5-2.6 8-7 8Z"
                            fill="#F97316" fill-opacity="0.9" />
                        <path d="M12 21c-4-.5-6-3.8-6-7.8 0 4 2.4 6.7 6 7.4Z" fill="#15803D" />
                    </svg>
                </div>
            </div>

            <h2 class="mt-5 text-center text-2xl font-bold text-neutral-900">
                Bienvenue sur
                <span class="text-orange-500">Adéiferme</span>
            </h2>
            <p class="mt-1 text-center text-sm text-neutral-500">
                Connectez-vous à votre espace
            </p>

            <form class="mt-8 space-y-5" @submit.prevent="handleSubmit">
                <!-- Identifier -->
                <div>
                    <label for="identifier" class="mb-1.5 block text-sm font-medium text-neutral-800">
                        Email ou nom d'utilisateur
                    </label>
                    <div class="relative">
                        <span class="pointer-events-none absolute inset-y-0 left-4 flex items-center text-neutral-400">
                            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                                stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                                class="h-5 w-5">
                                <rect x="2" y="4" width="20" height="16" rx="2" />
                                <path d="m22 6-10 7L2 6" />
                            </svg>
                        </span>
                        <input id="identifier" v-model="form.identifier" type="text" autocomplete="username"
                            placeholder="Entrez votre email ou nom d'utilisateur"
                            class="w-full rounded-xl border border-neutral-200 bg-neutral-50/80 py-3.5 pl-12 pr-4 text-sm text-neutral-900 placeholder:text-neutral-400 outline-none transition focus:border-emerald-500 focus:bg-white focus:ring-2 focus:ring-emerald-500/20" />
                    </div>
                </div>

                <!-- Password -->
                <div>
                    <label for="password" class="mb-1.5 block text-sm font-medium text-neutral-800">
                        Mot de passe
                    </label>
                    <div class="relative">
                        <span class="pointer-events-none absolute inset-y-0 left-4 flex items-center text-neutral-400">
                            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                                stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                                class="h-5 w-5">
                                <rect x="4" y="10" width="16" height="10" rx="2" />
                                <path d="M8 10V7a4 4 0 0 1 8 0v3" />
                            </svg>
                        </span>
                        <input id="password" v-model="form.password" :type="showPassword ? 'text' : 'password'"
                            autocomplete="current-password" placeholder="Entrez votre mot de passe"
                            class="w-full rounded-xl border border-neutral-200 bg-neutral-50/80 py-3.5 pl-12 pr-12 text-sm text-neutral-900 placeholder:text-neutral-400 outline-none transition focus:border-emerald-500 focus:bg-white focus:ring-2 focus:ring-emerald-500/20" />
                        <button type="button"
                            class="absolute inset-y-0 right-4 flex items-center text-neutral-400 transition hover:text-neutral-600"
                            :aria-label="showPassword ? 'Masquer le mot de passe' : 'Afficher le mot de passe'"
                            @click="showPassword = !showPassword">
                            <svg v-if="showPassword" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                                stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                                class="h-5 w-5">
                                <path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7Z" />
                                <circle cx="12" cy="12" r="3" />
                            </svg>
                            <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
                                stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                                class="h-5 w-5">
                                <path
                                    d="M9.9 4.24A9.12 9.12 0 0 1 12 4c6.5 0 10 7 10 7a17 17 0 0 1-3.06 3.94M6.11 6.11A17 17 0 0 0 2 11s3.5 7 10 7a9.12 9.12 0 0 0 4.11-.94" />
                                <path d="M2 2l20 20" />
                                <path d="M9.53 9.53a3 3 0 0 0 4.24 4.24" />
                            </svg>
                        </button>
                    </div>
                </div>

                <!-- Remember / forgot -->
                <div class="flex items-center justify-between text-sm">
                    <label class="flex items-center gap-2 text-neutral-700">
                        <input v-model="form.rememberMe" type="checkbox"
                            class="h-4 w-4 rounded border-neutral-300 text-emerald-600 focus:ring-emerald-500" />
                        Se souvenir de moi
                    </label>
                    <a href="#" class="font-medium text-emerald-700 hover:text-emerald-800">
                        Mot de passe oublié ?
                    </a>
                </div>

                <!-- Submit -->
                <button type="submit" :disabled="isSubmitting"
                    class="flex w-full items-center justify-center gap-2 rounded-xl bg-gradient-to-r from-orange-500 to-orange-400 py-3.5 text-sm font-semibold text-white shadow-lg shadow-orange-500/30 transition hover:from-orange-600 hover:to-orange-500 disabled:cursor-not-allowed disabled:opacity-70">
                    <span class="flex h-6 w-6 items-center justify-center rounded-full bg-white/20">
                        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                            stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="h-3.5 w-3.5">
                            <path d="M5 12h14" />
                            <path d="m12 5 7 7-7 7" />
                        </svg>
                    </span>
                    {{ isSubmitting ? 'Connexion...' : 'Se connecter' }}
                </button>

                <!-- Divider -->
                <div class="flex items-center gap-3 pt-1">
                    <span class="h-px flex-1 bg-neutral-200"></span>
                    <span class="text-xs text-neutral-400">ou continuer avec</span>
                    <span class="h-px flex-1 bg-neutral-200"></span>
                </div>

                <!-- Social buttons -->
                <div class="grid grid-cols-3 gap-3">
                    <button type="button"
                        class="flex items-center justify-center rounded-xl border border-neutral-200 bg-white py-3 transition hover:bg-neutral-50"
                        aria-label="Continuer avec Google">
                        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="h-5 w-5">
                            <path fill="#4285F4"
                                d="M23.49 12.27c0-.79-.07-1.54-.2-2.27H12v4.3h6.47c-.28 1.5-1.13 2.77-2.4 3.62v3h3.87c2.27-2.09 3.55-5.17 3.55-8.65Z" />
                            <path fill="#34A853"
                                d="M12 24c3.24 0 5.95-1.08 7.94-2.92l-3.87-3c-1.08.72-2.45 1.15-4.07 1.15-3.13 0-5.78-2.11-6.73-4.96H1.28v3.09C3.26 21.3 7.31 24 12 24Z" />
                            <path fill="#FBBC05"
                                d="M5.27 14.27a7.2 7.2 0 0 1 0-4.54v-3.1H1.28a12 12 0 0 0 0 10.73l3.99-3.09Z" />
                            <path fill="#EA4335"
                                d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.94 1.19 15.24 0 12 0 7.31 0 3.26 2.7 1.28 6.63l3.99 3.09C6.22 6.86 8.87 4.75 12 4.75Z" />
                        </svg>
                    </button>
                    <button type="button"
                        class="flex items-center justify-center rounded-xl border border-neutral-200 bg-white py-3 transition hover:bg-neutral-50"
                        aria-label="Continuer avec Microsoft">
                        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="h-5 w-5">
                            <rect x="1" y="1" width="10" height="10" fill="#F35325" />
                            <rect x="13" y="1" width="10" height="10" fill="#81BC06" />
                            <rect x="1" y="13" width="10" height="10" fill="#05A6F0" />
                            <rect x="13" y="13" width="10" height="10" fill="#FFBA08" />
                        </svg>
                    </button>
                    <button type="button"
                        class="flex items-center justify-center rounded-xl border border-neutral-200 bg-white py-3 transition hover:bg-neutral-50"
                        aria-label="Continuer avec Apple">
                        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor"
                            class="h-5 w-5 text-neutral-900">
                            <path
                                d="M16.36 1.43c0 1.14-.42 2.13-1.24 2.96-.83.85-1.9 1.32-3.02 1.23-.13-1.1.42-2.17 1.23-2.98.84-.83 1.99-1.32 3.03-1.21ZM19.9 17.19c-.36.83-.79 1.6-1.29 2.32-.68.98-1.24 1.66-1.67 2.03-.66.62-1.36.94-2.13.96-.54 0-1.2-.15-1.96-.47-.76-.31-1.46-.47-2.1-.47-.67 0-1.39.16-2.16.47-.77.32-1.4.49-1.87.5-.73.03-1.45-.3-2.16-.98-.46-.4-1.05-1.11-1.76-2.13-.76-1.1-1.39-2.37-1.88-3.83-.53-1.57-.8-3.09-.8-4.56 0-1.68.36-3.13 1.09-4.35a6.4 6.4 0 0 1 2.28-2.31 6.15 6.15 0 0 1 3.08-.87c.58 0 1.34.18 2.3.53.95.35 1.56.53 1.83.53.2 0 .88-.21 2.02-.62 1.08-.38 1.99-.54 2.73-.48 2.02.16 3.53.96 4.53 2.4-1.8 1.1-2.7 2.63-2.68 4.6.02 1.53.57 2.81 1.65 3.82.49.47 1.04.83 1.65 1.08-.13.39-.27.76-.43 1.13Z" />
                        </svg>
                    </button>
                </div>
            </form>

            <p class="mt-7 text-center text-sm text-neutral-500">
                Pas encore de compte ?
                <a href="#"
                    class="inline-flex items-center gap-1 font-semibold text-emerald-700 hover:text-emerald-800">
                    Nous contacter
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                        stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="h-3.5 w-3.5">
                        <path d="m9 18 6-6-6-6" />
                    </svg>
                </a>
            </p>
        </div>
    </AuthLayout>
</template>