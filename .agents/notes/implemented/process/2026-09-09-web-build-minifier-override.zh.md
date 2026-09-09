# Agent Note: Selectable Web build minifier

Status: implemented

[English](2026-09-09-web-build-minifier-override.md) | 中文

## 问题

部分原生 Windows 11 宿主机会在前端 Vite 构建进入 `rendering chunks` 阶段后，仅在启用默认 `esbuild` 压缩器时长期无进展。同一份 bundle 图在关闭压缩时可以完成，改用 `terser` 也可以完成，因此构建需要一个受支持的本地覆盖入口，让受影响宿主机能够绕过该问题，同时不改变所有平台的默认压缩器。

## 决策

Web Vite 配置接受一个本地排障选择器 `DSH_BUILD_WEB_MINIFY`，并在构建启动前校验其取值。支持的值为 `esbuild`（默认值）、`terser` 与 `false`。默认值继续保持 `esbuild`，这样未改动的工作区和 CI 仍保留现有产物与性能特征；受影响的原生 Windows 宿主机则可在 `pnpm run build` 及相关本地 Web 构建中显式切换到 `terser`。

源码运行 README 与开发指南只把该选择器记录为原生 Windows 的排障路径。文档继续要求将检出目录、已安装依赖和 pnpm store 保持在同一操作系统环境中，并在原生工具链仍有问题时继续指向 WSL 2。

## 曾考虑的替代方案

**把所有 Windows Web 构建都切到 `terser`。** 不予采纳，因为已确认的失败是宿主机相关问题，而不是仓库级的 Windows 保证。若让 `terser` 自动成为 Windows 默认值，就会在不保留当前默认路径对照面的前提下，改变所有原生 Windows 构建的产物和构建耗时，包括未受影响的宿主机。

**检测到停滞后自动回退到原生 Windows 默认值。** 不予采纳，因为构建若不额外引入超时策略和第二次构建尝试，就无法区分真正卡住的压缩器与只是很慢的宿主机。显式且带校验的选择器可以让本地绕过路径保持确定且可观察。

**只记录 WSL 2，保持构建图固定。** 不予采纳，因为受影响宿主机在选择 `terser` 后仍可完成原生 Windows 构建。若不记录这条路径，就会迫使用户放弃受支持的原生环境，即使真正失败的只是默认压缩器。

## 后果

本地 Web 构建现在多了一个受支持的排障输入。受影响的原生 Windows 宿主机无需修改 package script 或 Vite 配置，就能完成仓库构建；未受影响的宿主机和 CI 则继续使用更快的默认 `esbuild` 路径，除非调用方显式选择其他设置。
