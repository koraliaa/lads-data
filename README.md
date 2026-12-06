# 恋与深空 · 公开数据

恋与深空排名与流水的公开页面。目前主页只放每日排名这一张截图；后续的排名、流水页面也加在这个仓库。

站点地址：`https://koraliaa.github.io/lads/`

## 目录

```
index.html          今日排名页
images/latest.json  最新一期的清单（页面只读这个文件）
images/YYYY-MM/     按日期归档的截图
.nojekyll           跳过 Jekyll，加快 Pages 构建
```

## 清单格式

`images/latest.json` 由服务端在排名更新后写入：

```json
{
  "date": "2026-12-06",
  "updatedAt": "2026-12-06T23:59:00+08:00",
  "groups": [
    {
      "name": "每日排名",
      "images": [
        { "src": "images/2026-12/06-1-1-rank.png", "label": "每日排名" }
      ]
    }
  ]
}
```

- `groups[].name` 固定是「每日排名」，页面不展示方案 / DAY 文案。
- `images[].src` 是仓库内的相对路径，页面按清单渲染，不扫描目录。
- 同一天重跑会覆盖同名文件；文件名里的序号避免互相覆盖。

## 发布流程

截图在 `jessica-homepage` 的服务端生成：排名监控在两榜都刷新后更新，点点槽位和每日总结兜底，
再由服务端用 GitHub Contents API 提交到本仓库。需要的环境变量：

```
RANK_PUBLISH_REPO=koraliaa/lads
RANK_PUBLISH_TOKEN=<fine-grained PAT，仅本仓库 Contents 读写>
# 可选
RANK_PUBLISH_BRANCH=main
RANK_PUBLISH_DIR=images
```

## 部署

仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。

## 容量

Pages 站点上限 1GB。每天 4~6 张图约 1~2MB，长期归档需要定期清理较早月份的
`images/YYYY-MM/`，页面只依赖 `images/latest.json`，删除旧图不影响展示。
