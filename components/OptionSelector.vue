
<template>
  <tr class="hover:bg-gray-50 cursor-pointer transition duration-300" @click="openModal">
    <th class="text-base p-4 text-left min-w-[156px] font-semibold">
      {{ props.optionType.displayName }}
    </th>
    <td class="px-6 py-4 text-base">
      {{ selectedOption.displayName }}
    </td>

    <teleport to="body">
      <div
        v-if="isModalOpen"
        class="fixed inset-0 bg-[rgba(0,0,0,.25)] flex justify-end z-50"
      >
        <div class="bg-white w-full max-w-lg relative">
          <div class="p-8 flex justify-between items-center mb-4 shadow-[0_0_16px_rgba(0,0,0,.08)]">
            <h2 class="text-[20px] uppercase tracking-[0.08em]">
              {{ props.optionType.displayName }}
            </h2>
            <button
              @click="closeModal"
              class=""
            >
              <NuxtImg src="/icons/plus.svg" class="rotate-[45deg]" alt="" width="24" height="24" />
            </button>
          </div>

          <div class="px-8">
            <button
              v-for="option in props.optionType.options"
              :key="option.uid"
              @click="selectOption(option)"
              class="relative text-sm font-semibold w-full border-b text-left py-4 transition hover:bg-gray-50 duration-300"
            >
              {{ option.displayName }}
              <span class="inline-flex items-center justify-center absolute right-0 top-1/2 -translate-y-1/2 w-5 h-5 border border-lightGray rounded-full"
                :class="[
                  selectedOption.uid === option.uid
                    ? 'bg-dark'
                    : ''
                ]"
              >
                <NuxtImg src="/icons/check.svg" alt="" width="12" height="9" />
              </span>
            </button>
          </div>

        </div>
      </div>
    </teleport>
  </tr>
</template>

<script setup lang="ts">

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

const props = defineProps<{
  optionType: OptionType
  modelValue?: Option
}>()


const emit = defineEmits<{
  (e: 'update:modelValue', value: Option): void
}>()


const selectedOption = ref<Option>(
  props.modelValue || props.optionType.options[0]
)

const isModalOpen = ref(false)

function openModal() {
  isModalOpen.value = true
}

function closeModal() {
  isModalOpen.value = false
}

function selectOption(option: Option) {
  selectedOption.value = option
  emit('update:modelValue', option)
  closeModal()
}

watch(
  () => props.modelValue,
  (val) => {
    if (val) selectedOption.value = val
  }
)

</script>

