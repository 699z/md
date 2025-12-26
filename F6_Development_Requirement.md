# F6 开发需求文档：数据导出模块 (Exporter)

## 一、任务概述

| 项目 | 内容 |
|------|------|
| 模块编号 | F6 |
| 模块名称 | Exporter（数据导出模块） |
| 版本号 | v1.F6 |
| 目标 | 将采集结果导出为JSON/CSV文件供下载 |
| 依赖 | F0（骨架）、F4（主页解析）、F5（粉丝采集） |
| 预计工时 | 1-2小时 |

**这是MVP的最后一个核心模块，完成后整个采集流程闭环。**

---

## 二、模块职责

### 2.1 这个模块做什么

**一句话**：把采集到的数据打包成文件，让用户下载。

**举例**：
```javascript
const exporter = new Exporter();

// 导出为JSON
exporter.exportJSON(collectedData, 'followers_pubg_mobile.json');
// 自动触发下载

// 导出为CSV
exporter.exportCSV(collectedData, 'followers_pubg_mobile.csv');
// 自动触发下载
```

### 2.2 为什么需要这个模块

1. **数据持久化**：采集的数据保存到本地文件
2. **格式标准化**：统一的输出格式，方便后续处理
3. **多格式支持**：JSON给程序用，CSV给Excel用

---

## 三、功能需求

### 3.1 核心功能

| 功能 | 描述 |
|------|------|
| 导出JSON | 将数据导出为格式化的JSON文件 |
| 导出CSV | 将数据导出为CSV文件（Excel可打开） |
| 自动命名 | 根据目标用户名和时间生成文件名 |
| 数据整理 | 添加元信息（采集时间、来源等） |
| 触发下载 | 自动弹出下载对话框 |

### 3.2 接口设计

```javascript
class Exporter {
  /**
   * 导出为JSON文件
   * @param {object} data - 要导出的数据
   * @param {string} filename - 文件名（可选，自动生成）
   * @returns {boolean} 是否成功
   */
  exportJSON(data, filename = null)
  
  /**
   * 导出为CSV文件
   * @param {object} data - 要导出的数据
   * @param {string} filename - 文件名（可选）
   * @returns {boolean} 是否成功
   */
  exportCSV(data, filename = null)
  
  /**
   * 生成完整的导出数据（添加元信息）
   * @param {object} collectResult - F5采集结果
   * @param {object} profileInfo - F4主页信息
   * @returns {object} 完整导出数据
   */
  prepareExportData(collectResult, profileInfo)
  
  /**
   * 生成文件名
   * @param {string} username - 目标用户名
   * @param {string} type - 文件类型 'json' | 'csv'
   * @returns {string} 文件名
   */
  generateFilename(username, type)
  
  /**
   * 下载文件
   * @param {string} content - 文件内容
   * @param {string} filename - 文件名
   * @param {string} mimeType - MIME类型
   */
  downloadFile(content, filename, mimeType)
}
```

---

## 四、数据格式

### 4.1 完整导出数据结构（JSON）

```javascript
{
  // 元信息
  "_meta": {
    "version": "1.0.0",
    "exportedAt": "2024-01-15T10:35:00Z",
    "source": "Instagram Follower Collector",
    "sourceVersion": "v1.F6"
  },
  
  // 目标用户信息
  "target": {
    "username": "pubg_mobile",
    "fullName": "PUBG MOBILE",
    "bio": "The official PUBG MOBILE account...",
    "followersCount": 12345678,
    "followingCount": 123,
    "postsCount": 456,
    "avatarUrl": "https://...",
    "isVerified": true,
    "isPrivate": false
  },
  
  // 采集统计
  "stats": {
    "requestedCount": 500,
    "collectedCount": 500,
    "startTime": "2024-01-15T10:30:00Z",
    "endTime": "2024-01-15T10:35:00Z",
    "duration": 300,
    "stopReason": "target_reached"
  },
  
  // 粉丝列表
  "followers": [
    {
      "username": "gamer_001",
      "fullName": "Pro Gamer",
      "avatarUrl": "https://...",
      "isVerified": false,
      "hasStory": true
    },
    {
      "username": "gamer_002",
      "fullName": "Another Gamer",
      "avatarUrl": "https://...",
      "isVerified": false,
      "hasStory": false
    }
    // ... 更多粉丝
  ]
}
```

### 4.2 CSV格式

```csv
username,fullName,avatarUrl,isVerified,hasStory
gamer_001,Pro Gamer,https://...,false,true
gamer_002,Another Gamer,https://...,false,false
...
```

**CSV只导出粉丝列表**，元信息在文件名中体现。

---

