<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { ShoppingCart, Heart } from '@lucide/vue';
import { useFavoritesStore } from '@/stores/favoritos'


import { useCartStore } from '@/stores/carrito'

const cart = useCartStore()
const favorites = useFavoritesStore()


</script>

<template>

  <div class="bg-beige min-h-screen">

    <div class="flex justify-end items-center gap-3 mb-6 pt-4 pr-3">
      <RouterLink
        to="/favoritos"
        class="relative flex items-center justify-center w-12 h-12 text-forest"
      >
        <Heart class="w-7 h-7" />
        <span
          v-if="favorites.favorites.length > 0"
          class="absolute top-0 right-0 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center"
        >
          {{ favorites.favorites.length }}
        </span>
      </RouterLink>

      <RouterLink
        to="/carrito"
        class="relative flex items-center justify-center w-12 h-12 text-forest"
      >
        <ShoppingCart class="w-7 h-7" />
        <span
          v-if="cart.items.length > 0"
          class="absolute top-0 right-0 bg-forest text-ivory text-xs rounded-full w-5 h-5 flex items-center justify-center"
        >
          {{ cart.items.length }}
        </span>
      </RouterLink>
    </div>
    <h1 class="flex justify-center idiqlat-regular min-width text-6xl  md:text-7xl lg:text-8xl text-forest font-bold h-auto pt-7">
      MARETTA
    </h1>

    <div>
      <div class="flex flex-row gap-8 pt-10 justify-center items-top h-auto ">
        <div>
          <Button class="bg-beige text-forest font-bold space-between hover:bg-sage border border-sage">
            <RouterLink to="/velas">Velas</RouterLink>
          </Button>
        </div>
        <div>
          <Button class="bg-beige text-forest font-bold hover:bg-sage border border-sage">
            <RouterLink to="/jabones">Jabones</RouterLink>
          </Button>
        </div>
        <div>
          <Button class="bg-beige text-forest font-bold hover:bg-sage border border-sage">
            <RouterLink to="/diamond-painting">Diamond painting</RouterLink>
          </Button>
        </div>
      </div>
      
      <div class="flex justify-center items-center px-10 py-15">
  
        <div class="relative z-10 bg-ivory rounded-2xl shadow-md p-8 md:p-10 lg:p-12 max-w-3xl lg:max-w-5xl w-full mx-auto text-center">

          <div class="flex items-center justify-center gap-4 mb-4">
            <div class="w-10 md:w-16 h-px bg-beige"></div>

            <p class="text-sage uppercase tracking-[0.25em] text-sm font-semibold">
              Nuestra esencia
            </p>

            <div class="w-10 md:w-16 h-px bg-beige"></div>
          </div>

          <h2 class="marck-script text-4xl md:text-5xl text-forest mb-6">
            Un poquito de nuestra historia
          </h2>

          <div class="flex items-center justify-center gap-2 mb-7">
            <div class="w-12 h-px bg-beige"></div>
            <span class="text-sage text-xl">✧</span>
            <div class="w-12 h-px bg-beige"></div>
          </div>

          <p class="text-forest text-lg md:text-xl leading-relaxed mb-5">
            Maretta nace del amor por las cosas hechas a mano y de la ilusión de crear algo especial.
          </p>

          <p class="text-forest text-lg md:text-xl leading-relaxed mb-5">
            Detrás de cada creación están las manos de una madre que dedica su tiempo, paciencia y cariño a elaborar cada pieza.
          </p>

          <p class="text-forest text-lg md:text-xl leading-relaxed">
            Queremos compartir contigo ese amor por los pequeños detalles y llevar un poquito de calidez a tu hogar.
          </p>

          <div class="mt-8">
            <span class="text-beige text-2xl">❧</span>

            <p class="marck-script text-2xl md:text-3xl text-sage mt-2">
              Hecho por sus manos, creado desde el corazón.
            </p>

            <span class="text-beige text-2xl">❧</span>
          </div>

        </div>
      </div>
    </div>  
  </div>
</template>


<style scoped>


</style>