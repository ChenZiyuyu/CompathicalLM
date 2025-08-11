<template>
  <div id="app">
    <div class="background">
      <!-- 中心图标 -->
      <view class="center-icon">
        <image src="/static/change.png" class="change-icon" />
      </view>

      <!-- 页面标题 -->
      <text class="main-title">寻心岛</text>
      <text class="sub-title">
        Psychological crisis intervention system based on multimodal emotion
        analysis and RAG
      </text>

      <!-- First House -->
      <div class="house" style="top: 47%; left: 67%;">
        <button @click="goToPage('/pages/chat/chat')">灯语解码站</button>
      </div>
      <!-- Second House -->
      <div class="house" style="top: 39%; left: 6%;">
        <button @click="goToPage('/pages/cat/cat')">憩林猫坞</button>
      </div>
      <!-- Third House -->
      <div class="house" style="top: 33%; left: 73%;">
        <button @click="goToPage('/pages/text/daohang/daohang')">测评医院</button>
      </div>
      <!-- Fourth House -->
      <div class="house" style="top: 68%; left: 70%;">
        <button @click="goToPage('/pages/knowledge/knowledge')">心知藏书阁</button>
      </div>
      <!-- Fifth House -->
      <div class="house" style="top: 67%; left: 10%;">
        <button @click="goToPage('/pages/tree/community')">茧语秘窑</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // 用于保存音频上下文
      audioContext: null
    };
  },

  // uni-app 特有的页面生命周期：页面加载时调用
  onLoad() {
    // 1. 创建音频上下文
    this.audioContext = uni.createInnerAudioContext();
    // 2. 设置音频资源路径
    // 注意大小写要和实际文件匹配 (music.MP4)
    this.audioContext.src = '/static/audio/music.MP4';
    // 可选：设置循环播放
    // this.audioContext.loop = true;

    // 3. 播放音频
    // 若在 iOS 或浏览器上被阻止自动播放，请在按钮点击事件里手动调用 .play()
    this.audioContext.play();

    // 可选：监听错误事件，排查音频加载失败等问题
    this.audioContext.onError((err) => {
      console.error('音频播放出错：', err);
    });
  },

  // 页面卸载（离开）时停止并销毁音频
  onUnload() {
    if (this.audioContext) {
      this.audioContext.stop();
      this.audioContext.destroy();
      this.audioContext = null;
    }
  },

  methods: {
    goToPage(pageUrl) {
      uni.navigateTo({
        url: pageUrl,
      });
    },
  },
};
</script>

<style scoped>
#app {
  height: 100vh;
  margin: 0;
}

.background {
  position: relative;
  width: 100%;
  background-image: url('/static/background8.jpg');
  background-size: cover;
  background-position: center;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* 页面标题 */
.main-title {
  font-size: 50rpx;
  color: #555555;
  font-weight: bold;
  margin-right: 20rpx;
  margin-top: 8rpx;
}

.sub-title {
  font-size: 28rpx;
  color: #b3b3b3;
  margin-top: 28rpx;
  text-align: center;
  width: 90%;
  margin-bottom: 60rpx;
}

/* 图标样式 */
.center-icon {
  margin-top: 40rpx;
  margin-bottom: 0rpx;
  margin-right: 25rpx;
}

.change-icon {
  width: 100rpx;
  height: 100rpx;
  opacity: 0.8; /* 设置图标轻微透明 */
}

.house {
  position: absolute;
  display: flex;
  justify-content: center;
  align-items: center;
}

button {
  padding: 1px 15px;
  font-size: 14px;
  color: #555555;
  background-color: rgba(255, 255, 255, 0.7);
  border: none;
  border-radius: 20px;
  cursor: pointer;
  box-shadow: 2px 2px 8px rgba(0, 0, 0, 0.5);
}

button:hover {
  background-color: rgba(255, 255, 255, 1);
}
</style>
