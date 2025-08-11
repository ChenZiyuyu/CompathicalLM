<!-- pages/index/index.vue -->
<template>
  <view class="container">
    <view class="content">
      <text class="title">焦虑症自评量表</text>
      <text class="subtitle">下面请根据您最近一周的感受进行选择。</text>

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
       在本量表中得分并不能作为焦虑症的诊断标准，仅供你了解自己使用。焦虑症的诊断和治疗，只有精神科医生才能进行哦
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
                          text: '我感到比往常更加神经过敏的焦虑',
                          options: [
                              { text: '绝大部分时间有', score: 4 },
                              { text: '大部分时间有', score: 3 },
                              { text: '有时有', score: 2 },
                              { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我无缘无故感到担心',
                          options: [
                             { text: '绝大部分时间有', score: 4 },
                             { text: '大部分时间有', score: 3 },
                             { text: '有时有', score: 2 },
                             { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我容易心烦意乱或感到恐慌',
                          options: [
                              { text: '绝大部分时间有', score: 4 },
                              { text: '大部分时间有', score: 3 },
                              { text: '有时有', score: 2 },
                              { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我感到我的身体好像被分成几块，支离破碎',
                          options: [
                              { text: '绝大部分时间有', score: 4 },
                              { text: '大部分时间有', score: 3 },
                              { text: '有时有', score: 2 },
                              { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我感到事事都很顺利，不会有倒霉的事情发生',
                          options: [
                             { text: '绝大部分时间有', score: 4 },
                             { text: '大部分时间有', score: 3 },
                             { text: '有时有', score: 2 },
                             { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我的四肢拌动和震颤',
                          options: [
                              { text: '绝大部分时间有', score: 4 },
                              { text: '大部分时间有', score: 3 },
                              { text: '有时有', score: 2 },
                              { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我因头痛、颈痛和背痛而烦恼',
                          options: [
                              { text: '绝大部分时间有', score: 4 },
                              { text: '大部分时间有', score: 3 },
                              { text: '有时有', score: 2 },
                              { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我感到无力而且容易疲劳',
                          options: [
                              { text: '绝大部分时间有', score: 4 },
                              { text: '大部分时间有', score: 3 },
                              { text: '有时有', score: 2 },
                              { text: '很少有', score: 1 }
                          ],
                          selected: null
                      },
					  {
					      text: '我感到平静，能安静坐下来',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我感到我的心跳较快',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我因阵阵的眩晕而不舒服',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我有阵阵要晕倒的感觉',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					   },   
					   {
						      text: '我呼吸时进气和出气都不费力',
						      options: [
						         { text: '绝大部分时间有', score: 4 },
						         { text: '大部分时间有', score: 3 },
						         { text: '有时有', score: 2 },
						         { text: '很少有', score: 1 }
						      ],
						      selected: null
					  },
					  {
					      text: '我的手指和脚趾感到麻木和刺激',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我因胃痛和消化不良而苦恼',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我必须频繁排尿',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的手总是温暖而干燥',
					      options: [
					         { text: '绝大部分时间有', score: 4 },
					         { text: '大部分时间有', score: 3 },
					         { text: '有时有', score: 2 },
					         { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我觉得脸发烧发红',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我容易入睡，晚上休息很好',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我做恶梦',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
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
      if (this.totalScore <= 49) {
        result = '焦虑水平在正常范围之内，您的情绪状态非常平稳噢'
      } else if (this.totalScore <= 59) {
        result = '您的焦虑水平在正常范围之内，正常范围内的焦虑水平，不意味着您此刻没有焦虑情绪，可能您正感到轻微的不适、不安，我们将此称为适度焦虑'
      } else if (this.totalScore <= 69) {
        result = '您的焦虑水平为轻度，也许焦虑情绪已经让你感到困扰，甚至有时感到肌肉紧张，呼吸不畅，过度思索感到无法停止思考，让你的生活受到了一定的影响，尝试做些什么来缓解一下焦虑吧'
      } else if (this.totalScore <= 80) {
        result = '您的焦虑水平为中度，而且焦虑情绪似乎已经不只是影响到了你的心态，你的身体也感受到了焦虑，身体过分紧张，肌肉过于紧绷，呼吸不够轻松，过分机警等等，在此情况下，可尝试运动、呼吸法、肌肉渐进放松法、正念、冥想、瑜伽等方式缓解情绪，如果感到靠自己的调整依然无法摆脱焦虑情绪，建议寻找专业的心理咨询师寻求专业帮助'
      } else {
        result = '您的焦虑水平较高，可尝试运动、呼吸法、肌肉渐进放松法、正念、冥想、瑜伽等方式缓解情绪，如果感到靠自己的调整依然无法摆脱焦虑情绪，建议寻找专业的心理咨询师寻求专业帮助'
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