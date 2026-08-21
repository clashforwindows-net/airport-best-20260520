# 机场自动化运维手册｜把"手动折腾"变成"定时任务"（2026-05-20 专题）

> 本仓库是「2026 年最佳机场推荐」系列的**自动化运维专项**。
> 核心命题只有一句：**凡是你每周要手动做第二次的事，都应该写成脚本让它自己跑。**
>
> 订阅更新、节点测速、失效检测、配置分发、多设备同步、到期提醒——全部可以自动化。
> 本篇给出可直接落地的脚本、定时任务配置和 CI/CD 流水线。

---

## 这篇解决什么问题

如果你符合以下任意 3 条，这篇就是给你写的：

- [ ] 每次机场换订阅域名，你都要手动改一遍所有设备
- [ ] 每天早上第一件事是打开客户端点"更新订阅"
- [ ] 不知道哪个节点昨晚挂了，只能一个一个点测速
- [ ] 家里 Windows / Mac / 手机 / 路由器四套配置，规则各不相同
- [ ] 订阅到期了才发现，断网半天
- [ ] 换了机场就要重新配一遍分流规则
- [ ] 想给家人共享，但每人配置都得手动教一遍

**自动化的收益不是"省时间"，而是"消除人为遗漏"。** 手动流程一定会漏，脚本不会。

---

## 目录