## 五、实现要点

### 5.1 导出JSON

```javascript
exportJSON(data, filename = null) {
  console.log('[IG采集器] 正在导出JSON文件');
  
  try {
    // 格式化JSON（缩进2空格，便于阅读）
    const jsonContent = JSON.stringify(data, null, 2);
    
    // 生成文件名
    const finalFilename = filename || this.generateFilename(data.target?.username, 'json');
    
    // 触发下载
    this.downloadFile(jsonContent, finalFilename, 'application/json');
    
    console.log(`[IG采集器] JSON导出成功: ${finalFilename}`);
    return true;
    
  } catch (error) {
    console.error('[IG采集器] JSON导出失败:', error);
    return false;
  }
}
```

### 5.2 导出CSV

```javascript
exportCSV(data, filename = null) {
  console.log('[IG采集器] 正在导出CSV文件');
  
  try {
    const followers = data.followers || [];
    
    if (followers.length === 0) {
      console.warn('[IG采集器] 没有数据可导出');
      return false;
    }
    
    // CSV头部
    const headers = ['username', 'fullName', 'avatarUrl', 'isVerified', 'hasStory'];
    
    // 构建CSV内容
    const rows = [headers.join(',')];
    
    for (const follower of followers) {
      const row = headers.map(header => {
        let value = follower[header];
        
        // 处理特殊字符
        if (value === null || value === undefined) {
          return '';
        }
        
        // 字符串需要处理逗号和引号
        if (typeof value === 'string') {
          // 如果包含逗号、引号或换行，用引号包裹
          if (value.includes(',') || value.includes('"') || value.includes('\n')) {
            value = '"' + value.replace(/"/g, '""') + '"';
          }
        }
        
        return value;
      });
      
      rows.push(row.join(','));
    }
    
    const csvContent = rows.join('\n');
    
    // 添加BOM以支持Excel正确识别UTF-8
    const bom = '\uFEFF';
    const csvWithBom = bom + csvContent;
    
    // 生成文件名
    const finalFilename = filename || this.generateFilename(data.target?.username, 'csv');
    
    // 触发下载
    this.downloadFile(csvWithBom, finalFilename, 'text/csv;charset=utf-8');
    
    console.log(`[IG采集器] CSV导出成功: ${finalFilename}`);
    return true;
    
  } catch (error) {
    console.error('[IG采集器] CSV导出失败:', error);
    return false;
  }
}
```

### 5.3 准备导出数据

```javascript
prepareExportData(collectResult, profileInfo = null) {
  const exportData = {
    _meta: {
      version: '1.0.0',
      exportedAt: new Date().toISOString(),
      source: 'Instagram Follower Collector',
      sourceVersion: 'v1.F6'
    },
    target: null,
    stats: {
      requestedCount: collectResult.requestedCount || 0,
      collectedCount: collectResult.collectedCount || 0,
      startTime: collectResult.startTime || null,
      endTime: collectResult.endTime || null,
      duration: collectResult.duration || 0,
      stopReason: collectResult.stopReason || 'unknown'
    },
    followers: collectResult.followers || []
  };
  
  // 添加目标用户信息
  if (profileInfo) {
    exportData.target = {
      username: profileInfo.username,
      fullName: profileInfo.fullName,
      bio: profileInfo.bio,
      followersCount: profileInfo.followersCount,
      followingCount: profileInfo.followingCount,
      postsCount: profileInfo.postsCount,
      avatarUrl: profileInfo.avatarUrl,
      isVerified: profileInfo.isVerified,
      isPrivate: profileInfo.isPrivate
    };
  } else if (collectResult.target) {
    // 如果没有profileInfo，尝试从collectResult获取
    exportData.target = collectResult.target;
  }
  
  return exportData;
}
```

### 5.4 生成文件名

```javascript
generateFilename(username, type) {
  const now = new Date();
  
  // 格式化日期：YYYYMMDD_HHMMSS
  const dateStr = now.getFullYear().toString() +
    String(now.getMonth() + 1).padStart(2, '0') +
    String(now.getDate()).padStart(2, '0') + '_' +
    String(now.getHours()).padStart(2, '0') +
    String(now.getMinutes()).padStart(2, '0') +
    String(now.getSeconds()).padStart(2, '0');
  
  // 用户名，如果没有则用unknown
  const user = username || 'unknown';
  
  // 文件名格式：followers_用户名_日期时间.扩展名
  return `followers_${user}_${dateStr}.${type}`;
}
```

### 5.5 触发下载

