# F7 开发需求文档：简易UI模块 (Popup UI)

## 一、任务概述

| 项目 | 内容 |
|------|------|
| 模块编号 | F7 |
| 模块名称 | Popup UI（简易UI模块） |
| 版本号 | v1.F7 |
| 目标 | 整合F1-F6，提供完整的用户操作界面 |
| 依赖 | F0-F6（所有前序模块） |
| 预计工时 | 3-4小时 |

**这是MVP的最后一个模块，完成后整个产品可用！**

---

## 二、模块职责

### 2.1 这个模块做什么

**一句话**：提供用户操作界面，串联整个采集流程。

**用户操作流程**：
```
1. 打开Instagram用户主页
2. 点击插件图标
3. 看到目标用户信息（自动解析）
4. 输入要采集的数量
5. 选择导出格式（JSON/CSV）
6. 点击"开始采集"
7. 看到实时进度
8. 采集完成，点击"下载结果"
```

### 2.2 界面要求

- **全中文界面**
- **简洁明了**
- **实时反馈**
- **错误提示友好**

---

## 三、功能需求

### 3.1 界面功能

| 功能 | 描述 |
|------|------|
| 状态显示 | 显示当前状态（就绪/采集中/完成/错误） |
| 目标信息 | 自动显示当前页面的用户信息 |
| 数量输入 | 输入要采集的粉丝数量 |
| 格式选择 | 选择导出格式（JSON/CSV） |
| 开始按钮 | 开始采集 |
| 停止按钮 | 中途停止采集 |
| 进度显示 | 实时显示采集进度 |
| 结果显示 | 显示采集结果统计 |
| 下载按钮 | 下载采集结果 |
| 错误提示 | 显示错误信息 |

### 3.2 状态流转

```
[就绪] → 点击开始 → [采集中] → 完成 → [已完成]
                   ↓
                点击停止 → [已停止]
                   ↓
                出错 → [错误]
```

---

## 四、界面设计

### 4.1 整体布局

```
┌─────────────────────────────────┐
│  IG粉丝采集器 v1.F7             │  ← 标题
├─────────────────────────────────┤
│  ● 就绪                         │  ← 状态指示
├─────────────────────────────────┤
│  目标用户                        │
│  ┌─────────────────────────────┐│
│  │ 👤 pubg_mobile              ││  ← 用户信息卡片
│  │ PUBG MOBILE ✓               ││
│  │ 粉丝: 12.3M | 关注: 123     ││
│  └─────────────────────────────┘│
├─────────────────────────────────┤
│  采集数量                        │
│  ┌─────────────────────────────┐│
│  │ 500                         ││  ← 数量输入
│  └─────────────────────────────┘│
│                                 │
│  导出格式                        │
│  ○ JSON  ● CSV                  │  ← 格式选择
├─────────────────────────────────┤
│  ┌─────────────────────────────┐│
│  │       开始采集               ││  ← 主按钮
│  └─────────────────────────────┘│
├─────────────────────────────────┤
│  进度: ████████░░ 80%           │  ← 进度条
│  已采集: 400 / 500              │  ← 进度文字
├─────────────────────────────────┤
│  ✓ 采集完成！                    │
│  共采集 500 个粉丝，耗时 5分钟    │  ← 结果统计
│                                 │
│  ┌─────────────────────────────┐│
│  │       下载结果               ││  ← 下载按钮
│  └─────────────────────────────┘│
├─────────────────────────────────┤
│  ⚠ 请先打开Instagram用户主页    │  ← 错误/提示
└─────────────────────────────────┘
```

### 4.2 宽度和样式

- 宽度：360px
- 风格：简洁现代，类似Instagram风格
- 颜色：主色#0095f6（Instagram蓝），成功#00c853，错误#ff1744

---

## 五、详细实现

### 5.1 popup.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>IG粉丝采集器</title>
  <link rel="stylesheet" href="popup.css">
