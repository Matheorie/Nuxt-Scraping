<script setup lang="ts">
import type { SearchHistoryEntry } from '~/composables/useSearchHistory'
import { MagnifyingGlassIcon, TrashIcon } from '@heroicons/vue/24/outline'

const props = defineProps<{
  item: SearchHistoryEntry
}>()

const emit = defineEmits<{
  delete: [id: number]
}>()

const router = useRouter()

function relaunchSearch() {
  router.push({ path: '/results', query: { q: props.item.query } })
}

const formattedDate = computed(() => {
  return new Date(props.item.createdAt).toLocaleString('fr-FR', {
    dateStyle: 'short',
    timeStyle: 'short',
  })
})
</script>

<template>
  <div class="flex items-center justify-between gap-4 px-5 py-4 bg-white border border-gray-200 rounded-lg shadow-sm hover:shadow-md transition-shadow">
    <button
      type="button"
      class="flex items-center gap-3 flex-1 text-left min-w-0"
      @click="relaunchSearch"
    >
      <MagnifyingGlassIcon class="h-4 w-4 text-blue-500 shrink-0" aria-hidden="true" />
      <span class="font-medium text-gray-900 truncate">{{ item.query }}</span>
      <span class="text-sm text-gray-400 shrink-0">{{ formattedDate }}</span>
    </button>
    <button
      type="button"
      class="p-2 rounded-lg text-gray-400 hover:text-red-500 hover:bg-red-50 transition-colors focus:outline-none focus:ring-2 focus:ring-red-300"
      aria-label="Supprimer cette recherche de l'historique"
      @click="emit('delete', item.id)"
    >
      <TrashIcon class="h-4 w-4" aria-hidden="true" />
    </button>
  </div>
</template>
