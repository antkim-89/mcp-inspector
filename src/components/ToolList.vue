<template>
  <el-col :span="8">
    <el-card class="box-card tool-list-card" shadow="never">
      <div slot="header">
        <span><i class="el-icon-set-up"></i> Available Tools</span>
      </div>
      <div v-if="tools.length === 0" class="empty-text">No tools found.</div>
      <div 
        v-for="tool in tools" 
        :key="tool.name" 
        class="tool-item" 
        :class="{active: selectedTool && selectedTool.name === tool.name}" 
        @click="$emit('select', tool)"
      >
        <div class="tool-name">{{ tool.name }}</div>
        <div class="tool-desc">{{ tool.description }}</div>
      </div>
    </el-card>
  </el-col>
</template>

<script>
export default {
  name: 'ToolList',
  props: {
    tools: {
      type: Array,
      default: () => []
    },
    selectedTool: {
      type: Object,
      default: null
    }
  }
}
</script>

<style scoped>
.tool-list-card {
  height: calc(100vh - 200px);
  overflow-y: auto;
}

.tool-item {
  padding: 15px;
  border-bottom: 1px solid #ebeef5;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.tool-item:hover {
  background-color: #f5f7fa;
}

.tool-item.active {
  background-color: #ecf5ff;
  border-left: 4px solid #409eff;
}

.tool-name {
  font-weight: bold;
  color: #409eff;
  margin-bottom: 5px;
}

.tool-desc {
  font-size: 13px;
  color: #606266;
}

.empty-text {
  text-align: center;
  color: #909399;
  margin-top: 40px;
}
</style>
