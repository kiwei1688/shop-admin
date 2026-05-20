<template>
  <el-form-item label="規格選項" v-loading="bodyLoading">
    <el-card 
      shadow="never" 
      class="w-full mb-2"
      v-for="(item, index) in sku_card_list"
      :key="item.id"
      v-loading="item.loading"
    >
      <!-- 規格選項 -->
      <template #header>
        <div class="flex items-center">
          <!-- input @change方法,input值有變更觸發hanhandleUpdate() -->
          <el-input
            v-model="item.newName"
            placeholder="規格名稱" 
            style="width: 200px;"
            @change="handleUpdate(item)"
          >
            <template #append>
              <el-icon
                class="cursor-pointer" 
                @click="handleChooseSku(item)"
              >
                <more/>
              </el-icon>
            </template>
          </el-input>
          <!-- 規格上移-第一個無法上移 -->
          <el-button 
            size="small"
            class="ml-auto"
            @click="sortCard('cardUp', index)"
            :disabled="index === 0"
          >
            <el-icon><Top/></el-icon>
          </el-button>
          <!-- 規格下移-最後一個無法下移 -->
          <el-button 
            size="small"
            @click="sortCard('cardDown', index)"
            :disabled="index === (sku_card_list.length -1)"
          >
            <el-icon><Bottom/></el-icon>
          </el-button>
            <!-- 刪除 -->
            <el-popconfirm 
              title="是否刪除該商品規格?"
              confirm-button-text="確認"
              cancel-button-text="取消"
              @confirm="handleDelete(item)"
            >
              <template #reference>
                <el-button size="small">
                  <el-icon><Delete/></el-icon>
                </el-button>
              </template>


            </el-popconfirm>
        </div>
      </template>
      <!-- card-body -->
       <SkuCardItem :skuCardId="item.id"/>
    </el-card>
    <el-button
      type="success"
      :loading="btnLoading"
      @click="addSkuCardEvent"
    >添加商品規格</el-button>
  </el-form-item>
  <!-- 規格選擇彈窗 -->
  <ChooseSku ref="ChooseSkuRef"/>
</template>
 
<script setup>
import { ref } from 'vue'
import ChooseSku from "@/components/ChooseSku.vue"
// 規格選項
import SkuCardItem from "./skuCardItem.vue"
import { 
  sku_card_list,
  addSkuCardEvent,
  btnLoading,
  handleUpdate,
  handleDelete,
  sortCard,
  bodyLoading,
  handleChooseSetGoodsSkusCard
} from "@/utils/useSku.js"

// 規格選擇彈窗組件dom元素
const ChooseSkuRef = ref(null)
const handleChooseSku = (item) => {
  // 開啟
  ChooseSkuRef.value.openChooseSku(async (value) => {
    // 更新選擇的--設置商品規格
    await handleChooseSetGoodsSkusCard(item.id, {
      name: value.name,
      value: value.list
    })
  })
}

</script>

<style>
.el-card__header {
  @apply !p-2 bg-gray-50;
}
</style>