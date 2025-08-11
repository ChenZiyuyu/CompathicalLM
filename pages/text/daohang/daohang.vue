<template>
  <view class="container" :style="{paddingTop: statusBarHeight + 'px'}">
    <!-- 拟物化手机边框 -->
    <view class="phone-frame">
      <view class="frame-shadow"></view>
    </view>

    <!-- 导航头 -->
<!--    <view class="header">
      <image class="decor-cloud" src="https://img.icons8.com/clouds/100/000000/mental-health.png"/>
      <text class="title">心理在线测评</text>
      <view class="decor-line"></view>
    </view> -->

    <!-- 量表卡片列表 -->
    <scroll-view scroll-y class="card-list">
          <view 
            v-for="(item,index) in testList" 
            :key="index" 
            class="test-button"
            :style="{'--btn-color': colorList[index % colorList.length]}"
            @click="goTest(item.path)"
            @touchstart="touchStart(index)"
            @touchend="touchEnd(index)"
            :class="{'button-active': activeIndex === index}"
          >
            <view class="button-icon">
              <image :src="item.icon" class="icon-image" mode="aspectFit"/>
            </view>
            <view class="button-content">
              <text class="button-title">{{ item.title }}</text>
              <text class="button-desc">{{ item.desc }}</text>
            </view>
          </view>
        </scroll-view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      colorList: ['#dcd9c9','#f3dbc5', '#f3c6c5', '#d2e5fd', '#d5d2fd', '#b6e3d0'],
      statusBarHeight: uni.getSystemInfoSync().statusBarHeight,
      activeIndex: -1,
      testList: [
		{
		  title: '心理健康综合测试',
		  desc: 'SCL-90症状自测量表',
	      icon: '/static/SCL.png',
	      path: '/pages/text/index/test6'
		},
        {
          title: '焦虑自评量表',
          desc: 'SAS标准版测评',
          icon: '/static/anxiety-icon.png',
          path: '/pages/text/index/test2'
        },
        {
          title: '抑郁自评量表',
          desc: 'SDS专业测评',
          icon: '/static/depression-icon.png',
          path: '/pages/text/index/index'
        },
        {
          title: '压力测试',
          desc: 'PSTR压力反应量表',
          icon: '/static/stress2.png',
          path: '/pages/text/index/test3'
        },
        {
          title: '社交回避及苦恼',
          desc: 'SAD标准版测评',
          icon: '/static/social-icon.png',
          path: '/pages/text/index/test4'
        },
		{
		  title: '强迫症状量表',
		  desc: 'Y-BOCS强迫症状自测量表',
		  icon: '/static/Y-BOCS.png',
		  path: '/pages/text/index/test5'
		}
      ]
    }
  },
  methods: {
    touchStart(index) {
      this.activeIndex = index
    },
    touchEnd() {
      this.activeIndex = -1
    },
   goTest(path) {
         console.log("Navigating to: " + path); // 调试日志，确认路径是否正确
         uni.navigateTo({
           url: path,
           animationType: 'slide-in-right',
           success: () => {
             console.log("Navigation successful!");
           },
           fail: (err) => {
             console.error("Navigation failed: ", err); // 输出错误信息
           }
         });
       }
     }
   }
</script>

<style lang="scss">
/* 样式保持不变 */



.container {
  background: linear-gradient(160deg, #ffffff 0%, #ffffff 100%);
}

/*.phone-frame {
  position: fixed;
  top: 20rpx;
  left: 20rpx;
  right: 20rpx;
  bottom: 20rpx;
  border: 16rpx solid #fff;
  border-radius: 64rpx;
  box-shadow: 0 20rpx 60rpx rgba(141,200,232,0.15);
  pointer-events: none;
 
  &::before {
    content: '';
    position: absolute;
    top: -16rpx;
    left: -16rpx;
    right: -16rpx;
    bottom: -16rpx;
    border: 2rpx solid rgba(255,255,255,0.3);
    border-radius: 64rpx;
  }
}
*/
.header {
  padding: 40rpx 32rpx 24rpx;
  position: relative;
  
  .title {
    font-size: 44rpx;
    color: #597F9C;
    font-weight: 500;
    letter-spacing: 2rpx;
    text-shadow: 0 4rpx 8rpx rgba(141,200,232,0.1);
  }

  .decor-cloud {
    position: absolute;
    right: 40rpx;
    top: 40rpx;
    width: 120rpx;
    height: 120rpx;
    opacity: 0.9;
    filter: drop-shadow(0 8rpx 16rpx rgba(141,200,232,0.2));
  }
}

.card-list {
  height: calc(100vh - 240rpx);
  padding: 0 32rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 40rpx;
}

.test-button {
  display: flex;
  align-items: center;
  width: 92%;
  height: 130rpx;
  margin: 30rpx 0;
  border-radius: 70rpx;
  background-color: var(--btn-color);
  box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.1);
  position: relative;
  transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);



 
 
  .button-icon {
    width: 100rpx;
    height: 100rpx;
    background: rgba(255,255,255,0.9);
    border-radius: 50%;
    margin-left: 23rpx;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.1);
    
    .icon-image {
      width: 60rpx;
      height: 60rpx;
    }
  }

  .button-content {
    margin-left: 40rpx;
    flex: 1;
    
    .button-title {
      font-size: 30rpx;
      color: #597F9C;
      font-weight: 600;
      margin-bottom: 12rpx;
    }
    
    .button-desc {
      font-size: 28rpx;
      color: #7A8FA6;
	  display: block;
	  padding-top:6rpx;
    }
  }

  &.button-active {
    transform: scale(0.96) translateY(4rpx);
    box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.1);
  }
}

.decor-line {
  width: 120rpx;
  height: 8rpx;
  background: linear-gradient(90deg, #8DC8E8 0%, #A5D6A7 100%);
  border-radius: 4rpx;
  margin-top: 16rpx;
  box-shadow: 0 4rpx 8rpx rgba(141,200,232,0.2);
}
</style>