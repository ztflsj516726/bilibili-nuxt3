<template>
  <div>
    <nuxt-page :keepalive="{ max: 10 }"></nuxt-page>
  </div>
</template>
<script setup lang="ts">
useSeoMeta({
  title: "哔哩哔哩(゜-゜)つロ干杯~-bilibili",
  description: "哔哩哔哩（bilibili.com)是国内知名的视频弹幕网站，这里有及时的动漫新番，活跃的ACG氛围，有创意的Up主。大家可以在这里找到许多欢乐。",
  // 搜索关键词
  keywords: "哔哩哔哩,哔哩哔哩弹幕,哔哩哔哩动画,哔哩哔哩番剧,哔哩哔哩UP主,哔哩哔哩直播,哔哩哔哩视频,哔哩哔哩音乐,哔哩哔哩游戏,哔哩哔哩鬼畜,哔哩哔哩舞蹈,哔哩哔哩鬼畜,哔哩哔哩番剧,哔哩哔哩漫画,哔哩哔哩电影,哔哩哔哩TV,哔哩哔哩动画,哔哩哔哩UP主"
})

</script>
<style lang="scss">
// 基础样式
@import "./assets/styles/base.scss";
// 字体图标
@import "./assets/styles/iconfont.scss";

:root {
  --van-primary-color: #fb7299 !important;
}
</style>
