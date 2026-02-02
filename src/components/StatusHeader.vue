<template>
  <el-header class="custom-header">
    <div class="header-content">
      <i class="el-icon-monitor"></i>
      <span class="title">MCP Inspector</span>
      <el-tag :type="isConnected ? 'success' : 'danger'" size="small" class="conn-status">
        {{ isConnected ? 'Connected' : 'Disconnected' }}
      </el-tag>
    </div>
  </el-header>
</template>

<script>
export default {
  name: 'StatusHeader',
  props: {
    isConnected: {
      type: Boolean,
      default: false
    }
  }
}
</script>

<style scoped>
.custom-header {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  color: white;
  display: flex;
  align-items: center;
  box-shadow: 0 2px 12px 0 rgba(0,0,0,0.1);
  width: 100%;
}

.header-content {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 20px;
  font-weight: bold;
}

.conn-status {
  margin-left: 20px;
}
</style>
