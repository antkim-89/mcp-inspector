<template>
  <el-col :span="16">
    <el-card class="box-card tester-card" shadow="never">
      <div slot="header">
        <span class="tester-title"><i class="el-icon-edit"></i> Test Tool: <strong>{{ selectedTool.name }}</strong></span>
      </div>
      
      <el-form label-position="top">
        <div v-for="(prop, name) in selectedTool.inputSchema.properties" :key="name">
          <el-form-item :label="getLabel(name)">
            <el-input 
              v-if="prop.type === 'string' && !prop.enum" 
              v-model="testArgs[name]" 
              :placeholder="prop.description"
            ></el-input>
            <el-input-number 
              v-else-if="prop.type === 'number' || prop.type === 'integer'" 
              v-model="testArgs[name]"
            ></el-input-number>
            <el-select 
              v-else-if="prop.enum" 
              v-model="testArgs[name]" 
              placeholder="Select operation"
            >
              <el-option v-for="opt in prop.enum" :key="opt" :label="opt" :value="opt"></el-option>
            </el-select>
          </el-form-item>
        </div>
        <el-form-item profile="margin-top: 20px">
          <el-button 
            type="success" 
            @click="$emit('execute')" 
            :loading="isCalling" 
            icon="el-icon-video-play"
          >Execute Tool</el-button>
        </el-form-item>
      </el-form>

      <div v-if="lastResult" class="result-box">
        <div class="result-header">Result:</div>
        <pre class="result-content">{{ lastResult }}</pre>
      </div>
    </el-card>
  </el-col>
</template>

<script>
export default {
  name: 'ToolTester',
  props: {
    selectedTool: {
      type: Object,
      required: true
    },
    testArgs: {
      type: Object,
      required: true
    },
    isCalling: {
      type: Boolean,
      default: false
    },
    lastResult: {
      type: String,
      default: null
    }
  },
  methods: {
    getLabel(name) {
      const isRequired = this.selectedTool.inputSchema.required?.includes(name);
      return name + (isRequired ? ' *' : '');
    }
  }
}
</script>

<style scoped>
.tester-card {
  height: calc(100vh - 200px);
  overflow-y: auto;
}

.tester-title {
  font-size: 18px;
}

.result-box {
  margin-top: 25px;
  background-color: #282c34;
  border-radius: 8px;
  padding: 15px;
}

.result-header {
  color: #61dafb;
  font-weight: bold;
  margin-bottom: 10px;
  font-size: 14px;
}

.result-content {
  margin: 0;
  color: #abb2bf;
  font-family: 'Fira Code', 'Roboto Mono', monospace;
  font-size: 13px;
  white-space: pre-wrap;
}
</style>
