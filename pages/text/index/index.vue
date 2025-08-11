<!-- pages/index/index.vue -->
<template>
  <view class="container">
    <view class="content">
      <text class="title">抑郁自评量表</text>
      <text class="subtitle">在过去两周里，你生活中以下症状出现的频率有多少？</text>

      <form @submit="calculateScore">
        <view class="question" v-for="(question, index) in questions" :key="index">
          <text class="question-text">{{ question.text }}</text>
          <radio-group @change="radioChange($event, index)">
            <label class="option" v-for="(option, idx) in question.options" :key="idx">
              <radio :value="option.score.toString()" :checked="question.selected === option.score"/>
              <text class="option-text">{{ option.text }}</text>
            </label>
          </radio-group>
        </view>
        <button class="submit-btn" form-type="submit">提交</button>
      </form>

      <text class="tip">
        温馨提示：\n
        1、该量表只是一种筛查工具，不能代替医生的诊断。即便你得分很高，也不一定表示你就是抑郁症患者；\n
        2、如果你的得分较高，请一定要及时到专业的心理咨询师或心理医生处咨询或就诊。
      </text>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      totalScore: 0,
      questions: [
                      {
                          text: '做事时提不起劲或没有兴趣',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '感到心情低落或没有兴趣',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '入睡困难、睡不安稳或睡眠过多',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '感觉疲倦或没有活力',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '食欲不振或吃太多',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '觉得自己很糟，或觉得自己很失败，或让自己或家人失望',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '对事物专注有困难，例如看报纸或看电视时',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '行动或说话速度缓慢到别人已经察觉或者比平时更坐立不安，动来动去',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '有不如死掉或用某种方式伤害自己的念头',
                          options: [
                              { text: '几乎每天', score: 3 },
                              { text: '一半以上时间', score: 2 },
                              { text: '有几天', score: 1 },
                              { text: '没有', score: 0 }
                          ],
                          selected: null
                      }
      ]
    }
  },
  methods: {
    radioChange(e, index) {
      const value = parseInt(e.detail.value)
      this.questions[index].selected = value
      this.calculateTotal()
    },
    calculateTotal() {
      this.totalScore = this.questions.reduce((acc, question) => {
        return acc + (question.selected || 0)
      }, 0)
    },
    calculateScore() {
      if (!this.questions.every(q => q.selected !== null)) {
        uni.showToast({
          title: '请回答所有问题',
          icon: 'none'
        })
        return
      }

      let result = ''
      if (this.totalScore <= 4) {
        result = '没有抑郁症'
      } else if (this.totalScore <= 9) {
        result = '你可能有些轻微抑郁，放松一下自己吧'
      } else if (this.totalScore <= 14) {
        result = '你可能有些中度抑郁症状'
      } else if (this.totalScore <= 19) {
        result = '你可能有些中重度抑郁症状'
      } else {
        result = '你可能有些重度抑郁症状'
      }

      uni.showModal({
        title: '测评结果',
        content: `你的总分是: ${this.totalScore}\n${result}`,
        showCancel: false
      })
    }
  }
}
</script>

<style>
.container {
  padding: 20rpx;
  background-color: #f5f5f5;
}

.content {
  background-color: #fff;
  padding: 30rpx;
  border-radius: 15rpx;
}

.title {
  font-size: 40rpx;
  font-weight: bold;
  display: block;
  margin-bottom: 20rpx;
}

.subtitle {
  font-size: 32rpx;
  color: #666;
  margin-bottom: 40rpx;
  display: block;
}

.question {
  margin-bottom: 50rpx;
}

.question-text {
  font-size: 34rpx;
  color: #333;
  display: block;
  margin-bottom: 30rpx;
}

.option {
  display: flex;
  align-items: center;
  margin: 20rpx 0;
}

.option-text {
  font-size: 30rpx;
  margin-left: 20rpx;
}

.submit-btn {
  background-color: #9FBCB3;
  color: white;
  margin-top: 40rpx;
  border-radius: 40rpx;
}

.tip {
  display: block;
  font-size: 28rpx;
  color: #888;
  margin-top: 50rpx;
  line-height: 1.8;
  white-space: pre-line;
}
</style>