</head>
<body>
  <div class="container">
    <!-- 标题栏 -->
    <header class="header">
      <h1>IG粉丝采集器</h1>
      <span class="version">v1.F7</span>
    </header>
    
    <!-- 状态指示 -->
    <div class="status-bar" id="statusBar">
      <span class="status-dot"></span>
      <span class="status-text">正在检测页面...</span>
    </div>
    
    <!-- 目标用户信息 -->
    <section class="section" id="targetSection" style="display: none;">
      <h2 class="section-title">目标用户</h2>
      <div class="user-card" id="userCard">
        <img class="user-avatar" id="userAvatar" src="" alt="头像">
        <div class="user-info">
          <div class="user-name">
            <span id="userName">-</span>
            <span class="verified-badge" id="verifiedBadge" style="display: none;">✓</span>
          </div>
          <div class="user-fullname" id="userFullName">-</div>
          <div class="user-stats">
            <span>粉丝: <strong id="followersCount">-</strong></span>
            <span>关注: <strong id="followingCount">-</strong></span>
            <span>帖子: <strong id="postsCount">-</strong></span>
          </div>
        </div>
      </div>
    </section>
    
    <!-- 采集设置 -->
    <section class="section" id="settingsSection" style="display: none;">
      <div class="form-group">
        <label for="collectCount">采集数量</label>
        <input type="number" id="collectCount" value="100" min="1" max="5000" placeholder="输入数量">
        <span class="input-hint">建议不超过1000，避免触发限制</span>
      </div>
      
      <div class="form-group">
        <label>导出格式</label>
        <div class="radio-group">
          <label class="radio-item">
            <input type="radio" name="exportFormat" value="json" checked>
            <span>JSON</span>
            <span class="radio-hint">适合程序处理</span>
          </label>
          <label class="radio-item">
            <input type="radio" name="exportFormat" value="csv">
            <span>CSV</span>
            <span class="radio-hint">适合Excel查看</span>
          </label>
        </div>
      </div>
    </section>
    
    <!-- 操作按钮 -->
    <section class="section" id="actionSection" style="display: none;">
      <button class="btn btn-primary" id="startBtn">
        <span class="btn-icon">▶</span>
        <span class="btn-text">开始采集</span>
      </button>
      <button class="btn btn-danger" id="stopBtn" style="display: none;">
        <span class="btn-icon">■</span>
        <span class="btn-text">停止采集</span>
      </button>
    </section>
    
    <!-- 进度显示 -->
    <section class="section" id="progressSection" style="display: none;">
      <div class="progress-header">
        <span>采集进度</span>
        <span id="progressPercent">0%</span>
      </div>
      <div class="progress-bar">
        <div class="progress-fill" id="progressFill" style="width: 0%"></div>
      </div>
      <div class="progress-detail">
        <span>已采集: <strong id="currentCount">0</strong> / <strong id="targetCount">0</strong></span>
        <span id="progressTime">耗时: 0秒</span>
      </div>
    </section>
    
    <!-- 结果显示 -->
    <section class="section result-section" id="resultSection" style="display: none;">
      <div class="result-icon" id="resultIcon">✓</div>
      <div class="result-title" id="resultTitle">采集完成！</div>
      <div class="result-stats" id="resultStats">
        共采集 <strong id="resultCount">0</strong> 个粉丝，耗时 <strong id="resultTime">0</strong>
      </div>
      <button class="btn btn-success" id="downloadBtn">
        <span class="btn-icon">↓</span>
        <span class="btn-text">下载结果</span>
      </button>
      <button class="btn btn-secondary" id="newCollectBtn">
        <span class="btn-text">重新采集</span>
      </button>
    </section>
    
    <!-- 错误/提示 -->
    <section class="section" id="messageSection" style="display: none;">
      <div class="message" id="messageBox">
        <span class="message-icon">⚠</span>
        <span class="message-text" id="messageText">提示信息</span>
      </div>
    </section>
    
    <!-- 页面不对提示 -->
    <section class="section" id="notInstagramSection" style="display: none;">
      <div class="empty-state">
        <div class="empty-icon">📷</div>
        <div class="empty-title">请先打开Instagram</div>
        <div class="empty-desc">
          请在Instagram网站上打开任意用户的主页，<br>
          然后点击此插件开始采集粉丝。
        </div>
        <a href="https://www.instagram.com" target="_blank" class="btn btn-outline">
          打开Instagram
        </a>
      </div>
    </section>
    
    <!-- 非主页提示 -->
    <section class="section" id="notProfileSection" style="display: none;">
      <div class="empty-state">
        <div class="empty-icon">👤</div>
        <div class="empty-title">请打开用户主页</div>
        <div class="empty-desc">
          当前页面不是用户主页。<br>
          请点击任意用户名进入其主页后再使用。
        </div>
      </div>
    </section>
    
    <!-- 私密账号提示 -->
    <section class="section" id="privateSection" style="display: none;">
      <div class="empty-state">
        <div class="empty-icon">🔒</div>
        <div class="empty-title">私密账号</div>
        <div class="empty-desc">
          该用户是私密账号，<br>
          无法查看其粉丝列表。
        </div>
      </div>
    </section>
    
  </div>
  
  <script src="popup.js"></script>
</body>
</html>
```

### 5.2 popup.css

```css
/* 基础样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  width: 360px;
  min-height: 200px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif;
  font-size: 14px;
  color: #262626;
  background: #fafafa;
}

.container {
  padding: 0;
}

/* 标题栏 */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  background: linear-gradient(135deg, #405DE6, #5851DB, #833AB4, #C13584, #E1306C, #FD1D1D);
  color: white;
}

.header h1 {
  font-size: 18px;
  font-weight: 600;
}

.version {
  font-size: 12px;
  opacity: 0.8;
}

/* 状态栏 */
.status-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  background: white;
  border-bottom: 1px solid #efefef;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #8e8e8e;
}

