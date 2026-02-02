<template>
  <div id="app">
    <el-container class="main-container">
      <el-header class="custom-header">
        <div class="header-content">
          <i class="el-icon-monitor"></i>
          <span class="title">MCP Inspector</span>
          <el-tag :type="isConnected ? 'success' : 'danger'" size="small" class="conn-status">
            {{ isConnected ? 'Connected' : 'Disconnected' }}
          </el-tag>
        </div>
      </el-header>

      <el-main>
        <el-row :gutter="20">
          <!-- 연결 설정 섹션 -->
          <el-col :span="24">
            <el-card class="box-card glass-panel" shadow="hover">
              <div slot="header">
                <span><i class="el-icon-link"></i> Server Connection</span>
              </div>
              <el-form :inline="true" :model="connection" class="demo-form-inline">
                <el-form :model="connection" layout="inline">
                  <el-input v-model="connection.url" placeholder="SSE URL (e.g. http://localhost:3000/sse)" style="width: 400px;"></el-input>
                  <el-button type="primary" @click="toggleConnection" :loading="isConnecting" :icon="isConnected ? 'el-icon-close' : 'el-icon-connection'">
                    {{ isConnected ? 'Disconnect' : 'Connect' }}
                  </el-button>
                </el-form>
              </el-form>
            </el-card>
          </el-col>

          <!-- 툴 목록 및 테스터 섹션 -->
          <el-col :span="8" v-if="isConnected">
            <el-card class="box-card tool-list-card" shadow="never">
              <div slot="header">
                <span><i class="el-icon-set-up"></i> Available Tools</span>
              </div>
              <div v-if="tools.length === 0" class="empty-text">No tools found.</div>
              <div v-for="tool in tools" :key="tool.name" class="tool-item" :class="{active: selectedTool && selectedTool.name === tool.name}" @click="selectTool(tool)">
                <div class="tool-name">{{ tool.name }}</div>
                <div class="tool-desc">{{ tool.description }}</div>
              </div>
            </el-card>
          </el-col>

          <el-col :span="16" v-if="isConnected && selectedTool">
            <el-card class="box-card tester-card" shadow="never">
              <div slot="header">
                <span class="tester-title"><i class="el-icon-edit"></i> Test Tool: <strong>{{ selectedTool.name }}</strong></span>
              </div>
              
              <el-form label-position="top">
                <div v-for="(prop, name) in selectedTool.inputSchema.properties" :key="name">
                  <el-form-item :label="name + (selectedTool.inputSchema.required?.includes(name) ? ' *' : '')">
                    <el-input v-if="prop.type === 'string' && !prop.enum" v-model="testArgs[name]" :placeholder="prop.description"></el-input>
                    <el-input-number v-else-if="prop.type === 'number' || prop.type === 'integer'" v-model="testArgs[name]"></el-input-number>
                    <el-select v-else-if="prop.enum" v-model="testArgs[name]" placeholder="Select operation">
                      <el-option v-for="opt in prop.enum" :key="opt" :label="opt" :value="opt"></el-option>
                    </el-select>
                  </el-form-item>
                </div>
                <el-form-item>
                  <el-button type="success" @click="callTool" :loading="isCalling" icon="el-icon-video-play">Execute Tool</el-button>
                </el-form-item>
              </el-form>

              <div v-if="lastResult" class="result-box">
                <div class="result-header">Result:</div>
                <pre class="result-content">{{ lastResult }}</pre>
              </div>
            </el-card>
          </el-col>
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script>
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { SSEClientTransport } from "@modelcontextprotocol/sdk/client/sse.js";

export default {
  data() {
    return {
      connection: {
        url: 'http://localhost:3000/sse'
      },
      isConnected: false,
      isConnecting: false,
      isCalling: false,
      client: null,
      transport: null,
      tools: [],
      selectedTool: null,
      testArgs: {},
      lastResult: null
    };
  },
  methods: {
    async toggleConnection() {
      if (this.isConnected) {
        await this.disconnect();
      } else {
        await this.connect();
      }
    },
    async connect() {
      this.isConnecting = true;
      try {
        const url = new URL(this.connection.url);
        this.transport = new SSEClientTransport(url);
        this.client = new Client({
          name: "mcp-inspector",
          version: "1.0.0"
        }, {
          capabilities: {}
        });

        await this.client.connect(this.transport);
        this.isConnected = true;
        this.fetchTools();
        this.$message.success('Connected to MCP Server');
      } catch (error) {
        console.error(error);
        this.$message.error('Connection failed: ' + error.message);
      } finally {
        this.isConnecting = false;
      }
    },
    async disconnect() {
      if (this.client) {
        await this.client.close();
      }
      this.isConnected = false;
      this.tools = [];
      this.selectedTool = null;
      this.$message.info('Disconnected');
    },
    async fetchTools() {
      try {
        const response = await this.client.listTools();
        this.tools = response.tools;
      } catch (error) {
        this.$message.error('Failed to fetch tools: ' + error.message);
      }
    },
    selectTool(tool) {
      this.selectedTool = tool;
      this.testArgs = {};
      this.lastResult = null;
      
      // 기본값 설정 (schema 기반)
      if (tool.inputSchema.properties) {
        Object.keys(tool.inputSchema.properties).forEach(key => {
          const prop = tool.inputSchema.properties[key];
          if (prop.enum) {
            this.$set(this.testArgs, key, prop.enum[0]);
          } else if (prop.type === 'number' || prop.type === 'integer') {
            this.$set(this.testArgs, key, 0);
          } else {
            this.$set(this.testArgs, key, '');
          }
        });
      }
    },
    async callTool() {
      this.isCalling = true;
      this.lastResult = null;
      try {
        const result = await this.client.callTool({
          name: this.selectedTool.name,
          arguments: this.testArgs
        });
        this.lastResult = JSON.stringify(result, null, 2);
        this.$message.success('Tool executed successfully');
      } catch (error) {
        this.lastResult = 'Error: ' + error.message;
        this.$message.error('Tool execution failed');
      } finally {
        this.isCalling = false;
      }
    }
  }
};
</script>

<style>
body {
  margin: 0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #f0f2f5;
  color: #2c3e50;
}

.main-container {
  height: 100vh;
}

.custom-header {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  color: white;
  display: flex;
  align-items: center;
  box-shadow: 0 2px 12px 0 rgba(0,0,0,0.1);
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

.glass-panel {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,0.3);
}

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

.tester-card {
  height: calc(100vh - 200px);
  overflow-y: auto;
}

.tester-title {
  font-size: 18px;
}

.empty-text {
  text-align: center;
  color: #909399;
  margin-top: 40px;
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

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 6px;
}
::-webkit-scrollbar-thumb {
  background: #c0c4cc;
  border-radius: 10px;
}
</style>
