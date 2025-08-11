<template>
  <view class="tree-community-container">
    <!-- 今日心情区域（合并后的心情卡片） -->
    <view class="mood-card">
      <view class="mood-title">今日心情</view>
      <view class="mood-selection">
        <view 
          class="mood-item" 
          :class="{ active: selectedMood === 'sad' }" 
          @click="selectMood('sad')">
          <uni-icons 
            :type="selectedMood === 'sad' ? 'hand-down-filled' : 'hand-down'" 
            :size="32" 
            color="#ffffff" />
        </view>
        <view 
          class="mood-item" 
          :class="{ active: selectedMood === 'neutral' }" 
          @click="selectMood('neutral')">
          <uni-icons 
            :type="selectedMood === 'neutral' ? 'circle-filled' : 'circle'" 
            :size="32" 
            color="#ffffff" />
        </view>
        <view 
          class="mood-item" 
          :class="{ active: selectedMood === 'happy' }" 
          @click="selectMood('happy')">
          <uni-icons 
            :type="selectedMood === 'happy' ? 'hand-up-filled' : 'hand-up'" 
            :size="32" 
            color="#ffffff" />
        </view>
      </view>
      <view class="mood-slider">
        <view class="slider-bar">
          <view class="slider-progress" :style="{ width: progressWidth + '%' }"></view>
        </view>
      </view>
      <view class="mood-hint">点击记录今天的心情</view>
    </view>

    <!-- 功能区域 -->
    <view class="function-area">
      <view 
        class="function-item" 
        v-for="(item, index) in functions" 
        :key="index"
        @click="handleFunctionClick(item)">
        <view class="function-icon">
          <uni-icons :type="item.icon" size="24" color="#9FBCB3"/>
        </view>
        <view class="function-content">
          <view class="function-title">{{ item.title }}</view>
          <view class="function-desc">{{ item.desc }}</view>
        </view>
      </view>
    </view>

    <!-- 社区动态区域 -->
    <view class="community-area">
      <view class="section-title">社区动态</view>
      <view class="post-list">
        <view class="post-item" v-for="(item, index) in posts" :key="index">
          <view class="post-header">
            <view class="user-info">
              <uni-icons type="person" size="20" color="#68B98C"/>
              <uni-text class="username">{{ item.username }}</uni-text>
              <view class="user-tag">{{ item.tag }}</view>
            </view>
          </view>
          <view class="post-content">{{ item.content }}</view>
          <view class="post-footer">
            <view class="like-area" @click="toggleLike(index)">
              <uni-icons 
                :type="'heart'" 
                size="16" 
                :color="item.liked ? '#FF0000' : '#68B98C'" />
              <uni-text class="like-count">{{ item.likes }}</uni-text>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 底部咨询按钮 -->
    <view class="consult-button" @click="navigateToChat">
      <uni-icons type="headphones" size="20" color="#FFFFFF"/>
      <uni-text class="button-text">心理问答小助手在线</uni-text>
      <uni-text class="button-subtext">立即咨询小助手</uni-text>
    </view>
  </view>

  <!-- 匿名发帖弹窗 -->
  <view class="modal-overlay" v-if="showPostModal">
    <view class="modal">
      <view class="modal-header">匿名发帖</view>
      <textarea 
        v-model="postContent" 
        class="modal-textarea" 
        placeholder="请输入你的心情..."></textarea>
      <view class="modal-buttons">
        <button class="modal-send-button" @click="sendPost">匿名发送</button>
        <button class="modal-close-button" @click="closeModal">取消</button>
      </view>
    </view>
  </view>
</template>

<script lang="ts" setup>
import { ref, computed } from 'vue';

/* 今日心情区域 */
const selectedMood = ref('');
const progressWidth = computed(() => {
  switch (selectedMood.value) {
    case 'sad':
      return 0;
    case 'neutral':
      return 50;
    case 'happy':
      return 100;
    default:
      return 0;
  }
});
const selectMood = (mood: string) => {
  selectedMood.value = mood;
};

/* 功能区域数据 */
const functions = [
  {
    icon: 'staff',
    title: '匿名发帖',
    desc: '安全保护'
  },
  {
    icon: 'chat',
    title: '日记树洞',
    desc: '每日一写'
  }
];

/* 社区动态数据 */
const posts = ref([
  {
    username: '晴阳_2024',
    tag: '需要倾听',
    content: '今天感觉特别需要聊聊和人说说，有时候真的很想找个人倾诉...',
    likes: 12,
    liked: false
  },
  {
    username: '微风_8791',
    tag: '在恢复',
    content: '经过一段时间的调适，现在感觉好多了，谢谢大家的支持！',
    likes: 28,
    liked: false
  }
]);

/* 匿名发帖弹窗 */
const showPostModal = ref(false);
const postContent = ref("");

const handleFunctionClick = (item: { title: string }) => {
  if (item.title === "匿名发帖") {
    showPostModal.value = true;
  } else if (item.title === "日记树洞") {
    uni.navigateTo({
      url: '/pages/tree/tree'
    });
  }
};

