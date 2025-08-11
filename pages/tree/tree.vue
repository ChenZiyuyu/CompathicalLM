<template>
  <view class="container">
    <view class="messages">
		<view class="center-icon">
		  <image src="/static/tree10.png" class="change-icon"></image>
		</view>
          <view class="line"><text class="title1">hello~ 这里是小树洞</text></view>
          <view class="line"><text class="title2">你可以记录任何你想说的话</text></view>
          <view class="line"><text class="title3">或许是喜悦的，或许是悲伤的</text></view>
          <view class="line"><text class="title4">都没关系，因为这就是此刻的你</text></view>
      <view class="form">
        <textarea v-model="message" placeholder="写下来吧" class="textarea"></textarea>
        <button @click="submitMessage" class="submitBtn">寄存</button>
      </view>
      <scroll-view class="messageBoard" scroll-y="true">
        <view v-for="(msg, index) in messages" :key="index" class="message">
          <view class="message-info">
            <strong>记录</strong>
            <text>{{ msg.timestamp }}</text>
          </view>
          <text class="content">{{ msg.content }}</text>
        </view>
      </scroll-view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      message: '',
      messages: []
    };
  },
  methods: {
    submitMessage() {
      if (this.message === '') {
        uni.showToast({ title: '请输入内容', icon: 'none' });
        return;
      }
      const timestamp = this.getCurrentTime();
      this.messages.unshift({
        username: '我',  // 直接设置为"匿名"
        timestamp: timestamp,
        content: this.message
      });
      this.message = ''; // 清空留言内容
    },
    getCurrentTime() {
      const now = new Date();
      const year = now.getFullYear();
      const month = ('0' + (now.getMonth() + 1)).slice(-2);
      const day = ('0' + now.getDate()).slice(-2);
      const hours = ('0' + now.getHours()).slice(-2);
      const minutes = ('0' + now.getMinutes()).slice(-2);
      const seconds = ('0' + now.getSeconds()).slice(-2);
      return `${year}/${month}/${day} ${hours}:${minutes}:${seconds}`;
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box; /* 让所有元素的内外边距计算方式更合理 */
}

html, body {
  height: 100%; /* 确保 html 和 body 的高度为100% */
  margin: 0; /* 移除默认的外边距 */
}

.container {
  display: flex;
  justify-content: center;
  align-items: flex-start; /* 修改为居上 */
  height: 100vh; /* 设置高度为视口高度 */
  background-color:  #fcf8f5; /* 修改为单一背景颜色 */
  padding-top:10px;
  
  
}

.messages {
  margin-top: 100rpx;
  width: 86%; /* 使用90%的宽度适应小屏幕 */
  max-width: 600px; /* 限制最大宽度 */
  height: 60%; /* 让容器自适应内容高度 */
  padding: 20px;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 20px;
   box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}


.line {
  width: 100%;
  text-align: center; /* 居中文本 */
  margin: 10rpx 0; /* 每行间距 */
}

.title1, .title2 {
  font-size: 40rpx; /* 字体大小 */
  color: #707070; /* 字体颜色 */
  line-height: 1.5; /* 行高 */
}
.title3, .title4 {
  font-size: 20rpx; /* 字体大小 */
  color: #b3b3b3; /* 字体颜色 */
  line-height: 0.8; /* 行高 */
}



.form {
  margin-bottom: 20px;
}

.textarea {
  width: 100%;
  padding: 10px;
  margin-top: 50rpx;
  margin-bottom: 20px;
  border-radius: 5px;
  border: 1px solid #ccc;
  font-size: 16px; /* 增加输入框字体大小 */
  height: 120px; /* 调整文本区域的高度 */
  
}

.submitBtn {
  width: 60%;
  padding: 12px; /* 调整按钮的内边距 */
  background: #9FBCB3;
  color: white;
  border: none;
  border-radius: 60px;
  font-size: 18px; /* 增加按钮字体 */
  height: 120rpx;
  display: flex;
  justify-content: center; /* 水平居中 */
  align-items: center; /* 垂直居中 */
  text-align: center; /* 文本居中对齐 */
  box-sizing: border-box; /* 防止内边距影响宽度 */
}

.messageBoard {
  max-height: 300px; /* 限制滚动视图的最大高度 */
  overflow-y: scroll;
}

.message {
  padding: 10px;
  margin: 37px 0;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.9);
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
}

.message-info {
  display: flex;
  justify-content: space-between;
  font-size: 14px; /* 调整信息区域字体 */
  color:#707070;
}

.content {
  margin-top: 5px;
  font-size: 16px; /* 内容字体 */
}
.center-icon {
  margin-top: 40rpx;
  margin-bottom: 20rpx;
  margin-right: 25rpx;
  margin-left: 230rpx;
}

.change-icon {
  width: 100rpx;
  height: 100rpx;
  opacity: 0.8; /* 设置图标轻微透明 */
}
</style>