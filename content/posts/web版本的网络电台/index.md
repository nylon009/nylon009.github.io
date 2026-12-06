+++
date = '2026-12-06T21:19:32+08:00'
draft = false
title = 'Web版本的网络电台ReelAduio'
+++

## 1 背景
前面提到， 我做了一个鸿蒙版本的音频播放应用ReelAudio， 其实最初我是只想做网络收音机的，但后来演变成了一个可以播放音频的音频播放器，但一样可以通过添加电台的方式实现网络收音机的功能。
但由于无法做网络服务备案，因此使用过程中比较复杂，用户必须要到deepseek或豆包之类的ai应用中，通过对话来找到对应的广播链接， 用户使用极不方便。 

因此，希望通过一个web服务网站， 允许用户自己搜索电台，并得到对应的台名和播放链接, 并可以直接添加到ReelAduio中。
## 2 web服务主要功能
功能：
- 用户可以按名字，地区，语言，分类进行搜索电台
- 可以播放电台
- 可以添加收藏

主要特点：
- 无广告，无须登录，打开直接使用
- 可以导出电台数据为extinf格式，粘贴成纯文本，用于添加到ReelAudio或VLC中直接播放

## 3 链接和截图
[https://radioinfo.duckdns.org](https://radioinfo.duckdns.org/) 
由于申请是duckdns的免费子域名， 部分系统会认为有安全隐患，但其实没有问题。

主界面
![reelaudio_web_search.png](reelaudio_web_search.png)

收藏界面:
![reeladuio_favorite.png](reeladuio_favorite.png)
