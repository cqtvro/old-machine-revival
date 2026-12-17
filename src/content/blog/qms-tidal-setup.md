---
title: "QMS 开启 Tidal 教程：五步完成授权，最高 24/192 FLAC"
summary: "v7.3.2 新增 Tidal 海外无损流媒体。本文一步步讲清怎么在 QMS 里开启 Tidal 模块、生成授权链接、完成 PKCE 登录，最高 24bit/192kHz FLAC，界面显示实际码流。"
category: "qms"
categoryName: "七木数播 QMS"
date: "2026-12-17"
readTime: "3 分钟阅读"
views: 1
likes: 0
tags: ["七木数播", "QMS Audio OS", "Tidal", "教程"]
bannerGradient: "linear-gradient(135deg, #0a1726 0%, #162f4e 50%, #07101b 100%)"
---

# QMS 开启 Tidal 教程：五步完成授权，最高 24/192 FLAC

---

适用版本：v7.3.2 及以后。Tidal 是海外流媒体，需要你自己有海外网络和 Tidal 会员账号，QMS 只负责播放，最高 24bit/192kHz FLAC，界面显示实际播放的码流。

## 第一步：在发烧纯净模式里开启 Tidal 模块

打开 QMS 后台，进「发烧纯净模式」，找到最下面一项「Tidal Hi-Res 海外无损流媒体（扩展）」，点右边的按钮开启。

![开启 Tidal 模块](/images/tidal-1-module.jpg)

开启后左侧导航栏会出现「Tidal Hi-Res 24/192」入口。

![左侧导航出现 Tidal 入口](/images/tidal-2-sidebar.jpg)

同一页里其他模块（网易云、云盘、AirPlay 投流等）不用动，保持你原来的状态即可。

## 第二步：打开 Tidal 页面

点左侧导航的「Tidal Hi-Res」，进入设置页。页面上方有三项：

1. **HTTP/HTTPS 代理地址**：不用填，留空即可。
2. **期望音质档位**：默认 HI_RES_LOSSLESS（最高 24/192 FLAC）即可。没有 Max 订阅的账号会真实回落到你账号能播的档位，不会假标。
3. **自定义 Client ID**：不用改，保持默认。这一项是防社区凭证吊销时热替换用的，平时别动。

![Tidal 设置页](/images/tidal-3-settings.jpg)

## 第三步：生成授权链接并登录 Tidal

点蓝色按钮「1. 生成 PKCE 授权链接」，页面会出现一条黄色的授权链接。点击或复制这条链接，在浏览器里打开，用你的 Tidal 账号登录并授权。

![生成授权链接](/images/tidal-4-link.jpg)

## 第四步：复制跳转后的完整地址

登录成功后，浏览器会跳转到一个 `https://tidal.com/android/login/auth?code=...` 地址，页面显示「Page not found」——这是正常的，不用管页面内容。

![跳转页显示 Page not found 是正常的](/images/tidal-6-redirect.jpg)

把浏览器地址栏里的**完整地址**复制下来（从 https 一直到最后，一个字符都别少）。

## 第五步：粘贴回来，完成授权

回到 QMS 的 Tidal 页面，把复制的完整地址粘贴到下方输入框，点绿色按钮「2. 完成授权登录」。

![粘贴地址完成授权](/images/tidal-5-paste.jpg)

授权成功后即可同步 Tidal Mix、我的收藏与歌单，搜索曲目、专辑、歌单直接播放。

## 常见问题

- **跳转页显示 Page not found**：正常现象，要的就是地址栏里那串带 code 的地址。
- **粘贴后授权失败**：多半是地址没复制全，或者链接过期。重新点「生成 PKCE 授权链接」再走一遍，注意复制完整地址。
- **音质没到 24/192**：看你的 Tidal 订阅档位和这首歌本身有没有 Hi-Res 版本；界面显示的是实际码流，以显示为准。
- **连不上 Tidal**：确认你的网络能直达 Tidal（海外网络在路由器或旁路层面已通），QMS 里不用再填代理。

还没装 QMS？免费试用 3 天，下载和安装教程见官网首页。
