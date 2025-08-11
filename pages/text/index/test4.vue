<!-- pages/index/index.vue -->
<template>
  <view class="container">
    <view class="content">
      <text class="title">社交回避及苦恼量表</text>
      <text class="subtitle">社交回避及苦恼分别指回避社会交往的倾向及身临其境的苦恼感受情况，在下面每个条目上选择</text>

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
       回避是一种行为表现，苦恼则为情感反应。量表结果仅供参考，不能替代专业心理评估。社交中的回避或苦恼是常见的情绪反应，无需过度担忧。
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
                          text: '即使在不熟悉的社交场合里我仍感到放松',
                          options: [
                              { text: '是', score: 0 },
                              { text: '否', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我尽量避免迫使我参加交际应酬的情形',
                          options: [
                             { text: '是', score: 1 },
                             { text: '否', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '我同陌生人在一起时很容易放松',
                          options: [
                             { text: '是', score: 0 },
                             { text: '否', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我并不特别想去回避人们',
                          options: [
                              { text: '是', score: 0 },
                              { text: '否', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我通常发现社交场合令人心烦意乱',
                          options: [
                             { text: '是', score: 1 },
                             { text: '否', score: 0 }
                          ],
                          selected: null
                      },
                      {
                          text: '在社交场合我通常感觉平静及舒适',
                          options: [
                              { text: '是', score: 0 },
                              { text: '否', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '在同异性交谈时，我通常感觉放松',
                          options: [
                              { text: '是', score: 0 },
                              { text: '否', score: 1 }
                          ],
                          selected: null
                      },
                      {
                          text: '我尽量避免与人家讲话，除非特别熟',
                          options: [
                              { text: '是', score: 1 },
                              { text: '否', score: 0 }
                          ],
                          selected: null
                      },
					  {
					      text: '如果有同新人相会的机会，我会抓住的',
					      options: [
					          { text: '是', score: 0 },
					          { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '在非正式的聚会上如有异性参加，我通常觉得焦虑和紧张',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '我通常与人们在一起时感到焦虑，除非与他们特别熟',
					      options: [
							  { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '我与一群人在一起时通常感到放松',
					      options: [
					          { text: '是', score: 0 },
					          { text: '否', score: 1 }
					      ],
					   },   
					   {
						      text: '我经常想离开人群',
						      options: [
						         { text: '是', score: 1 },
						         { text: '否', score: 0 }
						      ],
						      selected: null
					  },
					  {
					      text: '在置身于不认识的人群中时．我感到不自在',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '在初次遇见某些人时，我通常是放松的',
					      options: [
					         { text: '是', score: 0 },
					         { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '被介绍给别人使我感到紧张的焦虑',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '尽管满房间都是生人，我可能还是会进去的',
					      options: [
					         { text: '是', score: 0 },
					         { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我会避免走上前去加入到一大群人中间',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '当上司想同我谈话时，我很高兴与他谈话',
					      options: [
							  { text: '是', score: 0 },
							  { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我经常想出一些借口以回避社交活动',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '我尽量避开正式的社交场合',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '在网上或社交聚会上与人们交谈对我不成问题',
					      options: [
					          { text: '是', score: 0 },
					          { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我有时充当为人们相互介绍的角色',
					      options: [
					          { text: '是', score: 0 },
					          { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '在一大群人中间，我极少能感到自在',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '当与—群人在一起时，我通常感觉忐忑不安',
					      options: [
					          { text: '是', score: 1 },
					          { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '我喜欢躲开人群',
					      options: [
					         { text: '是', score: 1 },
					         { text: '否', score: 0 }
					      ],
					      selected: null
					  },
					  {
					      text: '我通常参加我所能参加的各种社会交往。不管是什么社交活动，我一般是能去就去',
					      options: [
					          { text: '是', score: 0 },
					          { text: '否', score: 1 }
					      ],
					      selected: null
					  },
					  {
					      text: '我发现同他人在一起时放松很容易',
					      options: [
					        { text: '是', score: 0 },
					        { text: '否', score: 1 }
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
      if (this.totalScore <=12) {
        result = '您在人际关系社交上表现正常，无这方面的问题。 建议：请继续保持。'
      } else if (this.totalScore <= 20) {
        result = '您在社交上有一定的回避和苦恼，可能来源于你对自我表现的一种否定性评价，或者过分关注他人对你言行的评价和看法，这些想法和观念让您更倾向于一个人待着而不是去融入集体性的社交活动。 建议：您可以尝试换位思考，从自己看待别人的角度来看待自己，这才是真正的别人的眼光，而不是拘泥在自我的遐想里。可以尝试调整对待自己的目标，根据自己的实际情况出发，设定一个个能够实现的短期目标。'
	  } else if (this.totalScore <= 28) {
	    result = '您在社交上有较为严重的回避和苦恼，您曾经应该也尝试过很多次去融入集体中，可能都没能获得满意的效果，对于这些失败的经验印象过于深刻，所以您现在可能根本没有意愿与他人去做交流。建议：您可以试着去找寻符合自己兴趣的场合和话题，不必勉强自己去融入任何的团体。您也可以尝试进行心理咨询，在咨询的安全氛围中慢慢去恢复对人际交往的信心。'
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