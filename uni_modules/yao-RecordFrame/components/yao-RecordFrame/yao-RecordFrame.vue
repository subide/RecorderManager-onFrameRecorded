<template>
	<view
	:options="options"
	:change:options="record.startRecord"
	:status="status"
	:change:status="record.onStop"
	>
		
	</view>
</template>
<script>
	export default{
		data(){
			return{
				options:null,
				status:null
			}
		},
		methods:{
			start(option){
				this.options=option;
				this.status='start';
			},
			stop(){
				this.status='stop';
				this.options=null;
			},
			frameRecorded({isLastFrame,frameBuffer}){
				this.$emit('onFrameRecorded',{isLastFrame,frameBuffer:this.base64ToUint8Array(frameBuffer)})
			},
			base64ToUint8Array(base64) {
				const binaryString = atob(base64.split(',')[1] || base64);
				const len = binaryString.length;
				const bytes = new Uint8Array(len);
			  
				for (let i = 0; i < len; i++) {
					bytes[i] = binaryString.charCodeAt(i);
				}
			  
			  return bytes;
			},
			toShowToast(){
				uni.showToast({
					title:'发生错误,请检查是否有麦克风权限',
					icon:'none'
				});
				this.stop();
			},
			recordedChunks(base64){
				this.$emit('onStop',base64)
				
			},
			
		}
	}
</script>

