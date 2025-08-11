<!-- pages/index/index.vue -->
<template>
  <view class="container">
    <view class="content">
      <text class="title">Yale-Brown强迫症状量表</text>
      <text class="subtitle">下面请根据您最近一周的情绪进行选择:</text>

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
       本量表测试结果仅供参考，请勿自行诊断，若分数较高或症状困扰生活，请及时寻求专业帮助。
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
                          text: '一天之中,强迫性意念占据你多少时间？',
                          options: [
                              { text: '0小时', score: 0 },
                              { text: '0-1小时', score: 1 },
							  { text: '1-3小时', score: 2 },
							  { text: '3-8小时', score: 3 },
							  { text: '8个小时以上', score: 4 }
							  
                          ],
                          selected: null
                      },
                      {
                          text: '强迫性意念,对你日常生活或工作的影响程度？',
                          options: [
                             { text: '没有影响', score: 0 },
                             { text: '轻微影响', score: 1 },
                             { text: '中度影响', score: 2 },
                             { text: '严重影响', score: 3 },
                             { text: '完全无法工作/从事日常生活', score: 4 }
                          ],
                          selected: null
                      },
                      {
                          text: '强迫性意念发生时,对你造成多大的困扰？',
                          options: [
                             { text: '没有困扰', score: 0 },
                             { text: '轻微', score: 1 },
                             { text: '中度', score: 2 },
                             { text: '严重', score: 3 },
                             { text: '非常严重,一直持续着', score: 4 }
                          ],
                          selected: null
                      },
                      {
                          text: '强迫性意念发生时,你会花多少力气去抗拒它？',
                          options: [
                              { text: '尽全力抗拒', score: 0 },
                              { text: '拒抗大部分强迫意念', score: 1 },
                              { text: '抗拒部分强迫意念', score: 2 },
                              { text: '会屈服,但不甘愿', score: 3 },
                              { text: '心甘情愿不抗拒', score: 4 }
                          ],
                          selected: null
                      },
                      {
                          text: '你可以控制你的强迫性意念？',
                          options: [
                             { text: '完全可以', score: 0 },
                             { text: '大部分可以', score: 1 },
                             { text: '通常可以', score: 2 },
                             { text: '很难控制', score: 3 },
                             { text: '无法控制', score: 4 }
                          ],
                          selected: null
                      },
                      {
                          text: '一天之中,强迫行为占据你多少时间？',
                          options: [
                              { text: '0小时', score: 0 },
                              { text: '0-1小时', score: 1 },
                              { text: '1-3小时', score: 2 },
                              { text: '3-8小时', score: 3 },
                              { text: '8个小时以上', score: 4 }
                          ],
                          selected: null
                      },
                      {
                          text: '强迫行为,对你日常生活或工作的影响程度？',
                          options: [
                              { text: '没有影响', score: 0 },
                              { text: '轻微影响', score: 1 },
                              { text: '中度影响', score: 2 },
                              { text: '严重影响', score: 3 },
                              { text: '完全无法工作/从事日常生活', score: 4 }
                          ],
                          selected: null
                      },
                      {
                          text: '强迫行为发生时,对你造成多大的困扰？',
                          options: [
                              { text: '没有困扰', score: 0 },
                              { text: '轻微', score: 1 },
                              { text: '中度', score: 2 },
                              { text: '严重', score: 3 },
                              { text: '非常严重,一直持续着', score: 4 }
                          ],
                          selected: null
                      },
					  {
					      text: '当强迫行为发生时,你会花多少力气去抗拒它？',
					      options: [
					          { text: '尽全力抗拒', score: 0 },
					          { text: '拒抗大部分强迫意念', score: 1 },
					          { text: '抗拒部分强迫意念', score: 2 },
					          { text: '会屈服,但不甘愿', score: 3 },
					          { text: '心甘情愿不抗拒', score: 4 }
					      ],
					      selected: null
					  },
					  {
					      text: '在非正式的聚会上如有异性参加，我通常觉得焦虑和紧张',
					      options: [
					          { text: '没有困扰', score: 0 },
					          { text: '轻微', score: 1 },
					          { text: '中度', score: 2 },
					          { text: '严重', score: 3 },
					          { text: '非常严重,一直持续着', score: 4 }
					      ],
					      selected: null
					  },
					  {
					      text: '你可以控制你的强迫行为吗？',
					      options: [
							  { text: '完全可以', score: 0 },
							  { text: '大部分可以', score: 1 },
							  { text: '通常可以', score: 2 },
							  { text: '很难控制', score: 3 },
							  { text: '无法控制', score: 4 }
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
      if (this.totalScore <=7) {
        result = '经过检测您为【正常】，希望您继续保持良好的心情。'
      } else if (this.totalScore <= 15) {
        result = '经过检测您有【轻微强迫症】倾向，症状轻度影响生活，但尚能控制，建议进行更专业的检测。'
	  } else if (this.totalScore <= 23) {
	    result = '经过检测您有【中度强迫症】倾向，症状明显干扰日常生活，可能伴随焦虑或抑郁，建议进行更专业的检测。'
	  } else if (this.totalScore <= 31) {
	    result = '经过检测您有【严重强迫症】倾向，建议进行更专业的检测。'
	  } else if (this.totalScore <= 40) {
	    result = '经过检测您有【极严重强迫症】倾向，建议进行更专业的检测。'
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