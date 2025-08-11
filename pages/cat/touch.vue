<template>
  <div class="full-screen-image">
    <img :src="imageSource" alt="Sad Cat" />
    <div class="overlay-button" v-if="buttonVisible">
      <button @click="switchImage">{{ buttonText }}</button> <!-- 动态绑定按钮文本 -->
    </div>
  </div>
</template>

<script>
export default {
  name: "SadCatImage",
  data() {
    return {
      imageSource: "/static/sadcat.jpg", // 默认图片路径
      buttonText: "摸摸我", // 初始按钮文本
      buttonVisible: true, // 控制按钮是否可见
    };
  },
  methods: {
    switchImage() {
      this.imageSource = "/static/touchcat.jpg"; // 切换到 touchcat 图片
      this.buttonText = ""; // 点击后将按钮文本清空
      this.buttonVisible = false; // 隐藏按钮
    },
  },
};
</script>

<style scoped>
.full-screen-image {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.full-screen-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.overlay-button {
  position: absolute;
  top: 20%; /* 页面高度的1/3处 */
  width: 100%;
  display: flex;
  justify-content: center;
}

.overlay-button button {
  background-color: #c9af9e;
  color: white; /* 按钮文字为白色 */
  padding: 10px 55px;
  border: none;
  border-radius: 8px;
  font-size: 18px;
  cursor: pointer;
  transition: background 0.3s;
  border-radius: 50rpx;
}
</style>
