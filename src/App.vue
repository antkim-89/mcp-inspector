<template>
  <div id="app">
    <el-container class="main-container" direction="vertical">
      <StatusHeader :isConnected="isConnected" />

      <el-main>
        <el-row :gutter="20">
          <!-- 연결 설정 섹션 -->
          <ConnectionManager 
            :connection="connection" 
            :isConnected="isConnected" 
            :isConnecting="isConnecting"
            @toggle="toggleConnection"
          />

          <!-- 툴 목록 및 테스터 섹션 -->
          <ToolList 
            v-if="isConnected" 
            :tools="tools" 
            :selectedTool="selectedTool" 
            @select="selectTool"
          />

          <ToolTester 
            v-if="isConnected && selectedTool"
            :selectedTool="selectedTool"
            :testArgs="testArgs"
            :isCalling="isCalling"
            :lastResult="lastResult"
            @execute="callTool"
          />
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script>
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { SSEClientTransport } from "@modelcontextprotocol/sdk/client/sse.js";
import StatusHeader from "./components/StatusHeader.vue";
import ConnectionManager from "./components/ConnectionManager.vue";
import ToolList from "./components/ToolList.vue";
import ToolTester from "./components/ToolTester.vue";

export default {
  components: {
    StatusHeader,
    ConnectionManager,
    ToolList,
    ToolTester
  },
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
        try {
          await this.client.close();
        } catch (e) {
          console.warn('Error during disconnect:', e);
        }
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

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 6px;
}
::-webkit-scrollbar-thumb {
  background: #c0c4cc;
  border-radius: 10px;
}
</style>
