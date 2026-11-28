<script setup lang="ts">
import { products } from '@/components/data/productes';
import { computed, ref } from 'vue';
import { Heart, SlidersHorizontal } from '@lucide/vue';
import { useFavoritesStore } from '@/stores/favoritos'
import { Input } from '@/components/ui/input'

const favorites = useFavoritesStore()

const props = defineProps<{
  seccion: 'velas' | 'jabones' | 'diamond-painting'
}>()

const searchQuery = ref('')
const minPrice = ref('')
const maxPrice = ref('')
const sortOrder = ref('default')
const showFilters = ref(false)

function clearFilters() {
  searchQuery.value = ''
  minPrice.value = ''
  maxPrice.value = ''
  sortOrder.value = 'default'
}

const hasActiveFilters = computed(() =>
  searchQuery.value.trim() !== '' ||
  minPrice.value !== '' ||
  maxPrice.value !== '' ||
  sortOrder.value !== 'default'
)

const filteredProducts = computed(() => {
  const result = products.filter(product =>
    product.category === props.seccion &&
    product.name.toLowerCase().includes(searchQuery.value.toLowerCase()) &&
    (minPrice.value === '' || product.price >= Number(minPrice.value)) &&
    (maxPrice.value === '' || product.price <= Number(maxPrice.value))
  )

  if (sortOrder.value === 'low-high') {
    result.sort((a, b) => a.price - b.price)
  } else if (sortOrder.value === 'high-low') {
    result.sort((a, b) => b.price - a.price)
  } else if (sortOrder.value === 'name') {
    result.sort((a, b) => a.name.localeCompare(b.name))
  }

  return result
})

</script>

<template>
  
  <section class="bg-ivory min-h-screen p-8">

    <h1 class="text-4xl font-bold text-forest text-center mb-8">
      Catálogo
    </h1>
    <div class="flex justify-end mb-4">
      <button
        @click="showFilters = !showFilters"
        class="relative flex items-center gap-2 px-5 py-2 rounded-lg bg-forest text-ivory hover:opacity-90 transition"
      >
        <SlidersHorizontal class="w-5 h-5" />
        Filtrar

        <span
          v-if="hasActiveFilters"
          class="w-2 h-2 rounded-full bg-beige"
        ></span>
      </button>
    </div>
    
    <Transition
      enter-active-class="transition-all duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
    <div
      v-if="showFilters"
      class="bg-ivory border border-sage/40 rounded-xl p-5 mb-6 space-y-4"
    >
      <Input
        v-model="searchQuery"
        placeholder="Buscar productos..."
      />

      <div class="flex gap-4">
        <Input
          v-model="minPrice"
          type="number"
          placeholder="Precio mínimo (€)"
        />

        <Input
          v-model="maxPrice"
          type="number"
          placeholder="Precio máximo (€)"
        />
      </div>

      <div>
        <label class="block text-forest mb-2 font-medium">
          Ordenar productos
        </label>

        <select
          v-model="sortOrder"
          class="w-full md:w-64 p-3 rounded-lg border border-sage bg-white text-forest"
        >
          <option value="default">Orden predeterminado</option>
          <option value="low-high">Precio: menor a mayor</option>
          <option value="high-low">Precio: mayor a menor</option>
          <option value="name">Nombre: A a Z</option>
        </select>
      </div>

      <div>
        <button
          @click="clearFilters"
          class="px-5 py-2 rounded-lg bg-sage text-forest font-medium hover:opacity-80 transition"
        >
          Limpiar filtros
        </button>
      </div>
      
    </div>
    </Transition>
    
    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-5">
      <RouterLink
        v-for="product in filteredProducts"
        :key="product.id"
        :to="{ name: 'product-detail', params: { id: product.id } }"
        class="relative block bg-white rounded-xl shadow-md p-4 hover:shadow-lg transition cursor-pointer"
      >
        <button
          @click.stop.prevent="favorites.toggleFavorite(product.id)"
          class="absolute top-3 right-3 z-10 p-2 rounded-full bg-white shadow-sm hover:scale-110 transition"
        >
          <Heart
            class="w-5 h-5"
            :class="favorites.isFavorite(product.id) ? 'text-red-500' : 'text-forest'"
            :fill="favorites.isFavorite(product.id) ? 'currentColor' : 'none'"
          />
        </button>

        <img
          :src="product.image"
          :alt="product.name"
          class="bg-ivory aspect-square w-full rounded-lg object-cover"
        />

        <h2 class="text-xl font-bold mt-4 text-forest">
          {{ product.name }}
        </h2>

        <p class="text-gray-600">
          {{ product.shortDescription }}
        </p>

        <p class="font-bold text-forest mt-3">
          {{ product.price }} €
        </p>

      </RouterLink>

    </div>

  </section>

</template>



<style scoped>

</style>

