# TVBox 订阅地址

TVBox / 影视仓添加订阅时二选一即可。

## 王小二精简

- 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/newwex-20261213.json
- md5：a0b3a8a59e88e32a661db4b14a1ff16e

## 4K 精简

- 订阅地址：https://raw.githubusercontent.com/taboo-hash/tvbox/main/newwex.json
- md5：747ebc9d06d29e96b9d197bba3081e82

## 说明

- 两份配置结构相同：28 个站点、4 个解析、2 个直播源（Kimentanm、综合直播）
- 内容差异：王小二精简多一个「闪电┃秒播」，4K 精简多一个「蜡笔┃4K」
- 更新日期标注：20261213
- 两者共用同一远程 spider，换配置时 spider 不用重下
- 同目录下的 .md5 文件只是校验文件，不影响订阅

## raw 访问慢的加速写法

把 `raw.githubusercontent.com` 换成 `cdn.jsdelivr.net/gh`，路径中间的 `/main/` 保留：

- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox/main/newwex-20261213.json
- https://cdn.jsdelivr.net/gh/taboo-hash/tvbox/main/newwex.json
