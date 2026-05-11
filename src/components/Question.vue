<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
    data: Object,
    reveal: Boolean
})

const emit = defineEmits(['update:selection'])
const userSelection = ref([])

watch(() => props.data.question_number, () => {
    userSelection.value = []
})

watch(userSelection, (newVal) => {
    emit('update:selection', newVal)
}, { deep: true })

const toggle = (key) => {
    if (props.reveal) return
    
    const isMultiple = props.data.solutions.length > 1
    if (isMultiple) {
        const index = userSelection.value.indexOf(key)
        if (index > -1) userSelection.value.splice(index, 1)
        else userSelection.value.push(key)
    } else {
        userSelection.value = [key]
    }
}

const getCardStyle = (key) => {
    if (!props.reveal) {
        return userSelection.value.includes(key) 
            ? 'border-indigo-600 bg-indigo-50/50 ring-1 ring-indigo-600' 
            : 'border-gray-100 hover:border-indigo-200 hover:bg-gray-50'
    }
    
    const isCorrect = props.data.solutions.includes(key)
    const isSelected = userSelection.value.includes(key)

    if (isCorrect) return 'border-green-500 bg-green-50 ring-2 ring-green-200'
    if (isSelected && !isCorrect) return 'border-red-500 bg-red-50'
    return 'border-gray-100 opacity-50'
}
</script>

<template>
    <div class="animate-in fade-in duration-500">
        <div class="flex items-center justify-between mb-4">
            <h2 class="text-xs font-bold uppercase tracking-widest text-indigo-600">Question {{ data.question_number }}</h2>
            <span class="px-3 py-1 text-[10px] font-bold uppercase bg-gray-100 text-gray-500 rounded-full">
                {{ data.solutions.length > 1 ? 'Multiple Choice' : 'Single Choice' }}
            </span>
        </div>

        <div class="mb-8">
            <p class="text-lg md:text-xl text-gray-800 leading-relaxed font-semibold">
                {{ data.question }}
            </p>
        </div>

        <div class="space-y-3">
            <div
                v-for="(text, key) in data.choices"
                :key="key"
                @click="toggle(key)"
                :class="['group flex items-start p-4 border-2 rounded-xl cursor-pointer transition-all duration-200', getCardStyle(key)]"
            >
                <div :class="[
                    'flex-shrink-0 w-8 h-8 flex items-center justify-center rounded-lg font-bold text-sm transition-colors',
                    reveal && data.solutions.includes(key) ? 'bg-green-500 text-white' : 
                    userSelection.includes(key) ? 'bg-indigo-600 text-white' : 'bg-gray-100 text-gray-500 group-hover:bg-indigo-100'
                ]">
                    {{ key }}
                </div>

                <div class="ml-4 flex-grow">
                    <p :class="['text-sm leading-snug transition-colors', userSelection.includes(key) ? 'text-indigo-900 font-medium' : 'text-gray-700']">
                        {{ text }}
                    </p>
                </div>
            </div>
        </div>

        <div v-if="reveal" class="mt-8 p-6 bg-indigo-50 border-l-4 border-indigo-500 rounded-r-xl animate-in zoom-in-95 duration-300">
            <div class="flex items-center mb-2 text-indigo-800">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" viewBox="0 0 20 20" fill="currentColor">
                    <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd" />
                </svg>
                <h3 class="font-bold text-sm uppercase tracking-wider">Explanation</h3>
            </div>
            <p class="text-sm text-indigo-900 leading-relaxed italic">
                {{ data.explanation }}
            </p>
        </div>
    </div>
</template>
