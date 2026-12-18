# 伺服器與 PVE 主機：安裝與偵測設定

先完成[共通前置](安裝設定-共通前置與規則發布.md)。四站伺服器一律使用 `<site>-servers`，labels 為 `asset_type=server`，再以 `asset_role` 區分 pve、ad、web、database 等。以下是待實機測試的配置，不在文件工作區執行正式變更。

## 1. Windows Server／AD

### 1.1 安裝與分類

1. 先記錄 OS、服務角色、維護窗口與原稽核政策，確認 Agent 與 OS 支援矩陣；DC 先選非唯一控制站的測試／維護窗口。
2. 按[使用者電腦的 Windows MSI 流程](安裝設定-一般使用者電腦.md)下載、驗證簽章並安裝；只將群組改成本站 servers，例如 `WAZUH_AGENT_GROUP="wugu-servers"`。不要誤用 workstation 群組。
3. 在本機 `ossec.conf` 合併 `site=wugu`、`asset_type=server`、`asset_role=ad` 等 labels，保留實際唯一 Agent 名稱。
4. 確認 `WazuhSvc`、Dashboard Agent、群組、時間同步與 1514／1515 連線。

### 1.2 稽核政策

在 Server／DC 專用 GPO 啟用以下 Advanced Audit Policy，與桌面 OU 分開部署；先評估 DC 事件量與既有法遵政策。

| 服務角色 | 稽核項目 | 常見事件與用途 |
|---|---|---|
| 所有 Windows Server | Audit Logon、User Account Management、Security Group Management、Audit Policy Change | 4625 登入失敗、4720／4726 帳號異動、4728／4732／4756 群組異動、4719 稽核政策 |
| AD DC | Account Logon → Credential Validation、Kerberos Authentication Service／Service Ticket Operations | 4776、4768／4769／4771；解讀失敗碼、來源與基準，不能所有 Kerberos 事件都告警 |
| AD 物件異動 | DS Access → Directory Service Changes | 5136 等；還需對目標 AD 物件配置適當 SACL，不是啟用政策即監控所有物件 |
| 排程工作 | Object Access → Other Object Access Events | 4698／4702 等；依服務帳號與維護窗口判讀 |
| 檔案伺服器 | File System／File Share／Detailed File Share | 4663／5140／5145 等；File System 需相應 SACL，先選必要目錄 |
| 程序調查 | Process Creation＋必要命令列政策 | 4688；命令列敏感性與量測同使用者電腦流程 |

System log 的 7045 可用於新服務安裝調查；Security 1102 為安全日誌清除。上述 ID 是檢查來源與查詢的起點，不表示每個 ID 已被配置成相同等級或均為惡意。

### 1.3 日誌採集與 FIM

1. 確認預設 Security／System／Application 有採集，核對既有排除 query 是否會排掉上述事件。
2. 有 PowerShell 管理需求時，依電腦章節開啟 4104 並收集其 channel；需要 Task Scheduler Operational 時先確認 channel 存在／啟用再加入：

```xml
<localfile>
  <location>Microsoft-Windows-TaskScheduler/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

3. 檔案／應用程式日誌依實際產品加 localfile，不監控高量資料庫資料檔或所有共享文件；FIM 先用 `C:\WazuhTest` 完成基線與修改驗證，再選服務設定路徑。
4. 啟用 syscollector／相容 SCA；檢查 inventory、弱點與權限結果，不把 CIS 掃描分數當成業務設定可自動修改的授權。

## 2. Debian／Ubuntu Linux Server

### 2.1 Agent 與基本來源

按[共通 Linux 安裝](安裝設定-共通前置與規則發布.md)使用已驗證 APT repo 與核定版本，群組改成本站 servers，套用 server labels。

```xml
<labels>
  <label key="site">wugu</label>
  <label key="asset_type">server</label>
  <label key="asset_role">linux-server</label>
