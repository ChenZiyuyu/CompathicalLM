<template>
  <view class="new-post-container">
    <view class="header">匿名发帖</view>
    <textarea
      v-model="newPostContent"
      placeholder="写下你的心情..."
      class="post-textarea"
    ></textarea>
    <button class="submit-button" @click="submitPost">发布</button>
  </view>
</template>

<script lang="ts" setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
// import { postStore } from '@/store';

const newPostContent = ref('');

const router = useRouter();

const submitPost = () => {
  if (newPostContent.value.trim()) {
    postStore.posts.unshift({
      username: '匿名',
      tag: '匿名',
      content: newPostContent.value,
      likes: 0
    });
    router.push('/');
  } else {
    alert('请输入内容！');
  }
};
</script>

<style>
.new-post-container {
  padding: 20px;
}

.header {
  font-size: 18px;
  margin-bottom: 20px;
}

.post-textarea {
  width: 100%;
  height: 120px;
  padding: 10px;
  margin-bottom: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

.submit-button {
  background-color: #9FBCB3;
  color: #fff;
  border: none;
  padding: 10px 20px;
  border-radius: 8px;
}
</style>