.status-bar.ready .status-dot { background: #00c853; }
.status-bar.working .status-dot { background: #ffab00; animation: pulse 1s infinite; }
.status-bar.success .status-dot { background: #00c853; }
.status-bar.error .status-dot { background: #ff1744; }

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.status-text {
  font-size: 13px;
  color: #666;
}

/* 区块 */
.section {
  padding: 16px;
  background: white;
  border-bottom: 1px solid #efefef;
}

.section-title {
  font-size: 13px;
  font-weight: 600;
  color: #8e8e8e;
  margin-bottom: 12px;
  text-transform: uppercase;
}

/* 用户卡片 */
.user-card {
  display: flex;
  gap: 12px;
  align-items: center;
}

.user-avatar {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: 2px solid #efefef;
  object-fit: cover;
}

.user-info {
  flex: 1;
}

.user-name {
  display: flex;
  align-items: center;
  gap: 4px;
  font-weight: 600;
  font-size: 15px;
}

.verified-badge {
  color: #3897f0;
  font-size: 14px;
}

.user-fullname {
  color: #8e8e8e;
  font-size: 13px;
  margin-top: 2px;
}

.user-stats {
  display: flex;
  gap: 12px;
  margin-top: 8px;
  font-size: 12px;
  color: #666;
}

.user-stats strong {
  color: #262626;
}

/* 表单 */
.form-group {
  margin-bottom: 16px;
}

.form-group:last-child {
  margin-bottom: 0;
}

.form-group label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: #262626;
  margin-bottom: 8px;
}

.form-group input[type="number"] {
  width: 100%;
  padding: 12px;
  border: 1px solid #dbdbdb;
  border-radius: 8px;
  font-size: 15px;
  outline: none;
  transition: border-color 0.2s;
}

.form-group input[type="number"]:focus {
  border-color: #0095f6;
}

.input-hint {
  display: block;
  font-size: 12px;
  color: #8e8e8e;
  margin-top: 6px;
}

/* 单选组 */
.radio-group {
  display: flex;
  gap: 12px;
}

.radio-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 12px;
  border: 1px solid #dbdbdb;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.radio-item:has(input:checked) {
  border-color: #0095f6;
  background: #f0f8ff;
}

.radio-item input {
  display: none;
}

.radio-item span:first-of-type {
  font-weight: 600;
}

.radio-hint {
  font-size: 11px;
  color: #8e8e8e;
  margin-top: 4px;
}

/* 按钮 */
.btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: #0095f6;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #0086e0;
}

.btn-danger {
  background: #ff1744;
  color: white;
}

.btn-success {
  background: #00c853;
  color: white;
}

.btn-secondary {
  background: #efefef;
  color: #262626;
  margin-top: 8px;
}

.btn-outline {
  background: transparent;
  border: 1px solid #dbdbdb;
  color: #262626;
  text-decoration: none;
}

.btn-icon {
  font-size: 12px;
}

/* 进度条 */
.progress-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-size: 13px;
  color: #666;
}

.progress-bar {
  height: 8px;
  background: #efefef;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #0095f6, #00c853);
  border-radius: 4px;
  transition: width 0.3s ease;
}

.progress-detail {
  display: flex;
  justify-content: space-between;
  margin-top: 8px;
  font-size: 12px;
  color: #8e8e8e;
}

/* 结果区 */
.result-section {
  text-align: center;
  padding: 24px 16px;
}

.result-icon {
  width: 48px;
  height: 48px;
  margin: 0 auto 12px;
  background: #e8f5e9;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  color: #00c853;
}

.result-icon.error {
  background: #ffebee;
  color: #ff1744;
}

.result-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 8px;
}

.result-stats {
  font-size: 14px;
  color: #666;
  margin-bottom: 16px;
}

/* 消息提示 */
.message {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  padding: 12px;
  border-radius: 8px;
  font-size: 13px;
}

.message.warning {
  background: #fff8e1;
  color: #f57c00;
}

.message.error {
  background: #ffebee;
  color: #d32f2f;
}

.message.info {
  background: #e3f2fd;
  color: #1976d2;
}

.message-icon {
  flex-shrink: 0;
}

/* 空状态 */
.empty-state {
  text-align: center;
  padding: 24px 16px;
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.empty-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
}

.empty-desc {
  font-size: 13px;
  color: #8e8e8e;
  line-height: 1.5;
  margin-bottom: 16px;
}
```

### 5.3 popup.js

```javascript
/**
 * IG粉丝采集器 - Popup控制器
 * 版本: v1.F7
 */

class PopupController {
  constructor() {
    this.state = {
      status: 'init',        // init, ready, working, success, error
      pageType: null,        // profile, other, notInstagram
      profile: null,         // 目标用户信息
      collectResult: null,   // 采集结果
      startTime: null        // 采集开始时间
    };
    
    this.elements = {};
    this.timerInterval = null;
    
    this.init();
  }
  
