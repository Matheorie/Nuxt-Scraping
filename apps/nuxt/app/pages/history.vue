<script setup lang="ts">
import type { SearchHistoryEntry } from '~/composables/useSearchHistory'

useSeoMeta({
  title: 'Historique des recherches',
  description: 'Consultez et relancez vos recherches passées.',
})

const history = ref<SearchHistoryEntry[]>([])
const isLoading = ref(true)
const isError = ref(false)
const errorMessage = ref('')

async function loadHistory() {
  isLoading.value = true
  isError.value = false
  errorMessage.value = ''
  try {
    history.value = await getSearchHistory()
  } catch (e: unknown) {
    const err = e as { error?: string }
    isError.value = true
    errorMessage.value = err?.error ?? "Erreur lors du chargement de l'historique"
  } finally {
    isLoading.value = false
  }
}

async function handleDelete(id: number) {
  try {
    await deleteSearchHistory(id)
    history.value = history.value.filter((item) => item.id !== id)
  } catch (e: unknown) {
    const err = e as { error?: string }
    errorMessage.value = err?.error ?? 'Erreur lors de la suppression'
    isError.value = true
  }
}

onMounted(loadHistory)
</script>

<template>
  <div class="min-h-[calc(100vh-200px)] bg-linear-to-b from-blue-50 to-white">
    <div class="container mx-auto px-4 py-12 max-w-2xl">
      <h1 class="text-4xl font-bold text-gray-900 mb-2 text-center">Historique des recherches</h1>
      <p class="text-gray-500 text-center mb-10">Cliquez sur une ligne pour relancer la recherche.</p>

      <!-- Spinner -->
      <div v-if="isLoading" class="flex justify-center items-center py-20">
        <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
      </div>

      <!-- Erreur -->
      <div v-else-if="isError" class="bg-red-50 border border-red-200 rounded-lg p-6 text-center">
        <p class="text-red-800 font-medium">{{ errorMessage }}</p>
        <button
          type="button"
          class="mt-4 px-4 py-2 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors"
          @click="loadHistory"
        >
          Réessayer
        </button>
      </div>

      <!-- Historique vide -->
      <div v-else-if="history.length === 0" class="text-center py-20">
        <p class="text-gray-500 text-lg">Aucune recherche enregistrée pour le moment.</p>
        <NuxtLink
          to="/results"
          class="mt-4 inline-block px-5 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors"
        >
          Parcourir les offres
        </NuxtLink>
      </div>

      <!-- Liste -->
      <div v-else class="flex flex-col gap-3">
        <HistorySearchCard
          v-for="item in history"
          :key="item.id"
          :item="item"
          @delete="handleDelete"
        />
      </div>
    </div>
  </div>
</template>
