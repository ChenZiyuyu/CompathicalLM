<!-- pages/scl90/scl90.vue -->
<template>
  <view class="container">
    <view class="content">
      <text class="title">SCL-90症状自测量表</text>
      <text class="subtitle">根据最近一星期内的实际感受选择（1-5分）</text>

      <form @submit="calculateScore">
        <view class="question" v-for="(q, index) in questions" :key="index">
          <text class="question-text">{{ q.text }}</text>
          <radio-group @change="(e) => selectOption(e, index)">
            <label class="option" v-for="(opt, optIdx) in options" :key="optIdx">
              <radio 
                :value="opt.score" 
                :checked="q.selected === opt.score"
                color="#007AFF"
              />
              <text class="option-text">{{ opt.text }}</text>
            </label>
          </radio-group>
        </view>
        
        <button class="submit-btn" form-type="submit">提交评估</button>
      </form>

      <text class="tip">
        温馨提示：\n
        本量表测试结果仅供参考，专业诊断请咨询精神科医生。
      </text>
    </view>
  </view>
</template>

<script>
// 标准选项配置
const options = [
  { text: '没有', score: 1 },
  { text: '很轻', score: 2 },
  { text: '中等', score: 3 },
  { text: '偏重', score: 4 },
  { text: '严重', score: 5 }
]

// 问题数据（已补全90题）
const questionList = [
     "头痛",
        "神经过敏，心中不踏实",
        "头脑中有不必要的想法或字句盘旋",
        "头昏或昏倒",
        "对异性的兴趣减退",
        "对旁人责备求全",
        "感到别人能控制你的思想",
        "责怪别人制造麻烦",
        "忘记性大",
        "担心自己的衣饰整齐及仪态的端正",
        "容易烦恼和激动",
        "胸痛",
        "害怕空旷的场所或街道",
        "感到自己的精力下降，活动减慢",
        "想结束自己的生命",
        "听到旁人听不到的声音",
        "发抖",
        "感到大多数人都不可信任",
        "胃口不好",
        "容易哭泣",
        "同异性相处时感到害羞不自在",
        "感到受骗，中了圈套或有人想抓您",
        "无缘无故地突然感到害怕",
        "自己不能控制地大发脾气",
        "怕单独出门",
        "经常责怪自己",
        "腰痛",
        "感到难以完成任务",
        "感到孤独",
        "感到苦闷",
        "过分担忧",
        "对事物不感兴趣",
        "感到害怕",
        "我的感情容易受到伤害",
        "旁人能知道您的私下想法",
        "感到别人不理解您不同情您",
        "感到人们对你不友好，不喜欢你",
        "做事必须做得很慢以保证做得正确",
        "心跳得很厉害",
        "恶心或胃部不舒服",
        "感到比不上他人",
        "肌肉酸痛",
        "感到有人在监视您谈论您",
        "难以入睡",
        "做事必须反复检查",
        "难以作出决定",
        "怕乘电车、公共汽车、地铁或火车",
        "呼吸有困难",
        "一阵阵发冷或发热",
        "因为感到害怕而避开某些东西，场合或活动",
        "脑子变空了",
        "身体发麻或刺痛",
        "喉咙有梗塞感",
        "感到对前途没有希望",
        "不能集中注意力",
        "感到身体的某一部分软弱无力",
        "感到紧张或容易紧张",
        "感到手或脚发沉",
        "想到有关死亡的事",
        "吃得太多",
        "当别人看着您或谈论您时感到不自在",
        "有一些不属于您自己的想法",
        "有想打人或伤害他人的冲动",
        "醒得太早",
        "必须反复洗手、点数目或触摸某些东西",
        "睡得不稳不深",
        "有想摔坏或破坏东西的冲动",
        "有一些别人没有的想法或念头",
        "感到对别人神经过敏",
        "在商店或电影院等人多的地方感到不自在",
        "感到任何事情都很难做",
        "一阵阵恐惧或惊恐",
        "感到在公共场合吃东西很不舒服",
        "经常与人争论",
        "单独一人时神经很紧张",
        "别人对您的成绩没有作出恰当的评价",
        "即使和别人在一起也感到孤单",
        "感到坐立不安心神不宁",
        "感到自己没有什么价值",
        "感到熟悉的东西变成陌生或不象是真的",
        "大叫或摔东西",
        "害怕会在公共场合昏倒",
        "感到别人想占您的便宜",
        "为一些有关'性'的想法而很苦恼",
        "认为应该因为自己的过错而受到惩罚",
        "感到要赶快把事情做完",
        "感到自己的身体有严重问题",
        "从未感到和其他人很亲近",
        "感到自己有罪",
        "感到自己的脑子有毛病"
]

export default {
  data() {
    return {
      options: options,
      questions: questionList.map(text => ({
        text: text,
        selected: null
      }))
    }
  },
  methods: {
    selectOption(e, index) {
      const value = parseInt(e.detail.value)
      this.$set(this.questions[index], 'selected', value)
    },
    calculateScore() {
      if (!this.questions.every(q => q.selected)) {
        uni.showToast({ title: '请完成所有题目', icon: 'none' })
        return
      }

      const total = this.questions.reduce((sum, q) => sum + q.selected, 0)
      let result = total <= 160 ? '总分在正常范围内' : '总分超过临床界限'

      uni.showModal({
        title: `总分：${total}`,
        content: result,
        confirmText: '确定'
      })
    }
  }
}
</script>

<style>
.container {
  padding: 20rpx;
  background-color: #f5f5f5;
  min-height: 100vh;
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
  color: #333;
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
  line-height: 1.4;
}

.option {
  display: flex;
  align-items: center;
  margin: 25rpx 0;
  padding: 10rpx 0;
}

.option-text {
  font-size: 30rpx;
  margin-left: 20rpx;
  color: #333;
}

.submit-btn {
  background-color: #9FBCB3;
  color: white;
  margin-top: 40rpx;
  border-radius: 40rpx;
  height: 80rpx;
  line-height: 80rpx;
  font-size: 34rpx;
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