  async init() {
    // 绑定DOM元素
    this.bindElements();
    
    // 绑定事件
    this.bindEvents();
    
    // 监听来自content script的消息
    this.listenMessages();
    
    // 检测当前页面
    await this.checkCurrentPage();
  }
  
  bindElements() {
    // 状态栏
    this.elements.statusBar = document.getElementById('statusBar');
    this.elements.statusText = document.querySelector('.status-text');
    
    // 各个区块
    this.elements.targetSection = document.getElementById('targetSection');
    this.elements.settingsSection = document.getElementById('settingsSection');
    this.elements.actionSection = document.getElementById('actionSection');
    this.elements.progressSection = document.getElementById('progressSection');
    this.elements.resultSection = document.getElementById('resultSection');
    this.elements.messageSection = document.getElementById('messageSection');
    this.elements.notInstagramSection = document.getElementById('notInstagramSection');
    this.elements.notProfileSection = document.getElementById('notProfileSection');
    this.elements.privateSection = document.getElementById('privateSection');
    
    // 用户信息
    this.elements.userAvatar = document.getElementById('userAvatar');
    this.elements.userName = document.getElementById('userName');
    this.elements.userFullName = document.getElementById('userFullName');
    this.elements.verifiedBadge = document.getElementById('verifiedBadge');
    this.elements.followersCount = document.getElementById('followersCount');
    this.elements.followingCount = document.getElementById('followingCount');
    this.elements.postsCount = document.getElementById('postsCount');
    
    // 设置
    this.elements.collectCount = document.getElementById('collectCount');
    
    // 按钮
    this.elements.startBtn = document.getElementById('startBtn');
    this.elements.stopBtn = document.getElementById('stopBtn');
    this.elements.downloadBtn = document.getElementById('downloadBtn');
    this.elements.newCollectBtn = document.getElementById('newCollectBtn');
    
    // 进度
    this.elements.progressFill = document.getElementById('progressFill');
    this.elements.progressPercent = document.getElementById('progressPercent');
    this.elements.currentCount = document.getElementById('currentCount');
    this.elements.targetCount = document.getElementById('targetCount');
    this.elements.progressTime = document.getElementById('progressTime');
    
    // 结果
    this.elements.resultIcon = document.getElementById('resultIcon');
    this.elements.resultTitle = document.getElementById('resultTitle');
    this.elements.resultCount = document.getElementById('resultCount');
    this.elements.resultTime = document.getElementById('resultTime');
    
    // 消息
    this.elements.messageBox = document.getElementById('messageBox');
    this.elements.messageText = document.getElementById('messageText');
  }
  
  bindEvents() {
    // 开始按钮
    this.elements.startBtn.addEventListener('click', () => this.startCollect());
    
    // 停止按钮
    this.elements.stopBtn.addEventListener('click', () => this.stopCollect());
    
    // 下载按钮
    this.elements.downloadBtn.addEventListener('click', () => this.downloadResult());
    
    // 重新采集按钮
    this.elements.newCollectBtn.addEventListener('click', () => this.resetToReady());
  }
  
