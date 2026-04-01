<script setup lang="ts">
import { useGuessList } from '@/composables'
import {
  getMemberOrderByIdAPI,
  getMemberOrderConsignmentByIdAPI,
  getMemberOrderPreAPI,
  getMemberOrderPreNowAPI,
  getMemberOrderRepurchaseByIdAPI,
  getPayMockAPI,
  getPayWxPayMiniPayAPI,
  putMemberOrderReceiptByIdAPI,
  getMemberOrderCancelByIdAPI,
  deleteMemberOrderAPI,
  getMemberOrderLogisticsByIdAPI,
} from '@/services/pay'
import { OrderState, orderStateList } from '@/services/constants'
import type { OrderPreResult, OrderResult, OrderLogisticResult } from '@/types/pay'
import { onLoad, onReady } from '@dcloudio/uni-app'
import { ref } from 'vue'

const query = defineProps<{
  skuId?: string
  count?: string
  orderId?: string
}>()

const { safeAreaInsets } = uni.getSystemInfoSync()
const { guessRef, onScrolltolower } = useGuessList()

const popup = ref<UniHelper.UniPopupInstance>()
const reasonList = ref([
  '商品无货',
  '不想要了',
  '商品信息填错了',
  '地址信息填写错误',
  '商品降价',
  '其它',
])
const reason = ref('')

const order = ref<OrderResult>()
const orderPre = ref<OrderPreResult>()
const logistics = ref<OrderLogisticResult>()

const pages = getCurrentPages()
const pageInstance = pages.at(-1) as any

const isDev = import.meta.env.DEV

onReady(() => {
  pageInstance.animate(
    '.navbar',
    [{ backgroundColor: 'transparent' }, { backgroundColor: '#f8f8f8' }],
    1000,
    {
      scrollSource: '#scroller',
      startScrollOffset: 0,
      endScrollOffset: 50,
      timeRange: 1000,
    },
  )
  pageInstance.animate('.navbar .title', [{ color: 'transparent' }, { color: '#000' }], 1000, {
    scrollSource: '#scroller',
    timeRange: 1000,
    startScrollOffset: 0,
    endScrollOffset: 50,
  })
  pageInstance.animate('.navbar .back', [{ color: '#fff' }, { color: '#000' }], 1000, {
    scrollSource: '#scroller',
    timeRange: 1000,
    startScrollOffset: 0,
    endScrollOffset: 50,
  })
})

const getMemberOrderByIdData = async () => {
  if (!query.orderId) {
    uni.showToast({ icon: 'none', title: '订单ID不存在' })
    return
  }
  const res = await getMemberOrderByIdAPI(query.orderId)
  order.value = res.result
}

const getLogistics = async () => {
  if (!query.orderId) return
  const res = await getMemberOrderLogisticsByIdAPI(query.orderId)
  logistics.value = res.result
}

const getMemberOrderPreData = async () => {
  if (query.count && query.skuId) {
    const res = await getMemberOrderPreNowAPI({
      count: query.count,
      skuId: query.skuId,
    })
    orderPre.value = res.result
  } else if (query.orderId) {
    const res = await getMemberOrderRepurchaseByIdAPI(query.orderId)
    orderPre.value = res.result
  } else {
    const res = await getMemberOrderPreAPI()
    orderPre.value = res.result
  }
}

const onTimeup = () => {
  order.value!.orderState = OrderState.YiQuXiao
}

const onOrderPay = async () => {
  if (!query.orderId) return
  try {
    if (isDev) {
      await getPayMockAPI({ orderId: query.orderId })
    } else {
      const res = await getPayWxPayMiniPayAPI({ orderId: query.orderId })
      await wx.requestPayment(res.result)
    }
    uni.redirectTo({ url: `/pagesMember/payment/payment?id=${query.orderId}` })
  } catch (err) {
    uni.showToast({ icon: 'none', title: '支付失败' })
  }
}

const onOrderSend = async () => {
  if (!isDev || !query.orderId) return
  await getMemberOrderConsignmentByIdAPI(query.orderId)
  uni.showToast({ icon: 'success', title: '模拟发货完成' })
  order.value!.orderState = OrderState.DaiShouHuo
}

const onOrderConfirm = () => {
  uni.showModal({
    content: '为保障您的权益，请收到货并确认无误后，再确认收货',
    success: async (success) => {
      if (!success.confirm || !query.orderId) return
      const res = await putMemberOrderReceiptByIdAPI(query.orderId)
      order.value = res.result
      uni.showToast({ title: '确认收货成功' })
    },
  })
}

