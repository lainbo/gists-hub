# Clash 脚本说明

本目录保存 Clash/mihomo 规则的生成和转换脚本。

## fetchDirectAppRules.js

用于生成 `src/Clash/List/CustomDirectApp.list`。

这个脚本会拉取多个外部 Clash 规则列表，过滤空行和注释，排序、去重后合并为一个规则源文件。下载失败时会自动重试，最终失败会让任务以非零状态退出。该文件每天会在 GitHub Actions 中重新生成，不建议手工修改。

执行命令：

```sh
pnpm run generateDirectAppList
```

## fetchAppleAIRules.js

用于同步 `src/Clash/List/AppleAI.list`。

这个脚本会从 `RocM301/Apple-Rule` 下载 Apple AI 规则，过滤空行、注释和无法实际命中的 `DOMAIN-KEYWORD,siri` 后写入本地规则源。下载失败时会自动重试，最终失败会让任务以非零状态退出。该文件每天会在 GitHub Actions 中重新生成，不建议手工修改。

执行命令：

```sh
pnpm run generateAppleAIList
```

## list2yaml.js

用于把 `src/Clash/List/*.list` 转换为 `src/Clash/Yaml/*.yaml`。

`Yaml/` 是派生成品目录，不建议手工修改。每次生成前会清理旧的 YAML 成品，避免源规则删除后留下失效文件。需要维护规则时应修改 `List/` 中的源文件。

执行命令：

```sh
pnpm run generateClashYaml
```

## generateMrsRules.js

用于把 `src/Clash/List/*.list` 拆分并转换为 `src/Clash/MRS/*`。

脚本职责：

1. 读取 `src/Clash/List/*.list`。
2. 将 `DOMAIN`、`DOMAIN-SUFFIX` 转为 domain provider 临时输入。
3. 将 `IP-CIDR`、`IP-CIDR6` 转为 ipcidr provider 临时输入。
4. 将 `DOMAIN-KEYWORD`、`PROCESS-NAME`、`DST-PORT`、`IP-ASN` 等无法转换为 `mrs` 的规则写入 `<RuleName>.classical.list`。
5. 调用 `mihomo convert-ruleset domain text` 生成 `<RuleName>.domain.mrs`。
6. 调用 `mihomo convert-ruleset ipcidr text` 生成 `<RuleName>.ipcidr.mrs`。
7. 先在临时目录生成，全部成功后再更新 `MRS/`，并清理源规则已删除的旧成品；生成失败时 `MRS/` 保持不变。

分类逻辑故意使用白名单：

```text
DOMAIN, DOMAIN-SUFFIX -> domain mrs
IP-CIDR, IP-CIDR6     -> ipcidr mrs
其它规则类型          -> classical list
```

这样新增未知规则类型时不会被误转，也不会丢失。需要支持更多类型时，先确认 mihomo `mrs` 是否支持对应 `behavior`，再修改脚本分类。

执行命令：

```sh
pnpm run generateClashMrs
```

也可以一次同步外部规则源并生成 Clash 全部派生产物：

```sh
pnpm run generateClashRules
```

提交前使用的轻量派生命令：

```sh
pnpm run generateClashDerived
```

它只运行 `generateClashYaml` 和 `generateClashMrs`，不运行 `generateDirectAppList` 或 `generateAppleAIList`。这样本地提交不会因为外部规则网络请求改变 `CustomDirectApp.list` 或 `AppleAI.list`，但仍能确保现有 `List` 改动同步到 `Yaml`、`MRS` 和残留 `classical` 文件。

## GitHub Actions 顺序

推荐在自动任务中按以下顺序执行：

```sh
pnpm run generateDirectAppList
pnpm run generateAppleAIList
pnpm run generateClashYaml
pnpm run generateClashMrs
pnpm run generateQxList
```

原因是 `CustomDirectApp.list` 和 `AppleAI.list` 都是脚本同步的源规则，必须先更新它们，再生成 `Yaml/`、`MRS/` 和 `src/QuantumultX/List/` 成品。

本地 pre-commit hook 当前会执行：

```sh
pnpm run pre-commit-tasks && git add .
```

其中 `pre-commit-tasks` 只包含本地派生任务：`generateClashDerived` 和 `generateQxList`。提交时会自动把重新生成的 Clash 派生成品加入提交，但不会执行 `syncQx` / `syncLoon` 这类上传任务。

## MRS 生成依赖

生成 `.mrs` 需要安装 mihomo，并确保命令行可以直接执行 `mihomo`。

官方 rule-provider 文档说明：`format` 支持 `yaml` / `text` / `mrs`，但 `mrs` 目前只支持 `behavior: domain` 和 `behavior: ipcidr`。转换命令形态如下：

```sh
mihomo convert-ruleset domain text input.domain.txt output.domain.mrs
mihomo convert-ruleset ipcidr text input.ipcidr.txt output.ipcidr.mrs
```

macOS 本地建议用 Homebrew 安装：

```sh
brew install mihomo
```

GitHub Actions 建议下载对应 Linux amd64 release 二进制，或使用可复现的安装步骤把 `mihomo` 放入 `PATH`。

本仓库的 GitHub Actions 当前会从 `MetaCubeX/mihomo` latest release 查找 `mihomo-linux-amd64-v1-*.gz`，解压后放入 `/usr/local/bin/mihomo`。

## 配置校验注意

可以用下面的命令做 mihomo 配置测试：

```sh
mihomo -t -d /tmp/mihomo-check -f src/Clash/RemoteConfig/Lainbo-advanced.local.yaml
```

`-d /tmp/mihomo-check` 是为了避免 mihomo 在沙盒或受限环境下尝试写入用户目录。

如果机器处于 fake-ip/TUN 环境，或者 GitHub 解析被代理链路影响，测试可能失败在 geodata 下载阶段，例如 `can't download MMDB` 或 `dns resolve failed`。这种失败不等价于 MRS provider 配置错误。先用 YAML 解析和 RULE-SET provider 存在性检查确认结构问题：

```sh
ruby -e "require 'yaml'; data = YAML.load_file('src/Clash/RemoteConfig/Lainbo-advanced.local.yaml'); providers = data.fetch('rule-providers').keys; missing = []; data.fetch('rules').each { |rule| parts = rule.split(',', 3); missing << parts[1] if parts[0] == 'RULE-SET' && !providers.include?(parts[1]) }; abort(missing.join(%(\n))) unless missing.empty?; puts 'yaml ok'; puts 'all RULE-SET providers exist'"
```

参考文档：

- https://wiki.metacubex.one/config/rule-providers/
- https://wiki.metacubex.one/en/config/rule-providers/
