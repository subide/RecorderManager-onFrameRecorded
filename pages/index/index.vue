<template>
	<view class="content">
		<view class="start-record" @click="onStartRecord">开始录音</view>
		<view class="stop-record" @click="onStopRecord">停止录音</view>
		
		<view class="frame">
			<view>实时回调：是否是最后一帧：{{isLastFrame}}</view>
			<view class="frameBuffer">{{frameBuffer}}</view>
		</view>
		
		<yao-RecordFrame
		ref="recordFrame"
		@onFrameRecorded="frameRecorded"
		@onStop="stopIt"></yao-RecordFrame>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				frameBuffer:'',//实时帧的frameBuffer值
				isLastFrame:false,//是否是最后一帧
			}
		},
		onLoad() {
		},
		methods: {
			onStartRecord(){
				//开启录音(仅支持两种参数)
				this.$refs.recordFrame.start({
					sampleRate:16000,
					frameSize:1024
				});
				this.isLastFrame='false';
			},
			onStopRecord(){
				//停止录音
				this.$refs.recordFrame.stop();
			},
			//停止录音
			stopIt(base64){
				//base64音频只能在浏览器播放
				//也可以base64音频转成文件音频可app播放
				console.log(123456)
				console.log(base64);
			},
			//帧回调
			frameRecorded({isLastFrame,frameBuffer}){
				//console.log(isLastFrame,frameBuffer);
				if(!isLastFrame){
					this.frameBuffer=frameBuffer;
					
				}
				if(this.isLastFrame!='true'){
					this.isLastFrame=isLastFrame?'true':'false';
				}
				
				
			}
		}
	}
</script>

<style>
.start-record{
	background:#007aff;
	width:90%;
	margin:20rpx auto;
	color:#fff;
	padding:20rpx 0;
	text-align:center;
	border-radius: 20rpx;
}
.stop-record{
	background:#e64340;
	width:90%;
	margin:20rpx auto;
	color:#fff;
	padding:20rpx 0;
	text-align:center;
	border-radius: 20rpx;
}
.frame{
	width:90%;
	margin:0 auto;
}
.frameBuffer{
	width: 100%;
	word-wrap: break-word;
	word-break: break-all;
}
</style>
