---
title: Vite 构建优化实战：从 90 秒到 15 秒的全过程
date: 2026-12-02
category: 技术博客
tag:
  - 前端工程
  - Vite
cover: /assets/images/cover3.jpg
---

# Vite 构建优化实战：从 90 秒到 15 秒的全过程

前端工程的老毛病：本地开发飞快（Vite 的 dev server 谁用谁夸），一到生产构建就打回原形——`vite build` 转圈 90 秒起步，CI 上更惨。我们那个中后台项目（60+ 路由、echarts/antd/lodash 全家桶）构建一度逼近两分钟，忍无可忍做了一轮系统优化，最后稳定在 15 秒内。这篇按"先测量、再动刀"的顺序，把每一步的收益和坑写清楚。

## 第一步：让慢可见

别急着改配置，先看瓶颈在哪。两个开关先打开：

```bash
# 1. 构建耗时分析
vite build --profile   # 或用 rollup-plugin-visualizer 出产物占比图
# 2. 提高警告阈值，找出超长任务
```

```typescript
// vite.config.ts
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  build: {
    chunkSizeWarningLimit: 500,   // 超过 500KB 的 chunk 报警
    sourcemap: false,             // 生产先关，确认不需要后再议
  },
  plugins: [ visualizer({ open: true, gzipSize: true }) ],
});
```

一跑就现形：一个 1.8MB 的入口 chunk（全部路由打成一个包）、moment 带着全部 locale、`antd` 全量引入、还有两个 600KB 的静态数据 JSON 被打进 JS。构建慢的成因和产物肥大高度重合——**Vite 构建慢，多数是 Rollup 在替你做无用功**。

## 刀一：代码分割，让 Rollup 少干活

`vite build` 的耗时大头在 Rollup 的单线程串行转换+合并。路由懒加载是免费的午餐（动态 `import()` 天然分包），但很多项目其实已经做了——真正的大头在**手动分包**：

```typescript
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes("node_modules")) {
            if (id.includes("echarts") || id.includes("zrender")) return "vendor-charts";
            if (id.includes("antd") || id.includes("@ant-design")) return "vendor-antd";
            if (id.includes("xlsx")) return "vendor-xlsx";
            return "vendor";
          }
          if (id.includes("/src/views/")) return null; // 路由级分包交给动态 import
        },
      },
    },
  },
});
```

分包同时改善构建和加载：大依赖各自成 chunk 后，改业务代码不影响 vendor 哈希（长效缓存），Rollup 的合并压力也被切碎。收益：**90s → 62s**。

## 刀二：依赖瘦身，无用功直接删掉

- `moment` 换 `dayjs`（体积几十 KB 对几百 KB，API 用兼容插件过渡）：打包体积 -300KB，构建时的转换量同步减少；
- antd 按需：Vite 下无需 babel-plugin-import（已过时），ESM 的 `import { Button }` 本身可 tree-shake，真正要做的是**干掉 `import antd/dist/antd.css` 的全量样式**，换 `@ant-design/icons` 的按需 + `theme` 变量定制；
- 那两个 600KB 的静态 JSON：移出 `src/`，改成构建产物旁的静态资源，运行时 `fetch`。打进 bundle 的每一 KB，都在消耗 Rollup 的时间。

收益：**62s → 41s**。这轮的教训是：依赖瘦身永远排在配置调优前面——最快的转换是不转换。

## 刀三：esbuild 替身与 transform 复用

Vite 的 build 默认也用 esbuild 做转译，但有两处可以再加力：

```typescript
export default defineConfig({
  esbuild: { legalComments: "none" },   // 注释不进入产物，减小解析面
  build: {
    minify: "esbuild",                  // 默认 terser→esbuild，压缩环节 3 倍提速
    target: "es2018",
  },
});
```

再把 `@vitejs/plugin-vue` 的模板编译缓存确认打开（默认有，但配合自定义 transformer 时容易丢）。这轮没什么戏剧性：**41s → 33s**，工程优化到后面本来就是抠。

## 刀四：CI 上的缓存，最后的 18 秒

本地 33 秒，CI 上却是 90 秒——冷缓存的 node_modules 解析和二次转换都在吃时间。GitHub Actions 加双缓存：

```yaml
- uses: actions/cache@v4
  with:
    path: |
      node_modules/.vite          # 依赖预打包缓存
      node_modules/.cache         # 插件缓存
    key: vite-${{ runner.os }}-${{ hashFiles('pnpm-lock.yaml') }}
```

配合构建机从 2 核升 4 核（Rollup 单线程吃主频，esbuild 子进程吃核数，都值得给），**CI 90s → 18s**。

## 收尾：一张收益表

| 措施 | 耗时 | 单步收益 |
|---|---|---|
| 初始状态 | 90s | — |
| 路由/手动分包 | 62s | -28s |
| 依赖瘦身（dayjs/antd/JSON 外置） | 41s | -21s |
| esbuild 压缩链 + 缓存确认 | 33s | -8s |
| CI 缓存 + 构建机规格 | 18s | -15s |

还有两个没做的，列出来免得大家踩：上 `unbuild`/`tsup` 换构建器（生态兼容成本大于收益）、上 `vite-plugin-compression2` 预压缩（产物问题不是构建速度问题，该做但属于另一篇）。最后补一句心法：**Vite 构建优化，dev 体验是送的，build 速度是抢的**——Rollup 的活干得越少、干得越并行，你抢回来的时间越多。
