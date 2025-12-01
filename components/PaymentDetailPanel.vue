<template>
  <div class="payment-detail-panel">
    <div class="panel-content">
      <!-- 头部 -->
      <div class="panel-header">
        <div class="header-actions">
          <el-icon class="close-icon" @click="$emit('close')"><Close /></el-icon>
        </div>
        <div class="amount-section">
          <div class="amount-label">To {{ transaction.fromTo }}</div>
          <div class="amount-value">{{ transaction.amount }}</div>
          <div class="amount-time">02/23/2024 11:00</div>
        </div>
        <div class="status-badge">
          <el-tag type="warning" effect="plain">{{ transaction.status }}</el-tag>
        </div>
      </div>
      
      <!-- 金额和费用 -->
      <div class="info-section">
        <div class="info-row">
          <span class="info-label">Amount</span>
          <span class="info-value">$10</span>
        </div>
        <div class="info-row">
          <span class="info-label">Fees</span>
          <span class="info-value">No Fee</span>
        </div>
      </div>
      
      <!-- 来源账户 -->
      <div class="info-section">
        <div class="info-row">
          <span class="info-label">From</span>
          <span class="info-value primary">USD Wallet</span>
        </div>
      </div>
      
      <!-- 支付详情 -->
      <div class="info-section">
        <div class="section-title">Payment Details</div>
        <div class="info-row">
          <span class="info-label">To</span>
          <span class="info-value primary">{{ transaction.fromTo }}</span>
        </div>
        <div class="info-row">
          <span class="info-label">Bill Number</span>
          <span class="info-value">100000002609</span>
        </div>
        <div class="info-row">
          <span class="info-label">Bill Date</span>
          <span class="info-value">02/23/2034</span>
        </div>
        <div class="info-row">
          <span class="info-label">Invoice Number</span>
          <span class="info-value">12312312</span>
        </div>
        <div class="info-row">
          <span class="info-label">Invoice Date</span>
          <span class="info-value">02/23/2034</span>
        </div>
        <div class="info-row">
          <span class="info-label">Payment Method</span>
          <span class="info-value">ACH</span>
        </div>
        <div class="info-row">
          <span class="info-label">Account Number</span>
          <span class="info-value">12312412</span>
        </div>
        <div class="info-row">
          <span class="info-label">Routing Number</span>
          <span class="info-value">12321421412</span>
        </div>
        <div class="info-row">
          <span class="info-label">Account Type</span>
          <span class="info-value">Checking</span>
        </div>
      </div>
      
      <!-- 费用明细 -->
      <div class="info-section">
        <div class="section-title">Expenses</div>
        <div class="info-row">
          <span class="info-label">Account</span>
          <span class="info-value">office expense</span>
        </div>
        <div class="info-row">
          <span class="info-label">Amount</span>
          <span class="info-value">$20</span>
        </div>
        <div class="info-row">
          <span class="info-label">Description</span>
          <span class="info-value">This is expense item description</span>
        </div>
      </div>
      
      <!-- 账单描述 -->
      <div class="info-section">
        <div class="section-title">Bill Description</div>
        <div class="description-text">
          This is bill descriptionThis is bill descriptionThis is bill description 
          This is bill This is bill description This is bill description 
          This is bill description
        </div>
      </div>
      
      <!-- 帮助链接 -->
      <div class="help-section">
        <div class="help-item">
          <el-icon><QuestionFilled /></el-icon>
          <span>Get Help</span>
          <el-icon class="arrow"><ArrowRight /></el-icon>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { Close, QuestionFilled, ArrowRight } from '@element-plus/icons-vue'

defineProps({
  transaction: {
    type: Object,
    required: true
  }
})

defineEmits(['close'])
</script>

<style scoped>
.payment-detail-panel {
  position: fixed;
  right: 0;
  top: 0;
  width: 628px;
  height: 100vh;
  background: white;
  box-shadow: -17px 0px 46.852px 0px rgba(41, 72, 152, 0.04);
  overflow-y: auto;
  z-index: 999;
}

.panel-content {
  padding: 40px 97px;
}

.panel-header {
  margin-bottom: 30px;
}

.header-actions {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 20px;
}

.close-icon {
  font-size: 24px;
  cursor: pointer;
  color: #5f667a;
}

.amount-section {
  margin-bottom: 20px;
}

.amount-label {
  font-size: 16px;
  color: #5f667a;
  margin-bottom: 8px;
}

.amount-value {
  font-size: 28px;
  font-weight: 600;
  color: #000;
  margin-bottom: 8px;
}

.amount-time {
  font-size: 14px;
  color: #848a9f;
}

.status-badge {
  margin-top: 16px;
}

.info-section {
  background: white;
  border: 1px solid #ebedf2;
  border-radius: 6px;
  padding: 16px;
  margin-bottom: 16px;
}

.section-title {
  font-size: 18px;
  font-weight: 500;
  color: #333;
  margin-bottom: 16px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f5f5f5;
}

.info-row:last-child {
  border-bottom: none;
}

.info-label {
  font-size: 14px;
  color: #5f667a;
  min-width: 125px;
}

.info-value {
  font-size: 16px;
  color: #333;
  text-align: right;
  flex: 1;
}

.info-value.primary {
  color: #625afa;
}

.description-text {
  font-size: 16px;
  color: #5f667a;
  line-height: 1.5;
}

.help-section {
  margin-top: 20px;
}

.help-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px;
  background: #f3f3fe;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.help-item:hover {
  background: #e8e6fe;
}

.help-item .el-icon {
  font-size: 24px;
  color: #333;
}

.help-item .arrow {
  font-size: 12px;
}

.help-item span {
  flex: 1;
  margin-left: 12px;
  font-size: 16px;
  color: #333;
}
</style>
