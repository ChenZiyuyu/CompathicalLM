<template>
  <view class="container">
    <text class="title">心理健康评估结果</text>
    <view class="result">
      <text v-if="score <= 1" class="result-text">你的心理健康状况良好，但有些小压力，建议保持积极心态。</text>
      <text v-if="score > 1 && score <= 2" class="result-text">你有些焦虑情绪，建议尽量放松自己，避免过度紧张。</text>
      <text v-if="score > 2 && score <= 3" class="result-text">你可能有较高的焦虑情绪，考虑寻求专业帮助来缓解压力。</text>
      <text v-if="score > 3" class="result-text">你的心理健康状况需要引起重视，建议尽快咨询专业心理医生。</text>
    </view>
  </view>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();
const score = ref(0);

// 获取评分参数
onMounted(() => {
  score.value = parseInt(route.query.score) || 0;
});
</script>

<style scoped>
.container {
  padding: 20px;
  background-color: #f3f3f3;
}
.title {
  font-size: 24px;
  margin-bottom: 20px;
  text-align: center;
}
.result {
  margin-top: 20px;
}
.result-text {
  font-size: 18px;
  color: #333;
  text-align: center;
  margin-top: 10px;
}
</style>
