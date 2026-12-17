# TVBox 订阅地址

TVBox / 影视仓添加订阅时可按需选择；以下旧订阅地址均保持不变。

## 20261218 kstore 26 精简猫源（Gitee 国内直连）

- 推荐猫源脚本地址：https://gitee.com/tabooss/tvbox-kstore-26/raw/master/kstore26-v2.js
- 猫源校验文件（不要把 `.md5` 本身当作订阅地址）：https://gitee.com/tabooss/tvbox-kstore-26/raw/master/kstore26-v2.js.md5
- 猫源脚本 MD5：a0c3af28710a8fdf86c3b48b7b903dc4
- 组合订阅 JSON：https://gitee.com/tabooss/tvbox-kstore-26/raw/master/kstore-26-gitee.json
- JSON MD5：06b89767137883fb9c6c8786217ba057
- 直连 JSON（不经过 Gitee 猫源脚本 MD5 校验）：https://gitee.com/tabooss/tvbox-kstore-26/raw/master/kstore-26-gitee-direct.json
- 直连 JSON MD5：1f13d9a76251cef50ca7a49bd862fe6d
- 远程配置：https://gitee.com/tabooss/tvbox-kstore-26/raw/master/nodejs.txt
- 过滤版真身 MD5：1bcfdee7fff9b5a26d8187ddde8603dc
- Gitee 仓库：https://gitee.com/tabooss/tvbox-kstore-26
- 说明：基于 kstore 原始 `index.js` 与远程真身生成，脚本层过滤为截图中的 26 个站点；组合 JSON 同时只保留 26 个 `sites`，并把 `spider` 指向 Gitee 猫源。若 App 仍合并本地旧站点，需删除旧源、清除缓存后重新导入。旧版 `gitee-cat26.js` 若提示 MD5 不一致，请改用版本化新文件名 `kstore26-v2.js`，或使用直连 JSON。

## 王小二精简

- 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/newwex-20261213.json
- md5：a0b3a8a59e88e32a661db4b14a1ff16e

## 4K 精简

- 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/newwex.json
- md5：747ebc9d06d29e96b9d197bba3081e82

## 说明

- 20261213 两份配置结构相同：28 个站点、4 个解析、2 个直播源（Kimentanm、综合直播）
- 内容差异：王小二精简多一个「闪电┃秒播」，4K 精简多一个「蜡笔┃4K」
- 更新日期标注：20261213
- 两者共用同一远程 spider，换配置时 spider 不用重下
- 20261217 截图精简为 26 个站点，仅按截图筛选；spider、解析、直播等运行所需字段仍保留
- 20261218 起，26 精简猫源的对外订阅地址改为 Gitee；GitHub 仓库中的旧猫源文件仍保留，但 README 不再列出 GitHub 猫源订阅地址
- 同目录下的 .md5 文件只是校验文件，不影响订阅

## raw 访问慢的加速写法

把 `raw.githubusercontent.com` 换成 `cdn.jsdelivr.net/gh`，路径中间的 `/main/` 保留：

- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox/main/newwex-20261213.json
- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox/main/newwex.json

20261217 新配置使用 `@main` 形式：

- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox@main/newwex-20261217.json
