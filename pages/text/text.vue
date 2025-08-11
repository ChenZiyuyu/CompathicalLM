<template>
  <div class="page-container">
    <h1 class="page-title">心理测评</h1>
    
    <!-- 遍历所有问题并将它们传递给子组件 -->
    <div class="question-container" v-for="(question, index) in questions" :key="question.id">
      <div class="question-text">{{ question.text }}</div>
      <div class="options">
        <label v-for="option in question.options" :key="option">
          <input type="radio" :name="question.id" :value="option" v-model="answers[question.id]" /> {{ option }}
        </label>
      </div>
    </div>

    <!-- 提交按钮 -->
    <button class="submit-button" @click="submitTest">提交测评</button>
    
    <!-- 提示消息 -->
    <div v-if="message" class="message">{{ message }}</div>

    <!-- 模态框 -->
    <div v-if="showModal" class="modal-overlay">
      <div class="modal-content">
        <p>{{ modalMessage }}</p>
        <button @click="closeModal">关闭</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue';

// 问题数据
const questions = reactive([
  { id: 'q1', text: '您是否经常感到焦虑或紧张？', options: ['是', '否'] },
  { id: 'q2', text: '您是否能容易放松，享受生活中的乐趣？', options: ['是', '否'] },
  { id: 'q3', text: '您是否经常感到沮丧或情绪低落？', options: ['是', '否'] },
  { id: 'q4', text: '您是否感到难以集中注意力？', options: ['是', '否'] },
  { id: 'q5', text: '您是否经常感到不安或担心未来？', options: ['是', '否'] },
  { id: 'q6', text: '您是否觉得自己在人际关系中感到困惑或紧张？', options: ['是', '否'] },
  { id: 'q7', text: '您是否有失眠或睡眠问题？', options: ['是', '否'] },
  { id: 'q8', text: '您是否经常对自己的外貌或身体形象感到不满意？', options: ['是', '否'] },
  { id: 'q9', text: '您是否经常感到无助或感到无法应对生活中的挑战？', options: ['是', '否'] },
  { id: 'q10', text: '您是否常常感到愤怒或易怒？', options: ['是', '否'] },
  { id: 'q11', text: '您是否觉得自己很少有动力去做事情？', options: ['是', '否'] },
  { id: 'q12', text: '您是否觉得自己很容易疲劳或没有精力？', options: ['是', '否'] },
  { id: 'q13', text: '您是否曾经感到情绪非常低落并持续一段时间？', options: ['是', '否'] },
  { id: 'q14', text: '您是否认为自己有过度担心的情况？', options: ['是', '否'] },
  { id: 'q15', text: '您是否常感到社交场合令人紧张或不自在？', options: ['是', '否'] },
  { id: 'q16', text: '您是否觉得自己的情绪难以控制？', options: ['是', '否'] },
]);

// 存储用户的答案
const answers = reactive({});

// 成功/错误提示信息
const message = ref('');
const showModal = ref(false); // 控制模态框显示
const modalMessage = ref(''); // 存储模态框的消息内容

// 提交测评
function submitTest() {
  // 检查是否所有问题都已回答
  const allAnswered = questions.every((question) => answers[question.id]);

  if (allAnswered) {
    message.value = '提交成功！';
    
    // 模拟测试结果
    setTimeout(() => {
      modalMessage.value = "您的测试结果为85-95分";
      showModal.value = true; // 显示模态框
    }, 500); // 500ms 后弹出模态框
  } else {
    message.value = '您还有未完成的题目哦~';
  }
}

// 关闭模态框
function closeModal() {
  showModal.value = false;
}
</script>

<style scoped>
/* 背景容器 */
.page-container {
  background-color: #fcf8f5;
  min-height: 100vh;
  padding: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: 'Arial', sans-serif;
}

/* 标题样式 */
.page-title {
  color: #333333;
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 20px;
}

/* 问题容器样式 */
.question-container {
  background: white;
  border-radius: 20px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1); /* 按钮阴影 */
  width: 90%;
  max-width: 500px;
  margin: 10px 0;
  padding: 20px;
}

/* 问题文本样式 */
.question-text {
  font-size: 18px;
  margin-bottom: 10px;
  color: #333;
}

/* 选项容器 */
.options {
  display: flex;
  gap: 20px;  /* 增加选项之间的间距 */
  justify-content: flex-start;
}

/* 提交按钮 */
.submit-button {
  display: block;
  width: 150px;
  margin: 30px auto;
  padding: 10px 20px;
  background: #c9af9e;
  color: white;
  font-size: 18px;
  border: none;
  border-radius: 30px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  cursor: pointer;
  transition: all 0.3s ease;
}

.submit-button:hover {
  background: #c9af9e; /* 更亮的金色渐变 */
  transform: scale(1.05); /* 鼠标悬停放大效果 */
}

/* 提示消息 */
.message {
  font-size: 20px;
  color: #000000; 
  font-weight: bold;
  text-align: center;
  margin-top: 20px;
}

.message:nth-child(2) {
  color: green;
}

/* 模态框样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5); /* 半透明背景 */
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999; /* 确保模态框在最上层 */
}

.modal-content {
  background-color: white;
  border-radius: 20px;
  padding: 15px;
  padding-top: 50rpx;
  padding-bottom:50rpx;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  width: 300px;
  margin-top: -20%;
}

.modal-content button {
  margin-top: 20px;
  background-color: #c9af9e;
  color: white;
  border: none;
  border-radius: 30px;
  padding: 8px;
  cursor: pointer;
  width: 300rpx;
  
}

.modal-content button:hover {
  background-color:#c9af9e;
}
</style>
