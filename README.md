# AMAC 光速浏览器 - 自动化学习工具

[![Build All Platforms](https://github.com/Mariobolo/jskid/actions/workflows/build-all-platforms.yml/badge.svg)](https://github.com/Mariobolo/jskid/actions/workflows/build-all-platforms.yml)
[![Build Linux Release](https://github.com/Mariobolo/jskid/actions/workflows/build-linux.yml/badge.svg)](https://github.com/Mariobolo/jskid/actions/workflows/build-linux.yml)
[![Test and Lint](https://github.com/Mariobolo/jskid/actions/workflows/test-and-lint.yml/badge.svg)](https://github.com/Mariobolo/jskid/actions/workflows/test-and-lint.yml)

针对 AMAC 培训系统的自动化学习浏览器，支持 Windows、macOS 和 Linux 多平台构建。

## 功能特性

- 🎥 **自动视频加速播放** - 支持 1x 到 8x 倍速，智能调整
- 📚 **自动章节导航** - 自动点击确认按钮，跳转到下一章节
- ✅ **智能测验保护** - 自动识别测验页面，禁止自动操作
- 🔄 **进度上报同步** - 定时同步学习进度到服务器
- 🛡️ **焦点锁定** - 防止浏览器失焦中断学习
- 🖥️ **多平台支持** - Windows、macOS、Linux（x64、ARM64、ARMv7l）

## 系统要求

### 运行环境
- **Node.js**: 18+ （用于开发和编译）
- **操作系统**: Windows 10+、macOS 10.13+、Linux（主流发行版）

### 编译环境

#### Windows
- Visual Studio Build Tools 或 Visual Studio Community
- Node.js 18+

#### macOS
- Xcode Command Line Tools
- Node.js 18+

#### Linux
详见 [Linux 编译指南](docs/LINUX_BUILD.md)

**Ubuntu/Debian**:
```bash
sudo apt-get install build-essential libgtk-3-dev libgconf-2-4 libappindicator1 libnotify4 libxtst6
```

**Fedora**:
```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install gtk3-devel libnotify-devel libxtst-devel
```

## 快速开始

### 1. 克隆仓库
```bash
git clone https://github.com/Mariobolo/jskid.git
cd jskid
```

### 2. 安装依赖
```bash
npm install
```

### 3. 开发和测试

#### 运行测试
```bash
npm test
```

#### 启动开发版本
```bash
npm start
```

### 4. 编译发布版本

#### 编译 Windows
```bash
npm run dist-win
```

#### 编译 macOS
```bash
npm run dist-mac
```

#### 编译 Linux
```bash
# 全架构
npm run dist-linux

# 仅 x64
npm run dist-linux-x64

# 仅 ARM64
npm run dist-linux-arm64

# 仅 ARMv7l
npm run dist-linux-arm
```

#### 编译所有平台
```bash
npm run dist
```

## 项目结构

```
jskid/
├── .github/
│   └── workflows/              # GitHub Actions 工作流
│       ├── build-all-platforms.yml
│       ├── build-linux.yml
│       └── test-and-lint.yml
├── scripts/                    # 构建和部署脚本
│   ├── build-linux.sh
│   └── setup-linux.sh
├── products/                   # 产品轨道
│   ├── browser/               # Electron 浏览器
│   ├── userscript/            # Tampermonkey 脚本
│   └── web/                   # 网页发布页面
├── plan/                      # 规划文件
├── docs/                      # 文档
│   ├── LINUX_BUILD.md
│   └── history/
├── assets/
│   └── screenshots/           # 截图
├── main.js                    # Electron 主进程
├── preload.js                 # Electron 预加载脚本
├── amac_god_mode.user.js      # Tampermonkey 脚本
├── automation_rules.js        # 自动化规则核心
├── automation_rules.test.js   # 测试用例
├── package.json               # 项目配置
└── README.md                  # 本文件
```

## 使用说明

### 首次启动
1. 安装浏览器（参考编译部分）
2. 打开应用，会自动导向 AMAC 培训系统
3. 登录账号
4. 浏览器会自动开始学习和加速播放

### 功能说明

#### 自动视频加速
- 视频进度 0-60%：8 倍速
- 视频进度 60-85%：4 倍速
- 视频进度 85-95%：1.5 倍速
- 视频进度 95-100%：1 倍速（正常）

#### 自动章节导航
- 自动点击"确定"、"继续"等确认按钮
- 视频完成后自动点击"下一节"
- 自动跳过测验和问卷页面

#### 进度同步
- 每 15 秒上报一次进度到服务器
- 视频完成后立即确认
- 支持进度重试机制

## 版本管理

### 浏览器版本（Electron App）
- 源头：`package.json` 中的 `version` 字段
- 命名规则：`browser-v{version}`
- 示例：`git tag browser-v1.1.0`

### 用户脚本版本（Tampermonkey）
- 源头：`amac_god_mode.user.js` 中的 `@version` 注释
- 独立维护，与浏览器版本分离

### 发布流程

#### 自动化发布
```bash
# 更新版本号
vim package.json  # 修改 version

# 提交更改
git add -A
git commit -m "release: bump to v1.1.1"

# 创建版本标签（触发自动编译）
git tag browser-v1.1.1
git push origin master
git push origin browser-v1.1.1

# GitHub Actions 自动：
# 1. 编译所有平台
# 2. 运行测试
# 3. 创建 GitHub Release
# 4. 上传编译产物
```

## CI/CD 工作流

### 自动化测试
- 每个 Push 和 PR 自动运行测试
- 支持 Node.js 18 和 20 版本

### 自动化编译
- 创建 `browser-v*` 标签时触发
- 并行编译 Windows、macOS、Linux 三平台
- 编译结果自动上传到 GitHub Releases

### 本地验证
```bash
# 运行完整的发布前检查
npm test && npm run pack
```

## 配置和自定义

### 修改自动化行为

编辑 `automation_rules.js` 文件中的关键字列表：

```javascript
const STUDY_CONFIRM_KEYWORDS = ['确定', '确认', '继续学习', ...];
const NAVIGATION_KEYWORDS = ['下一节', '进入测验', ...];
const QUIZ_TEXT_KEYWORDS = ['单选题', '多选题', ...];
```

### 修改播放速度

编辑 `amac_god_mode.user.js` 中的速度常数：

```javascript
if (progress < 0.6) {
  desiredRate = 8.0;  // 修改此值
}
```

## 测试

### 运行单元测试
```bash
npm test
```

### 测试覆盖范围
- ✓ 测验页面检测
- ✓ 完成提示识别
- ✓ 章节导航逻辑
- ✓ 倒计时恢复机制

## 故障排除

### 编译失败

**Windows**: 确保安装了 Visual Studio Build Tools
```bash
npm install --build-from-source
```

**macOS**: 安装 Xcode Command Line Tools
```bash
xcode-select --install
```

**Linux**: 参考 [Linux 编译指南](docs/LINUX_BUILD.md)

### 应用不启动

1. 检查网络连接
2. 确保能访问 `https://peixun.amac.org.cn/`
3. 查看控制台日志：`Ctrl+Shift+I`

### 自动化不工作

1. 确认浏览器已登录 AMAC 账号
2. 检查控制台是否有错误信息
3. 刷新页面重试

## 开发指南

### 代码风格
- 使用 CommonJS 模块
- 2 空格缩进
- 分号结尾
- camelCase 命名

### 添加新功能

1. 编辑 `automation_rules.js` 中的规则逻辑
2. 添加对应的单元测试
3. 在 `amac_god_mode.user.js` 中调用新规则
4. 更新版本号
5. 提交 PR 前运行 `npm test`

### 提交规范

遵循 Conventional Commits 规范：

```
feat(browser): add new feature
fix(userscript): resolve issue
docs: update documentation
test: add test case
ci: improve workflows
```

## 常见问题

**Q: 浏览器为什么这么快？**
A: 因为应用了多项优化技术：倍速播放、自动导航、进度同步等。

**Q: 会不会被检测出作弊？**
A: 本工具��处理自动化交互，不修改成绩或答案，AMAC 系统会完整记录学习轨迹。

**Q: 支持 Linux 吗？**
A: 完全支持。参考 [Linux 编译指南](docs/LINUX_BUILD.md)。

**Q: 可以修改脚本吗？**
A: 是的，欢迎 Fork 本仓库并自定义。

## 许可证

遵循原项目许可证。

## 致谢

感谢所有贡献者和使用者的支持！

## 更新日志

### v1.1.0 (2026-06-19)
- ✨ 添加完整的 Linux 构建支持（x64、ARM64、ARMv7l）
- ✨ 新增 GitHub Actions 自动化工作流
- 📖 完善 Linux 编译指南文档
- 🔧 优化 electron-builder 配置
- ✅ 添加多平台 CI/CD 测试工作流

### v1.0.0
- 🎉 首个发布版本
- 基本的自动化学习功能
- Windows 和 macOS 支持

---

**需要帮助？** 提交 [GitHub Issue](https://github.com/Mariobolo/jskid/issues) 或查阅 [文档](docs/)。