const onOrderCancel = async () => {
  if (!reason.value) {
    uni.showToast({ icon: 'none', title: '请选择取消原因' })
    return
  }
  if (!query.orderId) return
  try {
    const res = await getMemberOrderCancelByIdAPI(query.orderId, { cancelReason: reason.value })
    order.value = res.result
    popup.value?.close?.()
    uni.showToast({ icon: 'success', title: '取消成功' })
  } catch (err) {
    uni.showToast({ icon: 'error', title: '取消失败' })
  }
}

const onOrderDelete = () => {
  uni.showModal({
    content: '确定要删除该订单吗？删除后无法恢复',
    success: async (success) => {
      if (!success.confirm || !query.orderId) return
      await deleteMemberOrderAPI({ ids: [query.orderId] })
      uni.showToast({ icon: 'success', title: '删除成功' })
      uni.navigateBack()
    },
  })
}

const onCopy = (id: string) => {
  uni.setClipboardData({ data: id })
}

onLoad(async () => {
  await getMemberOrderByIdData()
  getMemberOrderPreData()
  await getLogistics()
})
</script>

<template>
  <view class="navbar" :style="{ paddingTop: safeAreaInsets?.top + 'px' }">
    <view class="wrap">
      <navigator
        v-if="pages.length > 1"
        open-type="navigateBack"
        class="back icon-left"
      ></navigator>
      <navigator v-else url="/pages/index/index" open-type="switchTab" class="back icon-home">
      </navigator>
      <view class="title">订单详情</view>
    </view>
  </view>

  <scroll-view
    scroll-y
    class="viewport"
    id="scroller"
    @scrolltolower="onScrolltolower"
    enable-back-to-top
  >
    <template v-if="order">
      <view class="overview" :style="{ paddingTop: safeAreaInsets!.top + 20 + 'px' }">
        <template v-if="order.orderState === OrderState.DaiFuKuan">
          <view class="status icon-clock">等待付款</view>
          <view class="tips">
            <text class="money">应付金额: ¥ {{ order.payMoney }}</text>
            <text class="time">支付剩余</text>
            <uni-countdown
              :second="order.countdown"
              color="#fff"
              splitor-color="#fff"
              :show-day="false"
              :show-colon="false"
              @timeup="onTimeup"
            />
          </view>
          <view class="button" @tap="onOrderPay">去支付</view>
        </template>
        <template v-else>
          <view class="status"> {{ orderStateList[order.orderState]?.text || '未知状态' }}</view>
          <view class="button-group">
            <navigator class="button" :url="`/pages/pay/pay?orderId=${query.orderId}`">
              再次购买
            </navigator>
            <view
              v-if="isDev && order.orderState == OrderState.DaiFaHuo"
              @tap="onOrderSend"
              class="button"
            >
              模拟发货
            </view>
          </view>
        </template>
      </view>

      <view class="shipment">
        <view v-for="item in logistics?.list" :key="item.id" class="item">
          <view class="message">{{ item.text }}</view>
          <view class="date">{{ item.time }}</view>
        </view>
        <view class="locate">
          <view class="user">{{ order.receiverContact }} {{ order.receiverMobile }}</view>
          <view class="address">{{ order.receiverAddress }}</view>
        </view>
      </view>

      <view class="goods">
        <view class="item">
          <navigator
            class="navigator"
            v-for="item in order.skus"
            :key="item.id"
            :url="`/pages/goods/goods?id=${item.spuId}`"
          >
            <image class="cover" :src="item.image"></image>
            <view class="meta">
              <view class="name ellipsis">{{ item.name }}</view>
              <view class="type">{{ item.attrsText }}</view>
              <view class="price">
                <view class="actual">
                  <text class="symbol">¥</text>
                  <text>{{ item.curPrice }}</text>
                </view>
              </view>
              <view class="quantity">x{{ item.quantity }}</view>
            </view>
          </navigator>
          <view class="action" v-if="order.orderState === OrderState.DaiPingJia">
            <view class="button primary">申请售后</view>
            <navigator :url="`/pages/evaluate/evaluate?orderId=${query.orderId}`" class="button">
              去评价
            </navigator>
          </view>
        </view>
        <view class="total">
          <view class="row">
            <view class="text">商品总价: </view>
            <view class="symbol">{{ order.totalMoney }}</view>
          </view>
          <view class="row">
            <view class="text">运费: </view>
            <view class="symbol">{{ order.postFee }}</view>
          </view>
          <view class="row">
            <view class="text">应付金额: </view>
            <view class="symbol primary">{{ order.payMoney }}</view>
          </view>
        </view>
      </view>

      <view class="detail">
        <view class="title">订单信息</view>
        <view class="row">
          <view class="item">
            订单编号: {{ order.id }}
            <text class="copy" @tap="onCopy(order.id)">复制</text>
          </view>
          <view class="item">下单时间: {{ order.createTime }}</view>
        </view>
      </view>

      <XtxGuess ref="guessRef" />

      <view class="toolbar-height" :style="{ paddingBottom: safeAreaInsets?.bottom + 'px' }"></view>
    </template>
    <template v-else>
      <PageSkeleton />
    </template>
  </scroll-view>

  <view class="toolbar" :style="{ paddingBottom: safeAreaInsets?.bottom + 'px' }" v-if="order">
    <template v-if="order.orderState === OrderState.DaiFuKuan">
      <view class="button primary" @tap="onOrderPay"> 去支付 </view>
      <view class="button" @tap="popup?.open?.()"> 取消订单 </view>
    </template>
    <template v-else>
      <navigator
        class="button secondary"
        :url="`/pagesOrder/create/create?orderId=${query.orderId}`"
      >
        再次购买
      </navigator>
      <view
        v-if="order.orderState === OrderState.DaiShouHuo"
        @tap="onOrderConfirm"
        class="button primary"
        >确认收货
      </view>
      <view v-if="order.orderState === OrderState.DaiPingJia" class="button"> 去评价 </view>
      <view v-if="[4, 5, 6].includes(order.orderState)" @tap="onOrderDelete" class="button delete">
        删除订单
      </view>
    </template>
  </view>

  <uni-popup ref="popup" type="bottom" background-color="#fff">
    <view class="popup-root">
      <view class="title">订单取消</view>
      <view class="description">
        <view class="tips">请选择取消订单的原因：</view>
        <view class="cell" v-for="item in reasonList" :key="item" @tap="reason = item">
          <text class="text">{{ item }}</text>
          <text class="icon" :class="{ checked: item === reason }"></text>
        </view>
      </view>
      <view class="footer">
        <view class="button" @tap="popup?.close?.()">取消</view>
        <view class="button primary" @tap="onOrderCancel">确认</view>
      </view>
    </view>
  </uni-popup>
