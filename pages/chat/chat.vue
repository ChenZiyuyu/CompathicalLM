<template>
	<view>

		<view class="box-1" id="list-box">
			<view class="talk-list">
				<view v-for="(item,index) in talkList" @click="handleCopy(item.content)" :key="index"
					:id="`msg-${index}`">
					<view class="item flex_col" :class=" item.type == 1 ? 'push':'pull' ">
						<image v-if="item.type == 1" :src="vuex_user?vuex_user.avatar:'/static/avatar.png'" mode="aspectFill" class="pic"></image>
						<image v-else src="/static/heart.png" mode="aspectFill" class="pic"></image>
						<view v-if="item.content" class="content">{{item.content}}</view>
						<view v-else class="content"><u-loading-icon></u-loading-icon></view>
					</view>
				</view>
			</view>
		</view>
		<view class="box-2">
			<view class="flex_col">
				<view @click="handleopen">
					<image class="avatar" :src="vuex_user?vuex_user.avatar:'/static/avatar.png'"></image>
				</view>
				<view class="flex_grow">
					<input type="text" class="content" v-model="content" placeholder="请输入聊天内容"
						placeholder-style="color:#DDD;" :cursor-spacing="6">
				</view>
				<button class="send" @tap="send">发送</button>
			</view>
		</view>
		<u-popup :show="show" :round="10" mode="bottom" @close="close" closeable>
			
		</u-popup>
		<u-picker :show="picshow" :columns="columns" keyName="label" @cancel="handlepiccancel" @confirm="handlepicconfirm"></u-picker>
		
	</view>
</template>

<script>
    // 在页面中定义
    let videoAd = null;
    import models from '@/components/model/model.vue';
    import wxLogin from '@/components/wxLogin/wxLogin.vue';

    export default {
        components: {
            models,
            wxLogin
        },
        data() {
            return {
                apiUrl: "http://127.0.0.1:5001/api/generate", // FastAPI 服务地址
				// apiUrl: "https://ark.cn-beijing.volces.com/api/v3",
                picshow: false,
                channel: '',
                // 签到
                isSign: false,
                signShow: false,
                signTitle: '',
                signIntegral: 0,
                inviteIntegral: 0,
                adIntegral: 0,
                chatIntegral: 0,
                // 登录弹窗
                loginShow: false,
                talkList: [], // 聊天消息列表
                content: '', // 用户输入的消息
                downShow: false,
                downTitle: '',
                show: false,
                vuex_user: null, // Vuex 用户信息
            };
        },
        async onLoad() {
            uni.setNavigationBarTitle({
                title: `心理问答`,
            });
            this.getConfig();
        },
        mounted() {
            this.getHistoryMsg();
        },
        methods: {
            // 获取历史消息
            getHistoryMsg() {
                const initialMessages = [{
                    content: `Hello，这里是心理agent，\n有什么问题都可以向我们提出哦~\n\n- 抑郁与自杀危机\n- 重大损失与哀伤危机\n- 创伤与应激危机\n- 关系冲突危机\n- 成瘾行为危机\n- 青少年发展危机\n- 工作与职业倦怠危机\n- 经济与生活压力危机\n- 焦虑与恐慌危机\n- 社会重大问题危机\n`,
                    type: 0,
                    state: 1
                }];
                this.talkList = [...initialMessages];
                this.setPageScrollTo();
            },

            // 滚动页面到最新消息
            setPageScrollTo() {
                this.$nextTick(() => {
                    const selector = `#msg-${this.talkList.length - 1}`;
                    const view = uni.createSelectorQuery().in(this).select(selector);
                    view.boundingClientRect((res) => {
                        uni.pageScrollTo({
                            scrollTop: res.top - 30,
                            duration: 0
                        });
                    }).exec();
                });
            },

            // 发送消息
            async send() {
                if (!this.content) {
                    uni.showToast({
                        title: "请输入有效的内容",
                        icon: "none",
                    });
                    return;
                }

                // 添加用户消息到聊天列表
                this.talkList.push({
                    content: this.content,
                    type: 1, // 用户发送的消息
                    state: 1, // 消息状态：已发送
                });

                // 添加占位符消息（助手回复的占位符）
                this.talkList.push({
                    content: "正在生成中，请稍候...", // 占位符内容
                    type: 0, // 助手回复
                    state: 0, // 等待中
                });

                this.$forceUpdate();
                this.setPageScrollTo();

                const payload = {
                    prompt: this.content, // FastAPI 接口要求的字段
                };

                console.log("Payload:", payload);
                this.content = ""; // 清空输入框内容

                try {
                    // 调用 FastAPI 接口
                    const res = await uni.request({
                        url: this.apiUrl,
                        method: "POST",
                        header: {
                            "Content-Type": "application/json",
                        },
                        data: payload,
                    });

                    console.log("API Response:", res);

                    if (res.statusCode === 200 && res.data) {
                        // 解析返回的数据
                        const responseContent = res.data.response || "生成结果为空";
                        const done = res.data.done || false;

                        // 更新助手的回复到聊天列表
                        this.talkList[this.talkList.length - 1] = {
                            content: responseContent,
                            type: 0, // 助手回复
                            state: done ? 1 : 0, // 根据服务端返回的 `done` 字段决定状态
                        };
                    } else {
                        // 接口返回错误
                        throw new Error(res.data?.message || "服务端返回错误");
                    }
                } catch (error) {
                    console.error("Error during API call:", error);

                    // 如果发生错误，更新助手的占位符消息为错误提示
                    this.talkList[this.talkList.length - 1] = {
                        content: "请求失败，请稍后重试。",
                        type: 0,
                        state: 0,
                    };

                    uni.showToast({
                        title: `发送失败：${error.message}`,
                        icon: "none",
                    });
                } finally {
                    this.$forceUpdate();
                    this.setPageScrollTo();
                }
            },

            // 获取配置信息
            async getConfig() {
                try {
                    const config = await uniCloud.callFunction({
                        name: 'config_map',
                        data: {
                            appcode: this.appcode,
                            keys: ['signIntegral', 'inviteIntegral', 'adIntegral', 'chatIntegral']
                        },
                    });

                    if (config.result.success) {
                        this.signIntegral = parseInt(config.result.data[0]);
                        this.inviteIntegral = parseInt(config.result.data[1]);
                        this.adIntegral = parseInt(config.result.data[2]);
                        this.chatIntegral = parseInt(config.result.data[3]);
                    }
                } catch (error) {
                    console.error("Error fetching config:", error);
                }
            },
        }
    };
</script>


<style lang="scss">
@import "../../main/duihua/duihua.scss";

</style>