  listenMessages() {
    chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
      console.log('[Popup] 收到消息:', message);
      
      switch (message.type) {
        case 'PROGRESS':
          this.updateProgress(message.current, message.total);
          break;
          
        case 'COMPLETE':
          this.handleComplete(message.data);
          break;
          
        case 'ERROR':
          this.handleError(message.error);
          break;
          
        case 'PROFILE_INFO':
          this.updateProfileInfo(message.data);
          break;
      }
    });
  }
  
  async checkCurrentPage() {
    try {
      // 获取当前标签页
      const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
      
      if (!tab.url) {
        this.showNotInstagram();
        return;
      }
      
      // 检查是否是Instagram
      if (!tab.url.includes('instagram.com')) {
        this.showNotInstagram();
        return;
      }
      
      // 向content script请求页面信息
      try {
        const response = await chrome.tabs.sendMessage(tab.id, { action: 'GET_PAGE_INFO' });
        
        if (response) {
          this.handlePageInfo(response);
        } else {
          this.showNotProfile();
        }
      } catch (e) {
        console.error('[Popup] 通信失败:', e);
        // content script可能还没加载，等待一下重试
        setTimeout(() => this.checkCurrentPage(), 500);
      }
      
    } catch (error) {
      console.error('[Popup] 检测页面失败:', error);
      this.showError('无法检测页面状态');
    }
  }
  
  handlePageInfo(info) {
    console.log('[Popup] 页面信息:', info);
    
    this.state.pageType = info.pageType;
    
    if (info.pageType === 'profile') {
      // 是用户主页，获取用户信息
      this.requestProfileInfo();
    } else if (info.pageType === 'followers_dialog' || info.pageType === 'following_dialog') {
      // 已经打开了弹窗
      this.showMessage('info', '检测到已打开列表弹窗，请先关闭');
    } else {
      this.showNotProfile();
    }
  }
  
  async requestProfileInfo() {
    this.setStatus('init', '正在获取用户信息...');
    
    try {
      const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
      
      chrome.tabs.sendMessage(tab.id, { action: 'PARSE_PROFILE' }, (response) => {
        if (response) {
          this.updateProfileInfo(response);
        } else {
          this.showError('无法获取用户信息');
        }
      });
      
    } catch (error) {
      console.error('[Popup] 获取用户信息失败:', error);
      this.showError('获取用户信息失败');
    }
  }
  
  updateProfileInfo(profile) {
    console.log('[Popup] 用户信息:', profile);
    
    this.state.profile = profile;
    
    // 检查私密账号
    if (profile.isPrivate) {
      this.showPrivate();
      return;
    }
    
    // 更新UI
    this.elements.userAvatar.src = profile.avatarUrl || 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="12" fill="%23ddd"/></svg>';
    this.elements.userName.textContent = profile.username || '-';
    this.elements.userFullName.textContent = profile.fullName || '';
    this.elements.verifiedBadge.style.display = profile.isVerified ? 'inline' : 'none';
    this.elements.followersCount.textContent = this.formatNumber(profile.followersCount);
    this.elements.followingCount.textContent = this.formatNumber(profile.followingCount);
    this.elements.postsCount.textContent = this.formatNumber(profile.postsCount);
    
    // 显示相关区块
    this.showReady();
  }
  
  // ========== 状态切换 ==========
  
  setStatus(status, text) {
    this.state.status = status;
    
    this.elements.statusBar.className = 'status-bar ' + status;
    this.elements.statusText.textContent = text;
  }
  
  showNotInstagram() {
    this.hideAllSections();
    this.elements.notInstagramSection.style.display = 'block';
    this.setStatus('error', '不在Instagram');
  }
  
  showNotProfile() {
    this.hideAllSections();
    this.elements.notProfileSection.style.display = 'block';
    this.setStatus('error', '非用户主页');
  }
  
  showPrivate() {
    this.hideAllSections();
    this.elements.targetSection.style.display = 'block';
    this.elements.privateSection.style.display = 'block';
    this.setStatus('error', '私密账号');
  }
  
  showReady() {
    this.hideAllSections();
    this.elements.targetSection.style.display = 'block';
    this.elements.settingsSection.style.display = 'block';
    this.elements.actionSection.style.display = 'block';
    this.elements.startBtn.style.display = 'flex';
    this.elements.stopBtn.style.display = 'none';
    this.setStatus('ready', '就绪');
  }
  
  showWorking() {
    this.elements.settingsSection.style.display = 'none';
    this.elements.startBtn.style.display = 'none';
    this.elements.stopBtn.style.display = 'flex';
    this.elements.progressSection.style.display = 'block';
    this.elements.resultSection.style.display = 'none';
    this.setStatus('working', '采集中...');
  }
  
  showComplete() {
    this.elements.progressSection.style.display = 'none';
    this.elements.actionSection.style.display = 'none';
    this.elements.resultSection.style.display = 'block';
    this.setStatus('success', '已完成');
    
    // 停止计时器
    if (this.timerInterval) {
      clearInterval(this.timerInterval);
      this.timerInterval = null;
    }
  }
  
  showError(message) {
    this.elements.messageText.textContent = message;
    this.elements.messageBox.className = 'message error';
    this.elements.messageSection.style.display = 'block';
    this.setStatus('error', '出错');
  }
  
  showMessage(type, message) {
    this.elements.messageText.textContent = message;
    this.elements.messageBox.className = 'message ' + type;
    this.elements.messageSection.style.display = 'block';
  }
  
  hideAllSections() {
    this.elements.targetSection.style.display = 'none';
    this.elements.settingsSection.style.display = 'none';
    this.elements.actionSection.style.display = 'none';
    this.elements.progressSection.style.display = 'none';
    this.elements.resultSection.style.display = 'none';
    this.elements.messageSection.style.display = 'none';
    this.elements.notInstagramSection.style.display = 'none';
    this.elements.notProfileSection.style.display = 'none';
    this.elements.privateSection.style.display = 'none';
  }
  
  // ========== 采集控制 ==========
  
  async startCollect() {
    const count = parseInt(this.elements.collectCount.value, 10);
    
    // 验证输入
    if (isNaN(count) || count < 1) {
      this.showMessage('warning', '请输入有效的采集数量');
      return;
    }
    
    if (count > 5000) {
      this.showMessage('warning', '采集数量不能超过5000');
      return;
    }
    
    // 获取导出格式
    const formatRadio = document.querySelector('input[name="exportFormat"]:checked');
    const format = formatRadio ? formatRadio.value : 'json';
    
    // 更新UI
    this.showWorking();
    this.elements.targetCount.textContent = count;
    this.elements.currentCount.textContent = '0';
    this.elements.progressFill.style.width = '0%';
    this.elements.progressPercent.textContent = '0%';
    
    // 开始计时
    this.state.startTime = Date.now();
    this.timerInterval = setInterval(() => this.updateTimer(), 1000);
    
    // 发送开始指令
    try {
      const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
      
      chrome.tabs.sendMessage(tab.id, {
        action: 'START_COLLECT',
        data: {
          username: this.state.profile?.username,
          count: count,
          format: format
        }
      });
      
    } catch (error) {
      console.error('[Popup] 发送采集指令失败:', error);
      this.handleError('无法启动采集');
    }
  }
  
  async stopCollect() {
    try {
      const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
      
      chrome.tabs.sendMessage(tab.id, { action: 'STOP_COLLECT' });
      
      this.setStatus('working', '正在停止...');
      
    } catch (error) {
      console.error('[Popup] 发送停止指令失败:', error);
    }
  }
  
  updateProgress(current, total) {
    const percent = Math.round((current / total) * 100);
    
    this.elements.currentCount.textContent = current;
    this.elements.targetCount.textContent = total;
    this.elements.progressFill.style.width = percent + '%';
    this.elements.progressPercent.textContent = percent + '%';
  }
  
  updateTimer() {
    if (!this.state.startTime) return;
    
    const elapsed = Math.round((Date.now() - this.state.startTime) / 1000);
    this.elements.progressTime.textContent = '耗时: ' + this.formatDuration(elapsed);
  }
  
  handleComplete(data) {
    console.log('[Popup] 采集完成:', data);
    
    this.state.collectResult = data;
    
    // 更新结果显示
    const isSuccess = data.success !== false;
    
    this.elements.resultIcon.textContent = isSuccess ? '✓' : '⚠';
    this.elements.resultIcon.className = 'result-icon' + (isSuccess ? '' : ' error');
    this.elements.resultTitle.textContent = isSuccess ? '采集完成！' : '采集中断';
    this.elements.resultCount.textContent = data.collectedCount || 0;
    this.elements.resultTime.textContent = this.formatDuration(data.duration || 0);
    
    this.showComplete();
  }
  
  handleError(error) {
    console.error('[Popup] 采集出错:', error);
    
    // 停止计时器
    if (this.timerInterval) {
      clearInterval(this.timerInterval);
      this.timerInterval = null;
    }
    
    this.showError(typeof error === 'string' ? error : '采集过程中出错');
  }
  
  async downloadResult() {
    if (!this.state.collectResult) {
      this.showMessage('warning', '没有可下载的数据');
      return;
    }
    
    try {
      const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
      
      // 获取导出格式
      const formatRadio = document.querySelector('input[name="exportFormat"]:checked');
      const format = formatRadio ? formatRadio.value : 'json';
      
      chrome.tabs.sendMessage(tab.id, {
        action: 'EXPORT_DATA',
        data: { format }
      });
      
      this.showMessage('info', '正在准备下载...');
      
    } catch (error) {
      console.error('[Popup] 下载失败:', error);
      this.showError('下载失败');
    }
  }
  
  resetToReady() {
    this.state.collectResult = null;
    this.state.startTime = null;
    
    if (this.timerInterval) {
      clearInterval(this.timerInterval);
      this.timerInterval = null;
    }
    
    this.showReady();
  }
  
  // ========== 工具方法 ==========
  
  formatNumber(num) {
    if (num === null || num === undefined) return '-';
    
    if (num >= 1000000000) {
      return (num / 1000000000).toFixed(1) + 'B';
    }
    if (num >= 1000000) {
      return (num / 1000000).toFixed(1) + 'M';
    }
    if (num >= 1000) {
      return (num / 1000).toFixed(1) + 'K';
    }
    return num.toString();
  }
  
  formatDuration(seconds) {
    if (seconds < 60) {
      return seconds + '秒';
    }
    const minutes = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return minutes + '分' + secs + '秒';
  }
}

