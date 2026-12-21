# ie-out 兼容模式插件

`ie-out` 用于在不支持播放器运行环境的浏览器中提前拦截访问。它使用 ES5 语法实现，适合在新版和旧版浏览器中直接执行。

## 支持检测

插件会检测以下情况：

- Internet Explorer 全部版本。
- Edge Legacy。
- 缺少 `customElements`、`HTMLElement`、Shadow DOM。
- 缺少 `Promise`、`Symbol`、`Object.assign`。
- 缺少 `HTMLAudioElement`。

如果检测不通过，会直接跳转到：

```txt
https://support.dmeng.net/upgrade-your-browser.html?referrer=当前网站来源
```

HTTP(S) 页面只传协议与主机（含端口），不传路径、查询参数或片段。

## 引入方式

建议放在播放器主包之前，避免旧浏览器继续加载播放器文件：

```html
<script src="/plugin/ie-out/index.js"></script>
<script src="/music-player.min.js"></script>
```

如果部署在官网静态目录中，对应路径为：

```html
<script src="/player/plugin/ie-out/index.js"></script>
<script src="/player/music-player.min.js"></script>
```

## 注意事项

- 该插件只负责兼容检测和跳转，不会为旧浏览器注入 polyfill。
- 新版播放器依赖 Lit、Web Components 和 HTML5 Audio，不建议尝试兼容 IE。
- `old-music-player.min.js` 只适配旧版标签和配置，底层仍加载新版播放器；它不是 IE 播放器。
