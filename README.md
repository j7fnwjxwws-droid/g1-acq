> 💬 **AI羊毛交流群**:https://t.me/muihbb —— 交流 AI 优惠、订阅羊毛

# g1-acq · SKU 替换工具

**通过 Shadowrocket（小火箭）替换 Google App 方案页中的商品编号（SKU），并在本机管理页一键应用预制模板。**

本项目的主要作用是 **替换 SKU**：手机收到方案页响应后，脚本按你保存的规则，把原始商品编号替换为目标编号，再交给 App 加载对应商品。价格、周期和权益由 App Store 与 Google One 实际返回，脚本只修改商品编号。

项目同时提供原始 SKU 采集、手动映射和 JSON 导出，配置与记录保存在当前手机本地。

代码与版本：[GitHub 仓库](https://github.com/j7fnwjxwws-droid/g1-acq)（基于上游 [GitLab 仓库](https://gitlab.com/crhywun/g1-acq) `v7.14.0`）。

## 内置替换模板

当前版本 **v7.14.0** 内置以下五套模板，在管理页点击 **应用模板** 即可保存，无需编辑脚本。

| 模板 | 匹配方式 | 原始 SKU → 目标 SKU |
|---|---|---|
| **1 元 Pro · 月付源核对** | 两条精确匹配 | `g1.ios.2tb.ai.m` → `com.google.gemini.2tb.ai.m.3month_ip_99p`<br>`g1.ios.ai.2tb.m.ip_3mo_75p.acq` → `com.google.gemini.2tb.ai.m.3month_ip_99p` |
| **土区 20TB · 1989.99 里拉记录** | 精确匹配 | `g1.ios.20tb.m.v2` → `g1.ios.20tb.m` |
| **土区 30TB · 2949.99 里拉记录** | 精确匹配 | `g1.ios.30tb.ai.pro.m` → `com.google.one.30tb.m` |
| **Ultra 20TB / 30TB · 三个月 75p** | 两条精确匹配 | `g1.ios.20tb.m.v2` → `g1.20tb.3months_ip_75p.acq`<br>`g1.ios.30tb.ai.pro.m` → `g1.ai.ultra.3months_ip_75p.acq` |
| **2TB / Pro · 12个月 90p** | 前缀匹配 | `g1.ios.2tb.` → `g1.2tb.ai.12months_ip_90p` |

- **75p** 表示减免 75%、实付 25%（2.5折）；**90p** 表示减免 90%、实付 10%（一折）。
- “1 元”和土区里拉金额用于标识优惠候选或公开报价记录；实际商品、金额与周期看本次 App Store 购买面板。1 元 Pro 的第二条源是已采集的 AI 月付候选，套餐身份待实机核对。
- 首次安装且没有自定义配置时，默认使用 **20TB 三个月 75p**、**30TB (`com.google.one.30tb.m`)** 和 **2TB 12个月 90p**。选择其他模板需要在管理页点击应用；升级会保留已有配置。

## 使用教学

### 第 1 步：下载小火箭

在 App Store 安装 **[Shadowrocket（小火箭）](https://apps.apple.com/app/shadowrocket/id932747118)**。

### 第 2 步：设置好节点

1. 打开小火箭，添加你的节点或导入订阅链接。
2. 选择可用节点，开启首页连接开关。
3. 完成 iOS 的 VPN 配置添加，确认节点连接正常。

后续安装、打开 SKU 管理页和浏览 Google App 方案页时，保持小火箭连接。

### 第 3 步：进入 HTTPS 解密，安装并信任证书

1. 打开小火箭 **配置页**，点击 **当前使用配置右侧的 ⓘ 图标**。
2. 进入 **HTTPS 解密**，开启解密开关。
3. 在该页生成并安装证书；已有可用且受信任的 Shadowrocket 证书时可直接沿用。
4. 前往 iOS **设置 → 通用 → VPN 与设备管理**，安装 Shadowrocket 证书描述文件。
5. 再前往 **设置 → 通用 → 关于本机 → 证书信任设置**，开启对应 Shadowrocket 根证书的信任。

**入口在当前配置右侧的 ⓘ，如下图红框所示：**

![在小火箭配置页点击当前配置右侧的ⓘ图标](docs-config-entry-example.png)

### 第 4 步：安装本项目模块

复制下面的固定版本模块地址：

```text
https://raw.githubusercontent.com/j7fnwjxwws-droid/g1-acq/main/g1-acq-ultra-discount.sgmodule
```

**模块安装后使用的 SKU 管理页地址：** <https://one.google.com/g1-sku-report>

1. 在小火箭 **配置页 → 模块** 中添加上面的模块链接并安装。
2. 启用 **G1 ACQ SKU 管理**；已安装旧版 G1 模块或其他 G1 改写副本时，将旧副本关闭，只保留一个改写入口。
3. 回到当前配置的 **HTTPS 解密**，确认 hostname 列表包含 `one.google.com`；模块会通过 `%APPEND%` 自动追加该域名。
4. 断开并重新连接小火箭，使模块与解密配置生效。

模块已经包含响应改写脚本和管理页脚本，无需分别添加。

### 第 5 步：进入 SKU 管理页，点击模板应用

**复制下面的完整地址，在安装模块的同一手机上用 Safari 打开：**

```text
https://one.google.com/g1-sku-report
```

1. 保持小火箭连接，在 Safari 地址栏粘贴上面的完整地址，进入 **SKU 管理页**。
2. 确认页面显示 **本机脚本已接管 · v7.14.0**。
3. 找到 **预制映射模板**，点击所需卡片的 **应用模板**，等待保存成功提示。
4. 重新进入 **Google App（彩色 G 图标）→ Google One 管理** 中对应的方案页：1 元 Pro 模板核对 Pro / AI 月付方案，土区模板核对 20TB 或 30TB 方案。
5. 返回 Safari 刷新管理页，查看卡片的 **本模板命中次数**、每个原始 SKU 的次数和实际目标；最近执行版本应为 `g1-acq-v7.14-mappings`。
6. 在对应方案进入订阅流程，核对 App Store 返回的商品、价格和周期。

**应用模板先保存本机配置，下一次匹配的方案页响应才会读取新规则。** 已打开的方案页需要退出后重新进入；管理页的命中次数记录 HTTP 字符串替换，购买面板与账户权益另按手机实际结果核对。

## 模板切换与手动映射

- **1 元 Pro 与土区 20TB / 30TB 可以同时使用**，各自匹配不同的原始 SKU。
- **土区模板与 Ultra 75p 共用对应的 20TB / 30TB 源**；相同源和匹配方式以最后应用的目标为准。Ultra 75p 会同时更新 20TB、30TB 两条规则。
- **精确匹配优先于前缀匹配**。应用“12个月 90p”前缀模板不会覆盖 1 元 Pro 的两条月付精确规则；切回旧前缀行为时，先在映射管理中停用这两条月付精确规则。
- 从旧版升级后，重新应用 1 元 Pro 模板，会停用旧的整段 2TB 或 20TB 指向同一 1 元目标的规则，保留其他目标与历史记录。
- 管理页还支持手动添加、编辑、启停和删除映射，最多保存 **30 条规则**；**恢复默认映射**会恢复初始三条规则。

管理页显示“等待当前配置的新响应记录”时，重新进入方案页再刷新；出现当前配置的 **0 次命中** 时，查看原始 SKU 清单，核对实际下发的源编号是否与模板一致。

完整排错、字段说明与记录方式见 **[使用文档](docs/pro-annual-test.md)**。

## 开发验证

使用 **Node.js 22 或更新版本**，在仓库根目录执行：

```sh
node tools/build-variants.cjs --check
node --test tests/*.test.cjs
```

## 贡献致谢

感谢 [@cehomecambodia-lang](https://github.com/cehomecambodia-lang)（[PR #3](https://github.com/crhywun/g1-acq/pull/3)）与 [@duwqijlk](https://github.com/duwqijlk)（[PR #8](https://github.com/crhywun/g1-acq/pull/8)）的贡献。
