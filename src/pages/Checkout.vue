<script setup lang="ts">
import { computed } from 'vue'
import { useCartStore } from '@/stores/carrito'
import { products } from '@/components/data/productes'
import { ref } from 'vue'


const cart = useCartStore()

const pedidoConfirmado = ref(false)

const cartProducts = computed(() => {
  return products.flatMap(product => {
    const quantity = cart.items.filter(
      id => id === product.id
    ).length

    return quantity > 0
      ? [{ ...product, quantity }]
      : []
  })
})

const total = computed(() => {
  return cartProducts.value.reduce(
    (sum, product) => sum + product.price * product.quantity,
    0
  )
})
</script>

<template>
    <div v-if="!pedidoConfirmado" class="min-h-screen bg-ivory p-6 md:p-12">
        <div class="max-w-4xl mx-auto">
            <h1 class="text-forest text-3xl md:text-4xl font-bold text-center mb-4">
                Finalizar compra
            </h1>

            <p class="text-forest text-center text-base md:text-lg mb-10">
                Ya queda poquito para recibir tu pedido de Maretta.
            </p>
        </div>
        <div class="bg-white rounded-2xl shadow-sm p-6 md:p-8 mt-8">
            <h2 class="text-forest text-2xl font-semibold mb-6">
                Datos de contacto
            </h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <div>
                    <label class="block text-forest mb-2">Nombre</label>
                    <input
                        type="text"
                        placeholder="Tu nombre"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>

                <div>
                    <label class="block text-forest mb-2">Apellidos</label>
                    <input
                        type="text"
                        placeholder="Tus apellidos"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>

                <div>
                    <label class="block text-forest mb-2">Correo electrónico</label>
                    <input
                        type="email"
                        placeholder="correo@ejemplo.com"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>

                <div>
                    <label class="block text-forest mb-2">Teléfono</label>
                    <input
                        type="tel"
                        placeholder="Tu teléfono"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>
            </div>
        </div>
        <div class="bg-white rounded-2xl shadow-sm p-6 md:p-8 mt-6">
            <h2 class="text-forest text-2xl font-semibold mb-6">
                Dirección de envío
            </h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <div class="md:col-span-2">
                    <label class="block text-forest mb-2">Dirección</label>
                    <input
                        type="text"
                        placeholder="Calle, número, piso..."
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>

                <div>
                    <label class="block text-forest mb-2">Código postal</label>
                    <input
                        type="text"
                        placeholder="Código postal"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>

                <div>
                    <label class="block text-forest mb-2">Localidad</label>
                    <input
                        type="text"
                        placeholder="Tu localidad"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>

                <div>
                    <label class="block text-forest mb-2">Provincia</label>
                    <input
                        type="text"
                        placeholder="Tu provincia"
                        class="w-full border border-beige rounded-lg p-3 outline-none focus:ring-2 focus:ring-sage"
                    />
                </div>
            </div>
        </div>
        <div class="bg-white rounded-2xl shadow-sm p-6 md:p-8 mt-6">
            <h2 class="text-forest text-2xl font-semibold mb-6">
                Resumen de tu pedido
            </h2>

            <p v-if="cartProducts.length === 0" class="text-forest">
                Tu carrito está vacío.
            </p>

            <div v-else>
                <div
                    v-for="product in cartProducts"
                    :key="product.id"
                    class="flex justify-between items-center gap-4 py-4 border-b border-beige"
                >
                    <div>
                        <p class="text-forest font-medium">{{ product.name }}</p>
                        <p class="text-forest text-sm">
                            Cantidad: {{ product.quantity }}
                        </p>
                    </div>

                    <p class="text-forest font-semibold whitespace-nowrap">
                        {{ (product.price * product.quantity).toFixed(2) }} €
                    </p>
                </div>

                <div class="flex justify-between items-center mt-6">
                    <span class="text-forest text-xl font-semibold">Total</span>
                    <span class="text-forest text-xl font-bold">
                        {{ total.toFixed(2) }} €
                    </span>
                </div>
            </div>
        </div>
        <div class="flex flex-col sm:flex-row gap-4 mt-8">
            <RouterLink
                to="/carrito"
                class="w-full text-center border border-forest text-forest px-6 py-3 rounded-xl font-semibold hover:bg-beige transition"
            >
                Volver al carrito
            </RouterLink>

            <button
                class="w-full bg-forest text-ivory px-6 py-3 rounded-xl font-semibold hover:opacity-90 transition"
                @click="pedidoConfirmado = true"
            >
                Confirmar pedido
            </button>
        </div>
    </div>
    <div
        v-else
        class="min-h-screen bg-ivory flex items-center text-justify justify-center p-6"
        >
        <div class="bg-white rounded-2xl shadow-sm p-8 md:p-12 max-w-xl w-full text-center">
            <div class="text-5xl text-sage mb-6">
            ✧
            </div>

            <h1 class="text-forest text-3xl md:text-4xl font-bold mb-5">
            ¡Muchas gracias!
            </h1>

            <h2 class="marck-script text-3xl text-sage mb-6">
            Tu pedido está preparado...
            </h2>

            <p class="text-forest text-base md:text-lg leading-relaxed mb-6">
                Esto es una simulación de lo que se vería en la web de verdad, no se ha hecho ningun pago ni la información va a ningun sitio.
            </p>

            <RouterLink
            to="/"
            class="inline-block bg-forest text-ivory px-8 py-3 rounded-xl font-semibold hover:opacity-90 transition"
            >
            Volver a Maretta
            </RouterLink>
        </div>
    </div>
</template>



<style scoped>

</style>