```javascript
downloadFile(content, filename, mimeType) {
  // 创建Blob
  const blob = new Blob([content], { type: mimeType });
  
  // 创建下载链接
  const url = URL.createObjectURL(blob);
  
  // 创建临时a标签触发下载
  const link = document.createElement('a');
  link.href = url;
  link.download = filename;
  
  // 添加到页面、点击、移除
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  
  // 释放URL对象
  setTimeout(() => {
    URL.revokeObjectURL(url);
  }, 100);
}
```

### 5.6 Chrome Extension下载API（备选）

```javascript
/**
 * 使用Chrome Downloads API下载（需要downloads权限）
 * 这个方法更可靠，支持选择保存位置
 */
async downloadWithChromeAPI(content, filename, mimeType) {
  try {
    const blob = new Blob([content], { type: mimeType });
    const url = URL.createObjectURL(blob);
    
    // 使用Chrome下载API
    const downloadId = await chrome.downloads.download({
      url: url,
      filename: filename,
      saveAs: true  // 弹出保存对话框
    });
    
    console.log(`[IG采集器] 下载已开始，ID: ${downloadId}`);
    
    // 监听下载完成
    chrome.downloads.onChanged.addListener(function listener(delta) {
      if (delta.id === downloadId && delta.state?.current === 'complete') {
        console.log(`[IG采集器] 下载完成: ${filename}`);
        URL.revokeObjectURL(url);
        chrome.downloads.onChanged.removeListener(listener);
      }
    });
    
    return true;
    
  } catch (error) {
    console.error('[IG采集器] Chrome下载API失败:', error);
    // 回退到普通下载
    this.downloadFile(content, filename, mimeType);
    return true;
  }
}
```

---

## 六、与前序模块集成

### 6.1 文件位置

```
instagram-follower-collector/
├── core/
│   ├── element-finder.js     # F1
│   ├── behavior-simulator.js # F2
│   ├── navigator.js          # F3
│   ├── profile-parser.js     # F4
│   ├── follower-collector.js # F5
│   └── exporter.js           # 本模块
```

### 6.2 在content-script.js中使用

```javascript
// content/content-script.js

let exporter = null;

async function init() {
  // F1-F5 初始化...
  
  // F6: 数据导出
  exporter = new Exporter();
  
  console.log('[IG采集器] 所有模块初始化完成');
}

// 完整采集流程
async function handleFullCollect(data) {
  const { username, count, exportFormat } = data;
  
  // 1. 解析主页信息（F4）
  const profileInfo = await profileParser.parse();
  
  // 2. 采集粉丝（F5）
  const collectResult = await followerCollector.collect(count, (current, total) => {
    chrome.runtime.sendMessage({ type: 'PROGRESS', current, total });
  });
  
  // 3. 准备导出数据
  const exportData = exporter.prepareExportData(collectResult, profileInfo);
  
  // 4. 导出文件
  if (exportFormat === 'csv') {
    exporter.exportCSV(exportData);
  } else {
    exporter.exportJSON(exportData);
  }
  
  // 5. 通知完成
  chrome.runtime.sendMessage({
    type: 'COMPLETE',
    data: {
      success: collectResult.success,
      collectedCount: collectResult.collectedCount,
      filename: exporter.generateFilename(profileInfo.username, exportFormat || 'json')
    }
  });
}
```

### 6.3 在popup.js中调用

```javascript
// popup/popup.js

// 下载按钮点击
document.getElementById('downloadBtn').addEventListener('click', async () => {
  const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
  
  // 获取导出格式
  const format = document.getElementById('formatSelect').value; // 'json' or 'csv'
  
  chrome.tabs.sendMessage(tab.id, {
    action: 'EXPORT_DATA',
    data: { format }
  });
});
```

---

## 七、输出要求

### 7.1 需要输出的文件

1. **core/exporter.js** - 完整实现的Exporter类
2. **content/content-script.js** - 集成Exporter，完整采集流程

### 7.2 打包格式

输出zip文件，命名：`instagram-collector-v1.F6.zip`

```
instagram-collector-v1.F6.zip
├── core/
│   └── exporter.js
└── content/
    └── content-script.js（更新版）
```

---

## 八、验收标准

| 序号 | 验收项 | 通过条件 |
|------|--------|----------|
| 1 | 类存在 | Exporter类可正常实例化 |
| 2 | JSON导出 | exportJSON()能触发下载 |
| 3 | CSV导出 | exportCSV()能触发下载 |
| 4 | 文件名正确 | 包含用户名和时间戳 |
| 5 | JSON格式正确 | 文件能被解析，结构完整 |
| 6 | CSV格式正确 | Excel能正确打开，中文不乱码 |
| 7 | 元信息完整 | _meta和stats字段存在 |
| 8 | 中文日志 | 控制台日志是中文 |

