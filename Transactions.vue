<template>
  <div class="transactions-page">
    <!-- 侧边栏 -->
    <Sidebar />
    
    <!-- 主内容区域 -->
    <div class="main-content">
      <!-- 标题 -->
      <h1 class="page-title">Transactions</h1>
      
      <!-- 筛选器栏 -->
      <FilterBar 
        :filters="filters"
        @filter-change="handleFilterChange"
        @apply="handleApply"
        @clear="handleClear"
      />
      
      <!-- 交易列表 -->
      <div class="table-container">
        <TransactionTable 
          :data="transactionData"
          :loading="loading"
          @row-click="handleRowClick"
        />
      </div>
    </div>
    
    <!-- 右侧支付详情面板 -->
    <PaymentDetailPanel 
      v-if="selectedTransaction"
      :transaction="selectedTransaction"
      @close="selectedTransaction = null"
    />
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import Sidebar from './components/Sidebar.vue'
import FilterBar from './components/FilterBar.vue'
import TransactionTable from './components/TransactionTable.vue'
import PaymentDetailPanel from './components/PaymentDetailPanel.vue'

const loading = ref(false)
const selectedTransaction = ref(null)

const filters = reactive({
  startDate: '08/02/2022',
  endDate: '08/02/2022',
  paymentType: '',
  status: ''
})

const transactionData = ref([
  {
    id: 1,
    date: '01/29/2023',
    fromTo: 'Facebooks Ads',
    paymentType: 'Pay Bill',
    status: 'Pending',
    amount: '-$10.00',
    direction: 'out'
  },
  {
    id: 2,
    date: '01/29/2023',
    fromTo: 'Demo Inc',
    paymentType: 'Withdraw',
    status: 'Processing',
    amount: '-$10.00',
    direction: 'out'
  },
  {
    id: 3,
    date: '01/29/2023',
    fromTo: 'Amazon Inc',
    paymentType: 'Incoming',
    status: 'Returned',
    amount: '+$10.00',
    direction: 'in'
  },
  {
    id: 4,
    date: '01/29/2023',
    fromTo: 'Moden Tech Inc',
    paymentType: 'Get Paid',
    status: 'Paid',
    amount: '+$10.00',
    direction: 'in'
  },
  {
    id: 5,
    date: '01/29/2023',
    fromTo: 'Facebooks Ads',
    paymentType: 'Pay Bill',
    status: 'Failed',
    amount: '-$10.00',
    direction: 'out'
  },
  {
    id: 6,
    date: '01/29/2023',
    fromTo: 'AR Cash Account',
    paymentType: 'Transfer',
    status: 'Completed',
    amount: '-$10.00',
    direction: 'out'
  },
  {
    id: 7,
    date: '01/29/2023',
    fromTo: 'AP Cash Account',
    paymentType: 'Transfer',
    status: 'Completed',
    amount: '+$10.00',
    direction: 'in'
  },
  {
    id: 8,
    date: '01/29/2023',
    fromTo: 'USD Wallet',
    paymentType: 'Send Money',
    status: 'Completed',
    amount: '-$10.00',
    direction: 'out'
  },
  {
    id: 9,
    date: '01/29/2023',
    fromTo: 'GBP Wallet',
    paymentType: 'Send Money',
    status: 'Completed',
    amount: '+£10.00',
    direction: 'in'
  }
])

const handleFilterChange = (key, value) => {
  filters[key] = value
}

const handleApply = () => {
  loading.value = true
  // 模拟API调用
  setTimeout(() => {
    loading.value = false
  }, 500)
}

const handleClear = () => {
  filters.startDate = ''
  filters.endDate = ''
  filters.paymentType = ''
  filters.status = ''
}

const handleRowClick = (row) => {
  selectedTransaction.value = row
}
</script>

<style scoped>
.transactions-page {
  display: flex;
  min-height: 100vh;
  background-color: #f5f5f5;
}

.main-content {
  flex: 1;
  padding: 24px 30px;
  margin-left: 240px;
}

.page-title {
  font-size: 20px;
  font-weight: 600;
  color: #000;
  margin: 0 0 24px 0;
}

.table-container {
  background: white;
  border: 1px solid #ebedf2;
  border-radius: 10px;
  padding: 20px;
  margin-top: 12px;
}
</style>
