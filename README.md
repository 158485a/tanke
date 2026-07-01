# 🎮 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas 和 JavaScript 开发的经典坦克大战游戏。

## 🕹️ 玩法

- **移动**: 方向键 / WASD
- **射击**: 空格键
- **重新开始**: R 键（游戏结束后）
- 手机端支持触摸按钮操控

## ✨ 特性

- 🎨 Canvas 绘制的精美像素风格画面
- 🧱 可破坏的砖墙和不可破坏的钢铁墙
- 🤖 智能敌方 AI（追踪玩家 + 随机移动）
- 💥 粒子爆炸特效
- 🌊 无限波次，难度递增
- 🏆 积分系统
- 📱 移动端触摸操控支持
- 🦅 保护基地机制

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可开始游戏。

或者使用任意 HTTP 服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js (需要安装 http-server)
npx http-server
```

然后在浏览器访问 `http://localhost:8000`

## 📸 截图

![游戏截图](screenshot.png)

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- 无任何外部依赖
