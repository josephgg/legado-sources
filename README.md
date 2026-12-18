# 「阅读」APP 书源精选库

由 [aoaostar/legado](https://github.com/aoaostar/legado) 全量合集精简而来：8751 条原始记录按 `bookSourceUrl` 去重至 **2862 条**，剔除空字段、按类型拆分。更新时间：2026-12-18。

## 在线导入

在「阅读」APP 中：`我的 → 书源管理 → 右上角菜单 → 网络导入`，粘贴对应直链即可。

**手机网络导入推荐使用 jsDelivr CDN 链接**（国内可直连；GitHub raw 在国内多数网络下不可达）：

| 分类 | 条数 | jsDelivr 直链（推荐） |
|---|---|---|
| 精选推荐（优先导入） | 133 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/00_jingxuan.json |
| 正版免费站 | 207 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/01_zhengban.json |
| 女频言情 | 177 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/02_nvpin.json |
| 聚合网文站 | 2127 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/03_juhe.json |
| 漫画动漫 | 167 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/04_manhua.json |
| 有声听书 | 49 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/05_tingshu.json |
| 期刊学术 | 2 | https://cdn.jsdelivr.net/gh/josephgg/legado-sources@main/sources/06_qikan.json |

> 备用（电脑/科学上网环境）：`https://raw.githubusercontent.com/josephgg/legado-sources/main/sources/` + 同名文件。
> jsDelivr 有 CDN 缓存，仓库更新后新内容一般数分钟内生效。

## 说明

- 去重口径：`bookSourceUrl` 归一化（小写、去尾斜杠）后唯一，保留口碑合集（XIU2 > 破冰 > 关耳女频）的版本。
- 分类依据书源名称 / 分组 / 域名关键词规则，聚合网文站数量最多、可用性参差，建议按需筛选。
- 仅供学习研究，请于下载后 24 小时内删除（合规口径），支持正版阅读。