// 初始化
document.addEventListener('DOMContentLoaded', () => {
  new PopupController();
});
```

---

## 六、content-script.js 更新

需要更新content-script.js，支持所有Popup消息：

```javascript
// content/content-script.js

// 所有模块实例
let finder = null;
let behavior = null;
let navigator = null;
let profileParser = null;
let followerCollector = null;
let exporter = null;

// 当前采集结果（用于导出）
let currentCollectResult = null;
let currentProfileInfo = null;

// 初始化
async function init() {
  console.log('[IG采集器] 正在初始化...');
  
  try {
    // F1: 选择器引擎
    finder = new ElementFinder();
    const selectorsUrl = chrome.runtime.getURL('config/selectors.json');
    const selectorsResp = await fetch(selectorsUrl);
    finder.setSelectors(await selectorsResp.json());
    
    // F2: 行为模拟器
    behavior = new BehaviorSimulator();
    const paramsUrl = chrome.runtime.getURL('config/params.json');
    const paramsResp = await fetch(paramsUrl);
    behavior.loadParams(await paramsResp.json());
    
    // F3: 导航模块
    navigator = new Navigator(finder, behavior);
    
    // F4: 主页解析
    profileParser = new ProfileParser(finder);
    
    // F5: 粉丝采集
    followerCollector = new FollowerCollector(finder, behavior, navigator);
    
    // F6: 数据导出
    exporter = new Exporter();
    
    console.log('[IG采集器] 初始化完成 v1.F7');
    
  } catch (error) {
    console.error('[IG采集器] 初始化失败:', error);
  }
}

