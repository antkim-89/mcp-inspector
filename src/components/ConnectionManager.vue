<template>
  <el-col :span="24">
    <el-card class="box-card glass-panel" shadow="hover">
      <div slot="header">
        <span><i class="el-icon-link"></i> Server Connection</span>
      </div>
      <el-form :inline="true" :model="connection" @submit.native.prevent>
        <el-input 
          v-model="connection.url" 
          placeholder="SSE URL (e.g. http://localhost:3000/sse)" 
          style="width: 400px; margin-right: 10px;"
          :disabled="isConnected"
        ></el-input>
        <el-button 
          type="primary" 
          @click="$emit('toggle')" 
          :loading="isConnecting" 
          :icon="isConnected ? 'el-icon-close' : 'el-icon-connection'"
        >
          {{ isConnected ? 'Disconnect' : 'Connect' }}
        </el-button>
      </el-form>
    </el-card>
  </el-col>
</template>

<script>
export default {
  name: 'ConnectionManager',
  props: {
    connection: {
      type: Object,
      required: true
    },
    isConnected: {
      type: Boolean,
      default: false
    },
    isConnecting: {
      type: Boolean,
      default: false
    }
  }
}
</script>

<style scoped>
.glass-panel {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,0.3);
  margin-bottom: 20px;
}
</style>