<script module="record" lang="renderjs">
	// 保存需要关闭的引用
	let mediaStream;
	let audioContext;
	let processor;
	// 全局变量存储录音数据
	let recordedChunks = [];
	export default{
		data(){
			return{
				
			}
		},
		methods:{
			async startRecord(options){
				if(options==null) return;
				
				if (audioContext)  return;
				
				try{
					recordedChunks = [];
					// 配置参数
					var a, i = options.sampleRate,
						s = options.frameSize;
						
					audioContext = new AudioContext();
					const devSampleRate = audioContext.sampleRate; // 例如 44100、48000 等
					// 加载并初始化AudioWorklet
					await audioContext.audioWorklet.addModule('static/dist/processor.worklet.js');
					
					//const mediaStream = new MediaStream();
					mediaStream = await navigator.mediaDevices.getUserMedia({ 
						audio: {
							sampleRate: options.sampleRate,
						}
					});
					console.log(mediaStream)
					const track = mediaStream.getAudioTracks()[0];
					const settings = track.getSettings();
					
					console.log(settings.sampleRate,settings.channelCount)
					
					const source = audioContext.createMediaStreamSource(mediaStream);
					processor = new AudioWorkletNode(audioContext, 'processor-worklet');
					
					 // 初始化处理器
					processor.port.postMessage({
					  type: 'init',
					  data: {
						frameSize: options.frameSize,       // 样本数 (1280字节 / 2字节每样本)
						fromSampleRate: devSampleRate, // 输入采样率
						toSampleRate: options.sampleRate,   // 输出采样率 (1/3)
						arrayBufferType: 'short16'
					  }
					});
					
					// 接收40ms间隔的音频数据
					processor.port.onmessage = (t) => {
						
						var r = t.data,
							o = r.frameBuffer,
							n = r.isLastFrame;
	
						if (null == o ? void 0 : o.byteLength)
							for (var a = 0; a < o.byteLength;) {
								const frameData = {
									isLastFrame: n && a + s >= o.byteLength,
									frameBuffer: t.data.frameBuffer.slice(a, a + s)
								};
								this.onFrameRecorded(frameData);
								
								// 存储录音数据（仅在非暂停状态）
								recordedChunks.push(frameData.frameBuffer);
								
								a += s;
							}
						else this.onFrameRecorded(t.data);
						
						
						
					};
					
					source.connect(processor);
					processor.connect(audioContext.destination);
				}catch(err){
					this.$ownerInstance.callMethod('toShowToast');
					
				}
				
								
			},
			onFrameRecorded({isLastFrame,frameBuffer}){	
				this.$ownerInstance.callMethod('frameRecorded', {isLastFrame,frameBuffer:this.toBase64(frameBuffer)});
			},
			toBase64(buffer){
				let binary = "";
				const bytes = new Uint8Array(buffer);
				const len = bytes.byteLength;
				for (let i = 0; i < len; i++) {
				  binary += String.fromCharCode(bytes[i]);
				}
				return window.btoa(binary);
			},
			async onRecordedChunks(chunks){
				
				var mergedBuffer=this.mergeAudioBuffers(chunks);
				// 2. 将合并的二进制流转换为WAV格式（需要添加WAV文件头）
				const wavBlob = this.createWavBlob(mergedBuffer, 1, 16000); // 单声道，44100Hz
				// 3. 将WAV转为Base64（可选，若需传输）
				const base64 = await this.blobToBase64(wavBlob);
				this.$ownerInstance.callMethod('recordedChunks',base64)
			},
			onStop(value){
				if(value!=='stop') return;
				
				this.onFrameRecorded({isLastFrame:true,frameBuffer:''});
				
				this.onRecordedChunks(recordedChunks);
				if (mediaStream) {
					// 停止所有媒体轨道
					mediaStream.getTracks().forEach(track => track.stop());
					mediaStream = null;
				  }
				  
				  if (processor) {
					// 断开音频节点连接
					processor.disconnect();
					processor = null;
				  }
				  
				  if (audioContext) {
					// 关闭音频上下文
					audioContext.close().then(() => {
					  audioContext = null;
					});
				}
			},
			//合并所有buffer
			mergeAudioBuffers(buffers) {
			   let totalLength = buffers.reduce((acc, buf) => acc + buf.byteLength, 0);
			    const result = new Uint8Array(totalLength);
			    let offset = 0;
			    buffers.forEach(buffer => {
			      result.set(new Uint8Array(buffer), offset);
			      offset += buffer.byteLength;
			    });
			    // 验证合并后的长度是否正确
			    if (offset !== totalLength) console.error("合并后的长度不符！");
			    return result.buffer;
			},
			// 新增WAV封装函数（基于前序回答的createWavBlob）
			createWavBlob(pcmData, numChannels, sampleRate) {
			  const bytesPerSample = 2; // 16-bit PCM
			  const blockAlign = numChannels * bytesPerSample;
			  const byteRate = sampleRate * blockAlign;
			  const bufferLength = pcmData.byteLength;
			  const totalLength = 44 + bufferLength; // WAV头(44字节) + 音频数据
			  
			  const buffer = new ArrayBuffer(totalLength);
			  const view = new DataView(buffer);
			  
			  // 写入WAV文件头（RIFF、fmt、data区块）
			  this.writeString(view, 0, 'RIFF');
			  view.setUint32(4, totalLength - 8, true);
			  this.writeString(view, 8, 'WAVE');
			  this.writeString(view, 12, 'fmt ');
			  view.setUint32(16, 16, true); // fmt区块大小
			  view.setUint16(20, 1, true);  // PCM格式
			  view.setUint16(22, numChannels, true);
			  view.setUint32(24, sampleRate, true);
			  view.setUint32(28, byteRate, true);
			  view.setUint16(32, blockAlign, true);
			  view.setUint16(34, 16, true); // 16位采样
			  this.writeString(view, 36, 'data');
			  view.setUint32(40, bufferLength, true);
			  
			  // 写入音频数据（假设pcmData是Uint8Array，需转换为16位PCM）
			  const pcm16 = new Int16Array(pcmData);
			  for (let i = 0; i < pcm16.length; i++) {
			    view.setInt16(44 + i * 2, pcm16[i], true);
			  }
			  
			  return new Blob([buffer], { type: 'audio/wav' });
			},
			// 辅助函数：Blob转Base64
			blobToBase64(blob) {
			  return new Promise((resolve, reject) => {
			    const reader = new FileReader();
			    reader.onloadend = () => resolve(reader.result);
			    reader.onerror = reject;
			    reader.readAsDataURL(blob);
			  });
			},
			// 辅助函数：字符串写入DataView
			writeString(view, offset, string) {
			  for (let i = 0; i < string.length; i++) {
			    view.setUint8(offset + i, string.charCodeAt(i));
			  }
			}
		}
	}
</script>

<style>
	
</style>
