<script setup>
import { ref, computed, onMounted } from 'vue'
import Question from './Question.vue'
import badge from '../assets/badge.png'
import quizData from '../assets/quiz.json'

const selectedQuestions = ref([])
const currentIndex = ref(0)
const isRevealed = ref(false)
const currentSelection = ref([])
const score = ref(0)
const quizFinished = ref(false)

onMounted(() => {
    const validQuestions = quizData.filter(q => q.solutions && q.solutions.length > 0)
    
    const shuffled = [...validQuestions].sort(() => 0.5 - Math.random())
    selectedQuestions.value = shuffled.slice(0, 20)
})

const currentQuestion = computed(() => selectedQuestions.value[currentIndex.value])

const handleCheck = () => {
    if (!currentQuestion.value) return

    const correctAnswers = [...currentQuestion.value.solutions].sort().join(',')
    const userAnswers = [...currentSelection.value].sort().join(',')
    
    if (correctAnswers === userAnswers) score.value++
    isRevealed.value = true
}

const handleNext = () => {
    if (currentIndex.value < 19 && currentIndex.value < selectedQuestions.value.length - 1) {
        currentIndex.value++
        isRevealed.value = false
        currentSelection.value = []
    } else {
        quizFinished.value = true
    }
}

const restart = () => {
    window.location.reload()
}
</script>

<template>
    <div class="min-h-screen bg-slate-100 flex items-center justify-center p-4">
        
        <div v-if="quizFinished" class="max-w-md w-full bg-white p-8 rounded-3xl shadow-2xl text-center">
            <div class="text-6xl mb-4">Winner</div>
            <h2 class="text-2xl font-bold text-gray-800">Exam Completed</h2>
            <p class="text-gray-500 mt-2">Your final score is:</p>
            <div class="text-5xl font-black text-indigo-600 my-6">{{ score }} / {{ selectedQuestions.length }}</div>
            <button @click="restart" class="w-full py-4 bg-indigo-600 text-white rounded-2xl font-bold hover:bg-indigo-700 transition-transform active:scale-95">
                Restart Test
            </button>
        </div>

        <div v-else-if="currentQuestion" class="max-w-6xl w-full bg-white rounded-[2rem] shadow-2xl overflow-hidden flex flex-col md:flex-row min-h-[750px]">
            
            <div class="md:w-1/3 bg-indigo-900 p-10 flex flex-col items-center justify-between text-white">
                <div class="text-center">
                    <img :src="badge" class="w-32 mx-auto mb-6 drop-shadow-lg" />
                    <h1 class="text-xl font-bold tracking-tight">AWS Solutions Architect</h1>
                    <p class="text-indigo-300 text-xs uppercase mt-2 tracking-widest">Practice Mode</p>
                </div>

                <div class="w-full space-y-4">
                    <div class="flex justify-between text-xs font-medium text-indigo-200 uppercase">
                        <span>Progress</span>
                        <span>{{ currentIndex + 1 }} / {{ selectedQuestions.length }}</span>
                    </div>
                    <div class="w-full bg-indigo-950 rounded-full h-3 p-1">
                        <div class="bg-indigo-400 h-full rounded-full transition-all duration-700" :style="{ width: ((currentIndex + 1) / selectedQuestions.length) * 100 + '%' }"></div>
                    </div>
                    <div class="flex justify-center gap-2 pt-4">
                        <div class="px-3 py-1 bg-indigo-800 rounded text-xs font-bold text-indigo-200">Score: {{ score }}</div>
                    </div>
                </div>
            </div>

            <div class="md:w-2/3 p-8 md:p-14 flex flex-col">
                <div class="flex-grow">
                    <Question 
                        :key="currentQuestion.question_number" 
                        :data="currentQuestion" 
                        :reveal="isRevealed"
                        @update:selection="currentSelection = $event"
                    />
                </div>

                <div class="mt-12 flex items-center justify-between">
                    <button 
                        @click="handleNext"
                        class="text-gray-400 hover:text-gray-600 font-semibold transition-colors"
                    >
                        {{ isRevealed ? 'Next' : 'Skip' }}
                    </button>

                    <button 
                        v-if="!isRevealed"
                        @click="handleCheck"
                        :disabled="currentSelection.length === 0"
                        class="px-10 py-4 bg-green-600 disabled:bg-gray-200 disabled:cursor-not-allowed text-white rounded-2xl font-bold shadow-lg shadow-green-100 hover:bg-green-700 transition-all transform active:scale-95"
                    >
                        Check
                    </button>

                    <button 
                        v-else
                        @click="handleNext"
                        class="px-10 py-4 bg-indigo-600 text-white rounded-2xl font-bold shadow-lg shadow-indigo-200 hover:bg-indigo-700 transition-all transform active:scale-95"
                    >
                        {{ currentIndex === selectedQuestions.length - 1 ? 'Show Results' : 'Next Question' }}
                    </button>
                </div>
            </div>

        </div>
    </div>
</template>
