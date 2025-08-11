<template>
  <view class="knowledge-container">
    <view class="top-nav">
      <view
        v-for="(item, index) in topNavList"
        :key="index"
        :class="['nav-item', { active: currentNav === item.name }]"
        @click="selectNav(item.name)"
      >
        <text>{{ item.label }}</text>
      </view>
    </view>


    <view class="content">
      <!-- 情感页面 -->
      <view v-if="currentNav === '情感'" class="article-list">
        <view class="article-item" @click="gotoArticle5">
          <view class="article-header">
            <text class="article-title">不要压抑情绪，是治愈自己的第一步</text>
          </view>
          <image class="article-image" src="/static/image/p5.jpg"></image>
          <view class="article-content">
            <text>
			  正确处理情绪的方式不是逃避，而是面对。不要再压抑情绪，去真正了解它想表达的，是治愈自己的第一步。
            </text>
          </view>
		  <view class="article-footer">
		    <text>情绪疗愈</text>
		  </view>
        </view>
        <view class="article-item" @click="gotoArticle2">
          <view class="article-header">
            <text class="article-title">爱自己是终身浪漫的开始</text>
          </view>
          <image class="article-image" src="/static/image/p2.jpg"></image>
          <view class="article-content">
            <text>
              一切有能力爱别人的人必定也爱自己。——弗洛姆《爱的艺术》
            </text>
          </view>
          <view class="article-footer">
            <text>爱与被爱</text>
          </view>
        </view>
		<view class="article-item" @click="gotoArticle8">
		  <view class="article-header">
		    <text class="article-title">不同情绪竟然会“攻击”不同的身体器官！解析藏在你身体中的“情绪地图”</text>
		  </view>
		  <image class="article-image" src="/static/image/p9.jpg"></image>
		  <view class="article-content">
		    <text>
		      压抑的情绪不会消失，会转换成身体的痛。
		    </text>
		  </view>
		  <view class="article-footer">
		    <text>情绪疗愈</text>
		  </view>
		</view>
        <view class="article-item">
          <view class="article-header">
            <text class="article-title">每日一句</text>
          </view>
          <view class="article-content">
            <text>种自己的花，爱自己的宇宙。</text>
          </view>
        </view>
      </view>

      <!-- 人际页面 -->
      <view v-if="currentNav === '人际'" class="article-list">
        <view class="article-item" @click="gotoArticle3">
          <view class="article-header">
            <text class="article-title">社交|与人交往，谨记这三点</text>
          </view>
          <image class="article-image" src="/static/image/p1.jpg"></image>
          <view class="article-content">
            <text>
              人际关系向来复杂无比，人生中的大多数烦恼也都源于此。唯有距离分寸得当，才能让彼此没有负担、低耗节能，耐得住漫长时光的流转。
            </text>
          </view>
		  <view class="article-footer">
		    <text>人际关系</text>
		  </view>
        </view>
        <view class="article-item" @click="gotoArticle4">
          <view class="article-header">
            <text class="article-title">搞好人际关系最好的方法，不是请客吃饭，而是坚持“登门槛效应”</text>
          </view>
          <image class="article-image" src="/static/image/p4.jpg"></image>
          <view class="article-content">
            <text>
              作为社会性动物，人际交往是每个人人生中的重要课题。良好的人际交往，能够帮助我们更好的工作和生活。
            </text>
          </view>
          <view class="article-footer">
            <text>人际关系</text>
          </view>
        </view>
        <view class="article-item" @click="gotoArticle3">
          <view class="article-header">
            <text class="article-title">社交密钥</text>
          </view>
          <view class="article-content">
            <text>真诚、尊重、共情</text>
          </view>
        </view>
      </view>

      <!-- 知识页面 -->
      <view v-if="currentNav === '知识'" class="article-list">
        <view class="article-item" @click="gotoArticle1">
          <view class="article-header">
            <text class="article-title">科普 | 视觉颠倒：为什么你不会感觉世界是颠倒的？</text>
          </view>
          <image class="article-image" src="/static/image/p10.jpg"></image>
          <view class="article-content">
            <text>
              大家一定很好奇，既然外界景物在视网膜上成的是倒立的像，那为什么我们看到的物体都是正立的呢？为什么我们不会感觉这个世界是上下颠倒的呢？
            </text>
          </view>
		  <view class="article-footer">
		    <text>科普</text>
		  </view>
        </view>
        <view class="article-item" @click="gotoArticle6">
          <view class="article-header">
            <text class="article-title">生活中有哪些「实用」的「心理学」知识？</text>
          </view>
          <image class="article-image" src="/static/image/p7.jpg"></image>
          <view class="article-content">
            <text>
              美好生活是以爱为动力，以知识为向导的。 ——伯特兰·罗素
            </text>
          </view>
          <view class="article-footer">
            <text>实用知识</text>
          </view>
        </view>
        <view class="article-item" @click="gotoArticle7">
          <view class="article-header">
            <text class="article-title">超有意思的50个经典心理学效应，看完恍然大悟！</text>
          </view>
          <image class="article-image" src="/static/image/p8.jpg"></image>
          <view class="article-content">
            <text>
              50个经典心理学效应，让你学会用心理学知识解释日常问题。
            </text>
          </view>
          <view class="article-footer">
            <text>心理学效应</text>
          </view>
        </view>
		
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      topNavList: [
        { name: '情感', label: '情感' },
        { name: '人际', label: '人际' },
        { name: '知识', label: '知识' }
      ],
      currentNav: '情感', // 默认显示“情感”页面
    };
  },
  methods: {
    selectNav(name) {
      this.currentNav = name; // 切换当前导航项
    },
    gotoArticle1() {
      // 跳转到外部链接
      window.location.href = 'https://mp.weixin.qq.com/s/n42hf-qAXp_JEssrAgQkJA';
    },
    gotoArticle2() {
      // 跳转到外部链接
      window.location.href = 'https://mp.weixin.qq.com/s/yAKbb7cq5IN1uXMbZcBKDQ';
    },
    gotoArticle3() {
      window.location.href = 'https://mp.weixin.qq.com/s/3UR1A6jJRPNkrZdpi05mxA';
    },
	gotoArticle4() {
	  window.location.href = 'https://mp.weixin.qq.com/s/bMWtCOl8-b7NKVKY_s_V8A';
	},
	gotoArticle5() {
	  window.location.href = 'https://mp.weixin.qq.com/s/8vGRqOh4aKKzrU2Sh9QQ7A';
	},
	gotoArticle6() {
	  window.location.href = 'https://mp.weixin.qq.com/s/xKgZWB0n6cA80p5tr36fBw';
	},
	gotoArticle7() {
	  window.location.href = ' https://mp.weixin.qq.com/s/7ALrohvbcA_mgdIqK32WJA';
	},
	gotoArticle8() {
	  window.location.href = ' https://mp.weixin.qq.com/s/6WThY_r0C4Nj8-8TF8VS1Q';
	},
  }
};
</script>

<style>
.knowledge-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.top-nav {
  display: flex;
  justify-content: space-around;
  background-color: #fcf8f5;
  padding: 10px;
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
}

.nav-item.active {
  color: #c9af9e;
}

.content {
  flex: 1;
  overflow-y: scroll;
  padding: 20px;
}

.article-list {
  margin-top: 20rpx;
}

.article-item {
  margin-bottom: 20px;
  background-color: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
  padding: 10px;
}

.article-header {
  display: flex;
  justify-content: space-between;
}

.article-title {
  margin-top: 10rpx;
  font-size: 18px;
  font-weight: bold;
  margin-left: 3%;
  margin-right: 3%;
}

.article-image {
  width: 95%;
  height: 200px;
  border-radius: 10px;
  margin: 10px 9px;
}

.article-content {
  padding: 10px;
}

.article-footer {
  text-align: right;
  padding: 10px;
  color: #999;
}
</style>