// 监听来自Popup的消息
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  console.log('[IG采集器] 收到消息:', message.action);
  
  switch (message.action) {
    case 'GET_PAGE_INFO':
      sendResponse(getPageInfo());
      break;
      
    case 'PARSE_PROFILE':
      handleParseProfile(sendResponse);
      return true; // 异步响应
      
    case 'START_COLLECT':
      handleStartCollect(message.data);
      break;
      
    case 'STOP_COLLECT':
      handleStopCollect();
      break;
      
    case 'EXPORT_DATA':
      handleExport(message.data);
      break;
  }
});

// 获取页面信息
function getPageInfo() {
  const pageType = navigator ? navigator.getPageType() : detectPageType();
  
  return {
    url: window.location.href,
    pageType: pageType,
    isInstagram: window.location.href.includes('instagram.com')
  };
}

// 简单的页面类型检测（navigator未初始化时用）
function detectPageType() {
  const url = window.location.href;
  const pathname = window.location.pathname;
  
  if (document.querySelector('div[role="dialog"]')) {
    if (url.includes('/followers')) return 'followers_dialog';
    if (url.includes('/following')) return 'following_dialog';
    return 'dialog';
  }
  
  if (pathname.match(/^\/[\w._]+\/?$/) && !pathname.includes('/explore') && !pathname.includes('/reels')) {
    return 'profile';
  }
  
  return 'other';
}

// 解析主页
async function handleParseProfile(sendResponse) {
  try {
    if (!profileParser) {
      await init();
    }
    
    const profile = await profileParser.parse();
    currentProfileInfo = profile;
    sendResponse(profile);
    
  } catch (error) {
    console.error('[IG采集器] 解析主页失败:', error);
    sendResponse(null);
  }
}

// 开始采集
async function handleStartCollect(data) {
  const { count, format } = data;
  
  try {
    if (!followerCollector) {
      await init();
    }
    
    // 采集粉丝
    const result = await followerCollector.collect(count, (current, total) => {
      // 发送进度
      chrome.runtime.sendMessage({
        type: 'PROGRESS',
        current,
        total
      });
    });
    
    // 保存结果
    currentCollectResult = result;
    
    // 准备导出数据
    const exportData = exporter.prepareExportData(result, currentProfileInfo);
    
    // 自动导出
    if (format === 'csv') {
      exporter.exportCSV(exportData);
    } else {
      exporter.exportJSON(exportData);
    }
    
    // 发送完成消息
    chrome.runtime.sendMessage({
      type: 'COMPLETE',
      data: {
        success: result.success,
        collectedCount: result.collectedCount,
        duration: result.duration,
        stopReason: result.stopReason
      }
    });
    
  } catch (error) {
    console.error('[IG采集器] 采集失败:', error);
    chrome.runtime.sendMessage({
      type: 'ERROR',
      error: error.message
    });
  }
}

// 停止采集
function handleStopCollect() {
  if (followerCollector) {
    followerCollector.stop();
  }
}

// 导出数据
function handleExport(data) {
  const { format } = data;
  
  if (!currentCollectResult) {
    console.warn('[IG采集器] 没有可导出的数据');
    return;
  }
  
  const exportData = exporter.prepareExportData(currentCollectResult, currentProfileInfo);
  
  if (format === 'csv') {
    exporter.exportCSV(exportData);
  } else {
    exporter.exportJSON(exportData);
  }
}

// 页面加载完成后初始化
if (document.readyState === 'loading') {
  document.addEventListener('DOMContentLoaded', init);
} else {
  init();
}
```

---

## 七、输出要求

### 7.1 需要输出的文件

1. **popup/popup.html** - 完整界面（替换F0的）
2. **popup/popup.css** - 完整样式（替换F0的）
3. **popup/popup.js** - 完整逻辑（替换F0的）
4. **content/content-script.js** - 完整版（整合所有模块）

### 7.2 打包格式

输出zip文件，命名：`instagram-collector-v1.F7.zip`

```
instagram-collector-v1.F7.zip
├── popup/
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
└── content/
    └── content-script.js
