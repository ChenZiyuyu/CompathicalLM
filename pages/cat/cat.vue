<template>
  <view class="cat-container">
    <!-- 标题区域 -->
    <view class="cat-header">
      <text class="title">治愈猫咪小屋</text>
      <text class="subtitle">今天也要保持好心情</text>
    </view>

    <!-- 主卡片区域 -->
    <view class="main-card">
      <view class="status-tag">
        <text>呼吸指引中</text>
      </view>
      <view class="card-content" >
        <image src="../../static/cat1.png" class="cat"></image>
        <text class="practice-text">喵喵~</text>
        <text class="desc-text">用慢呼吸的时光好好休息</text>
      </view>
    </view>

    <!-- 功能卡片区域 -->
    <view class="function-cards">
      <view class="function-card" @click="goToPage('/pages/cat/timekeeping')">
        <uni-icons custom-prefix="custom-icon" type="heart" size="24" color="#666666"/>
        <text class="card-title">呼吸同步</text>
        <text class="card-desc">深呼吸</text>
      </view>
      <view class="function-card" @click="goToPage('/pages/cat/touch')">
        <uni-icons custom-prefix="custom-icon" type="star" size="24" color="#666666"/>
        <text class="card-title">压力释放</text>
        <text class="card-desc">点击互动</text>
      </view>
      <!-- <view class="function-card">
        <uni-icons custom-prefix="custom-icon" type="heart" size="24" color="#666666"/>
        <text class="card-title">情绪日记</text>
        <text class="card-desc">记录心情</text>
      </view>
      <view class="function-card">
        <uni-icons custom-prefix="custom-icon" type="email" size="24" color="#666666"/>
        <text class="card-title">猫咪信箱</text>
        <text class="card-desc">倾诉烦恼</text>
      </view> -->
    </view>
  </view>
</template>

<script>
export default {
  methods: {
    goToPage(pageUrl) {
      uni.navigateTo({
        url: pageUrl,
      });
    },
  },
};
</script>

<style>
page {
  height: 100%;
  background-color: #FBF7F4;
 
}

.cat-container {
  padding: 40rpx;
  height: 100%;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  gap: 40rpx;
}

.cat-header {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.title {
  font-size: 32px;
  color: #333333;
  font-weight: bold;
}

.subtitle {
  font-size: 14px;
  color: #999999;
}

.main-card {
  background-color: #F3EBE4;
  border-radius: 24rpx;
  padding: 40rpx;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20rpx;
}

.status-tag {
  position: absolute;
  top: 20rpx;
  right: 20rpx;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 8rpx 20rpx;
  border-radius: 100rpx;
}
.cat{
	width: 330rpx;
}

.status-tag text {
  font-size: 12px;
  color: #666666;
}

.card-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16rpx;
}

.practice-text {
  font-size: 20px;
  color: #333333;
  font-weight: 500;
}

.desc-text {
  font-size: 14px;
  color: #999999;
}

.function-cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20rpx;
}

.function-card {
  background-color: #FFFFFF;
  border-radius: 20rpx;
  padding: 30rpx;
  display: flex;
  flex-direction: column;
  gap: 12rpx;
  align-items: center;
}

.card-title {
  font-size: 16px;
  color: #333333;
  margin-top: 12rpx;
}

.card-desc {
  font-size: 12px;
  color: #999999;
}
</style>

