---
name: dsh-plugin-compat
description: 宿主 DSH 升级后检查并适配本地插件仓库。Use when DSH 更新了、要判断几个插件仓库需不需要适配、npm run compat 报了 DRIFT 或 OUT-OF-RANGE、engines.dsh 要不要改、插件升级后不加载或某块界面静默消失。
---

# dsh-plugin-compat — 宿主升级后的适配流程

先在仓库里跑检查，它给出结论；只有 DRIFT 或 OUT-OF-RANGE 才需要动手。绝大多数宿主升级是 UNCHANGED，那时什么都不用改。

```sh
npm run compat                 # 判定，看退出码
npm run compat -- --verbose    # 需要逐项明细时
npm run compat -- --json       # 机器可读，给定时任务或脚本用
```

退出码：

| 码 | 含义 | 要做的事 |
|---|---|---|
| 0 | UNCHANGED，接口表面与参照记录一致 | 什么都不用做 |
| 10 | DRIFT，接口表面变了；或 NO-BASELINE，还没记录参照 | 看差异行；没有参照就先记录 |
| 20 | OUT-OF-RANGE，宿主会拒绝装载本插件 | 改版本范围 |
| 30 | UNVERIFIABLE，无法判定 | 检查宿主路径，或产物是否完整 |

**exit 0 只表示「确实没事」。** 没有参照记录、找不到宿主、产物不完整都会以非 0 退出，不会伪装成通过。

## 第一个仓库要做的准备

检查需要两份文件，缺了会把事情说清楚而不是瞎猜：

- `dsh-surfaces.json`：本插件依赖的宿主接口清单。这是唯一需要人维护的部分。新增对宿主接口的调用时，把服务名和方法加进去。
- `dsh-baseline.json`：参照记录，由 `npm run compat:baseline` 生成。确认当前宿主上插件确实好用之后再写。

清单的基本形状：

```json
{
  "host": {
    "services": [
      { "name": "workspaceRegistry", "members": ["get", "create", "resolveByPath"], "why": "做什么用" }
    ],
    "packages": ["dsh-workspace"],
    "providerPackages": ["dsh-workspace"]
  },
  "client": {
    "services": [{ "name": "slots", "members": ["inject", "register"] }],
    "slots": ["shell.overlay"],
    "packages": ["dsh-client-ui-workspace"],
    "providerPackages": ["dsh-client-ui-renderer"]
  }
}
```

`providerPackages` 是完整性检查用的：这些包必须都在，否则说明拿到的宿主产物是残缺副本（只抽了几个包做实验），此时任何「接口不见了」的结论都不成立。

新的仓库要接进来，从已有的仓库拷 `scripts/compat-probe.mjs`、`scripts/lib/compat-rules.mjs`、`test/compat-rules.test.mjs`，写上自己的清单，跑 `npm run compat:baseline`。

## 检查在读什么

判定依据全部取自宿主产物，不靠仓库里手抄的表：

- **版本范围**：复用宿主自带的那份 semver，并和宿主一样传 `includePrerelease: true`。宿主侧规则在 `dsh-app-boot` 的 `evaluatePluginCompatibility`：清单里有 `engines.dsh` 就只看它、忽略 peer；否则逐条校验 `@deepseek-ai/dsh` 与 `@deepseek-ai/dsh-*` 的 peer。
- **服务与方法**：扫宿主产物里 `super(ctx, "<名>")` 与 `ctx.provide("<名>", …)`，方法取该类的实例成员。用宿主自带的 acorn 解析，不做正则猜测。
- **插槽**：读客户端包里 `"<名>": { kind, scope }` 字面量。
- **参照记录**：只存声明层面的事实，不存文件哈希——哈希会让每次升级都报变化，等于没有结论。
- **只有包版本号变了不算 DRIFT**：包版本随宿主每次发版都动，算成差异会让人学会忽略结论。这类变化单独记在 `versionOnly` 里。

## 先分清「宿主真变了」和「探针看不见了」

宿主会改自己的产物格式，探针的语法假设会因此失效，表现为**成片**的假警报。2026-11-14 就这样踩过一次：0.2.2-rc.3 把客户端产物压成单行、字符串字面量从单双引号改成**反引号**（`super(ctx, \`slots\`)`），只认单双引号的探针把 `slots`、`locale`、所有插槽全判成「未提供」，三个仓库齐刷刷报 DRIFT，实际接口一个没变。

识别手法：

- 一次升级里**多个互不相干的服务同时**变成「未提供」；
- `parseFailures` 为空（说明不是解析器炸了，是扫描规则没匹配上）；
- 单个服务内部的成员反而都还能读出来。

