# Md2Obsidian

[![Zotero Plugins grade](https://zoteroplugins.org/badge/zotero-mineru-obsidian.svg)](https://zoteroplugins.org/p/zotero-mineru-obsidian)

Md2Obsidian 是一个 Zotero 插件。选好 Zotero 分类和 Obsidian 仓库，它就会把 MinerU 解析好的论文全文和插图一起同步到仓库里。

每个 PDF 对应一篇 Markdown 笔记。打开笔记就能读到正文、看到插图，也可以通过笔记里的链接回到 Zotero 原条目。以后往分类里添加论文，等解析完成后再同步即可。

## 安装

1. 打开 [GitHub Releases](https://github.com/fenghsu2019/zotero-mineru-obsidian/releases)，在最新版本的 **Assets** 中下载 `.xpi` 文件。
2. 在 Zotero 中打开 **工具 → 插件**，点击齿轮图标，选择 **从文件安装插件**，然后选中刚下载的文件。

升级时按相同步骤安装新版即可，已有配置会保留。目前需要手动升级，Zotero 检查在线更新时可能提示连接失败。

## 第一次同步

先用 [LLM for Zotero 的 MinerU 功能](https://github.com/yilewang/llm-for-zotero#mineru-pdf-parsing) 解析一篇 PDF，在 MinerU 文件管理界面确认解析结果已保存到本地。Md2Obsidian 读取这些结果，不会自行解析 PDF 或运行 OCR。

1. **打开设置。** 在 macOS 上，进入 **Zotero → 设置 → Md2Obsidian**。在 Windows 或 Linux 上，从 **编辑 → 设置** 进入。
2. **选择分类。** 勾选刚才那篇论文所在的分类。可以多选，也可以勾选 **包含子分类**。同一个 PDF 附件出现在多个分类里时，只会同步一次。
3. **选择仓库。** 在 **Obsidian 仓库** 一栏选择仓库根目录。默认情况下，正文放在 `raw/papers/`，插图放在 `raw/assets/mineru/`。这两个子目录都可以改。除非你改过缓存位置，否则 **MinerU 缓存目录** 留空即可。
4. **点击预览同步。** 看看哪些论文会新增或更新，有没有缺失的文件或同名冲突。预览不会写入文件。

   > 如果你打算直接在论文原文里做批注，请在 **已有导出文件** 下选择 **保留手动编辑并报告冲突**。默认的 **用 Zotero 缓存更新** 会覆盖你对已同步正文和图片的修改。也可以把阅读笔记单独写在另一篇笔记里，再链接到原文。

5. **点击立即同步。** 完成后，打开 Obsidian 仓库中的正文目录，就能找到这篇论文。
6. **点击保存配置**，下次就能继续使用这组设置。**立即同步** 只按当前设置执行一次，不会自动保存配置。

如果你在用 [Karpathy 的 LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，可以把正文目录设为存放原始资料的文件夹，再用自己的工作流生成摘要、概念页和索引。普通 Obsidian 仓库也可以直接使用，无需配置 LLM Wiki 或 Obsidian API。

## 日常使用

### 按分类同步到不同仓库

点击 **新建任务**，为另一组分类选择目标仓库，再保存配置。比如，你可以把课题组的论文同步到项目仓库，把个人阅读的论文同步到自己的笔记库。

分类较多时，可以按名称、完整路径或文献库搜索。切换搜索词不会清除已勾选的分类。点击 **仅显示已选** 可以核对整个任务的范围。

### 定时同步

勾选 **启用自动同步**，选择运行时间，再点击 **保存配置**。你可以每隔 1–1440 分钟同步一次，也可以每天或每隔 1–365 天在指定的本地时间同步。

自动同步只在 Zotero 运行时执行。如果关机或退出 Zotero 期间错过了几次同步，下次启动时只补跑一次。手动同步会重新计算分钟间隔，按天设置的运行时刻保持不变。

### 更新和删除

同步方向是 **Zotero → Obsidian**。在 Obsidian 中的修改不会写回 Zotero。

- **第一次同步遇到同名文件**时，如果内容不同，插件会报告冲突并保留原文件。即使选了默认的更新方式，也不会直接覆盖它。
- **开启手动编辑保护**后，插件会将正文和图片与上次导出的副本比较。发现修改时，会跳过整个 PDF 附件并报告冲突。
- **重命名 PDF 或更改正文目录**后，已导出的 Markdown 会留在原处，原有的笔记链接仍然有效。
- **把论文移出分类或点击移除配置**，都不会删除已导出的文件。正文不再引用的旧图片也会保留。

## 常见问题

### 为什么有些论文没有同步？

先看设置面板中的 **同步报告**。内容没有变化的附件不会列出。实际同步后，还可以查看仓库中的 `.zotero-mineru-sync/last-report.json`。

| 报告状态 | 原因和处理方法 |
| --- | --- |
| `missing` | 找不到解析结果，或正文引用的本地图片缺失。检查 MinerU 缓存是否完整，必要时重新解析 PDF。 |
| `conflict` | 目标文件与待导出的内容冲突，或插件检测到手动修改。先备份需要保留的内容，再决定如何处理。 |
| `preserved` | 插件无法从当前缓存中还原旧笔记里的全部插图，因此保留了原来的笔记。可检查新解析结果中的图片是否齐全。 |
| `failed` | 同步出错。根据报告中的具体提示，检查文件路径、写入权限、图片清单或同步状态文件。 |

如果之前勾选的分类已被删除，打开对应任务，重新选择分类并保存。

### 在哪里找 MinerU 缓存？

默认路径是 `<Zotero 数据目录>/llm-for-zotero-mineru/<PDF 附件的数字 ID>/full.md`。这里用的是 PDF 附件的数字 ID，和父条目的 ID 不同。

如果你把缓存放在了别处，请在 **MinerU 缓存目录** 中选择包含各个附件编号文件夹的上级目录。

### 为什么文件名末尾有一串编号？

以一篇带插图的 `Paper.pdf` 为例，默认导出路径如下。

- 正文位于 `raw/papers/Paper--1-ABCD1234.md`
- 插图位于 `raw/assets/mineru/1-ABCD1234/images/figure.jpg`

其中 `1` 是文献库 ID，`ABCD1234` 是附件的 key。这样即使两篇论文的 PDF 同名，也能区分。笔记顶部的 YAML 属性还会记录标题、作者、年份、DOI 和 Zotero 条目链接等信息。

### 为什么缓存里的图片没有全部导出？

插件只复制正文实际引用的本地图片，并把链接改成相对路径。远程图片保留原链接，不会下载。

如果解析结果里有图片却缺少对应的插图标记，可以勾选 **恢复有可靠位置的图片标记**。插件会根据 `manifest.json` 中的位置或能唯一匹配的编号图注补回标记。无法确定位置的图片会跳过，原始缓存保持不变。

### 可以删除 `.zotero-mineru-sync` 吗？

建议保留。插件靠这个目录识别之前导出的文件、判断你是否改过正文或图片，并保存最近一次同步报告。历史副本目前不会自动清理，频繁更新大量论文时会占用更多磁盘空间。

### 论文会上传到云端吗？

Md2Obsidian 只在本机读写文件。解析 PDF 时是否上传取决于你为 LLM for Zotero 配置的 MinerU 服务。如果仓库使用了 Obsidian Sync、iCloud 等服务，导出的文件也会按这些服务的设置同步。

## 兼容性与开发

插件允许安装的 Zotero 版本范围为 `7.0` 至 `10.0.*`。目前已在 macOS 上的 Zotero 10 做过部分验证。Zotero 7–9、Windows、Linux 和群组库尚未实测，具体范围见 [测试记录](TESTING.md)。

直接安装 `.xpi` 无需额外安装开发工具。要从源码运行测试和打包，请准备 Node.js 20 或更高版本和 Python 3，在项目根目录运行以下命令。

```sh
npm test
python3 scripts/build.py
```

打包后的 `.xpi` 文件位于 `dist/`。

## 官方参考

- [Zotero 10 插件开发要求](https://www.zotero.org/support/dev/zotero_10_for_developers)
- [Zotero 9 插件开发要求](https://www.zotero.org/support/dev/zotero_9_for_developers)
- [Zotero 7 插件开发文档](https://www.zotero.org/support/dev/zotero_7_for_developers)
- [Zotero 8 插件开发文档](https://www.zotero.org/support/dev/zotero_8_for_developers)
- [Zotero 官方 Make It Red 示例插件](https://github.com/zotero/make-it-red)
- [Mozilla IOUtils 文件接口](https://raw.githubusercontent.com/mozilla/gecko-dev/master/dom/chrome-webidl/IOUtils.webidl)
- [Mozilla PathUtils 路径接口](https://raw.githubusercontent.com/mozilla/gecko-dev/master/dom/chrome-webidl/PathUtils.webidl)