</labels>
```

先檢查 `test -f /var/log/auth.log` 與 `journalctl -u ssh -n 20`，在既有收集沒有涵蓋時選擇以下一種：

```xml
<localfile>
  <location>/var/log/auth.log</location>
  <log_format>syslog</log_format>
</localfile>
```

或本版本支援的 journald 收集：

```xml
<localfile>
  <location>journald</location>
  <log_format>journald</log_format>
  <filter field="_SYSTEMD_UNIT">^(ssh|sshd)\.service$</filter>
</localfile>
<localfile>
  <location>journald</location>
  <log_format>journald</log_format>
  <filter field="SYSLOG_IDENTIFIER">^sudo$</filter>
</localfile>
```

先以 `journalctl -t sudo -o verbose` 核對實際欄位。SSH／sudo 的 filter 不涵蓋所有系統訊息；依角色另外加入 cron、systemd、應用服務，不能未量測就開全 journal。避免同時讀 auth.log 及相同 journald 事件。

### 2.2 重要設定 FIM

合併到原有 syscheck；路徑需實際存在，先確認原設定是否已涵蓋 `/etc`，避免重複監控：

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
  <scan_on_start>yes</scan_on_start>
  <directories realtime="yes" check_all="yes">/etc/ssh</directories>
  <directories realtime="yes" check_all="yes">/etc/sudoers.d</directories>
  <directories realtime="yes" check_all="yes">/etc/cron.d</directories>
  <directories realtime="yes" check_all="yes">/opt/wazuh-test</directories>
</syscheck>
```

正式也可評估 `/etc/passwd`、`/etc/group`、`/etc/sudoers` 等已內建監控的範圍。不要開 shadow、私鑰或秘密設定檔的內容 diff，也不對整個資料庫目錄做 realtime FIM。掃描頻率、file limit 與 NFS 掃描政策按實際負載驗證。

### 2.3 auditd 詳細稽核（選配，需變更窗口）

若要辨識設定變更的執行帳號／程序，可加 auditd；不要和既有 audit 管理工具／immutable policy 衝突。先檢查 `auditctl -s`、`auditctl -l`，immutable 狀態不強行解除，依組織程序安排調整。

Debian／Ubuntu 試點主機：

```bash
apt-get update
apt-get install -y auditd
systemctl enable --now auditd
auditctl -s
auditctl -l
```

在 `/etc/audit/rules.d/60-wazuh-local.rules` 合併以下持久規則；路徑先建立／確認存在，不覆蓋其他 rules：

```text
-w /etc/ssh/ -p wa -k wazuh-ssh-config
-w /etc/sudoers.d/ -p wa -k wazuh-sudo-config
-w /opt/wazuh-test/ -p wa -k wazuh-validation
```

```bash
augenrules --check
# --check 是比較合併狀態，不是完整語法驗證；確認變更窗口後載入
augenrules --load
auditctl -l
```

不得使用 `auditctl -D` 清除整機既有規則。若系統只支援不同 audit 規則形式或顯示 watch 語法警告，依 OS 官方文件採支援的 syscall 等效規則並測量效能，不為通過而關閉稽核。

Agent 檢查是否已有下列來源，沒有才加：

```xml
<localfile>
  <location>/var/log/audit/audit.log</location>
  <log_format>audit</log_format>
</localfile>
```

Manager master 的 `/var/ossec/etc/lists/audit-keys` 可依官方 CDB 流程合併：

```text
wazuh-ssh-config:write
wazuh-sudo-config:write
wazuh-validation:write
```

先檢查重複 key 與原分類，保存既有內容；以上 `write` 是此範例的分類起點，若要區分 attribute 與 write 應另設 key／規則。同步到 workers、測試並逐台重啟 Manager。原始 audit `SYSCALL`／`PATH` 可能是多筆記錄，驗證 decoder 的事件關聯、`audit.key`、auid／uid；不能只看到一行 audit.log 就假設完整還原操作者。

## 3. PVE 宿主特別設定

### 3.1 安裝限制

