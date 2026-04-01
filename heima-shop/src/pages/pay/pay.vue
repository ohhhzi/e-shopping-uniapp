<script setup lang="ts">
import { getMemberOrderPreAPI, getMemberOrderPreNowAPI, postMemberOrderAPI } from '@/services/pay'
import { useAddressStore } from '@/stores/modules/address'
import type { OrderCreateParams, OrderPreResult } from '@/types/pay'
import { onLoad } from '@dcloudio/uni-app'
import { computed, ref } from 'vue'

const { safeAreaInsets } = uni.getSystemInfoSync()
const buyerMessage = ref('')

const deliveryList = ref([
  { type: 1, text: '时间不限 (周一至周日)' },
  { type: 2, text: '工作日送 (周一至周五)' },
  { type: 3, text: '周末配送 (周六至周日)' },
])
const activeIndex = ref(0)
const activeDelivery = computed(() => deliveryList.value[activeIndex.value])

const onChangeDelivery = (ev: any) => {
  activeIndex.value = ev.detail.value
}

const query = defineProps<{
  skuId?: string
  count?: string
}>()

const orderPre = ref<OrderPreResult>()
const getMemberOrderPreData = async () => {
  try {
    if (query.count && query.skuId) {
      const res = await getMemberOrderPreNowAPI({ count: query.count, skuId: query.skuId })
      orderPre.value = res.result
    } else {
      const res = await getMemberOrderPreAPI()
      orderPre.value = res.result
    }
  } catch (err) {
    uni.showToast({ icon: 'none', title: '加载订单失败' })
  }
}

onLoad(() => {
  getMemberOrderPreData()
})

const addressStore = useAddressStore()
const selecteAddress = computed(() => {
  return (
    addressStore.selectedAddress || orderPre.value?.userAddresses.find((v) => v.isDefault === 1)
  )
})

const onOrderSubmit = async () => {
  if (!orderPre.value) return uni.showToast({ icon: 'none', title: '订单加载中' })
  if (!selecteAddress.value?.id) return uni.showToast({ icon: 'none', title: '请选择收货地址' })

  const params: OrderCreateParams = {
    addressId: selecteAddress.value.id,
    buyerMessage: buyerMessage.value,
    deliveryTimeType: activeDelivery.value.type,
    goods: orderPre.value.goods.map((v) => ({
      count: v.count,
      skuId: v.skuId,
      id: v.id, // 补充商品ID
    })),
    payChannel: 2,
    payType: 1,
  }

  try {
    const res = await postMemberOrderAPI(params)
    uni.redirectTo({ url: `/pagesMember/detail/detail?orderId=${res.result.id}` })
  } catch (err: any) {
    uni.showToast({ icon: 'none', title: err.data?.message || '提交订单失败' })
  }
}
</script>

<template>
  <scroll-view scroll-y class="viewport">
    <navigator class="shipment" url="/pagesMember/address/address?from=order">
      <view v-if="selecteAddress">
        <view class="user">{{ selecteAddress.receiver }} {{ selecteAddress.contact }}</view>
        <view class="address">{{ selecteAddress.fullLocation }} {{ selecteAddress.address }}</view>
      </view>
      <view v-else class="empty">请选择收货地址</view>
      <text class="icon icon-right"></text>
    </navigator>

    <view class="goods" v-if="orderPre">
      <navigator
        v-for="item in orderPre.goods"
        :key="item.skuId"
        :url="`/pages/goods/goods?id=${item.id}`"
        class="item"
      >
        <image class="picture" :src="item.picture" />
        <view class="meta">
          <view class="name ellipsis">{{ item.name }}</view>
          <view class="attrs">{{ item.attrsText }}</view>
          <view class="prices">
            <view class="pay-price">¥{{ item.payPrice }}</view>
            <view class="price">¥{{ item.price }}</view>
          </view>
          <view class="count">x{{ item.count }}</view>
        </view>
      </navigator>
    </view>

    <view class="related">
      <view class="item">
        <text class="text">配送时间</text>
        <picker :range="deliveryList" range-key="text" @change="onChangeDelivery">
          <view class="picker">{{ activeDelivery.text }}</view>
        </picker>
      </view>
      <view class="item">
        <text class="text">订单备注</text>
        <input class="input" v-model="buyerMessage" placeholder="选填" />
      </view>
    </view>

    <view class="settlement" v-if="orderPre">
      <view class="item"
        ><text class="text">商品总价:</text
        ><text class="number">¥{{ orderPre.summary.totalPrice }}</text></view
      >
      <view class="item"
        ><text class="text">运费:</text
        ><text class="number">¥{{ orderPre.summary.postFee }}</text></view
      >
    </view>
  </scroll-view>

  <view class="toolbar" :style="{ paddingBottom: safeAreaInsets?.bottom + 'px' }">
    <view class="total-pay" v-if="orderPre"
      >实付：<text class="number">¥{{ orderPre.summary.totalPayPrice }}</text></view
    >
    <view class="button" :class="{ disabled: !selecteAddress }" @tap="onOrderSubmit">提交订单</view>
  </view>
