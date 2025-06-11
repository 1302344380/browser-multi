<script setup>

import {reactive, watch} from "vue";
import {ArrowDown} from "@element-plus/icons-vue";

import {ListWorkspace, GetCurrWorkspace, AddWorkspace, LoadCurrWorkspaceConf, ChangeBrowserType, SetCurrentWorkspace, SelectPath, ListInstance, AddInstance, StartInstance} from "../../../wailsjs/go/main/HomeEvent.js";
import {LogInfo, LogWarning} from "../../../wailsjs/runtime/runtime.js";
import {ElMessage, ElMessageBox} from "element-plus";

import { execute } from "../../utils/dto.js";

const workspace = {
  data: reactive({
    list: [],
    curr: '',
    conf: {
      browserPath: '',
      browserType: ''
    }
  }),
  async showAdd() {
    ElMessageBox.prompt("请输入工作空间名称", "添加工作空间", {
      confirmButtonText: "确定",
      cancelButtonText: "取消",
    }).then(res => {
      if (!res.value) {
        ElMessage.error("请输入工作空间名称")
        return
      }
      workspace.add(res.value)
    })
  },
  async add(name) {
    LogInfo("添加工作空间: " + name)
    console.log('添加工作空间:', name)
    if (workspace.data.list.indexOf(name) >= 0) {
      ElMessage.warning("工作空间已存在")
      return
    }
    await execute(AddWorkspace, name)
    await workspace.list()
  },
  async list() {
    workspace.data.list = (await execute(ListWorkspace)) || [];
    if (workspace.data.list.length === 0) {
      ElMessageBox.alert("请先创建工作空间").finally(() => {
        workspace.showAdd()
      })
      return
    }
    const currWorkspace = await execute(GetCurrWorkspace)
    if (!currWorkspace) {
      await execute(SetCurrentWorkspace, this.data.list[0])
      await workspace.list()
      return
    }
    workspace.data.curr = currWorkspace
    await workspace.onChangeWorkspace(currWorkspace)
  },
  async loadConf() {
    const data = await execute(LoadCurrWorkspaceConf);
    console.log('当前工作空间配置: ', data)
    workspace.data.conf.browserPath = data.browserPath
    workspace.data.conf.browserType = data.browserType
  },
  async selectPath() {
    workspace.data.conf.browserPath = await execute(SelectPath, workspace.data.conf.browserPath)
  },
  async onChangeWorkspace(currWorkspace) {
    console.log('修改工作空间, 重新加载配置', currWorkspace)
    LogInfo('修改工作空间, 重新加载配置 ->' + currWorkspace)
    if (!currWorkspace) {
      return
    }
    await execute(SetCurrentWorkspace, currWorkspace)
    await workspace.loadConf()
    await instance.list()
  },
  async onChangeBrowserType(browserType) {
    if (!browserType) {
      return
    }
    await execute(ChangeBrowserType, browserType)
  },
}
workspace.list()

const instance = {
  form: reactive({
    name: ''
  }),
  data: reactive({
    list: [],
    total: 0
  }),
  async add() {
    const name = instance.form.name;
    if (!name) {
      ElMessageBox.alert('请输入名称', '提示')
      return
    }
    if (instance.data.list.indexOf(name) >= 0) {
      ElMessageBox.alert('实例名称已存在', '提示')
      return
    }
    await execute(AddInstance, name)
    instance.list()
  },
  async list() {
    const data = await execute(ListInstance);
    LogInfo(`当前实例: ${data}`)
    instance.data.list = data || []
    instance.data.total = data?.length || 0
  },
  async start(name) {
    await execute(StartInstance, name)
  }
}

</script>

<template>
<div class="main">
  <div class="workspace_conf">
    <el-descriptions column="1" border label-width="100">
      <el-descriptions-item label="工作空间">
        <div style="display: flex;">
          <el-select
              v-model="workspace.data.curr"
              @change="workspace.onChangeWorkspace"
          >
            <el-option
                v-for="(v, i) in workspace.data.list"
                :key="v"
                :label="v"
                :value="v"
            >
            </el-option>
          </el-select>
          <el-button @click="workspace.showAdd">添加</el-button>
        </div>
      </el-descriptions-item>
    </el-descriptions>
  </div>
  <div class="browser_conf">
    <el-descriptions column="1" border label-width="100">
      <el-descriptions-item label="浏览器路径">
        <el-input v-model="workspace.data.conf.browserPath" readonly>
          <template #append>
            <el-button @click="workspace.selectPath">选择</el-button>
          </template>
        </el-input>
      </el-descriptions-item>
      <el-descriptions-item label="浏览器类型">
        <el-select
          v-model="workspace.data.conf.browserType"
          @change="workspace.onChangeBrowserType"
        >
          <el-option value="chrome" label="Chrome" />
          <el-option value="firefox" label="Firefox" />
          <el-option value="edge" label="Edge" />
        </el-select>
      </el-descriptions-item>
    </el-descriptions>
  </div>
  <div class="instance_add">
    <el-descriptions column="1" border label-width="100">
      <el-descriptions-item label="实例名称">
        <el-input v-model="instance.form.name" placeholder="请输入实例名称">
          <template #append>
            <el-button @click="instance.add">添加</el-button>
          </template>
        </el-input>
      </el-descriptions-item>
    </el-descriptions>
  </div>
  <div class="instance_table">
    <el-table
      :data="instance.data.list"
      stripe
      border
    >
      <el-table-column label="实例名称">
        <template #default="{row}">
          <span>{{ row }}</span>
        </template>
      </el-table-column>
      <el-table-column label="操作" width="200">
        <template #default="{row}">
          <div style="display: flex; align-items: center">
            <el-button size="small" type="primary" @click="instance.start(row)">启动</el-button>
            <el-button size="small" type="primary" @click="handleClick(row)">删除</el-button>
            <el-dropdown style="margin-left: 0.5rem;">
              <span class="el-dropdown-link">
                更多
                <el-icon class="el-icon--right"><arrow-down /></el-icon>
              </span>
              <template #dropdown>
                <el-dropdown-item>停止</el-dropdown-item>
                <el-dropdown-item>重启</el-dropdown-item>
                <el-dropdown-item>修改</el-dropdown-item>
              </template>
            </el-dropdown>
          </div>
        </template>
      </el-table-column>
    </el-table>
  </div>
</div>
</template>

<style scoped>
.main {
  display: flex;
  flex-direction: column;
}
.workspace_conf {
  padding: 0.5rem;
}
.browser_conf {
  padding: 0.5rem;
}

.instance_add {
  padding: 0.5rem;
}
.instance_table {
  padding: 0 0.5rem;
}
</style>