const closeModal = () => {
  showPostModal.value = false;
};

const sendPost = () => {
  if (postContent.value.trim() === "") {
    alert("请输入内容！");
    return;
  }
  posts.value.push({
    username: "匿名",
    tag: "匿名",
    content: postContent.value,
    likes: 0,
    liked: false
  });
  postContent.value = "";
  showPostModal.value = false;
};

const toggleLike = (index: number) => {
  const post = posts.value[index];
  if (post.liked) {
    post.likes--;
    post.liked = false;
  } else {
    post.likes++;
    post.liked = true;
  }
};

/* 底部咨询按钮跳转 */
const navigateToChat = () => {
  uni.navigateTo({
    url: '/pages/chat/chat'
  });
};
</script>




<style>
page {
  height: 100%;
}

/* 整体页面容器 */
.tree-community-container {
  min-height: 100%;
  background-color: #fcf8f5;
  padding: 30rpx;
  display: flex;
  flex-direction: column;
  gap: 30rpx;
}

/* 今日心情区域 - 合并后的心情卡片 */
.mood-card {
  width: 100%;
  max-width: 600rpx;
  margin: 0 auto;
  background-color: #96b6a6;
  border-radius: 20rpx;
  padding: 40rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
}

.mood-title {
  font-size: 20px;
  color: #ffffff;
  text-align: left;
  margin-bottom: 10rpx;
}

.mood-selection {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10rpx;
}

.mood-item {
  width: 80px;
  height: 80px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 50%;
  transition: transform 0.3s ease;
}

.mood-item.active {
  transform: scale(1.1);
}

.mood-slider {
  margin-bottom: 40rpx;
}

.slider-bar {
  height: 8rpx;
  background-color: rgba(255, 255, 255, 0.3);
  border-radius: 4rpx;
  overflow: hidden;
}

.slider-progress {
  height: 100%;
  background-color: #ffffff;
  transition: width 0.3s ease;
}

.mood-hint {
  font-size: 14px;
  color: #ffffff;
  text-align: center;
  opacity: 0.8;
}

/* 功能区域 */
.function-area {
  display: flex;
  justify-content: space-between;
  gap: 20rpx;
}

.function-item {
  flex: 1;
  background-color: #FFFFFF;
  border-radius: 16rpx;
  padding: 20rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.function-icon {
  margin-bottom: 16rpx;
}

.function-title {
  font-size: 14px;
  color: #333333;
  margin-bottom: 8rpx;
}

.function-desc {
  font-size: 12px;
  color: #999999;
}

/* 社区动态区域 */
.community-area {
  background-color: #FFFFFF;
  border-radius: 16rpx;
  padding: 30rpx;
}

.section-title {
  font-size: 16px;
  color: #333333;
  margin-bottom: 30rpx;
}

.post-list {
  display: flex;
  flex-direction: column;
  gap: 30rpx;
}

.post-item {
  border-bottom: 1px solid #F5F6F8;
  padding-bottom: 20rpx;
}

.post-header {
  display: flex;
  align-items: center;
  margin-bottom: 16rpx;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.username {
  font-size: 14px;
  color: #333333;
}

.user-tag {
  background-color: #F0F9F4;
  color: #9FBCB3;
  font-size: 12px;
  padding: 4rpx 12rpx;
  border-radius: 20rpx;
}

.post-content {
  font-size: 14px;
  color: #666666;
  margin-bottom: 16rpx;
  line-height: 1.5;
}

.post-footer {
  display: flex;
  justify-content: flex-end;
}

.like-area {
  display: flex;
  align-items: center;
  gap: 8rpx;
  cursor: pointer;
}

.like-count {
  font-size: 14px;
  color: #999999;
}

/* 底部咨询按钮 */
.consult-button {
  background-color: #9FBCB3;
  border-radius: 16rpx;
  padding: 30rpx;
  display: flex;
  align-items: center;
  gap: 16rpx;
  cursor: pointer;
}

.button-text {
  color: #FFFFFF;
  font-size: 16px;
}

.button-subtext {
  color: rgba(255, 255, 255, 0.8);
  font-size: 12px;
  margin-left: auto;
}

/* 弹窗遮罩层及弹窗样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal {
  width: 80%;
  max-width: 400px;
  background-color: #fff;
  border-radius: 16rpx;
  padding: 20rpx;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.modal-header {
  font-size: 18px;
  text-align: center;
  font-weight: bold;
}

.modal-textarea {
  width: 100%;
  height: 100px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 8rpx;
  box-sizing: border-box;
  margin: 0 auto;
}

.modal-buttons {
  display: flex;
  justify-content: space-between;
  padding: 20rpx;
}

.modal-send-button {
  background-color: #9FBCB3;
  color: #fff;
  padding: 5px 20px;
  border: none;
  border-radius: 40rpx;
}

.modal-close-button {
  background-color: #ccc;
  color: #fff;
  padding: 5px 20px;
  border: none;
  border-radius: 40rpx;
}
</style>
