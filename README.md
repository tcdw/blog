# tcdw 的博客

[在线访问](https://www.tcdw.net)

## 本地开发

依赖管理使用 `package.json` 中固定的 pnpm 版本，脚本使用 Bun 运行。

使用 proto 管理工具链时，先安装项目所需版本：

```sh
proto install pnpm 12.18.0
```

安装依赖并启动开发服务器：

```sh
pnpm install
bun dev
```

生产构建使用 `bun run build`，本地预览使用 `bun preview`。
