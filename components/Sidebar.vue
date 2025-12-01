<template>
  <div class="sidebar">
    <!-- Logo区域 -->
    <div class="logo-section">
      <div class="logo">New Store</div>
    </div>
    
    <!-- 导航菜单 -->
    <div class="nav-menu">
      <div 
        v-for="item in menuItems" 
        :key="item.id"
        :class="['nav-item', { active: item.active }]"
        @click="handleNavClick(item)"
      >
        <el-icon v-if="item.icon" class="nav-icon">
          <component :is="item.icon" />
        </el-icon>
        <span class="nav-text">{{ item.label }}</span>
        <div v-if="item.active" class="active-indicator"></div>
      </div>
    </div>
    
    <!-- 底部操作 -->
    <div class="sidebar-footer">
      <div class="nav-item">
        <el-icon class="nav-icon"><Help /></el-icon>
        <span class="nav-text">Get Help</span>
      </div>
      <div class="nav-item">
        <el-icon class="nav-icon"><SwitchButton /></el-icon>
        <span class="nav-text">Sign out</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { 
  Menu, 
  Wallet, 
  CreditCard, 
  Money, 
  Setting,
  Help,
  SwitchButton,
  Document,
  Files
} from '@element-plus/icons-vue'

const menuItems = ref([
  { id: 1, label: 'Smartflow', icon: Menu, active: false },
  { id: 2, label: 'Dashboard', icon: Menu, active: false },
  { id: 3, label: 'Accounts', icon: Wallet, active: true },
  { id: 4, label: 'Transfer', icon: Money, active: false },
  { id: 5, label: 'Transactions', icon: Document, active: true },
  { id: 6, label: 'Statements & Documents', icon: Files, active: false },
  { id: 7, label: 'Cash Management', icon: Money, active: false },
  { id: 8, label: 'Contracts Mgt', icon: Document, active: false },
  { id: 9, label: 'AR', icon: CreditCard, active: false },
  { id: 10, label: 'AP', icon: CreditCard, active: false },
  { id: 11, label: 'Withdraw', icon: Money, active: false },
  { id: 12, label: 'Settings', icon: Setting, active: false }
])

const handleNavClick = (item) => {
  menuItems.value.forEach(i => i.active = i.id === item.id)
}
</script>

<style scoped>
.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  width: 240px;
  height: 100vh;
  background-color: #2d2e35;
  display: flex;
  flex-direction: column;
  z-index: 1000;
}

.logo-section {
  padding: 24px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.logo {
  font-size: 20px;
  font-weight: 600;
  color: white;
}

.nav-menu {
  flex: 1;
  padding: 20px 10px;
  overflow-y: auto;
}

.nav-item {
  display: flex;
  align-items: center;
  padding: 10px 12px;
  margin-bottom: 4px;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
  color: #898d98;
  font-size: 14px;
}

.nav-item:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.nav-item.active {
  background-color: rgba(255, 255, 255, 0.15);
  color: white;
}

.nav-item {
  position: relative;
}

.nav-item.active::before {
  content: '';
  position: absolute;
  left: 0;
  width: 2px;
  height: 40px;
  background-color: white;
}

.nav-icon {
  margin-right: 12px;
  font-size: 18px;
}

.nav-text {
  flex: 1;
}

.sidebar-footer {
  padding: 20px 10px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}
</style>