</template>

<style lang="scss">
page {
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
}

.navbar {
  width: 750rpx;
  color: #000;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 9;
  /* background-color: #f8f8f8; */
  background-color: transparent;

  .wrap {
    position: relative;

    .title {
      height: 44px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 32rpx;
      /* color: #000; */
      color: transparent;
    }

    .back {
      position: absolute;
      left: 0;
      height: 44px;
      width: 44px;
      font-size: 44rpx;
      display: flex;
      align-items: center;
      justify-content: center;
      /* color: #000; */
      color: #fff;
    }
  }
}

.viewport {
  background-color: #f7f7f8;
}

.overview {
  display: flex;
  flex-direction: column;
  align-items: center;

  line-height: 1;
  padding-bottom: 30rpx;
  color: #fff;
  background-image: url(https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/images/order_bg.png);
  background-size: cover;

  .status {
    font-size: 36rpx;
  }

  .status::before {
    margin-right: 6rpx;
    font-weight: 500;
  }

  .tips {
    margin: 30rpx 0;
    display: flex;
    font-size: 14px;
    align-items: center;

    .money {
      margin-right: 30rpx;
    }
  }

  .button-group {
    margin-top: 30rpx;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .button {
    width: 260rpx;
    height: 64rpx;
    margin: 0 10rpx;
    text-align: center;
    line-height: 64rpx;
    font-size: 28rpx;
    color: #27ba9b;
    border-radius: 68rpx;
    background-color: #fff;
  }
}

.shipment {
  line-height: 1.4;
  padding: 0 20rpx;
  margin: 20rpx 20rpx 0;
  border-radius: 10rpx;
  background-color: #fff;

  .locate,
  .item {
    min-height: 120rpx;
    padding: 30rpx 30rpx 25rpx 75rpx;
    background-size: 50rpx;
    background-repeat: no-repeat;
    background-position: 6rpx center;
  }

  .locate {
    background-image: url(https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/images/locate.png);

    .user {
      font-size: 26rpx;
      color: #444;
    }

    .address {
      font-size: 24rpx;
      color: #666;
    }
  }

  .item {
    background-image: url(https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/images/car.png);
    border-bottom: 1rpx solid #eee;
    position: relative;

    .message {
      font-size: 26rpx;
      color: #444;
    }

    .date {
      font-size: 24rpx;
      color: #666;
    }
  }
}

.goods {
  margin: 20rpx 20rpx 0;
  padding: 0 20rpx;
  border-radius: 10rpx;
  background-color: #fff;

  .item {
    padding: 30rpx 0;
    border-bottom: 1rpx solid #eee;

    .navigator {
      display: flex;
      margin: 20rpx 0;
    }

    .cover {
      width: 170rpx;
      height: 170rpx;
      border-radius: 10rpx;
      margin-right: 20rpx;
    }

    .meta {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      position: relative;
    }

    .name {
      height: 80rpx;
      font-size: 26rpx;
      color: #444;
    }

    .type {
      line-height: 1.8;
      padding: 0 15rpx;
      margin-top: 6rpx;
      font-size: 24rpx;
      align-self: flex-start;
      border-radius: 4rpx;
      color: #888;
      background-color: #f7f7f8;
    }

    .price {
      display: flex;
      margin-top: 6rpx;
      font-size: 24rpx;
    }

    .symbol {
      font-size: 20rpx;
    }

    .original {
      color: #999;
      text-decoration: line-through;
    }

    .actual {
      margin-left: 10rpx;
      color: #444;
    }

    .text {
      font-size: 22rpx;
    }

    .quantity {
      position: absolute;
      bottom: 0;
      right: 0;
      font-size: 24rpx;
      color: #444;
    }

    .action {
      display: flex;
      flex-direction: row-reverse;
      justify-content: flex-start;
      padding: 30rpx 0 0;

      .button {
        width: 200rpx;
        height: 60rpx;
        text-align: center;
        justify-content: center;
        line-height: 60rpx;
        margin-left: 20rpx;
        border-radius: 60rpx;
        border: 1rpx solid #ccc;
        font-size: 26rpx;
        color: #444;
      }

      .primary {
        color: #27ba9b;
        border-color: #27ba9b;
      }
    }
  }

  .total {
    line-height: 1;
    font-size: 26rpx;
    padding: 20rpx 0;
    color: #666;

    .row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10rpx 0;
    }

    .symbol::before {
      content: '¥';
      font-size: 80%;
      margin-right: 3rpx;
    }

    .primary {
      color: #cf4444;
      font-size: 36rpx;
    }
  }
}

