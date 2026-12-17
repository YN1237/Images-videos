# 项目文件库（本地与 GitHub 仓库严格同构）

素材实体放在 GitHub 仓库，后台「项目文件库」只存 **目录 + 文件 + jsDelivr 外链** 的索引。本地这个 `assets/` 目录的层级、文件名，与 GitHub 仓库里的路径一一对应。

## 文件夹层级

| 目录 | 用途 |
| --- | --- |
| `shoes/` | A 区鞋类商品图 / 视频 |
| `beauty/` | B 区美妆商品图 / 视频 |
| `brand/` | 品牌、logo、宣传素材 |
| `awards/` | 荣誉、资质、证书 |
| `products/` | 通用商品素材（兜底） |

## 用法

1. 把图片/视频放进对应文件夹，文件名用英文、数字、短横线，不要用中文和空格。
2. 后台「项目文件库」里登记文件：填文件名、相对路径（如 `shoes/air-01.jpg`）、大小、类型；也可直接填完整 `https` 外链。
3. 推送到 GitHub 后，前端通过 jsDelivr 读取：
   `https://cdn.jsdelivr.net/gh/<用户名>/<仓库名>@main/assets/shoes/air-01.jpg`
4. 新增/替换资源后需要 `git push` 才会出现在 CDN；jsDelivr 有几分钟缓存，刷新不出来可等一会或加版本号。

## 限制（jsDelivr 免费档）

- 单文件 ≤ 20MB；图片建议压到 500KB 以内，视频尽量短。
- 目录内文件数量不宜过多；量很大时再考虑 R2 等图床。

## 后续接入

后台「上传到 GitHub」「一键更新」按钮待接入 GitHub API（需在 `wrangler.toml` 配置 `GH_REPO / GH_BRANCH / GH_PREFIX / GH_TOKEN`）：
- 上传：把选中文件直接写进仓库对应目录；
- 一键更新：拉取仓库现有目录树，自动重建索引（去重、删除仓库里已移除的文件）。
