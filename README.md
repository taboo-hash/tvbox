# TVBox 订阅地址

TVBox / 影视仓添加订阅时可按需选择；以下旧订阅地址均保持不变。

## 20261217 截图精简（26 个站点）

- 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/newwex-20261217.json
- md5：83600750a5093c5f34552c4e16840e0f
- jsDelivr 加速：https://cdn.jsdelivr.net/gh/taboo-hash/tvbox@main/newwex-20261217.json
- 说明：按两张截图保留 26 个站点，未覆盖 `newwex.json`；截图中的“快映、片库、文采”分别对应原配置中的“快影、盘库、文才”，仅显示名称做了对齐。

## 20261218 kstore 26 精简猫源订阅

- 组合订阅 JSON：https://raw.githubusercontent.com/taboo-hash/tvbox/main/kstore-26-cat-20261218.json
- JSON MD5：1e1affc592ecace0b295af0092fd5fb4
- 猫源脚本：https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/cat26-lite.js.md5
- 猫源 MD5：64f1a726d83986816abbf4add1f9edbb
- 说明：基于 kstore 原始 `index.js` 与远程真身生成，脚本层过滤为截图中的 26 个站点；组合 JSON 同时只保留 26 个 `sites`，并把 `spider` 指向该猫源。若 App 仍合并本地旧站点，需删除旧源、清除缓存后重新导入。

## 20261218 kstore 全量（97 个站点）

- JSON 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/kstore-full-20261218.json
- JSON MD5：dfde8095969b961d5fcd54a176086e72
- 全量猫源引导地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/kstore-full.js.md5
- 全量猫源 MD5：b760e9e6d6b32749f979affdc680eaee
- 说明：从 `https://9280.kstore.vip/newwex.json` 原样生成，保留全部 97 个站点及 spider、解析、直播等字段，仅移除 `ads` 广告字段；不覆盖 26 站点精简版和旧订阅。

## 猫源订阅（index.js.md5）

- 26 站点精简猫源（专用文件名，GitHub 直连）：https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/cat26-lite.js.md5
- 26 站点精简猫源（专用文件名，国内加速）：https://gh-proxy.com/https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/cat26-lite.js.md5
- 猫源订阅地址（GitHub 直连，cat27 多镜像故障转移）：https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/cat27.js.md5
- 猫源订阅地址（国内加速，cat27）：https://gh-proxy.com/https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/cat27.js.md5
- 猫源订阅地址（cat26 备用）：https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/cat26.js.md5
- 猫源订阅地址（旧文件名）：https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat/index.js.md5
- cat27 引导脚本 MD5：64f1a726d83986816abbf4add1f9edbb
- cat26 引导脚本 MD5：4d7f429b859164d564c0af87b79063f6
- 过滤版真身 MD5：1bcfdee7fff9b5a26d8187ddde8603dc
- 订阅地址合集：https://gh-proxy.com/https://raw.githubusercontent.com/taboo-hash/tvbox/main/cat-subscription.txt
- 说明：该猫源已在脚本层过滤为截图中的 26 个站点；有单独“猫源 / JS 源”入口时填写 `.md5` 地址，“配置地址 / 订阅地址”入口也可填写 `newwex-20261217.json`。若 App 仍显示旧站点，请清除该源缓存或重新导入。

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
- 同目录下的 .md5 文件只是校验文件，不影响订阅

## raw 访问慢的加速写法

把 `raw.githubusercontent.com` 换成 `cdn.jsdelivr.net/gh`，路径中间的 `/main/` 保留：

- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox/main/newwex-20261213.json
- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox/main/newwex.json

20261217 新配置使用 `@main` 形式：

- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox@main/newwex-20261217.json