---

## 九、给Michael的验收指引

### 9.1 这个版本能做什么（真功能）

| 功能 | 真/假 | 说明 |
|------|-------|------|
| 导出JSON | ✅ 真 | 格式化JSON文件下载 |
| 导出CSV | ✅ 真 | Excel可打开，中文正常 |
| 自动文件名 | ✅ 真 | followers_用户名_时间.json |
| 完整数据 | ✅ 真 | 包含目标信息+采集统计+粉丝列表 |

### 9.2 这个版本完成后

**MVP基本完成！** 可以：
1. 打开用户主页
2. 采集粉丝列表
3. 导出文件下载

只差F7（UI整合）就是完整产品了。

### 9.3 测试重点

**测试场景1：导出JSON**

1. 先采集一些粉丝：
```javascript
const collectResult = await followerCollector.collect(20);
const profileInfo = await profileParser.parse();
```

2. 导出JSON：
```javascript
const exportData = exporter.prepareExportData(collectResult, profileInfo);
exporter.exportJSON(exportData);
```

**期望结果**：
- 浏览器弹出下载
- 文件名类似：`followers_instagram_20240115_103500.json`
- 打开文件，JSON格式正确

---

**测试场景2：检查JSON内容**

下载的JSON文件应该包含：
```javascript
// 用文本编辑器或JSON查看器打开
{
  "_meta": { ... },        // ✅ 有元信息
  "target": { ... },       // ✅ 有目标用户信息
  "stats": { ... },        // ✅ 有采集统计
  "followers": [ ... ]     // ✅ 有粉丝列表
}
```

---

**测试场景3：导出CSV**

```javascript
const exportData = exporter.prepareExportData(collectResult, profileInfo);
exporter.exportCSV(exportData);
```

**期望结果**：
- 浏览器弹出下载
- 文件名类似：`followers_instagram_20240115_103500.csv`

---

**测试场景4：用Excel打开CSV**

1. 下载CSV文件
2. 用Excel打开

**期望结果**：
- 第一行是表头：username, fullName, avatarUrl, isVerified, hasStory
- 数据正确显示
- 中文不乱码（如果有中文fullName）

---

**测试场景5：测试文件名生成**

```javascript
const filename1 = exporter.generateFilename('pubg_mobile', 'json');
console.log(filename1);
// 期望：followers_pubg_mobile_20240115_103500.json

const filename2 = exporter.generateFilename(null, 'csv');
console.log(filename2);
// 期望：followers_unknown_20240115_103500.csv
```

---

**测试场景6：完整流程测试**

```javascript
// 一键完成：解析 → 采集 → 导出
async function fullTest() {
  // 1. 解析主页
  const profile = await profileParser.parse();
  console.log('目标:', profile.username, '粉丝:', profile.followersCount);
  
  // 2. 采集50个粉丝
  const result = await followerCollector.collect(50, (c, t) => {
    console.log(`进度: ${c}/${t}`);
  });
  console.log('采集完成:', result.collectedCount);
  
  // 3. 导出
  const exportData = exporter.prepareExportData(result, profile);
  exporter.exportJSON(exportData);
  
  console.log('导出完成！');
}

fullTest();
```

### 9.4 通过标准

- ✅ JSON文件能下载
- ✅ CSV文件能下载
- ✅ 文件名包含用户名和时间
- ✅ JSON结构完整（_meta/target/stats/followers）
- ✅ CSV能被Excel正确打开
- ✅ 中文不乱码
- ✅ 中文日志
- ✅ 无报错

### 9.5 常见问题

| 问题 | 可能原因 | 解决方法 |
|------|----------|----------|
| 下载没反应 | 弹窗被拦截 | 检查浏览器设置 |
| JSON格式错误 | stringify失败 | 检查数据中是否有循环引用 |
| CSV乱码 | 没加BOM | 确保添加了UTF-8 BOM |
| 文件名乱码 | 特殊字符 | 文件名只用英文和数字 |

---

## 十、界面要求

### 10.1 中文日志

- `[IG采集器] 正在导出JSON文件`
- `[IG采集器] JSON导出成功: xxx.json`
- `[IG采集器] JSON导出失败: xxx`
- `[IG采集器] 正在导出CSV文件`
- `[IG采集器] CSV导出成功: xxx.csv`
- `[IG采集器] 没有数据可导出`
- `[IG采集器] 下载已开始`
- `[IG采集器] 下载完成`

### 10.2 版本号

- zip命名：`instagram-collector-v1.F6.zip`
- manifest.json版本：`0.1.6`
- 代码版本常量：`VERSION = 'v1.F6'`
