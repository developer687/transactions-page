<template>
  <div class="filter-bar">
    <!-- 日期选择器 -->
    <el-date-picker
      v-model="dateRange"
      type="daterange"
      range-separator="至"
      start-placeholder="Start Date"
      end-placeholder="End Date"
      format="MM/DD/YYYY"
      value-format="MM/DD/YYYY"
      class="filter-item date-picker"
      @change="handleDateChange"
    />
    
    <!-- 支付类型选择器 -->
    <el-select
      v-model="localFilters.paymentType"
      placeholder="Payment Type"
      class="filter-item"
      clearable
      @change="handleChange('paymentType', $event)"
    >
      <el-option label="Pay Bill" value="Pay Bill" />
      <el-option label="Transfer" value="Transfer" />
      <el-option label="Send Money" value="Send Money" />
      <el-option label="Withdraw" value="Withdraw" />
      <el-option label="Get Paid" value="Get Paid" />
    </el-select>
    
    <!-- 状态选择器 -->
    <el-select
      v-model="localFilters.status"
      placeholder="Status"
      class="filter-item"
      clearable
      @change="handleChange('status', $event)"
    >
      <el-option label="Pending" value="Pending" />
      <el-option label="Completed" value="Completed" />
      <el-option label="Processing" value="Processing" />
      <el-option label="Failed" value="Failed" />
      <el-option label="Paid" value="Paid" />
      <el-option label="Returned" value="Returned" />
    </el-select>
    
    <!-- 操作按钮 -->
    <div class="action-buttons">
      <el-button @click="handleClear">Clear</el-button>
      <el-button type="primary" @click="handleApply">Apply</el-button>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch } from 'vue'

const props = defineProps({
  filters: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['filter-change', 'apply', 'clear'])

const dateRange = ref([props.filters.startDate, props.filters.endDate])
const localFilters = reactive({
  paymentType: props.filters.paymentType,
  status: props.filters.status
})

const handleDateChange = (value) => {
  if (value && value.length === 2) {
    emit('filter-change', 'startDate', value[0])
    emit('filter-change', 'endDate', value[1])
  } else {
    emit('filter-change', 'startDate', '')
    emit('filter-change', 'endDate', '')
  }
}

const handleChange = (key, value) => {
  emit('filter-change', key, value)
}

const handleApply = () => {
  emit('apply')
}

const handleClear = () => {
  dateRange.value = []
  localFilters.paymentType = ''
  localFilters.status = ''
  emit('clear')
}

watch(() => props.filters, (newFilters) => {
  localFilters.paymentType = newFilters.paymentType
  localFilters.status = newFilters.status
  dateRange.value = [newFilters.startDate, newFilters.endDate]
}, { deep: true })
</script>

<style scoped>
.filter-bar {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
  align-items: center;
}

.filter-item {
  width: 375px;
}

.date-picker {
  width: 375px;
}

.action-buttons {
  display: flex;
  gap: 12px;
  margin-left: auto;
}

.action-buttons .el-button {
  width: 124px;
  height: 42px;
}
</style>