三条同时成立就先怀疑探针，别改插件。验证办法是直接去宿主产物里搜那个名字，看它是用什么引号写的：

```powershell
$s = Get-Content -Raw <解出来的 client.js>
[regex]::Matches($s, 'super\([^)]{0,40}\)') | Select-Object -First 3 | ForEach-Object { $_.Value }
```

## OUT-OF-RANGE 怎么修

宿主会在装载阶段拒绝本插件，插件整个不出现。修法是改版本范围，不是改代码。

- `engines.dsh` 和 `peerDependencies` 里的 `@deepseek-ai/dsh*` 必须写同一个范围：宿主只要看到 `engines.dsh` 就只看它。
- 别写死精确版本（`0.2.0-rc.2` 这种），宿主一换就被拒。按新版宿主的主次版本写宽松范围，例如 `^0.2.1-0 || ^0.2.2-0`。
- `includePrerelease` 下 `^0.2.1-0` 覆盖 `0.2.2-rc.1`，但**不覆盖** `0.3.0-rc.1`。这是有意的：跨大版本要人工判断。

改完再跑一次，确认变成 0 或 10。

## DRIFT 怎么修

逐条看差异行，每条都能落到一个具体动作：

| 差异 | 怎么改 |
|---|---|
| `缺少方法 X` | 读宿主产物里该服务的类，确认方法是不是改名或挪到了别的服务；改插件调用，或走降级路径 |
| `未提供` | 该服务在这个宿主上没挂载。先确认清单里的服务名对不对，再确认它是不是被合并进了别的包 |
| `成员未能判定` | 宿主产物解析失败，看输出的 parseFailures。这是检查的局限，别当成宿主变了 |
| 插槽 `未声明` | 槽位名写错或宿主改名了。宿主没声明的槽位会让那块界面**静默消失**，不报错 |
| 插槽 `kind`/`scope` 变了 | 注册方式要跟着改，参照宿主里别的插件的注册代码 |
| `包不存在` | 清单里的包名过时了，或宿主把包合掉了 |

改完必须重新记录参照：`npm run compat:baseline`，然后 `npm run compat` 确认 UNCHANGED。

## 两个不在差异行里的坑

**注册 id 必须等于包名。** 用短名注册的插件在宿主里会报「bundle loaded without registering」，而界面上只表现为一片空白，看不出原因。这条靠 `check-registration` 那类脚本盯，检查本身查不出来。

**降级路径会悄悄变成主路径。** 插件对旧宿主保留了回退（例如 `sessions.open` → `uiWorkspace.openSession`）时，宿主升级后如果新路径其实不可用，回退分支就成了唯一活着的代码。确认新路径是主路径之后再删旧分支。

## 适配另一个仓库时的起点

`dsh-workspace-manager` 是这套东西的样板，四份都接好了：`dsh-workspace-manager`、`dsh-temptask`、`dsh-run-deck`、`dsh-taskoutsource`。

新增仓库时，清单从代码里读出来而不是凭印象写：`grep -o "ctx\.[a-zA-Z]*\.[a-zA-Z]*" src/*.ts | sort -u` 给出服务与方法，`grep -o "slots\.inject('[a-z.]*'" src/*.tsx` 给出插槽。写完先跑一次不带参照的检查，它会把清单里写错的方法名当场报出来——这比等宿主升级才发现要早得多。

## 定时任务怎么用这套

多仓库一次跑完用总表脚本（在 `dsh-workspace-manager` 下）：

```sh
node scripts/compat-all.mjs --quiet
```

退出码取四个仓库里最严重的那个：`30` > `20` > `10` > `0`。`--quiet` 在全部正常时只输出一行，适合定时任务直接判断。

prompt 只写按退出码分流：0 就回一行结论别展开；10 逐仓库列差异给判断；20 最高优先级说明会被拒载；30 说明原因。需要改代码时按仓库开子代理并行做。

检查在 UNCHANGED 时只花几秒和零模型成本，所以按天跑也可以。宿主停机期间定时投递只补最近一次，不会积压。

上游有一个比读 diff 更快的消息源：官方仓库 `docs/upgrade-guide/<版本>/` 逐条列了对外破坏性变更，`git pull` 一下看有没有新目录即可。

## 边界

- 只比对声明层面的事实，不判断行为是否一致。方法签名加了必填参数、返回值形状变了，它看不出来——那类改动靠仓库自己的测试和快速回归检查。
- 服务名和方法都在，不代表插件一定正常：运行期错误仍要靠实际装载一次来暴露。
- 服务名和方法**不在**时，要在插件里找对应的 `ctx.get` 降级分支，确认它是有意的兼容处理还是遗漏。
