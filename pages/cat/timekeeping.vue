<template>
  <view class="container">
    <view class="clock-container">
      <view class="progress-circle" :style="{ background: `conic-gradient(#333333 ${progress}%, #E8E8E8 0%)` }">
        <view class="inner-circle">
          <text class="time">{{ formatTime }}</text>
        </view>
      </view>
    </view>
    <view class="controls">
      <view class="preset-times">
        <view
          v-for="(time, index) in presetTimes"
          :key="index"
          :class="['preset-card', { active: selectedPreset === index }]"
          @click="selectPreset(index)"
        >
          <text>{{ time.label }}</text>
        </view>
      </view>
      <view class="buttons">
        <view class="button reset" @click="resetTimer">
          <uni-icons type="refresh" size="24" color="#333333" />
        </view>
        <view class="button main" @click="toggleTimer">
          <text style="color: #FFFFFF; font-size: 14px">{{ isRunning ? '停止' : '开始' }}</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script lang="ts" setup>
import { ref, computed, onUnmounted, onMounted } from 'vue';

const totalTime = ref(1500); // 25分钟
const remainingTime = ref(1500);
const isRunning = ref(false);
const timer = ref<number | null>(null);
const selectedPreset = ref(0);
const presetTimes = [
  { label: '25分钟', value: 1500 },
  { label: '15分钟', value: 900 },
  { label: '5分钟', value: 300 },
];

const progress = computed(() => {
  return ((totalTime.value - remainingTime.value) / totalTime.value) * 100;
});

const formatTime = computed(() => {
  const minutes = Math.floor(remainingTime.value / 60);
  const seconds = remainingTime.value % 60;
  return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
});

// 创建音频上下文，并设置音频资源路径
const audioContext = uni.createInnerAudioContext();
audioContext.src = '/static/audio/breath.mp4';

const startTimer = () => {
  if (timer.value) return;
  timer.value = setInterval(() => {
    if (remainingTime.value > 0) {
      remainingTime.value--;
    } else {
      stopTimer();
      uni.vibrateLong();
      audioContext.stop(); // 倒计时结束后停止音频播放
    }
  }, 1000);
};

const stopTimer = () => {
  if (timer.value) {
    clearInterval(timer.value);
    timer.value = null;
  }
};

const toggleTimer = () => {
  isRunning.value = !isRunning.value;
  if (isRunning.value) {
    startTimer();
    audioContext.loop = true; // 设置音频为循环播放
    audioContext.play();      // 播放音频
  } else {
    stopTimer();
    audioContext.stop();      // 点击“停止”时结束音频播放并重置进度
  }
};

const resetTimer = () => {
  stopTimer();
  isRunning.value = false;
  remainingTime.value = totalTime.value;
  audioContext.stop(); // 重置时停止音频播放
};

const selectPreset = (index: number) => {
  selectedPreset.value = index;
  totalTime.value = presetTimes[index].value;
  remainingTime.value = presetTimes[index].value;
  stopTimer();
  isRunning.value = false;
  audioContext.stop(); // 选择预设时间时停止音频播放
};

const goBack = () => {
  uni.navigateBack();
};

const onSetting = () => {
  uni.showToast({
    title: '设置',
    icon: 'none'
  });
};

// 页面加载完成后自动启动定时器并播放音频
onMounted(() => {
  isRunning.value = true;
  startTimer();
  audioContext.loop = true;
  audioContext.play();
});

// 组件销毁时停止定时器和音频播放
onUnmounted(() => {
  stopTimer();
  audioContext.stop();
});
</script>

<style>
page {
  height: 100%;
}

.container {
  height: 100%;
  background-color: #FBF7F4;
  display: flex;
  flex-direction: column;
  padding: 0 32rpx;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 88rpx;
  margin-top: 20rpx;
}

.title {
  font-size: 18px;
  color: #333333;
  font-weight: 500;
}

.clock-container {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 60rpx 0;
}

.progress-circle {
  width: 400rpx;
  height: 400rpx;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: background 0.3s;
}

.inner-circle {
  width: 360rpx;
  height: 360rpx;
  background-color: #FBF7F4;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.time {
  font-size: 48px;
  color: #333333;
  font-weight: 500;
}

.controls {
  margin-bottom: 60rpx;
}

.preset-times {
  display: flex;
  justify-content: space-between;
  margin-bottom: 40rpx;
}

.preset-card {
  background-color: #FFFFFF;
  padding: 20rpx 40rpx;
  border-radius: 16rpx;
  box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.05);
}

.preset-card.active {
  border: 2px solid #333333;
}

.preset-card text {
  font-size: 14px;
  color: #333333;
}

.buttons {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 40rpx;
}

.button {
  width: 96rpx;
  height: 96rpx;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: transform 0.2s;
  margin-bottom: 40%;
}

.button:active {
  transform: scale(0.95);
}

.button.reset {
  border: 2px solid #333333;
  background-color: transparent;
}

.button.main {
  background-color: #333333;
}
</style>