```

---

## 八、验收标准

| 序号 | 验收项 | 通过条件 |
|------|--------|----------|
| 1 | 中文界面 | 所有文字都是中文 |
| 2 | 页面检测 | 非Instagram显示提示 |
| 3 | 主页检测 | 非用户主页显示提示 |
| 4 | 用户信息显示 | 显示头像、用户名、粉丝数 |
| 5 | 私密检测 | 私密账号显示提示 |
| 6 | 开始采集 | 点击按钮能开始 |
| 7 | 进度显示 | 实时显示进度 |
| 8 | 停止功能 | 能中途停止 |
| 9 | 结果显示 | 显示采集数量和耗时 |
| 10 | 下载功能 | 能下载JSON/CSV |

---

## 九、给Michael的验收指引

### 9.1 这个版本能做什么

| 功能 | 状态 | 说明 |
|------|------|------|
| 完整中文界面 | ✅ 真 | 所有文字中文 |
| 自动识别页面 | ✅ 真 | 判断是否在用户主页 |
| 显示用户信息 | ✅ 真 | 头像、用户名、粉丝数 |
| 输入采集数量 | ✅ 真 | 可自定义 |
| 选择导出格式 | ✅ 真 | JSON或CSV |
| 实时进度 | ✅ 真 | 进度条+数字 |
| 停止采集 | ✅ 真 | 可中途停止 |
| 自动下载 | ✅ 真 | 采集完自动下载 |

### 9.2 这是MVP的最终版本

**F7完成后，MVP全部完成！** 

可以：
1. 打开任意用户主页
2. 点击插件
3. 设置数量和格式
4. 一键采集
5. 自动下载结果

### 9.3 测试重点

**测试场景1：非Instagram页面**

1. 打开百度或其他网站
2. 点击插件图标

**期望**：显示"请先打开Instagram"

---

**测试场景2：Instagram非主页**

1. 打开 instagram.com（首页Feed）
2. 点击插件图标

**期望**：显示"请打开用户主页"

---

**测试场景3：正常用户主页**

1. 打开 instagram.com/instagram
2. 点击插件图标

**期望**：
- 显示用户头像、用户名
- 显示粉丝数 6.7亿 之类
- 显示蓝V标识
- 显示采集设置

---

**测试场景4：完整采集流程**

1. 打开任意公开用户主页
2. 点击插件
3. 输入数量：50
4. 选择格式：JSON
5. 点击"开始采集"

**期望**：
- 显示进度条
- 进度实时更新
- 采集完成显示结果
- 自动弹出下载

---

**测试场景5：中途停止**

1. 开始采集500个
2. 中途点击"停止采集"

**期望**：
- 采集停止
- 显示已采集数量
- 可以下载已采集的

---

**测试场景6：私密账号**

1. 找一个私密账号（可能需要找朋友帮忙）
2. 打开其主页
3. 点击插件

**期望**：显示"私密账号，无法查看粉丝列表"

---

**测试场景7：CSV格式**

1. 选择CSV格式
2. 采集并下载
3. 用Excel打开

**期望**：数据正确，中文不乱码

### 9.4 通过标准

- ✅ 界面全中文
- ✅ 非Instagram显示正确提示
- ✅ 非主页显示正确提示
- ✅ 用户信息正确显示
- ✅ 采集进度实时更新
- ✅ 能停止采集
- ✅ 能下载JSON
- ✅ 能下载CSV（中文不乱码）
- ✅ 无报错

### 9.5 常见问题

| 问题 | 可能原因 | 解决方法 |
|------|----------|----------|
| 点击插件无反应 | content script未加载 | 刷新页面 |
| 用户信息不显示 | 选择器不对 | 检查F4 |
| 进度不更新 | 消息通信问题 | 检查chrome.runtime |
| 下载没反应 | 弹窗被拦截 | 检查浏览器设置 |

---

## 十、界面要求

### 10.1 全中文

所有文字必须是中文，包括：
- 标题：IG粉丝采集器
- 状态：就绪/采集中/已完成/出错
- 按钮：开始采集/停止采集/下载结果/重新采集
- 提示：请先打开Instagram/请打开用户主页/私密账号
- 标签：采集数量/导出格式/采集进度

### 10.2 版本号

- zip命名：`instagram-collector-v1.F7.zip`
- manifest.json版本：`0.1.7`
- 界面显示：v1.F7
- 代码版本常量：`VERSION = 'v1.F7'`

---

## 十一、MVP完成总结

### F0-F7 全部模块

| 模块 | 功能 | 状态 |
|------|------|------|
| F0 | 项目骨架 | ✅ |
| F1 | 选择器引擎 | ✅ |
| F2 | 行为模拟器 | ✅ |
| F3 | 导航模块 | ✅ |
| F4 | 主页解析 | ✅ |
| F5 | 粉丝采集 | ✅ |
| F6 | 数据导出 | ✅ |
| F7 | 简易UI | ✅ |

### MVP完成后可以

1. 打开Instagram任意用户主页
2. 一键采集粉丝列表
3. 导出JSON/CSV文件

### 后续Phase 2规划

- 关注列表采集
- 自动关注功能
- 噪音行为
- 多账号管理
- 云端任务下发
