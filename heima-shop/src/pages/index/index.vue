<script setup lang="ts">
import XtxSwiper from '@/components/Home/XtxSwiper.vue'
import CategoryPanel from '@/components/Home/CategoryPanel.vue'
import HotPanel from '@/components/Home/HotPanel.vue'
import type { BannerItem, CategoryItem, HotItem } from '@/types/home'
import { onMounted, ref } from 'vue'
import { getHomeBannerAPI, getHomeCategoryAPI, getHomeHotAPI } from '@/services/home'
import type { XtxGuessInstance } from '@/types/component'
import { onLoad } from '@dcloudio/uni-app'
const bannerList = ref<BannerItem[]>([])
const categoryList = ref<CategoryItem[]>([])
const hotItemList = ref<HotItem[]>([])
const guessRef = ref<XtxGuessInstance>()
const isTriggered = ref(false)

const onScrolltolower = () => {
  guessRef.value?.getMore()
}
// 获取首页广告
const getBanner = async () => {
  const res = await getHomeBannerAPI(1)
  bannerList.value = res.result as BannerItem[]
  console.log('广告数据：', res) // 看控制台有没有数据
}
const getCategory = async () => {
  const res = await getHomeCategoryAPI()
  categoryList.value = res.result as CategoryItem[]
  console.log('分类数据', res)
}
const getHotItem = async () => {
  const res = await getHomeHotAPI()
  hotItemList.value = res.result as HotItem[]
  console.log('热门数据', res)
}
const onRefresherrefresh = async () => {
  // 开启动画
  isTriggered.value = true
  // 重置猜你喜欢组件数据
  guessRef.value?.resetData() // 加载数据
  await Promise.all([getBanner(), getCategory(), getHotItem()]) // 关闭动画
  isTriggered.value = false
}

// 页面加载时自动获取
onMounted(() => {
  getBanner()
  getCategory()
  getHotItem()
})
</script>

<template>
  <!-- 整个页面只用 一个 scroll-view！-->
  <scroll-view
    refresher-enabled
    @refresherrefresh="onRefresherrefresh"
    :refresher-triggered="isTriggered"
    class="scroll-view"
    scroll-y
    @scrolltolower="onScrolltolower"
  >
    <include src="./index.skeleton.wxml" />

    <view class="navbar">
      <!-- logo文字 -->
      <view class="logo">
        <image class="logo-image" src="@/static/images/logo.png"></image>
        <text class="logo-text">新鲜 · 亲民 · 快捷</text>
      </view>
      <!-- 搜索条 -->
      <view class="search">
        <text class="icon-search">搜索商品</text>
        <text class="icon-scan"></text>
      </view>
    </view>

    <XtxSwiper :list="bannerList"></XtxSwiper>
    <CategoryPanel :list="categoryList"></CategoryPanel>
    <HotPanel :list="hotItemList"></HotPanel>

    <!-- 猜你喜欢 放进同一个滚动区域 -->
    <XtxGuess ref="guessRef" />
  </scroll-view>
</template>

<style lang="scss">
.scroll-view {
  height: 100vh; /* 必须加 */
}
.navbar {
  background-image: url(@/static/images/navigator_bg.png);
  background-size: cover;
  position: relative;
  display: flex;
  flex-direction: column;
  padding-top: 20px;
  .logo {
    display: flex;
    align-items: center;
    height: 64rpx;
    padding-left: 30rpx;
    padding-top: 20rpx;
    .logo-image {
      width: 166rpx;
      height: 39rpx;
    }
    .logo-text {
      flex: 1;
      line-height: 28rpx;
      color: #fff;
      margin: 2rpx 0 0 20rpx;
      padding-left: 20rpx;
      border-left: 1rpx solid #fff;
      font-size: 26rpx;
    }
  }
  .search {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 10rpx 0 26rpx;
    height: 64rpx;
    margin: 16rpx 20rpx;
    color: #fff;
    font-size: 28rpx;
    border-radius: 32rpx;
    background-color: rgba(255, 255, 255, 0.5);
  }
  .icon-search {
    &::before {
      margin-right: 10rpx;
    }
  }
  .icon-scan {
    font-size: 30rpx;
    padding: 15rpx;
  }
}
</style>
