<template>
  <div
    class="flex flex-col md:flex-row justify-between items-start max-w-[1240px] px-5 mx-auto gap-10 pt-[120px] pb-10"
  >
    <div
      class="flex-1 w-full md:w-[588px] md:max-w-[50%] rounded-xl flex items-center justify-center"
    >
      <ProductCarousel />
    </div>

    <div class="flex-1 w-full md:w-[510px] md:max-w-[50%]">
      <div class="mb-12">
        <h1 class="text-5xl font-normal mb-6 leading-[1.2]">
          {{ productData.product.name }}
        </h1>
        <p class="text-base">
          {{ productData.product.description }}
        </p>
      </div>

      <div class="mt-6">
        <h2 class="uppercase text-xl flex items-center gap-4 tracking-[0.08em] mb-5">
          Choose Options
          <span class="flex-1 block w-full h-0 border-t border-t-dark" />
        </h2>
        <table class="min-w-full border border-gray-200 divide-y divide-gray-200">
          <tbody class="bg-white divide-y divide-gray-200">
            <OptionSelector
              v-for="optionType in productData.optionTypes || []"
              :key="optionType.optionTypeId"
              :optionType="optionType"
              v-model="selectedOptions[optionType.optionTypeId]"
            />
          </tbody>
        </table>
      </div>

      <div
        class="font-semibold text-[28px] my-5"
      >
        ${{ formatPrice(finalPrice) }}
      </div>

      <div class="">
        <p class="text-sm mb-1">Quantity</p>
        <div class="flex gap-3">
          <div class="inline-flex items-center border border-lightGray h-[44px] overflow-hidden px-2">
            <button
              @click="decreaseQuantity"
              class="min-w-[26px] hover:bg-gray-50 transition duration-300"
            >
              <NuxtImg src="/icons/minus.svg" alt="" width="26" height="24" />
            </button>
            <input
              type="number"
              v-model="quantity"
              class="w-[52px] text-center border-none outline-none appearance-none"
              min="1"
            />
            <button
              @click="increaseQuantity"
              class="min-w-[26px] hover:bg-gray-50 transition duration-300"
            >
              <NuxtImg src="/icons/plus.svg" alt="" width="26" height="24" />
            </button>
          </div>
  
          <button
            class="group flex-1 gap-3 flex w-full pr-2 items-center justify-center text-white text-sm uppercase border border-dark tracking-[0.08em] bg-dark hover:text-dark hover:bg-white transition duration-300"
            @click="addToCart"
            >
            <span class="text-white group-hover:text-dark transition duration-300">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M4 6L4.867 18.143C4.90322 18.6483 5.12982 19.121 5.50104 19.4656C5.87226 19.8103 6.36044 20.0013 6.867 20H17.143C17.6496 20.0013 18.1377 19.8103 18.509 19.4656C18.8802 19.121 19.1068 18.6483 19.143 18.143L20.01 6H4.01H4Z" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M8.5 6C8.5 4.347 10 2 12 2C14 2 15.5 4.347 15.5 6" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M12 10V16" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M9 13H15" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </span>
            Add to Cart
          </button>
        </div>
      </div>
    </div>
    <transition name="fade">
      <div
        v-if="showToast"
        class="fixed top-4 right-4 bg-green-500 text-white text-base py-4 px-8 rounded-lg"
      >
        The product has been added to your cart
      </div>
    </transition>

  </div>
</template>

<script setup lang="ts">
import { ref, reactive, computed } from 'vue'
import productData from '@/data/products.json'

interface Option {
  uid: string
  skuCode: string
  displayName: string
  price: number
}

interface OptionType {
  optionTypeId: number
  displayName: string
  options: Option[]
}


const quantity = ref<number>(1)
const selectedOptions = reactive<Record<number, Option>>({})
const showToast = ref(false)
let toastTimeout: ReturnType<typeof setTimeout> | null = null

productData.optionTypes.forEach((optionType: OptionType) => {
  if (optionType.options.length > 0) {
    selectedOptions[optionType.optionTypeId] = optionType.options[0]
  }
})

const totalPrice = computed(() => {
  let total = 0
  for (const key in selectedOptions) {
    total += selectedOptions[key]?.price || 0
  }
  return total
})

const finalPrice = computed(() => totalPrice.value * quantity.value)

function increaseQuantity() {
  quantity.value++
}

function decreaseQuantity() {
  if (quantity.value > 1) quantity.value--
}

function formatPrice(cents: number): string {
  return (cents / 100).toLocaleString('en-US', {
    minimumFractionDigits: 0,
  })
}

const addToCart = () => {
  showToast.value = true

  if (toastTimeout) clearTimeout(toastTimeout)
  toastTimeout = setTimeout(() => {
    showToast.value = false
  }, 3000)
}
</script>