.detail {
  line-height: 1;
  padding: 30rpx 20rpx 0;
  margin: 20rpx 20rpx 0;
  font-size: 26rpx;
  color: #666;
  border-radius: 10rpx;
  background-color: #fff;

  .title {
    font-size: 30rpx;
    color: #444;
  }

  .row {
    padding: 20rpx 0;

    .item {
      padding: 10rpx 0;
      display: flex;
      align-items: center;
    }

    .copy {
      border-radius: 20rpx;
      font-size: 20rpx;
      border: 1px solid #ccc;
      padding: 5rpx 10rpx;
      margin-left: 10rpx;
    }
  }
}

.toolbar-height {
  height: 100rpx;
  box-sizing: content-box;
}

.toolbar {
  position: fixed;
  left: 0;
  right: 0;
  bottom: calc(var(--window-bottom));
  z-index: 1;

  height: 100rpx;
  padding: 0 20rpx;
  display: flex;
  align-items: center;
  flex-direction: row-reverse;
  border-top: 1rpx solid #ededed;
  border-bottom: 1rpx solid #ededed;
  background-color: #fff;
  box-sizing: content-box;

  .button {
    display: flex;
    justify-content: center;
    align-items: center;

    width: 200rpx;
    height: 72rpx;
    margin-left: 15rpx;
    font-size: 26rpx;
    border-radius: 72rpx;
    border: 1rpx solid #ccc;
    color: #444;
  }

  .delete {
    order: 4;
  }

  .button {
    order: 3;
  }

  .secondary {
    order: 2;
    color: #27ba9b;
    border-color: #27ba9b;
  }

  .primary {
    order: 1;
    color: #fff;
    background-color: #27ba9b;
  }
}

.popup-root {
  padding: 30rpx 30rpx 0;
  border-radius: 10rpx 10rpx 0 0;
  overflow: hidden;

  .title {
    font-size: 30rpx;
    text-align: center;
    margin-bottom: 30rpx;
  }

  .description {
    font-size: 28rpx;
    padding: 0 20rpx;

    .tips {
      color: #444;
      margin-bottom: 12rpx;
    }

    .cell {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15rpx 0;
      color: #666;
    }

    .icon::before {
      content: '\e6cd';
      font-family: 'erabbit' !important;
      font-size: 38rpx;
      color: #999;
    }

    .icon.checked::before {
      content: '\e6cc';
      font-size: 38rpx;
      color: #27ba9b;
    }
  }

  .footer {
    display: flex;
    justify-content: space-between;
    padding: 30rpx 0 40rpx;
    font-size: 28rpx;
    color: #444;

    .button {
      flex: 1;
      height: 72rpx;
      text-align: center;
      line-height: 72rpx;
      margin: 0 20rpx;
      color: #444;
      border-radius: 72rpx;
      border: 1rpx solid #ccc;
    }

    .primary {
      color: #fff;
      background-color: #27ba9b;
      border: none;
    }
  }
}
</style>
