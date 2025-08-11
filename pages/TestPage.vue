<template>
  <div>
    <h1>心理测评</h1>
    
    <!-- 遍历所有问题并将它们传递给子组件 -->
    <div v-for="(question, index) in questions" :key="question.id">
      <!-- 使用 v-model 来实现双向数据绑定 -->
      <Question :question="question" v-model:selectedAnswer="answers[question.id]" />
    </div>

    <!-- 提交按钮 -->
    <button @click="submitTest">提交测评</button>
  </div>
</template>

<script setup>
// 引入 Question 组件
import { reactive } from 'vue';
import Question from '@/components/Question.vue';  // 根据实际路径修改

// 问题数据
const questions = reactive([
  {
    id: 'q1',
    text: '您是否经常感到焦虑或紧张？',
    options: ['是', '否']
  },
  {
    id: 'q2',
    text: '您是否能容易放松，享受生活中的乐趣？',
    options: ['是', '否']
  },
  {
    id: 'q3',
    text: '您是否经常感到沮丧或情绪低落？',
    options: ['是', '否']
  },
]);

// 存储用户的答案
const answers = reactive({});

// 提交测评
function submitTest() {
  console.log(answers);
}
</script>