- [第一章：自动化分层模型](#第一章自动化分层模型)
- [第二章：订阅自动更新与校验](#第二章订阅自动更新与校验)
- [第三章：节点自动测速与优选](#第三章节点自动测速与优选)
- [第四章：定时任务配置大全](#第四章定时任务配置大全)
- [第五章：多设备批量分发](#第五章多设备批量分发)
- [第六章：配置自动化测试](#第六章配置自动化测试)
- [第七章：GitHub Actions 流水线](#第七章github-actions-流水线)
- [第八章：到期与流量自动提醒](#第八章到期与流量自动提醒)
- [第九章：自愈：故障自动切换](#第九章自愈故障自动切换)
- [第十章：运维最佳实践 20 条](#第十章运维最佳实践-20-条)
- [机场选择：自动化友好度评估](#机场选择自动化友好度评估)
- [推荐服务与资源](#推荐服务与资源)

---

## 第一章：自动化分层模型

不要一上来就写复杂脚本。按下面五层，从上到下逐步实施，每层都能独立产生价值。

| 层级 | 名称 | 做什么 | 投入 | 收益 |
|------|------|-------|------|------|
| L0 | 手动 | 全靠点鼠标 | 0 | 0 |
| L1 | 脚本化 | 常用操作写成脚本，手动触发 | 1 小时 | 单次操作从 3 分钟到 3 秒 |
| L2 | 定时化 | 脚本挂到计划任务/cron | 30 分钟 | 完全不用记 |
| L3 | 集中化 | 一处生成配置，分发到所有设备 | 3 小时 | 改一次生效全家 |
| L4 | 自愈化 | 检测异常自动切换/回滚 | 1 天 | 故障时间从小时级到分钟级 |

**建议路线**：先做 L1+L2（订阅更新 + 测速），一周内就能感受到差别；
L3 在设备超过 3 台时才值得做；L4 只有对可用性敏感（远程办公、家人共用）才需要。

---

## 第二章：订阅自动更新与校验

### 为什么不能直接 curl 覆盖配置

最常见的自动化事故：脚本半夜跑，机场服务器抖了一下返回 502，
脚本把 502 的 HTML 写进了 `config.yaml`，第二天全家断网。

**正确流程五步走**：

```
下载到临时文件 → 校验 HTTP 状态 → 校验 YAML 合法 → 校验节点数量合理 → 备份旧配置 → 原子替换
```

### Bash 版（Linux / macOS / 路由器）

```bash
#!/usr/bin/env bash
# 订阅安全更新脚本 update-sub.sh
# 特性：多订阅源回退、YAML 校验、节点数量下限校验、自动备份、失败不覆盖
set -uo pipefail

CONF_DIR="${HOME}/.config/clash"
CONF="${CONF_DIR}/config.yaml"
BAK_DIR="${CONF_DIR}/backups"
TMP="$(mktemp)"
MIN_PROXIES=5          # 节点数低于此值视为异常订阅
UA="clash-verge/2.0"

# 主订阅 + 备用订阅（备用可以是同机场的备用域名，或另一家机场）
SUBS=(
  "${SUB_PRIMARY:?需要设置 SUB_PRIMARY 环境变量}"
  "${SUB_BACKUP:-}"
)

mkdir -p "$BAK_DIR"
log() { printf '[%s] %s\n' "$(date '+%F %T')" "$*"; }

validate() {
  local f="$1"
  # 1) 非空
  [[ -s "$f" ]] || { log "校验失败：文件为空"; return 1; }
  # 2) 不是 HTML 错误页
  head -c 200 "$f" | grep -qiE '<html|<!doctype' && { log "校验失败：返回了 HTML"; return 1; }
  # 3) YAML 合法 + 节点数达标
  python3 - "$f" "$MIN_PROXIES" <<'PY' || return 1
import sys, yaml
path, minp = sys.argv[1], int(sys.argv[2])
d = yaml.safe_load(open(path, encoding='utf-8'))
assert isinstance(d, dict), 'YAML 根节点不是字典'
ps = d.get('proxies') or []
assert len(ps) >= minp, f'节点数过少: {len(ps)} < {minp}'
assert d.get('proxy-groups'), '缺少 proxy-groups'
print(f'YAML OK, proxies={len(ps)}, groups={len(d["proxy-groups"])}')
PY
  return $?
}

ok=0
for url in "${SUBS[@]}"; do
  [[ -z "$url" ]] && continue
  log "尝试下载: ${url%%\?*}?<redacted>"
  if curl -fsSL --max-time 30 --retry 2 --retry-delay 3 \
        -A "$UA" "$url" -o "$TMP" && validate "$TMP"; then
    ok=1; break
  fi
  log "该订阅源失败，尝试下一个"
done

if [[ "$ok" -ne 1 ]]; then
  log "全部订阅源失败，保留原配置不动"
  rm -f "$TMP"; exit 1
fi

# 备份 + 原子替换 + 保留最近 10 份
[[ -f "$CONF" ]] && cp "$CONF" "${BAK_DIR}/config-$(date +%Y%m%d-%H%M%S).yaml"
ls -1t "${BAK_DIR}"/config-*.yaml 2>/dev/null | tail -n +11 | xargs -r rm -f
mv "$TMP" "$CONF"
log "配置已更新"

# 热重载（不中断连接）
CTRL="http://127.0.0.1:9090"
curl -s -X PUT "${CTRL}/configs?force=true" \
  -H 'Content-Type: application/json' \
  ${CLASH_SECRET:+-H "Authorization: Bearer ${CLASH_SECRET}"} \
  -d "{\"path\":\"${CONF}\"}" >/dev/null && log "已热重载" || log "热重载失败，请手动重启"
```

### PowerShell 版（Windows）

```powershell
<#
  订阅安全更新（Windows）
  用法：.\Update-Subscription.ps1 -Primary $env:SUB_PRIMARY -Backup $env:SUB_BACKUP
#>
param(
    [Parameter(Mandatory)][string]$Primary,
    [string]$Backup = '',
    [int]$MinProxies = 5,
    [string]$Controller = 'http://127.0.0.1:9090',
    [string]$Secret = ''
)

$confDir = Join-Path $env:USERPROFILE '.config\clash'
$conf    = Join-Path $confDir 'config.yaml'
$bakDir  = Join-Path $confDir 'backups'
New-Item -ItemType Directory -Path $bakDir -Force | Out-Null
$tmp = [System.IO.Path]::GetTempFileName()

function Test-Config([string]$Path, [int]$Min) {
    if (-not (Test-Path $Path) -or (Get-Item $Path).Length -eq 0) { return $false }
    $head = Get-Content $Path -TotalCount 3 -Encoding utf8 -ErrorAction SilentlyContinue
    if ($head -match '(?i)<html|<!doctype') { Write-Warning '返回了 HTML'; return $false }
    $text = Get-Content $Path -Raw -Encoding utf8
    # 轻量校验：不引入 YAML 库，用结构特征判断
    if ($text -notmatch '(?m)^proxies:')       { Write-Warning '缺少 proxies';      return $false }
    if ($text -notmatch '(?m)^proxy-groups:')  { Write-Warning '缺少 proxy-groups'; return $false }
    $count = ([regex]::Matches($text, '(?m)^\s{2}-\s+\{?\s*name:')).Count
    if ($count -lt $Min) { Write-Warning "节点数过少: $count"; return $false }
    Write-Host "校验通过，节点数 $count" -ForegroundColor Green
    return $true
}

$ok = $false
foreach ($url in @($Primary, $Backup) | Where-Object { $_ }) {
    try {
        Invoke-WebRequest -Uri $url -OutFile $tmp -TimeoutSec 30 -UseBasicParsing `
            -Headers @{ 'User-Agent' = 'clash-verge/2.0' }
        if (Test-Config $tmp $MinProxies) { $ok = $true; break }
    } catch { Write-Warning "下载失败: $($_.Exception.Message)" }
}

if (-not $ok) { Write-Error '全部订阅源失败，保留原配置'; Remove-Item $tmp -Force; exit 1 }

if (Test-Path $conf) {
    Copy-Item $conf (Join-Path $bakDir ("config-{0}.yaml" -f (Get-Date -Format 'yyyyMMdd-HHmmss')))
    Get-ChildItem $bakDir -Filter 'config-*.yaml' |
        Sort-Object LastWriteTime -Descending | Select-Object -Skip 10 | Remove-Item -Force
}
Move-Item $tmp $conf -Force
Write-Host '配置已更新' -ForegroundColor Green

$hdr = @{ 'Content-Type' = 'application/json' }
if ($Secret) { $hdr['Authorization'] = "Bearer $Secret" }
try {
    Invoke-RestMethod "$Controller/configs?force=true" -Method Put -Headers $hdr `
        -Body (@{ path = $conf } | ConvertTo-Json) -TimeoutSec 10 | Out-Null
    Write-Host '已热重载' -ForegroundColor Green
} catch { Write-Warning '热重载失败，请手动重启客户端' }
```

**关键设计点**：失败时**绝不覆盖**原配置。宁可用旧配置多跑一天，也不要写坏配置全家断网。

---

## 第三章：节点自动测速与优选

### 测速的三个层次

| 层次 | 测什么 | 耗时 | 能回答的问题 |
|------|-------|------|-------------|
| L1 延迟 | TCP/HTTP 握手时间 | 秒级 | 节点活着吗 |
| L2 带宽 | 固定大小文件下载 | 分钟级 | 能看 4K 吗 |
| L3 场景 | 目标站点可达性 + 出口地区 | 分钟级 | 能解锁吗、能开发吗 |

**只测 L1 是不够的**：很多节点延迟 60ms 但带宽只有 2Mbps，晚高峰完全不可用。

### 自动测速脚本（Python，走内核 API）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
节点自动测速 + 打分 + 输出优选清单
依赖：内核开启 external-controller
用法：python3 speedtest.py --top 8 --out best.json
"""
import argparse
import json
import time
import urllib.request
import urllib.parse

CTRL = 'http://127.0.0.1:9090'
SECRET = ''          # 有 secret 就填
TEST_URL = 'https://www.gstatic.com/generate_204'
TIMEOUT_MS = 3000


def api(path, method='GET'):
    req = urllib.request.Request(f'{CTRL}{path}', method=method)
    if SECRET:
        req.add_header('Authorization', f'Bearer {SECRET}')
    with urllib.request.urlopen(req, timeout=15) as r:
        body = r.read()
        return json.loads(body) if body else {}


def delay(name):
    q = urllib.parse.urlencode({'url': TEST_URL, 'timeout': TIMEOUT_MS})
    try:
        return api(f'/proxies/{urllib.parse.quote(name)}/delay?{q}').get('delay', 9999)
    except Exception:
        return 9999


def score(samples):
    """samples: 同一节点多次延迟。综合可用率 + 中位延迟 + 抖动"""
    alive = [d for d in samples if d < 9999]
    if not alive:
        return 0.0, {'avail': 0, 'median': None, 'jitter': None}
    avail = len(alive) / len(samples)
    alive.sort()
    median = alive[len(alive) // 2]
    jitter = max(alive) - min(alive)
    # 延迟分：<80ms 满分，>400ms 归零
    lat_score = max(0.0, min(1.0, (400 - median) / 320))
    # 抖动分：<30ms 满分，>200ms 归零
    jit_score = max(0.0, min(1.0, (200 - jitter) / 170))
    total = 100 * (0.5 * avail + 0.35 * lat_score + 0.15 * jit_score)
    return round(total, 1), {'avail': round(avail, 2), 'median': median, 'jitter': jitter}


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('--rounds', type=int, default=3, help='每节点测试轮数')
    ap.add_argument('--top', type=int, default=8)
    ap.add_argument('--out', default='best.json')
    args = ap.parse_args()

    proxies = api('/proxies')['proxies']
    # 只测真实节点，跳过选择器/策略组
    targets = [n for n, v in proxies.items()
               if v.get('type') not in ('Selector', 'URLTest', 'Fallback',
                                        'LoadBalance', 'Direct', 'Reject', 'Relay')]
    print(f'待测节点: {len(targets)} 个，轮数 {args.rounds}')

    results = {}
    for r in range(args.rounds):
        print(f'--- 第 {r + 1} 轮 ---')
        for n in targets:
            d = delay(n)
            results.setdefault(n, []).append(d)
            print(f'  {n:<32} {d if d < 9999 else "timeout"}')
        if r < args.rounds - 1:
            time.sleep(5)

    ranked = []
    for n, samples in results.items():
        s, detail = score(samples)
        ranked.append({'name': n, 'score': s, **detail, 'samples': samples})
    ranked.sort(key=lambda x: -x['score'])

    print('\n=== 优选排行 ===')
    print(f'{"节点":<32}{"评分":>7}{"可用率":>8}{"中位延迟":>10}{"抖动":>8}')
    for x in ranked[:args.top]:
        print(f'{x["name"]:<32}{x["score"]:>7}{x["avail"]:>8}'
              f'{str(x["median"]):>10}{str(x["jitter"]):>8}')

    dead = [x['name'] for x in ranked if x['score'] == 0]
    if dead:
        print(f'\n⚠ 完全不可用节点 {len(dead)} 个: {", ".join(dead[:10])}')

    with open(args.out, 'w', encoding='utf-8') as f:
        json.dump(ranked, f, ensure_ascii=False, indent=2)
    print(f'\n完整结果已写入 {args.out}')

    # 自动切换到最优节点（可选）
    if ranked and ranked[0]['score'] > 60:
        best = ranked[0]['name']
        try:
            req = urllib.request.Request(
                f'{CTRL}/proxies/' + urllib.parse.quote('PROXY'),
                data=json.dumps({'name': best}).encode(), method='PUT')
            req.add_header('Content-Type', 'application/json')
            if SECRET:
                req.add_header('Authorization', f'Bearer {SECRET}')
            urllib.request.urlopen(req, timeout=10)
            print(f'已将策略组 PROXY 切至: {best}')
        except Exception as e:
            print(f'自动切换失败（策略组名可能不是 PROXY）: {e}')


if __name__ == '__main__':
    main()
```

### 场景化探测（L3）

延迟好 ≠ 你要用的站点能用。加一层业务探测：

```bash
#!/usr/bin/env bash
# 场景可达性探测：解锁 / 开发 / 办公
PROXY="http://127.0.0.1:7890"
declare -A T=(
  [Netflix]="https://www.netflix.com/title/81280792"
  [YouTube]="https://www.youtube.com/generate_204"
  [GitHub]="https://api.github.com/zen"
  [NPM]="https://registry.npmjs.org/-/ping"
  [Docker]="https://registry-1.docker.io/v2/"
  [OpenAI]="https://api.openai.com/v1/models"
)
printf '%-10s %-6s %-8s\n' 场景 状态 耗时
for k in "${!T[@]}"; do
  s=$(date +%s%3N)
  code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 12 -x "$PROXY" "${T[$k]}")
  e=$(date +%s%3N)
  printf '%-10s %-6s %-8s\n' "$k" "$code" "$((e-s))ms"
done
echo "--- 出口信息 ---"
curl -s -x "$PROXY" https://ipinfo.io/json | python3 -m json.tool | grep -E 'country|region|org'
```

---

## 第四章：定时任务配置大全

### Windows 计划任务（推荐用 PowerShell 注册，可复现）

```powershell
# 每 6 小时更新订阅；每天 21:30 晚高峰测速
$ps = (Get-Command powershell).Source
$dir = "$env:USERPROFILE\clash-ops"

# 任务一：订阅更新
$a1 = New-ScheduledTaskAction -Execute $ps `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$dir\Update-Subscription.ps1`""
$t1 = New-ScheduledTaskTrigger -Once -At (Get-Date).Date.AddHours(3) `
    -RepetitionInterval (New-TimeSpan -Hours 6)
$s1 = New-ScheduledTaskSettingsSet -StartWhenAvailable `
    -DontStopIfGoingOnBatteries -MultipleInstances IgnoreNew
Register-ScheduledTask -TaskName 'Clash-UpdateSub' -Action $a1 -Trigger $t1 `
    -Settings $s1 -Description '机场订阅自动更新（含校验与备份）' -Force

# 任务二：晚高峰测速
$a2 = New-ScheduledTaskAction -Execute 'python' `
    -Argument "`"$dir\speedtest.py`" --rounds 3 --top 8 --out `"$dir\best.json`""
$t2 = New-ScheduledTaskTrigger -Daily -At '21:30'
Register-ScheduledTask -TaskName 'Clash-PeakSpeedTest' -Action $a2 -Trigger $t2 `
    -Settings $s1 -Description '晚高峰节点测速与优选' -Force

Get-ScheduledTask -TaskName 'Clash-*' |
    Select-Object TaskName, State, @{n='NextRun';e={(Get-ScheduledTaskInfo $_).NextRunTime}}
```

### Linux / macOS crontab

```cron
# 编辑：crontab -e
# 订阅更新：每 6 小时（避开整点，减少与他人同时请求）
7 */6 * * *  SUB_PRIMARY="https://..." SUB_BACKUP="https://..." /usr/local/bin/update-sub.sh >> /var/log/clash-sub.log 2>&1

# 晚高峰测速：每天 21:30
30 21 * * *  /usr/bin/python3 /opt/clash-ops/speedtest.py --rounds 3 >> /var/log/clash-speed.log 2>&1

# 场景探测：每 2 小时
15 */2 * * * /opt/clash-ops/scene-check.sh >> /var/log/clash-scene.log 2>&1

# 日志清理：每天 4:00
0 4 * * *    find ~/.config/clash/logs -name '*.log' -mtime +7 -delete

# 到期检查：每天 9:00
0 9 * * *    /opt/clash-ops/expire-check.sh
```

### 路由器 OpenWrt

```bash
# /etc/crontabs/root
5 */6 * * * /root/update-sub.sh
# 生效
/etc/init.d/cron restart
```

**踩坑提醒**：cron 环境变量极其贫瘠，`PATH` 里往往没有 `/usr/local/bin`。
脚本里一律用**绝对路径**，或在脚本头部显式 `export PATH=...`。

### 调度频率建议

| 任务 | 建议频率 | 理由 |
|------|---------|------|
| 订阅更新 | 6-12 小时 | 太频繁会被机场判定异常请求 |
| 延迟测速 | 2-4 小时 | 够用，且不给节点添压 |
| 晚高峰专测 | 每天 1 次（21:00-22:30） | 这才是真实体验时段 |
| 场景探测 | 2-6 小时 | 解锁状态变化没那么快 |
| 到期检查 | 每天 1 次 | 提前 7 天提醒足够 |
| 日志清理 | 每天 1 次 | 防止磁盘写满 |

---

## 第五章：多设备批量分发

### 架构：一处生成，多处消费

```
        ┌──────────────────┐
        │  主机（生成端）    │
        │  base-rules.yaml │  ← 你只维护这一份规则
        │  + 机场订阅       │
        └────────┬─────────┘
                 │ 合并生成
        ┌────────▼─────────┐
        │  局域网 HTTP 服务 │  http://192.168.1.10:8899/config.yaml
        └────────┬─────────┘
      ┌──────────┼──────────┬───────────┐
   Windows      Mac       Android     路由器
```

### 规则与订阅分离（关键设计）

把「机场给的节点」和「你自己的分流规则」彻底分开，换机场时只换节点部分：

```yaml
# base-rules.yaml —— 你自己维护，与机场无关
mixed-port: 7890
allow-lan: true
mode: rule
log-level: error
external-controller: 0.0.0.0:9090

proxy-providers:
  main:
    type: http
    url: "SUB_PRIMARY_PLACEHOLDER"
    interval: 21600
    health-check: { enable: true, url: https://www.gstatic.com/generate_204, interval: 300 }
  backup:
    type: http
    url: "SUB_BACKUP_PLACEHOLDER"
    interval: 43200
    health-check: { enable: true, url: https://www.gstatic.com/generate_204, interval: 600 }

proxy-groups:
  - { name: PROXY,     type: select,  use: [main, backup], proxies: [AUTO, FALLBACK] }
  - { name: AUTO,      type: url-test, use: [main], tolerance: 50, interval: 300 }
  - { name: FALLBACK,  type: fallback, use: [main, backup], interval: 180 }
  - { name: STREAM,    type: select,  use: [main] }
  - { name: DEV,       type: select,  use: [main], proxies: [AUTO] }

rules:
  - DOMAIN-SUFFIX,github.com,DEV
  - DOMAIN-SUFFIX,npmjs.org,DEV
  - DOMAIN-SUFFIX,netflix.com,STREAM
  - DOMAIN-SUFFIX,disneyplus.com,STREAM
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

用 `proxy-providers` 的好处：**订阅节点自动拉取，你的规则永远不被覆盖。**
这一条就能省掉一半的手动工作。

### 分发脚本

```bash
#!/usr/bin/env bash
# 生成并分发配置到局域网
set -euo pipefail
SRC="/opt/clash-ops/base-rules.yaml"
OUT="/srv/clash/config.yaml"
mkdir -p "$(dirname "$OUT")"

sed -e "s#SUB_PRIMARY_PLACEHOLDER#${SUB_PRIMARY}#" \
    -e "s#SUB_BACKUP_PLACEHOLDER#${SUB_BACKUP:-$SUB_PRIMARY}#" \
    "$SRC" > "$OUT"

python3 -c "import yaml;yaml.safe_load(open('$OUT'));print('YAML OK')"
echo "配置已发布: http://$(hostname -I | awk '{print $1}'):8899/config.yaml"

# 局域网静态服务（首次运行）
pgrep -f 'http.server 8899' >/dev/null || \
  (cd /srv/clash && nohup python3 -m http.server 8899 >/dev/null 2>&1 &)
```

各设备只需把订阅地址填成 `http://192.168.1.10:8899/config.yaml`，
以后你改规则、换机场，所有设备下次更新自动生效。

**安全提示**：该地址包含你的订阅链接，**仅限局域网**，不要暴露到公网，也别开端口映射。

---

## 第六章：配置自动化测试

自动化最怕"静默失败"。给配置加测试，改完立刻知道有没有坏。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
配置自动化测试：结构 / 规则 / 冲突 / 泄漏 四类断言
用法：python3 test_config.py config.yaml
退出码非 0 表示测试失败，可直接用于 CI
"""
import sys
import yaml

FAILS, WARNS = [], []


def fail(m): FAILS.append(m)
def warn(m): WARNS.append(m)


def test_structure(d):
    for k in ('proxy-groups', 'rules'):
        if not d.get(k):
            fail(f'缺少必需字段: {k}')
    if not (d.get('proxies') or d.get('proxy-providers')):
        fail('既没有 proxies 也没有 proxy-providers')
    port = d.get('mixed-port') or d.get('port')
    if not port:
        warn('未显式指定端口，将使用默认值')


def test_rules(d):
    rules = d.get('rules', [])
    if not rules:
        return fail('规则为空')
    if not rules[-1].upper().startswith('MATCH'):
        fail('最后一条规则必须是 MATCH（兜底）')
    for i, r in enumerate(rules[:-1]):
        if r.upper().startswith('MATCH'):
            fail(f'第 {i+1} 条出现 MATCH，后续 {len(rules)-i-1} 条规则永不生效')


def test_conflicts(d):
    seen = {}
    for i, r in enumerate(d.get('rules', [])):
        parts = [p.strip() for p in r.split(',')]
        if len(parts) < 3:
            continue
        key = (parts[0].upper(), parts[1].lower())
        if key in seen:
            warn(f'规则重复: {parts[1]} 在第 {seen[key]+1} 与第 {i+1} 条，后者失效')
        else:
            seen[key] = i


def test_leak(d):
    """检查高风险域名是否被直连"""
    risky = ('google', 'youtube', 'github', 'openai', 'netflix', 'telegram')
    for i, r in enumerate(d.get('rules', [])):
        parts = [p.strip() for p in r.split(',')]
        if len(parts) >= 3 and parts[2].upper() == 'DIRECT':
            if any(x in parts[1].lower() for x in risky):
                fail(f'第 {i+1} 条把 {parts[1]} 指向 DIRECT，疑似泄漏')


def test_groups(d):
    names = {g['name'] for g in d.get('proxy-groups', []) if 'name' in g}
    builtin = {'DIRECT', 'REJECT', 'REJECT-DROP', 'PASS', 'COMPATIBLE'}
    for i, r in enumerate(d.get('rules', [])):
        parts = [p.strip() for p in r.split(',')]
        target = parts[-1]
        if target.upper() in builtin:
            continue
        if target not in names and not (d.get('proxies') and
           any(p.get('name') == target for p in d['proxies'])):
            fail(f'第 {i+1} 条引用了不存在的策略组/节点: {target}')
    for g in d.get('proxy-groups', []):
        if not g.get('proxies') and not g.get('use'):
            fail(f'策略组 {g.get("name")} 既无 proxies 也无 use，加载会失败')


def main(path):
    try:
        d = yaml.safe_load(open(path, encoding='utf-8'))
    except Exception as e:
        print(f'✗ YAML 解析失败: {e}')
        return 2
    if not isinstance(d, dict):
        print('✗ 根节点不是字典')
        return 2

    for t in (test_structure, test_rules, test_conflicts, test_leak, test_groups):
        t(d)

    print(f'节点数: {len(d.get("proxies") or [])}  '
          f'providers: {len(d.get("proxy-providers") or {})}  '
          f'组数: {len(d.get("proxy-groups") or [])}  '
          f'规则数: {len(d.get("rules") or [])}')
    for w in WARNS:
        print(f'⚠ {w}')
    for f_ in FAILS:
        print(f'✗ {f_}')
    if not FAILS:
        print('✓ 全部测试通过')
    return 1 if FAILS else 0


if __name__ == '__main__':
    sys.exit(main(sys.argv[1] if len(sys.argv) > 1 else 'config.yaml'))
```

---

## 第七章：GitHub Actions 流水线

把规则文件放进私有仓库，每次 push 自动测试并生成成品配置。

```yaml
# .github/workflows/build-config.yml
name: build-clash-config

on:
  push:
    paths: ['base-rules.yaml', 'rulesets/**', 'test_config.py']
  schedule:
    - cron: '17 19 * * *'      # 每天 UTC 19:17 ≈ 北京 03:17
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install deps
        run: pip install pyyaml

      - name: Render config
        env:
          SUB_PRIMARY: ${{ secrets.SUB_PRIMARY }}
          SUB_BACKUP: ${{ secrets.SUB_BACKUP }}
        run: |
          python - <<'PY'
          import os, pathlib
          t = pathlib.Path('base-rules.yaml').read_text(encoding='utf-8')
          t = t.replace('SUB_PRIMARY_PLACEHOLDER', os.environ['SUB_PRIMARY'])
          t = t.replace('SUB_BACKUP_PLACEHOLDER',
                        os.environ.get('SUB_BACKUP') or os.environ['SUB_PRIMARY'])
          pathlib.Path('dist').mkdir(exist_ok=True)
          pathlib.Path('dist/config.yaml').write_text(t, encoding='utf-8')
          print('rendered')
          PY

      - name: Test config
        run: python test_config.py dist/config.yaml

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: clash-config
          path: dist/config.yaml
          retention-days: 7
```

**红线**：订阅链接一律放 **Secrets**，永远不要提交进仓库。
仓库必须是 **private**，产物用 artifact 而不是 Pages（Pages 是公开的）。

### 自建同步：私有 Gist 分发

```bash
#!/usr/bin/env bash
# 把渲染好的配置更新到私有 Gist，供各设备订阅
GIST_ID="your_private_gist_id"
TOKEN="${GH_TOKEN:?}"
CONTENT=$(python3 -c "import json,sys;print(json.dumps(open('dist/config.yaml',encoding='utf-8').read()))")
curl -sS -X PATCH "https://api.github.com/gists/${GIST_ID}" \
  -H "Authorization: token ${TOKEN}" \
  -H 'Accept: application/vnd.github+json' \
  -d "{\"files\":{\"config.yaml\":{\"content\":${CONTENT}}}}" \
  | python3 -c "import json,sys;print('updated:',json.load(sys.stdin)['updated_at'])"
```

---

## 第八章：到期与流量自动提醒

机场订阅一般在响应头里带用户信息，可以直接解析出到期时间和流量。

```bash
#!/usr/bin/env bash
# 到期与流量检查：解析订阅响应头 subscription-userinfo
URL="${SUB_PRIMARY:?}"
INFO=$(curl -sSI --max-time 20 -A 'clash-verge/2.0' "$URL" \
        | tr -d '\r' | grep -i '^subscription-userinfo:' | cut -d' ' -f2-)

[[ -z "$INFO" ]] && { echo "该机场未返回 subscription-userinfo 头"; exit 0; }

parse() { echo "$INFO" | tr ';' '\n' | grep -i "$1" | cut -d= -f2 | tr -d ' '; }
up=$(parse upload); down=$(parse download); total=$(parse total); expire=$(parse expire)

python3 - "$up" "$down" "$total" "$expire" <<'PY'
import sys, time, datetime
up, down, total, expire = (int(x or 0) for x in sys.argv[1:5])
GB = 1024 ** 3
used = up + down
pct = used / total * 100 if total else 0
print(f'已用流量: {used/GB:.2f} GB / {total/GB:.2f} GB  ({pct:.1f}%)')
if expire:
    left = (expire - time.time()) / 86400
    print(f'到期时间: {datetime.datetime.fromtimestamp(expire):%Y-%m-%d}  剩余 {left:.1f} 天')
    if left < 7:
        print('⚠ 即将到期，请及时续费')
if pct > 85:
    print('⚠ 流量即将耗尽，请调整使用策略或升级套餐')
PY
```

Windows 桌面通知：

```powershell
function Show-Toast([string]$Title, [string]$Msg) {
    Add-Type -AssemblyName System.Windows.Forms
    $n = New-Object System.Windows.Forms.NotifyIcon
    $n.Icon = [System.Drawing.SystemIcons]::Information
    $n.BalloonTipTitle = $Title
    $n.BalloonTipText  = $Msg
    $n.Visible = $true
    $n.ShowBalloonTip(10000)
    Start-Sleep -Seconds 11
    $n.Dispose()
}
Show-Toast '机场提醒' '订阅将在 5 天后到期，流量已用 88%'
```

---

## 第九章：自愈：故障自动切换

### 决策树

```
探测失败
  ├─ 只有单个节点失败      → 切同组其他节点（url-test 自动完成）
  ├─ 整组失败，其他组正常  → 切换策略组（HK → JP/US）
  ├─ 全部节点失败
  │    ├─ 订阅可下载       → 疑似机房/线路问题，切备用订阅
  │    └─ 订阅不可下载
  │         ├─ 直连也不通  → 本地网络问题，不要乱切
  │         └─ 直连通      → 订阅域名被墙/机场故障，用备用域名
  └─ 恢复后              → 回切主线路并发送恢复通知
```

### 看门狗脚本

```bash
#!/usr/bin/env bash
# 机场看门狗：连续失败自动降级，恢复自动回切
set -uo pipefail
CTRL="http://127.0.0.1:9090"
PROXY="http://127.0.0.1:7890"
GROUP="PROXY"
PRIMARY="AUTO"; SECONDARY="FALLBACK"
FAIL=0; MAX_FAIL=3; STATE="primary"
auth=(); [[ -n "${CLASH_SECRET:-}" ]] && auth=(-H "Authorization: Bearer ${CLASH_SECRET}")

switch() {
  curl -s -X PUT "${CTRL}/proxies/${GROUP}" "${auth[@]}" \
    -H 'Content-Type: application/json' -d "{\"name\":\"$1\"}" >/dev/null
  echo "[$(date '+%F %T')] 已切换至 $1"
}

while true; do
  if curl -s -o /dev/null --max-time 8 -x "$PROXY" https://www.gstatic.com/generate_204; then
    if [[ "$STATE" == "secondary" && $FAIL -eq 0 ]]; then
      switch "$PRIMARY"; STATE="primary"
      echo "[$(date '+%F %T')] 主线路已恢复"
    fi
    FAIL=0
  else
    FAIL=$((FAIL+1))
    echo "[$(date '+%F %T')] 探测失败 ${FAIL}/${MAX_FAIL}"
    if [[ $FAIL -ge $MAX_FAIL && "$STATE" == "primary" ]]; then
      # 先确认不是本地断网
      if curl -s -o /dev/null --max-time 5 https://www.baidu.com; then
        switch "$SECONDARY"; STATE="secondary"
      else
        echo "[$(date '+%F %T')] 本地网络异常，不做切换"
      fi
      FAIL=0
    fi
  fi
  sleep 30
done
```

**重要**：自愈脚本一定要有"**本地网络健康检查**"这一步，否则家里断网时它会疯狂乱切，
把配置搅得一团糟。

---

## 第十章：运维最佳实践 20 条

1. **一切配置进版本控制**，订阅链接进 Secrets，永不入库
2. **改配置前先备份**，保留最近 10 份，且备份带时间戳
3. **失败不覆盖**：校验不通过就保留旧配置
4. **规则与节点分离**，用 `proxy-providers` 而不是把节点写死
5. **一处生成，多处消费**，不要在每台设备各自维护规则
6. **定时任务错峰**，别都放在整点，避开机场请求高峰
7. **测速要测晚高峰**，凌晨测出来的数据没有参考价值
8. **打分而非单指标**，可用率 + 中位延迟 + 抖动三者结合
9. **自动化必须可观测**，脚本要写日志，日志要能看懂
10. **告警分级**，P3 只记录、P1 才推送手机
11. **自愈前先自检**，区分"机场挂了"和"我家断网了"
12. **备用订阅常备**，最好来自不同服务商，避免同时挂
13. **UA 要合规**，用客户端标准 UA 拉订阅，别用裸 curl
14. **不要高频拉订阅**，6 小时一次足够，1 分钟一次会被封
15. **脚本用绝对路径**，cron 环境没有你想象的 PATH
16. **敏感信息脱敏**，日志和报错里不要出现 token/UUID
17. **保留回滚能力**，任何自动化都要能一键回到上一个好状态
18. **变更记录**：每次改规则写一行 changelog，排错时救命
19. **每季度做一次演练**：手动断掉主订阅，看自愈是否真的生效
20. **别过度工程**：3 台设备以内，L1+L2 就够，不必上 CI/CD

---

## 机场选择：自动化友好度评估

自动化能不能落地，一半取决于机场自身的接口质量。这是本仓库独有的评估维度：

| 维度 | 优秀 | 及格 | 不适合自动化 |
|------|------|------|-------------|
| 订阅稳定性 | 域名多年不变 + 多备份地址 | 偶尔变更且提前通知 | 频繁换域名，脚本天天坏 |
| 用户信息头 | 返回完整 `subscription-userinfo` | 只返回流量 | 什么都不返回，无法自动提醒 |
| 请求频率限制 | 明确说明允许频率 | 宽松未说明 | 稍频繁就 429/封号 |
| 节点命名 | 规范可解析（地区-序号-倍率） | 含地区 | 纯 emoji/随机串，脚本无法分组 |
| 节点变更 | 提前公告，命名保持稳定 | 事后公告 | 静默替换，url-test 全乱 |
| 多协议支持 | 提供多种协议订阅端点 | 单一 | 只有一种且不支持 UDP |
| 状态页 | 独立 status + 历史记录 | 群公告 | 无 |
| 客户端兼容 | 同一订阅兼容主流客户端 | 需手动转换 | 需专用客户端，无法脚本化 |

**结论**：做自动化要选**订阅地址稳定、节点命名规范、返回用户信息头**的服务商。
本系列长期推荐 [ClashVIP](https://clashvip.net)（订阅稳定、命名规范、支持多协议与 UDP relay、
返回标准用户信息头，便于脚本化管理）。更多服务商对比见 [nav.clashvip.net](https://nav.clashvip.net)，
配置进阶教程见 [clashhub.net](https://clashhub.net)，真实使用反馈见 [bbs.clashhub.net](https://bbs.clashhub.net)。

如果你需要一台常驻机器来跑这些定时任务（局域网分发、看门狗、日志归档），
低配 VPS 或家里的小主机都够用，选购参考 [vpsvip.net](https://vpsvip.net)。
Windows 客户端下载见 [clash-for-windows.net](https://clash-for-windows.net)。

---

## 常见问题

**Q1：自动测速会不会被机场认为是滥用？**
延迟测速走的是内核的 `/proxies/{name}/delay`，请求很轻。但**带宽测速**（大文件下载）
频繁跑会真实消耗流量，建议每天不超过 1-2 次，且用小文件（10-50MB）估算。

**Q2：为什么我的定时任务在 Windows 上不执行？**
三个常见原因：任务未勾选"不管用户是否登录都运行"、脚本路径含空格未加引号、
执行策略拦截（需要 `-ExecutionPolicy Bypass`）。

**Q3：`proxy-providers` 和直接写 `proxies` 哪个好？**
只要客户端支持，一律用 `proxy-providers`。它让"节点"和"规则"解耦，是自动化的地基。

**Q4：多设备分发一定要自建 HTTP 服务吗？**
不是。私有 Gist、私有对象存储、Syncthing 同步文件都行。
局域网 HTTP 最简单，但只能在家生效。

**Q5：自愈脚本会不会和 url-test 打架？**
会。分工要明确：`url-test` 负责**组内**换节点，看门狗负责**跨组/跨订阅**切换。
不要让两者都去改同一个策略组。

**Q6：能不能全托管给机场的智能节点？**
可以，也确实最省事。但你会失去可观测性与举证能力。
建议：日常靠机场的 url-test，出问题时用本篇脚本自查。

---

## 免责声明

1. 本仓库仅提供技术信息与脚本参考，不参与任何商业活动
2. 所有脚本请在理解代码后使用，涉及配置覆盖的操作请先备份
3. 请勿高频请求订阅接口，遵守服务商使用条款
4. 请遵守当地法律法规使用网络服务
5. 请勿用于任何违法用途

## 许可证

MIT License

---
**本篇专题**：自动化运维 ｜ **系列**：2026 年最佳机场推荐
更新时间：2026-08-21
