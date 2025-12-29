# uni-app-vite-vue3-tailwind-vscode-template

基于 `uni-app` 的 `vite` + `vue3` + `tailwindcss` 模板


# 开发

对于 375px 的手机，2rpx = 1px

1. 安装依赖
```bash
rm -rf node_modules pnpm-lock.yaml
pnpm config set save-prefix=''
pnpm i
```

2. 修改 `.env.development` 文件中 `VITE_APP_API_BASEURL`

3. 运行

```bash
pnpm dev
```
用微信开发者工具打开 `dist\dev\mp-weixin\app.wxss`

# 部署

```bash
pnpm build
```
用微信开发者工具打开 `dist\build\mp-weixin\app.wxss`

## 升级依赖

- `pnpm up:pkg` 升级除了 `uni-app` 相关的其他依赖
- `pnpm up:uniapp` 升级 `uni-app` 相关的依赖

推荐先使用 `pnpm up:pkg` 升级, 再使用 `pnpm up:uniapp` 进行升级，因为 `pnpm up:uniapp` 很有可能会进行版本的降级已达到和 `uni-app` 版本匹配的效果

## 包管理器

本项目默认使用 `pnpm@9.6.0` 进行管理，当然你也可以切换到其他包管理器，比如 `yarn`, `npm`

你只需要把 `pnpm-lock.yaml` 删掉，然后把 `package.json` 中的 `packageManager` 字段去除或者换成你具体的包管理器版本，然后重新安装即可

## 单位转换

- `rem` -> `rpx` (默认开启, 见 `vite.config.ts` 中 `uvtw` 插件的 `rem2rpx` 选项)
- `px` -> `rpx` (默认不开启，可在 `postcss.config.ts` 中引入 `postcss-pxtransform` 开启配置)
