<template>
  <div class="question">
    <p>{{ question.text }}</p>
    <div v-for="(option, index) in question.options" :key="index">
      <label>
        <input type="radio" 
               :name="question.id" 
               :value="option" 
               v-model="selectedAnswer" />
        {{ option }}
      </label>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits, watch } from 'vue';

// 接收父组件传递的 props（包括问题数据和初始答案）
const props = defineProps({
  question: {
    type: Object,
    required: true
  },
  modelValue: {
    type: String,
    default: ''
  }
});

// 定义 emit 事件，用来将选择的答案传递给父组件
const emit = defineEmits(['update:modelValue']);

// 存储当前问题的选中的答案
let selectedAnswer = props.modelValue || '';

// 使用 watch 来监听 selectedAnswer 的变化，并通知父组件
watch(
  () => selectedAnswer,
  (newAnswer) => {
    emit('update:modelValue', newAnswer);  // 触发更新事件，将答案传递给父组件
  }
);
</script>

<style scoped>
.question {
  margin: 20px 0;
}

.question p {
  font-size: 18px;
  font-weight: bold;
}

label {
  display: block;
  margin: 10px 0;
}

input[type="radio"] {
  margin-right: 10px;
}
</style>
