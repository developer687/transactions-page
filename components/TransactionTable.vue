<template>
  <div class="transaction-table">
    <!-- 表格头部 -->
    <div class="table-header">
      <div class="header-cell" style="width: 120px;">Date</div>
      <div class="header-cell" style="width: 300px;">From/To</div>
      <div class="header-cell" style="width: 300px;">Payment Type</div>
      <div class="header-cell" style="width: 200px;">
        <span>Status</span>
        <el-icon class="sort-icon"><Sort /></el-icon>
      </div>
      <div class="header-cell" style="width: 200px; text-align: right;">Amount</div>
    </div>
    
    <!-- 表格内容 -->
    <div v-loading="loading" class="table-body">
      <div 
        v-for="row in data" 
        :key="row.id"
        class="table-row"
        @click="$emit('row-click', row)"
      >
        <div class="table-cell" style="width: 120px;">{{ row.date }}</div>
        <div class="table-cell" style="width: 300px;">
          <div class="from-to-cell">
            <el-icon v-if="row.direction === 'out'" class="direction-icon out">
              <ArrowUp />
            </el-icon>
            <el-icon v-else class="direction-icon in">
              <ArrowDown />
            </el-icon>
            {{ row.fromTo }}
          </div>
        </div>
        <div class="table-cell" style="width: 300px;">{{ row.paymentType }}</div>
        <div class="table-cell" style="width: 200px;">
          <el-tag :type="getStatusType(row.status)" :effect="getStatusEffect(row.status)">
            {{ row.status }}
          </el-tag>
        </div>
        <div class="table-cell amount-cell" style="width: 200px; text-align: right;">
          <span :class="['amount', row.direction]">{{ row.amount }}</span>
        </div>
      </div>
    </div>
    
    <!-- 分页 -->
    <div class="table-footer">
      <span class="result-count">Over 40 Results</span>
      <el-pagination
        v-model:current-page="currentPage"
        :page-size="10"
        :total="40"
        layout="prev, pager, next"
        class="pagination"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { Sort, ArrowUp, ArrowDown } from '@element-plus/icons-vue'

defineProps({
  data: {
    type: Array,
    required: true
  },
  loading: {
    type: Boolean,
    default: false
  }
})

defineEmits(['row-click'])

const currentPage = ref(1)

const getStatusType = (status) => {
  const statusMap = {
    'Pending': 'warning',
    'Completed': 'success',
    'Processing': 'info',
    'Failed': 'danger',
    'Paid': 'success',
    'Returned': 'danger'
  }
  return statusMap[status] || ''
}

const getStatusEffect = (status) => {
  // 根据状态返回不同的效果
  if (status === 'Pending') return 'plain'
  if (status === 'Completed' || status === 'Paid') return 'plain'
  if (status === 'Failed' || status === 'Returned') return 'plain'
  return 'plain'
}
</script>

<style scoped>
.transaction-table {
  width: 100%;
}

.table-header {
  display: flex;
  padding: 12px 30px;
  background-color: transparent;
  border-bottom: 1px solid #ebedf2;
  font-size: 14px;
  color: #848a9f;
  font-weight: 400;
}

.header-cell {
  display: flex;
  align-items: center;
  gap: 8px;
}

.sort-icon {
  font-size: 18px;
  cursor: pointer;
  color: #848a9f;
}

.table-body {
  min-height: 400px;
}

.table-row {
  display: flex;
  padding: 20px 30px;
  border-bottom: 1px solid #ebedf2;
  cursor: pointer;
  transition: background-color 0.2s;
}

.table-row:hover {
  background-color: #fafafb;
}

.table-row:first-child {
  background-color: #fafafb;
}

.table-cell {
  display: flex;
  align-items: center;
  font-size: 16px;
  color: #333333;
}

.from-to-cell {
  display: flex;
  align-items: center;
  gap: 8px;
}

.direction-icon {
  font-size: 16px;
}

.direction-icon.out {
  color: #333;
  transform: rotate(180deg);
}

.direction-icon.in {
  color: #333;
}

.amount-cell {
  font-weight: 500;
}

.amount {
  font-size: 16px;
}

.amount.out {
  color: #333;
}

.amount.in {
  color: #333;
}

.table-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 30px;
  margin-top: 20px;
}

.result-count {
  font-size: 14px;
  color: #848a9f;
}

.pagination {
  display: flex;
  gap: 8px;
}

:deep(.el-tag) {
  border-radius: 4px;
  padding: 4px 12px;
  font-size: 14px;
}

:deep(.el-tag--warning) {
  background-color: #fff1d4;
  border-color: #fff1d4;
  color: #333;
}

:deep(.el-tag--success) {
  background-color: #e6f7ef;
  border-color: #e6f7ef;
  color: #333;
}

:deep(.el-tag--danger) {
  background-color: #ffebea;
  border-color: #ffebea;
  color: #333;
}

:deep(.el-tag--info) {
  background-color: #ecebfe;
  border-color: #ecebfe;
  color: #333;
}
</style>