PVE 宿主只安裝 Wazuh Agent，使用本版本相容的 Debian 套件；先在非關鍵節點或維護窗口驗證。安裝過程若要求移除 Proxmox 套件／變更核心，立即停止。不要在宿主裝 Manager、Indexer 或為了 Agent 改 PVE kernel。

群組為 `<site>-servers`，labels 的 `asset_role=pve`。記錄安裝前後 CPU、RAM、IO、pvecm status、VM 工作負載及叢集健康，確認偵測負載沒有影響虛擬化服務。

### 3.2 收集 PVE 服務

先讀實際 unit 與日誌，確認存在：

```bash
pveversion -v
pvecm status
systemctl status pveproxy pvedaemon pve-cluster --no-pager
journalctl -u pveproxy -u pvedaemon -u pve-cluster -n 50 --no-pager
```

在 PVE 端本機設定加入，不要將 PVE 專用路徑派送給全部 Linux servers：

```xml
<localfile>
  <location>journald</location>
  <log_format>journald</log_format>
  <filter field="_SYSTEMD_UNIT">^(pveproxy|pvedaemon|pve-cluster)\.service$</filter>
</localfile>
```

如果 `/var/log/pveproxy/access.log` 存在且格式已確認，可另外收集 Web/API 存取：

```xml
<localfile>
  <location>/var/log/pveproxy/access.log</location>
  <log_format>syslog</log_format>
</localfile>
```

這個 `syslog` 格式代表按文字行收集，不保證內建 decoder 已理解該版本 PVE access log。以實際樣本跑 logtest，確認來源 IP、HTTP 動作、成功／失敗，再撰寫版本對應 decoder／rules。登入失敗、使用者／ACL／token 變更、VM 刪除／備份失敗等事件要分別核對實際來源；有些需要 PVE API／task log 整合，並非上述三個 unit 已完整涵蓋。

API 整合只使用專用最低權限帳號／token，依所讀端點核定權限，token 不放進 Git 或 command line。主機可用性、VM 狀態與 Ceph／Corosync 效能另用既有監控，不能只靠 SIEM 日誌替代。

### 3.3 `/etc/pve` 的 FIM

`/etc/pve` 是 pmxcfs 叢集檔案系統，可能跨節點同步，預設先不開全目錄 realtime／whodata。僅選必要項目、排除正常高頻與私密資料，先採週期掃描：

```xml
<syscheck>
  <frequency>43200</frequency>
  <directories check_all="yes" realtime="no">/etc/pve/user.cfg</directories>
  <directories check_all="yes" realtime="no">/etc/pve/datacenter.cfg</directories>
</syscheck>
```

片段需合併既有 syscheck；檔案不存在時調整，不盲目建立 PVE 設定檔。檢查 skip_nfs／掛載判定、實際掃描日誌與測試變更是否受監控；未取得證據前不宣稱 pmxcfs FIM 已生效。跨節點相同變更可能各產生告警，按 cluster／設定物件與時間視窗彙整，但保留原始來源。

## 4. Web／資料庫等服務角色

先確認產品與日誌格式，再於相應主機本機或專用角色政策加入，例如 Ubuntu NGINX：

```xml
<localfile>
  <location>/var/log/nginx/access.log</location>
  <log_format>apache</log_format>
</localfile>
<localfile>
  <location>/var/log/nginx/error.log</location>
  <log_format>syslog</log_format>
</localfile>
```

`apache` 適用已驗證的相容 access log 格式；若用 JSON／自訂格式則改相應採集與 decoder。先用 404、401／403 等無害測試請求檢查欄位，不把任何 404 都當攻擊。資料庫登入與權限稽核由產品功能開啟，可能有授權與效能成本；勿直接收集含機密查詢全文或密碼的 general log，且資料庫稽核與交易備份是不同需求。

## 5. 偵測規則範例與驗證

### 5.1 Linux SSH 設定稽核

使用 auditd 來源、官方 audit decoder 與前述自訂 key 時，在 master 合併：

