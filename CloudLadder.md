# Language
介绍一下语言特点

# Data Types
## Image
### Introduction
介绍一下Image类型
### Methods
介绍Image的方法，例如构造一个image，展示image等
### AI Methods
介绍AI驱动的方法，例如转文字等
### Examples
写一些例子

## Audio
### Introduction
CLAudio是cloud-ladder中的一种数据类型，可以在程序中使用音频作为数据进行操作，目前支持.wav和.mp3格式的音频。
### Methods
概述：Audio目前支持对音频的输入、播放、保存等基本操作，对音频进行处理，进行语音识别等操作。  
1.  Audio的构造：
支持通过给定音频文件路径或者传入一个Audio类型的变量进行构造：  
```
let x = audio("data/audio/test.wav");  
let y = audio(x);
```
2. Audio音频的播放：
可以通过play方法播放音频：
```
let x = audio("data/audio/test.wav"); 
Audio.play(x);
#或写为
"data/audio/test.wav"
    | audio
    | Audio.play()
    ;
```
3. Audio音频的保存：
对于经过处理后的音频，可以调用save方法保存在想要的位置
```
let x = audio("data/audio/test.wav"); 
...
save(x,"data/audio/processed.wav");
```
4. toString方法：
对于从文件中读取的音频，toString方法会返回路径；对于没有文件路径的音频则返回AudioInputStream.toString();
5. cutAudio方法：
可以从音频中剪切掉从start到end的部分：
```
let x = audio("data/audio/test.wav"); 
let y = Audio.cutAudio(x,start,end); 
```
6. mergeAudio方法：
将两个音频拼接在一起：
```
let x = audio("data/audio/test1.wav"); 
let y = audio("data/audio/test2.wav"); 
let z = Audio.mergeAudio(x,y); 
```
7. mixAudio方法：
将两个音频混合在一起同时播放：
```
let x = audio("data/audio/test1.wav"); 
let y = audio("data/audio/test2.wav"); 
let z = Audio.mixAudioAudio(x,y); 
```
8. mp3ToWav方法：
对于大部分音频操作，都是直接wav进行处理的，因此有时候需要将MP3文件转为wav文件，对于Audio类型，会自动转换。
```
let x = audio("data/audio/test.mp3); 
```
此时x中保存的就是wav的音频了。  

9. wavToMp3方法：
同样支持由wav转mp3，参数为mp3文件的保存路径
```
let x = audio("data/audio/test.wav"); 
Audio.wavToMp3("data/audio/test.mp3");
```
10. toVoiceConversion音调变声方法：
可以对输入的音频进行音调变声，需要cloud-ladder-server的支持，通过上传音频让服务器进行变声，并返回音频。
```
let x = audio("data/audio/test.wav"); 
#进行高音调变声
let y = Audio.toVoiceConversion(x,"high");
    #或写为
x
| Audio,toVoiceConversion("high")
;
#进行低音调变声
let y = Audio.toVoiceConversion("low");
```
### AI Methods
此类方法都需要cloud-ladder-server支持，提供AI服务。
1. toSpeechRecognition语音识别方法：
该方法可以通过上传wav类型音频，对该音频进行语音识别并返回字符串结果。目前仅支持普通话(zh-CN)和英语(en-US)
```
let x = audio("data/audio/test.wav"); 
print(Audio.toSpeechRecognition(x,"zh-CN"));
```
### Examples
```
let x = audio("data/audio/test.wav"); 
Audio.play(x);

"data/audio/test.wav"
    | audio
    | Audio.toSpeechRecognition("zh-CN")
    | print
    ;
    
let y = Audio.toVoiceConversion(x,"high");
save(y,"data/audio/processed.wav");
```

## Text
### Introduction
### Methods
### AI Methods
### Examples
