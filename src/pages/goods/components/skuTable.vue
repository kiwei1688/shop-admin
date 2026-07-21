<template>
  <el-form-item label="規格設置" class="sku-table-form-item">
    <div v-loading="loading" class="sku-table-wrapper">
      <el-table
        :data="skuList"
        border
        class="sku-table"
        empty-text="暫無規格資料"
      >
        <el-table-column label="商品規格" align="center">
          <el-table-column
            v-for="(label, index) in skuLabels"
            :key="label.id ?? index"
            :label="label.name"
            align="center"
          >
            <template #default="{ row }">
              {{ getSkuValue(row, label, index) }}
            </template>
          </el-table-column>
        </el-table-column>

        <el-table-column
          v-for="column in editableColumns"
          :key="column.prop"
          :label="column.label"
          align="center"
        >
          <template #default="{ row }">
            <el-input
              v-model="row[column.prop]"
              :inputmode="column.isPrice ? 'decimal' : 'text'"
              @blur="column.isPrice && formatPrice(row, column.prop)"
            />
          </template>
        </el-table-column>
      </el-table>
    </div>
  </el-form-item>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'
import { initSkuTable } from '@/utils/useSku.js'

const loading = ref(false)
const skuLabels = ref([])
const skuList = ref([])
const editableColumns = ref([])

const columnProps = {
  銷售價: 'pprice',
  市場價: 'oprice',
  成本價: 'cprice',
  庫存: 'stock',
  體積: 'volume',
  重量: 'weight',
  編碼: 'code'
}

// 將價格數值轉換成固定小數點後兩位的字串，無效數值則回傳 0.00。
const toFixedPrice = (value) => {
  const price = Number.parseFloat(value)
  return Number.isFinite(price) ? price.toFixed(2) : '0.00'
}

// 格式化指定資料列的價格欄位，供輸入框失焦時更新顯示內容。
const formatPrice = (row, prop) => {
  row[prop] = toFixedPrice(row[prop])
}

// 批次格式化所有 SKU 資料中的銷售價、市場價與成本價。
const formatSkuPrices = (rows = []) => {
  rows.forEach((row) => {
    editableColumns.value
      .filter((column) => column.isPrice)
      .forEach((column) => formatPrice(row, column.prop))
  })
}

// 將 API 回傳的陣列、物件或 JSON 字串規格資料統一轉換成陣列。
const normalizeSpecs = (specs) => {
  if (Array.isArray(specs)) return specs

  if (typeof specs === 'string') {
    try {
      return normalizeSpecs(JSON.parse(specs))
    } catch (error) {
      console.warn('無法解析 SKU 規格資料：', specs, error)
      return []
    }
  }

  if (specs && typeof specs === 'object') {
    return Object.entries(specs).map(([name, spec]) => {
      return spec && typeof spec === 'object'
        ? { name, ...spec }
        : { name, value: spec }
    })
  }

  return []
}

// 依規格 ID 或規格名稱找出該資料列對應的規格值。
const getSkuValue = (row, label, index) => {
  const specs = normalizeSpecs(row.skus ?? row.goodsSkusCardValue)
  const matchedSpec = specs.find((spec) =>
    String(spec.goods_skus_card_id ?? spec.id ?? '') === String(label.id ?? '') ||
    spec.name === label.name
  )

  return matchedSpec?.value ?? specs[index]?.value ?? ''
}

// 初始化規格表格，並監聽 initSkuTable 回傳的表頭及表格資料變化。
const loadSkuTable = async () => {
  loading.value = true

  try {
    const result = await Promise.resolve(initSkuTable())

    watch(result.skuLabels, (labels) => {
      skuLabels.value = labels
    }, { immediate: true })

    watch(result.tableThs, (headers) => {
      editableColumns.value = headers
        .filter((header) => header.name !== '商品規格')
        .map((header) => ({
          label: header.name,
          prop: columnProps[header.name],
          isPrice: ['銷售價', '市場價', '成本價'].includes(header.name)
        }))
    }, { immediate: true })

    watch(result.sku_list, (rows) => {
      skuList.value = rows
      formatSkuPrices(rows)
    }, { immediate: true })
  } catch (error) {
    console.error('初始化規格表格失敗：', error)
  } finally {
    loading.value = false
  }
}

onMounted(loadSkuTable)
</script>

<style scoped lang="scss">
.sku-table-form-item {
  :deep(.el-form-item__content) {
    min-width: 0;
  }
}

.sku-table-wrapper {
  width: 100%;
}

.sku-table {
  width: 100%;

  :deep(.el-table__header th) {
    color: var(--el-text-color-primary);
    font-weight: 600;
    background-color: var(--el-fill-color-light);
  }

  :deep(.el-table__cell) {
    padding: 6px 0;
  }

  :deep(.el-input__wrapper) {
    padding: 1px 8px;
  }
}
</style>
