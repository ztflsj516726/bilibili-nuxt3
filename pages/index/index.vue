<template>
  <AppHeader></AppHeader>
  <!-- 频道模块 -->
  <van-tabs>
    <van-tab v-for="item in chnnel" :key="item.id" :title="item.name" />
  </van-tabs>
  <!-- 视频列表 -->
  <van-list v-model:loading="loading" :finished finished-text="去bilibili app查看更多" @load="onLoad">
    <div class="video-list">
      <AppVideo v-for="item in list" :key="item.aid" :item="item"></AppVideo>
    </div>
  </van-list>

</template>

<script setup lang="ts">
import type { VideoItem } from "~/types/video"


let chnnel = ref<any>([]);
useFetch('/api/chnnel').then(res => {
  chnnel.value = res.data.value
})

let videoList = ref<VideoItem[]>([]);
useFetch('/api/video').then(res => {
  if (res.data.value) {
    videoList.value = res.data.value
    onLoad()

  }
})
const list = ref<VideoItem[]>([])
let loading = ref(false)
let finished = ref(false)

let page = 1
let pageSize = 10
const onLoad = () => {
  console.log("触底加载");
  loading.value = true
  const data = videoList.value.slice((page - 1) * pageSize, page * pageSize)
  list.value.push(...data)
  loading.value = false
  // 页码增加
  page++
  // 加载结束
  if (list.value.length >= videoList.value.length) {
    finished.value = true
  }
}


</script>

<style lang="scss">
// 公共头部


// 视频列表
.video-list {
  display: flex;
  flex-wrap: wrap;
  padding: 10px 5px;
}


</style>