</template>

<style lang="scss">
page {
  height: 100%;
  background-color: #f4f4f4;
}
.viewport {
  height: 100%;
  padding-bottom: 120rpx;
}

.shipment {
  margin: 20rpx;
  padding: 30rpx 30rpx 30rpx 84rpx;
  font-size: 26rpx;
  border-radius: 10rpx;
  background: url(https://pcapi-xiaotuxian-front-devtest.itheima.net/miniapp/images/locate.png)
    20rpx center / 50rpx no-repeat #fff;
  position: relative;

  .icon {
    font-size: 36rpx;
    color: #333;
    transform: translateY(-50%);
    position: absolute;
    top: 50%;
    right: 20rpx;
  }

  .user {
    color: #333;
    margin-bottom: 5rpx;
  }

  .address,
  .empty {
    color: #666;
  }
}

.goods {
  margin: 20rpx;
  padding: 0 20rpx;
  border-radius: 10rpx;
  background-color: #fff;

  .item {
    display: flex;
    padding: 30rpx 0;
    border-top: 1rpx solid #eee;

    &:first-child {
      border-top: none;
    }

    .picture {
      width: 170rpx;
      height: 170rpx;
      border-radius: 10rpx;
      margin-right: 20rpx;
    }

    .meta {
      flex: 1;
      position: relative;
    }

    .name {
      font-size: 26rpx;
      color: #333;
      margin-bottom: 8rpx;
    }

    .attrs {
      font-size: 24rpx;
      color: #888;
      background: #f7f7f8;
      padding: 4rpx 10rpx;
      border-radius: 4rpx;
      display: inline-block;
    }

    .prices {
      margin-top: 10rpx;
      .pay-price {
        color: #cf4444;
        font-size: 28rpx;
      }
      .price {
        font-size: 24rpx;
        color: #999;
        text-decoration: line-through;
      }
    }

    .count {
      position: absolute;
      bottom: 0;
      right: 0;
      font-size: 26rpx;
      color: #444;
    }
  }
}

.related {
  margin: 20rpx;
  padding: 0 20rpx;
  border-radius: 10rpx;
  background-color: #fff;

  .item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 80rpx;
    font-size: 26rpx;
    color: #333;
  }

  .input {
    flex: 1;
    text-align: right;
    color: #999;
  }

  .text {
    width: 125rpx;
  }

  .picker {
    color: #666;
  }
}

.settlement {
  margin: 20rpx;
  padding: 0 20rpx;
  border-radius: 10rpx;
  background-color: #fff;

  .item {
    display: flex;
    justify-content: space-between;
    height: 80rpx;
    font-size: 26rpx;
  }
}

.toolbar {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  background: #fff;
  height: 100rpx;
  padding: 0 20rpx;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1rpx solid #eee;

  .total-pay {
    font-size: 32rpx;
    color: #cf4444;
  }

  .button {
    width: 240rpx;
    height: 72rpx;
    line-height: 72rpx;
    text-align: center;
    color: #fff;
    background: #27ba9b;
    border-radius: 40rpx;
  }

  .disabled {
    opacity: 0.6;
  }
}
</style>
