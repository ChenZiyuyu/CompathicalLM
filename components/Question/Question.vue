<template>
  <view class="question-container">
    <text class="question-text">{{ question.text }}</text>
    <view class="options">
      <radio-group v-model="selected">
        <radio
          v-for="(option, index) in question.options"
          :key="index"
          :value="option"
          class="option-item"
        >
          {{ option }}
        </radio>
      </radio-group>
    </view>
  </view>
</template>

<script setup>
import { ref, defineProps } from 'vue';

const props = defineProps({
  question: {
    type: Object,
    required: true
  }
});

const selected = ref('');
</script>

<style scoped>
.question-container {
  margin-bottom: 20px;
}
.question-text {
  font-size: 18px;
  margin-bottom: 10px;
}
.options {
  display: flex;
  justify-content: space-between;
}
.option-item {
  margin-right: 10px;
}
</style>
