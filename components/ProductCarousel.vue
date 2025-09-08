<template>
  <div class="w-full transition duration-300" :class="!isSwiperReady ? 'opacity-0' : 'opacity-100'">
    <Swiper
      :modules="[Navigation, Thumbs]"
      navigation
      :thumbs="{ swiper: thumbsSwiper }"
      class="products-swiper mb-3 border border-[rgba(0,0,0,.1)]"
      @slide-change="onSlideChange"
      @swiper="onMainSwiperInit"
    >
      <SwiperSlide v-for="(image, index) in images" :key="index" class="pt-[100%] relative">
        <img :src="image" class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 object-contain w-[90%] h-[75%]" />
      </SwiperSlide>
    </Swiper>

    <Swiper
      :modules="[Thumbs]"
      :slidesPerView="4"
      space-between="10"
      class="cursor-pointer flex gap-12"
      @swiper="onThumbsSwiper"
    >
      <SwiperSlide 
        v-for="(image, index) in images"
        :key="'thumb-' + index"
        class="border"
        :class="{ 'border-dark': index === activeIndex }"
      >
        <div class="pt-[100%] relative">
          <img
            :src="image"
            class="absolute inset-0 object-contain w-full h-full"
          />
        </div>
      </SwiperSlide>
    </Swiper>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'

import 'swiper/css'
import 'swiper/css/navigation'
import 'swiper/css/thumbs'

import { Navigation, Thumbs } from 'swiper/modules'

const thumbsSwiper = ref(null)
const activeIndex = ref(0)
const isSwiperReady = ref(false)
const mainSwiper = ref(null)

const onSlideChange = (swiper: any) => {
  activeIndex.value = swiper.activeIndex
}

const onThumbsSwiper = (swiper: any) => {
  thumbsSwiper.value = swiper
}

const onMainSwiperInit = (swiper: any) => {
  mainSwiper.value = swiper
  isSwiperReady.value = true
}

const images = [
  '/images/image-1.png',
  '/images/image-2.png',
  '/images/image-3.png',
  '/images/image-4.png',
]

</script>

<style scoped>
.products-swiper ::v-deep(.swiper-button-prev),
.products-swiper ::v-deep(.swiper-button-next) {
  color: white;
  width: 40px;
  height: 40px;
  background-color: #EFF2F6;
  border-radius: 50%;
  top: auto;
  bottom: 12px;
  background: center/24px auto no-repeat;
  transition: all .3s ease;
  &::after {
    display: none;
  }
}

.products-swiper ::v-deep(.swiper-button-prev:hover),
.products-swiper ::v-deep(.swiper-button-next:hover) {
  background-color: rgba(239, 242, 246, .5);
}

.products-swiper ::v-deep(.swiper-button-prev) {
  left: 0.5rem;
  background: rgba(239, 242, 246, .8) url('/icons/arrow-left.svg') center/24px auto no-repeat;
  right: 56px;
  left: auto;
}
.products-swiper ::v-deep(.swiper-button-next) {
  right: 0.5rem;
  background: rgba(239, 242, 246, .8) url('/icons/arrow-right.svg') center/24px auto no-repeat;;
  right: 12px;
  left: auto;
}
</style>