```xml
<group name="local,server_detection,">
  <rule id="110200" level="10">
    <if_group>audit</if_group>
    <field name="audit.key">^wazuh-ssh-config$</field>
    <description>Audit: SSH configuration write or attribute change; verify change ticket.</description>
    <group>configuration_changed,</group>
  </rule>
  <rule id="110201" level="3">
    <if_group>audit</if_group>
    <field name="audit.key">^wazuh-validation$</field>
    <description>Server audit validation path changed; not an attack verdict.</description>
    <group>validation_only,</group>
  </rule>
  <rule id="110202" level="5">
    <if_group>windows</if_group>
    <field name="win.system.eventID">^4698$</field>
    <description>Windows scheduled task created; review account and task content.</description>
    <group>scheduled_task_created,</group>
  </rule>
</group>
```

以真實 audit 樣本確認 `audit` 群組與 `audit.key` 欄位，再依共通流程檢查／發布。110202 也可能出現在使用者電腦，應依 labels 分派，不因規則描述有 server 就假設只限 server。建立排程不等於惡意，需服務帳號、動作、路徑與維護窗口基準。

### 5.2 不影響正式 SSH 的安全測試

先在試點建立 `/opt/wazuh-test`、載入對應 audit 規則並完成 Agent FIM 基線，再執行：

```bash
printf '%s\n' 'WAZUH-SERVER-VALIDATION' >> /opt/wazuh-test/change.txt
ausearch -k wazuh-validation -ts recent
```

預期本機有 audit 記錄，Manager 出現 110201，FIM 另有檔案變更告警；兩種來源分開驗證。110200 使用核准原始樣本跑 logtest，不為測試直接更改正式 `sshd_config`。

SSH 暴力破解先驗證內建規則：在 Manager `wazuh-logtest` 貼入官方示例或本機去識別樣本：

```text
Oct 15 21:07:00 linux-agent sshd[29205]: Invalid user wazuh-validation from 192.0.2.50 port 48928
```

核對 decoder、srcip 與 auth failure 規則，再以同一 logtest session 測試內建頻率關聯；閾值與 ID 以實際版本為準。不要對正式帳號進行大量登入失敗，避免鎖定或觸發既有防護。

### 5.3 驗收表

| 對象 | 最低驗收 |
|---|---|
| Windows Server | 正確 servers 群組／labels、4625 可收集；指定的角色稽核與 FIM 可觸發 |
| AD | 核定物件／測試帳號異動可追蹤，不把全域稽核開關當作 SACL 已配置 |
| Linux | SSH／sudo 來源、FIM、audit（有啟用時）、inventory／弱點分別驗證 |
| PVE | Agent 不影響叢集、PVE 來源解析正確、指定 pmxcfs 路徑有實證或明確列為未覆蓋 |
| 應用主機 | 每種實際日誌格式經 logtest，來源／使用者／結果欄位正確 |
| 通知與 DR | 依 servers 類分派；台中接管後保留原始 site 與角色 |

查詢例如 `rule.id:"110201"`、`agent.labels.asset_role:"pve"`。若無事件，先確認來源檔與 audit key 真的存在、無重複收集，再查 Manager／Indexer；不是先把所有告警等級降門檻。

## 6. 回復與維護

Agent／群組／規則變更依備份回復。auditd 只移除本次新增的 rule 檔／條目並依核定流程重載，先確認不會殘留 runtime 規則；不可清除全機稽核規則。immutable 模式可能需核定重啟，不能保證即時撤銷。

每週檢查 audit lost／backlog、Manager dropped、服務日誌輪替與規則誤報；每月抽測一台各角色並核對版本。PVE 核心與 Agent 升級在獨立窗口進行，保留回復手段，不同時變更多個承載 Indexer 的宿主。

參考：[官方 Linux Audit 設定](https://documentation.wazuh.com/4.14/user-manual/capabilities/system-calls-monitoring/audit-configuration.html)、[PVE 管理指南](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)。PVE 實際格式、Windows GPO 與角色稽核仍須依現場版本驗證。
