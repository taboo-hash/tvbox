# TVBox 订阅地址

TVBox / 影视仓添加订阅时可按需选择；以下旧订阅地址均保持不变。

## 20261217 截图精简（26 个站点）

- 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/newwex-20261217.json
- md5：83600750a5093c5f34552c4e16840e0f
- jsDelivr 加速：https://cdn.jsdelivr.net/gh/taboo-hash/tvbox@main/newwex-20261217.json
- 说明：按两张截图保留 26 个站点，未覆盖 `newwex.json`；截图中的“快映、片库、文采”分别对应原配置中的“快影、盘库、文才”，仅显示名称做了对齐。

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
