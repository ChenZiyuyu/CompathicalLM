<!-- pages/index/index.vue -->
<template>
  <view class="container">
    <view class="content">
      <text class="title">压力测试</text>
      <text class="subtitle">请根据自己的情况选择，不要在每一题上花太多时间考虑。</text>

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
       该测试表能够帮助你大致了解自己的压力，对你的压力管理有一个很好的引导。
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
                          text: '我受背痛之苦',
                          options: [
                              { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我的睡眠不足且睡不安稳',
                          options: [
                             { text: '总是', score: 4 },
                             { text: '经常', score: 3 },
                             { text: '有时', score: 2 },
                             { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我头痛',
                          options: [
                              { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我颚部疼痛',
                          options: [
                              { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '若需要等待，我会不安',
                          options: [
                             { text: '总是', score: 4 },
                             { text: '经常', score: 3 },
                             { text: '有时', score: 2 },
                             { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我的后颈感到疼痛',
                          options: [
                              { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我比多数人更神经紧张',
                          options: [
                              { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我很难入睡',
                          options: [
                              { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
                          ],
                          selected: null
                      },
					  {
					      text: '我的头感到紧或痛',
					      options: [
					          { text: '绝大部分时间有', score: 4 },
					          { text: '大部分时间有', score: 3 },
					          { text: '有时有', score: 2 },
					          { text: '很少有', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的胃有毛病',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我对自己没有信心',
					      options: [
					         { text: '总是', score: 4 },
					         { text: '经常', score: 3 },
					         { text: '有时', score: 2 },
					         { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我会自言自语',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					   },   
					   {
						      text: '我忧虑财务问题',
						      options: [
						         { text: '总是', score: 4 },
						         { text: '经常', score: 3 },
						         { text: '有时', score: 2 },
						         { text: '很少', score: 1 }
						      ],
						      selected: null
					  },
					  {
					      text: '与人见面时，我会胆怯',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我怕发生可怕的事',
					      options: [
					         { text: '总是', score: 4 },
					         { text: '经常', score: 3 },
					         { text: '有时', score: 2 },
					         { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '白天我觉得很累',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '下午感到喉咙痛，但并非由于染上感冒',
					      options: [
					         { text: '总是', score: 4 },
					         { text: '经常', score: 3 },
					         { text: '有时', score: 2 },
					         { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我心情不安，无法静坐',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我感到非常口干',
					      options: [
							  { text: '总是', score: 4 },
                              { text: '经常', score: 3 },
                              { text: '有时', score: 2 },
                              { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的心脏有毛病',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我觉得自己不是很有用',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我吸烟',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我肚子不舒服',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我流汗',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我喝酒',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我很敏感',
					      options: [
					         { text: '总是', score: 4 },
					         { text: '经常', score: 3 },
					         { text: '有时', score: 2 },
					         { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我觉得自己像被四分五裂了似的',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的眼睛又酸又累',
					      options: [
					         { text: '总是', score: 4 },
					         { text: '经常', score: 3 },
					         { text: '有时', score: 2 },
					         { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的腿或脚抽筋',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的心跳快速',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我怕结识新人',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的手脚冰冷',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我患便秘',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我未经医师的指示使用各种药物',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我发现自己很容易哭',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我消化不良',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我咬指甲',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我耳中有嗡嗡声',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我小便频繁',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我有胃溃疡的毛病',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我有皮肤方面的毛病',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我的咽喉很紧',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我有十二指肠溃疡的毛病',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我担心我的工作',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我有口腔溃疡',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我为琐事忧虑',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我觉得胸部紧迫',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我呼吸浅促',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我发现很难做决定',
					      options: [
					          { text: '总是', score: 4 },
					          { text: '经常', score: 3 },
					          { text: '有时', score: 2 },
					          { text: '很少', score: 1 }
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
      if (this.totalScore <=26) {
        result = '这个分数表示你在生活中所经历的压力经验不够，或者你并没有正确地分析自己。你最好更主动些，在工作、社交、娱乐等活动上多寻求些刺激。做放松训练对你没有很大用处，但一些心理辅导也许会对你有帮助'
      } else if (this.totalScore <= 37) {
        result = '这个分数表示你的生活可能是相当沉闷的，即使刺激或有趣的事情发生了，你也很少有反应。可能你必须参与更多的社会活动或娱乐活动，以增加你的压力激活反应'
	  } else if (this.totalScore <= 48) {
	    result = '这个分数表示你对所遭遇的压力毫不在乎，好像并没有发生过一样。这对你的健康不会有什么负面的影响，但你的生活缺乏适度的兴奋，因此，趣味也有限'
	  } else if (this.totalScore <= 59) {
	    result = '这个分数表示你能够控制你自己的压力反应，你是一个相当放松的人'
	  } else if (this.totalScore <= 70) {
        result = '这个分数表示你生活中的兴奋与压力量也许是相当适中的。偶尔会有一段时间压力太多，但你也许有能力去管理压力，并且很快地回到平静的状态，因此，它对你的健康并不会造成威胁。做一些放松训练是有益的'
      } else if (this.totalScore <= 81) {
        result = '这个分数表示你的压力程度中等，它可能正开始对你的健康不利。你可以仔细反省自己对压力如何反应，并学习在压力出现时控制自己的肌肉紧张，以消除生理激活反应'
      } else if (this.totalScore <= 92) {
        result = '这个分数表示你正经历太多的压力且它正在损害你的健康，并令你的人际关系发生问题。你的行为会伤害自己，也可能会影响其他人。因此，对你来说，学习如何减少自己的压力反应是非常重要的。你可能必须花很多时间做练习，学习控制压力，也可以寻找专业的帮助'
      } else {
        result = '这个分数表示你确实经受着极度的压力且它正在伤害你的健康。你需要专业的心理治疗师给予一些忠告，他可以帮助你消减你对于压力的知觉，并帮助你改良生活的品质'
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