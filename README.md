# 🎮 坦克大战游戏

一个经典的HTML5 Canvas坦克大战游戏，使用纯HTML、CSS和JavaScript构建。

## 🎯 游戏特性

- **玩家控制**: 支持WASD和方向键控制坦克移动
- **敌人AI**: 智能敌人坦克，会自动移动和射击
- **射击系统**: 按空格键发射子弹
- **得分系统**: 击中敌人获得分数
- **生命系统**: 3条生命，被击中扣除
- **关卡系统**: 消灭所有敌人后进入下一关，难度递增
- **障碍物**: 随机生成的墙壁作为掩体
- **现代化UI**: 美观的界面和流畅的动画

## 🎮 操作说明

- **方向键 ↑ ↓ ← →** 或 **W A S D**: 移动坦克
- **空格键**: 射击
- **重新开始按钮**: 游戏结束后重新开始

## 🚀 如何运行

1. 直接用浏览器打开 `index.html` 文件
2. 或者使用本地服务器：
   ```bash
   # 使用 Python
   python -m http.server 8000
   # 然后在浏览器中访问 http://localhost:8000
   ```

## 📋 技术栈

- **HTML5**: 结构和Canvas元素
- **CSS3**: 样式和布局
- **JavaScript (ES6+)**: 游戏逻辑和Canvas渲染

## 🎯 游戏规则

- 控制绿色坦克，击破红色敌对坦克
- 每消灭一个敌人获得100分
- 被敌人子弹击中会损失一条生命
- 消灭当前关卡所有敌人后进入下一关
- 生命耗尽游戏结束

## 🌟 游戏亮点

- **无需框架**: 纯原生JavaScript实现
- **响应式设计**: 适配不同屏幕尺寸
- **流畅动画**: 使用requestAnimationFrame实现60FPS
- **像素风格**: 经典复古坦克游戏体验
- **可扩展性**: 代码结构清晰，易于添加新功能

## 📝 GitHub部署说明

要将此项目上传到GitHub，请按照以下步骤操作：

### 方法1: 使用GitHub CLI (推荐)
```bash
# 如果已安装GitHub CLI
gh repo create tank-battle-game --public --source=. --push
```

### 方法2: 手动创建和推送
1. 在GitHub上创建新仓库 (名为 `tank-battle-game`)
2. 添加远程仓库：
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/tank-battle-game.git
   ```
3. 推送代码到GitHub：
   ```bash
   git push -u origin master
   ```

### 方法3: 使用GitHub Desktop
1. 打开GitHub Desktop
2. File → Add Local Repository → 选择当前文件夹
3. Repository → Publish repository
4. 设置仓库名称和可见性，然后点击Publish

## 🎨 自定义和扩展

游戏代码结构清晰，易于自定义：

- 修改`Tank`类参数可以改变坦克外观和性能
- 调整`createEnemies()`函数可以控制敌人生成数量
- 修改`createObstacles()`可以改变地图障碍物
- 可以添加音效、道具、多种敌人类型等新功能

## 📄 许可证

MIT License - 可自由使用、修改和分发

## 🙏 致谢

使用HTML5 Canvas和现代JavaScript技术构建的经典坦克游戏。

---

**享受游戏！如有问题欢迎提Issue！** 🎮🚀