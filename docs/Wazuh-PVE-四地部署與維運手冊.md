# Wazuh × PVE 四地部署、備援與維運手冊

適用據點：台北、五股、台中、高雄；五股為主控中心。

文件性質：架構建議與實作範本。尚未連入你的 PVE、建立 VM 或執行正式環境安裝。以下 IP、DNS、容量、服務目標都是規劃值，須以實際網路與試運轉結果定案。安裝命令以 Wazuh 4.14 系列官方文件為基準，不代表宣稱它是目前最新版本；正式部署須選定仍受支援的安全修補版，確認相容 OS，並讓中央元件版本一致。

## 1. 建議架構

建議「五股站內高可用 HA ＋ 台中異地災難復原 DR ＋ 四地日誌蒐集」。四個既有 PVE 叢集各自維持獨立，不為了 Wazuh 將四地合併成跨 WAN 的 PVE／Corosync／Ceph 叢集。

五股部署三台 Wazuh Indexer、一台 Manager master、兩台 Manager worker、兩台 Dashboard，以及兩台 HAProxy／Keepalived。台中預留同等服務規格的獨立 DR 環境，正常時不接正式 Agent 流量，災難時經人工決策切換。台北、台中、高雄各配置兩台 Syslog relay，收集網路設備日誌並以磁碟佇列暫存；Windows／Linux／macOS 端點依官方支援方式以 Agent 連入五股。四個據點都納入一般使用者桌機、筆電與 VDI，並與伺服器／PVE 主機、網路設備分成三類管理。

詳見[四地使用者電腦、主機與網路設備分類偵測](Wazuh-PVE-使用者電腦與主機網路分類偵測.md)及[四地資產分類盤點表](Wazuh-PVE-四地資產分類盤點表.csv)：以「據點 × 資產類型」建立十二個基本分類，區分收集政策、偵測規則、視圖、告警分派與權限驗收；這是共用平台分類管理，非十二套獨立叢集。

```mermaid
flowchart TB
  TP[台北 PVE：Agent／Syslog relay 雙機]
  TC[台中 PVE：Agent／Syslog relay 雙機]
  KH[高雄 PVE：Agent／Syslog relay 雙機]
  WGEP[五股端點與網路設備]
  subgraph WG[五股 PVE：正式主控中心]
    LB[HAProxy 雙機＋站內 VIP]
    M[Manager master：註冊與設定同步]
    W[Manager worker × 2：事件分析]
    I[Indexer × 3：至少 1 份 replica]
    D[Dashboard × 2]
    B[Indexer snapshots／設定備份／PBS]
    LB -->|1514| W
    LB -->|1515| M
    M -.設定與金鑰同步.-> W
    W --> I
    M --> I
    LB -->|443| D
    D --> I
    D -->|55000 API| M
    I --> B
  end
  TP -->|VPN／私有 WAN| LB
  TC -->|VPN／私有 WAN| LB
  KH -->|VPN／私有 WAN| LB
  WGEP --> LB
  B -->|加密異地備份| DR[台中獨立 DR：Indexer／Manager／Dashboard／LB]
  DR -.宣告災難、隔離五股後切換.-> END[固定服務 DNS 更新至台中 VIP]
```

重要邊界：

- PVE HA 處理實體主機／VM 故障後重啟；Wazuh 叢集處理應用節點失效；PBS 與 Indexer snapshot 處理復原，三者都需要。
- 三台 Indexer 都設在五股低延遲網路，且分散至不同 PVE 實體主機。若只有三台具投票資格節點，失去兩台便無法維持多數決；增加 shard replica 也不能取代仲裁。
- 不採「五股兩台 Indexer＋台中一台」來宣稱可承受五股全站故障：台中僅剩一票，仍不能形成多數。
- Manager 叢集僅一台 master；worker 可繼續處理已知 Agent 的事件，但不會因 master 故障自動升任，註冊、設定變更與部分管理功能會受影響。
- Dashboard 雙機必須測試登入、登出、權限、加密設定與切換行為；兩台開機不等於完成應用 HA。
- Keepalived VIP 僅用於站內相容的 L2 網段；四地之間採路由／DNS 或既有全域流量管理，不延伸 VRRP。
- 若要求「每個據點即使斷線仍有完整偵測與本地查詢」，應改為各站獨立 Wazuh stack，另規劃集中查詢或告警彙整。四組獨立叢集不會自動形成一個中央管理平面，成本也會增加。

## 2. 規劃假設與定案資料

| 項目 | 本版規劃基準 |
|---|---|
| 受管端點 | 四地合計約 1,000 個端點／來源，包含一般使用者電腦、伺服器／PVE 主機及網路設備；不是每站各 1,000 台 |
| 平均告警量 | 200 APS，即每秒進入索引的告警筆數；不等同原始 EPS |
| 峰值 | 先用平均值 3～5 倍進行壓力測試，再調整 CPU／worker 數量 |
| 線上索引保存 | 90 天，未包含所有原始日誌全文索引 |
| Indexer 備援 | 3 節點、重要索引至少 1 份 replica，預留 N−1 容量 |
| 分站 Syslog 暫存 | 以 72 小時為初始設計目標，實際依每日資料量估算 |
| 異地 DR | 台中，獨立叢集與獨立儲存，平時限制正式流量 |
| OS | 中央元件建議 Ubuntu Server 22.04 LTS x86_64；實施時再次核對選定版本支援表 |

定案前要盤點：各站端點／網路設備數量、平均及尖峰 EPS／APS、是否要保存全部原始日誌、保存天數、可用 CPU／RAM／SSD、PVE 版本與各站主機數、Ceph／ZFS／SAN 架構、WAN 頻寬／延遲、可接受停機時間與資料遺失量、AD／SSO／郵件整合需求。

上述資訊不影響先建立本方案，但會影響採購數量、磁碟大小與 SLA；不得把端點數當成唯一 sizing 指標。

## 3. 虛擬機規格建議表

以下是本方案的工程起始規格，並非官方對 1,000 台端點的效能保證。磁碟皆為 VM 可用邏輯容量；TB 採十進位，尚未計入底層 Ceph／RAID 額外副本與 PVE 其他工作負載。

### 3.1 五股正式環境

| VM 名稱 | 數量 | 每台 vCPU | 每台 RAM | 每台系統碟 | 每台資料碟 | 用途 |
|---|---:|---:|---:|---:|---:|---|
| WG-IDX01～03 | 3 | 8 | 32 GB | 80 GB | 3 TB SSD／NVMe | 告警索引、查詢、shard 副本 |
| WG-MGR01 | 1 | 4 | 8 GB | 80 GB | 100 GB | Manager master，避免承擔主要事件流量 |
| WG-WRK01～02 | 2 | 8 | 16 GB | 80 GB | 300 GB | Manager worker＋Filebeat、短期告警檔 |
| WG-DASH01～02 | 2 | 4 | 8 GB | 80 GB | — | Web Dashboard |
| WG-LB01～02 | 2 | 2 | 2 GB | 32 GB | — | HAProxy＋Keepalived |
| 合計 | 10 | 56 | 156 GB | 704 GB 合計 | 約 9.7 TB 合計 | 不含作業系統／快照成長餘裕 |

五股 PVE 需另留「失去一台實體主機後」足以承載剩餘業務與故障 VM 的資源。建議先保留 25～30% 餘裕，再以實際主機配置驗算；這不是保證任何主機組合都足夠。

### 3.2 其他據點與備份

| 據點／VM | 數量 | 每台 vCPU／RAM | 每台磁碟 | 規劃 |
|---|---:|---|---|---|
| 台北 Syslog relay | 2 | 2／4 GB | 系統 40 GB＋資料 200 GB | 依設備可用功能選 TCP／TLS，做磁碟佇列 |
| 台中 Syslog relay | 2 | 2／4 GB | 系統 40 GB＋資料 200 GB | 與 DR stack 分開職責 |
| 高雄 Syslog relay | 2 | 2／4 GB | 系統 40 GB＋資料 200 GB | 與台北相同 |
| 台中 DR stack | 10 | 同五股，共 56 vCPU／156 GB | 同五股，資料碟約 9.7 TB | 可部分關機，但必須保留啟動時所需容量與運算資源 |
| 五股 PBS 備份伺服器 | 1 | 4／8～16 GB 起 | 系統 80 GB＋獨立 datastore 初估 8～16 TB | 不與正式索引共用唯一故障儲存 |
| 台中 PBS／異地備份端 | 1 | 4／8～16 GB 起 | 系統 80 GB＋獨立 datastore 初估 8～16 TB | 排程同步、verify、保留政策 |

PBS 建議獨立實體機／獨立故障域；若做成 VM，必須另保存可在不依賴該 PVE／datastore 的條件下啟動與還原的方法。PBS 磁碟數字只供預算起估，索引 churn、保留週期及去重成效差異很大，須實測，不能假設 8 TB 一定足夠。

### 3.3 容量計算與 PVE 設定

以「索引後每筆告警平均 1,000 bytes」為假設，200 APS × 86,400 秒 × 90 天 ≈ 1.56 TB 主資料。再乘 2（primary＋1 replica）與 1.3（索引／合併等規劃餘裕），約 4.04 TB。

要在三節點中失去一台後，剩下兩台都不超過 70% 資料碟使用率：每台至少 4.04 ÷ 2 ÷ 0.7 ≈ 2.89 TB，所以先建議每台 3 TB。這個配置接近該估算的 N−1 容量目標，試運轉若資料較大就要擴充。若啟用 archives 全量日誌索引，需重新估算，不能沿用。

先收集 7～14 天，從 primary store size、每日成長及最高負載修正。預估還須加上系統／庫存／弱點等索引、snapshot 儲存、合併尖峰及實際成長。

- 使用 KVM VM，系統碟與資料碟分離，安裝 QEMU Guest Agent，VirtIO 網路與適合儲存的 VirtIO SCSI／IO thread。
- Indexer 固定 RAM，避免 ballooning 與宿主記憶體超賣；32 GB VM 的 heap 初始設 16 GB，保留其餘給 OS cache，Xms＝Xmx。
- PVE 叢集主機 CPU 型號不同時，選擇可遷移的共同 CPU baseline；同型且已驗證遷移時才使用 host 模式。
- Indexer 三台、worker 兩台、Dashboard 兩台、LB 兩台各自分散宿主。使用該 PVE 版本支援的 HA placement／affinity 規則，不假設所有版本有相同語法。
- PVE HA 的重啟目標主機必須可存取所需儲存，或有已驗證的儲存複寫與對應限制；只有本機未複寫磁碟時，勾選 HA 不會使資料跟著移動。
- Ceph 若為 3 副本，本方案 9 TB Indexer 虛擬資料碟就可能需要約 27 TB 底層原始容量，再加 Ceph 重建餘裕；Wazuh replica 與 Ceph replica 是不同層的成本。
- 站內儲存網路建議 10 GbE 起，實際仍需驗證延遲與 IOPS；不在四站間延伸 Ceph／Corosync。

## 4. 備援機制與恢復目標

| 故障 | 機制 | 影響／限制 |
|---|---|---|
| 一台 worker 故障 | LB 排除後 Agent 重連另一台 | 需驗證另一台能承受尖峰；在途事件不保證零遺失 |
| Manager master 故障 | PVE HA 先重啟原 master；失敗後依程序人工接替 | 已有 worker 可處理已知 Agent，註冊／同步／管理功能受影響；無自動 master 選舉 |
| 一台 Indexer 故障 | 其餘兩台維持仲裁並使用 replica | 須事前確認重要索引有已分配 replica；恢復期間可能 yellow |
| 一台 Dashboard 故障 | LB 導向另一台 | 使用者可能需重新登入，須驗證共用安全設定 |
| 一台 LB 故障 | Keepalived 移轉站內 VIP | 健康檢查必須涵蓋 HAProxy；TCP 連線需重建 |
| 一台 PVE 主機故障 | 分散配置＋PVE HA＋Wazuh 應用 HA | 依剩餘實體資源、共享儲存及 quorum 決定是否可重啟 |
| 單站 WAN 中斷 | 雙線路；Syslog relay 持久佇列；來源端保留 | Agent 原生有限緩衝不保證涵蓋整段斷線，不能宣稱自動補齊全部事件 |
| 五股全站故障 | 台中獨立 DR 啟動、還原、人工切換服務 DNS | 接受最後一份可用異地備份之後的資料缺口 |
| 人為刪除／勒索 | 不可變／離線副本、分權、定期還原測試 | 即時 replica 會同步刪除，不是歷史備份 |

建議目標（待演練驗證）：

- 單節點資料接收恢復：5～15 分鐘內；LB 可更快，但要以實際偵測、重連及積壓排空時間計算。
- 五股全站故障後，新事件接收服務 RTO：1～4 小時；完整歷史查詢恢復另計，初估 4～24 小時，TB 級還原可能更久。
- 索引 DR RPO 目標：不超過 2 小時，以每小時 snapshot＋傳輸＋成功驗證為前提；任一環節超時便不達標。
- Agent keys／規則／設定 RPO 目標：15 分鐘，新增／刪除 Agent 或重要規則變更後立即觸發備份；排程成功與異地可讀均須監控。

若要求接近零 RPO／數分鐘站點切換，本方案的備份式 DR 不足，需另做具耐久性的雙路收集、持續複寫／事件匯流排與完整一致性設計。Wazuh Manager cluster 不會複寫所有告警檔或形成通用跨站訊息佇列。

### 4.1 台中 DR 切換程序

1. 宣告五股災難，記錄最後可確認的接收、索引、設定備份時間，指定操作與覆核人。
2. 隔離五股對 Agent 的服務流量，或確保其已停機，避免雙 master／雙站同時收流造成分歧。不要因 WAN 不通便假設五股已關閉。
3. 啟動台中 DR VM，確認 DNS、NTP、儲存與三台 Indexer quorum。DR 使用獨立叢集識別與自己的節點憑證，不加入五股的 Indexer discovery。
4. 以相容版本還原索引 snapshot；如歷史資料量大，可先依已演練的分階段方案恢復新事件接收，再還原歷史。新舊同名索引衝突必須事先規劃，不能直接覆蓋。
5. 在 DR master 還原 Agent 身分金鑰、群組、規則與必要資料庫／設定；將本地 IP、master 位址、憑證路徑與 Indexer 目的地改為台中。使用原檔複製會帶入五股位址，不能照搬。
6. 啟動 DR workers、Filebeat、Dashboard、LB。檢查 manager cluster、Indexer 健康、實際新事件可查，及一台既有 Agent 能以原身分連線。
7. 將固定接收／註冊／Dashboard DNS 改指台中 VIP，或切換已規劃的全域流量入口。平時 DNS TTL 建議 60～300 秒，但須實測 Agent／OS DNS cache 與重連，不把 TTL 當 RTO 保證。
8. 各站至少驗證一台 Windows、一台 Linux、一路網路設備日誌；確認通知到值班系統，記錄遺失窗口與 backlog。
9. 五股修復後保持隔離。以台中目前資料為準，經備份、資料整併／回復與維護窗口再回切；不能直接讓兩邊各自寫入後期待自動合併。

### 4.2 Manager master 人工接替

先由 PVE HA 復原原 master 是預設路徑。若要將 worker 改任 master：先 fencing 原 master，保存接替節點目前資料與最新備份，核對 Agent keys、群組與自訂規則；僅在已驗證版本及資料完整性下更改其 `node_type`，調整所有 worker 的 master 位址、LB 註冊目的地與 Dashboard API，重啟並檢查同步及註冊。原 master 回來時必須先隔離、調整角色再加入。worker 不一定具備 master 所有權威狀態，不能只改一行就宣稱無損接替；無法驗證時改從備份還原原 master。

## 5. 網路、DNS 與安全設定

示例網段：五股 `10.50.10.0/24`、台中 DR `10.60.10.0/24`，僅為範例；VPN 必須能路由四地且避免網段重疊。以下使用內部測試網域 `example.internal`，實施時換成你擁有並可管理的網域。

| 功能 | 五股範例 | 台中 DR 範例 |
|---|---|---|
| Indexer | .11、.12、.13 | 10.60.10.11～13 |
| Manager master | 10.50.10.21 | 10.60.10.21 |
| worker | 10.50.10.22、.23 | 10.60.10.22、.23 |
| Dashboard | 10.50.10.31、.32 | 10.60.10.31、.32 |
| LB | 10.50.10.41、.42 | 10.60.10.41、.42 |
| 站內 VIP | 10.50.10.40 | 10.60.10.40 |

`wazuh-ingest.example.internal`、`wazuh-enroll.example.internal`、`wazuh-ui.example.internal` 平時解析五股 VIP，災難時切台中 VIP。Indexer／master 節點另有自己的管理 DNS，不共用災難切換名稱。

| 來源 → 目的地 | 通訊埠／協定 | 用途／限制 |
|---|---|---|
| Agent → 接收 VIP → workers | TCP 1514 | Wazuh Agent 加密協定；不是 HTTPS |
| Agent → 註冊 VIP → master | TCP 1515 | Agent 註冊，限制可信網段、使用安全註冊政策 |
| workers → master | TCP 1516 | Manager 叢集；只允許叢集節點 |
| Manager／Filebeat → Indexer | TCP 9200 HTTPS | 含索引整合，設定全部可用 Indexer endpoint |
| Dashboard → Indexer | TCP 9200 HTTPS | 查詢，設定多節點 endpoint |
| Indexer 節點彼此 | TCP 9300～9400 | 依實際 transport 綁定值縮小規則；不可對外開放 |
| Dashboard → Manager API | TCP 55000 HTTPS | 只允許管理來源，不對所有端點開放 |
| 管理者 → UI VIP → Dashboard | TCP 443 | 走 VPN／管理網、RBAC／SSO 規劃 |
| 設備 → relay | UDP／TCP 514 或 TCP 6514 TLS | 依設備支援；能用 TCP／TLS 優先 |
| LB 彼此 | VRRP IP protocol 112 | 不是 TCP 112；依 L2／unicast 設計放行 |
| 各節點 → 內部 DNS／NTP | TCP／UDP 53、UDP 123 | 名稱與時間一致 |
| 中央元件 → packages.wazuh.com | TCP 443 | 安裝／更新與 Agent 升級套件 |
| Manager → cti.wazuh.com | TCP 443 | 弱點情報；離線環境需規劃官方離線流程 |
| VM／PVE → 備份服務 | 依所選方式 | PBS 通常 TCP 8007；NFSv4 通常 TCP 2049，限定來源 |

只開用途所需連線，避免把 PVE 管理介面、9200、55000 暴露到公網。Agent 通訊不是通用 TLS reverse proxy，HAProxy 對 1514 採 TCP passthrough。Dashboard 可使用企業 CA／公開信任憑證；Indexer API 以正確 CA 及符合 SAN 的節點 IP／DNS 驗證，不以 `curl -k` 作為正式流程。

## 6. 部署方式與安裝步驟

採「獨立 KVM VM＋官方套件／安裝助理」部署中央元件，便於 PVE 備份、維護與故障隔離。不要在 PVE 宿主直接安裝 Wazuh Manager／Indexer／Docker stack。PVE 宿主是否安裝 Agent 另經變更窗口測試，只裝受監控所需元件。

以下命令供在正式目標 VM 執行，不是要在本次雲端文件工作區建立正式 Wazuh。命令使用 root shell；任何設定檔先備份，示例不得覆蓋既有正式設定。

### 6.1 前置準備

1. 完成各站 PVE／儲存健康檢查、N+1 資源與 VM 分散規則。
2. 建立前述 VM、固定 IP、DNS、NTP、防火牆、管理帳號與 SSH 金鑰；資料碟掛載先於服務安裝，勿把資料放進未掛載目錄。
3. 記錄版本與套件來源。先在測試環境選定完整 patch 版，中央元件保持一致，Agent 不高於 Manager 支援版本。安裝助理 minor 路徑本身不是不可變鎖版來源，正式應保存經審核的安裝素材及套件清單。
4. 更新 OS 套件，必要時重啟，確認核心與磁碟設定。

```bash
apt-get update
apt-get install -y curl ca-certificates gnupg chrony qemu-guest-agent
systemctl enable --now chrony qemu-guest-agent
timedatectl
lsblk -f
df -h
```

在每台 Indexer 設定必要虛擬記憶體映射上限，持久檔案路徑可用 `/etc/sysctl.d/90-wazuh-indexer.conf`：

```ini
vm.max_map_count=262144
```

```bash
sysctl --system
sysctl vm.max_map_count
```

### 6.2 在五股產生安裝設定

選一台受控管理 VM 作為準備點，建立僅 root 可讀的工作目錄：

```bash
install -d -m 700 /root/wazuh-deploy
cd /root/wazuh-deploy
umask 077
WAZUH_MINOR=4.14
curl --fail --show-error --location \
  -o wazuh-install.sh "https://packages.wazuh.com/${WAZUH_MINOR}/wazuh-install.sh"
curl --fail --show-error --location \
  -o config.yml "https://packages.wazuh.com/${WAZUH_MINOR}/config.yml"
bash wazuh-install.sh --help
```

下載保留 HTTPS 驗證，先檢閱腳本與官方發布／套件簽章流程；不能用網路任意文章中的腳本取代。將 `config.yml` 調整如下，節點名稱須與後續參數完全一致：

```yaml
nodes:
  indexer:
    - name: wg-idx01
      ip: "10.50.10.11"
    - name: wg-idx02
      ip: "10.50.10.12"
    - name: wg-idx03
      ip: "10.50.10.13"
  server:
    - name: wg-mgr01
      ip: "10.50.10.21"
      node_type: master
    - name: wg-wrk01
      ip: "10.50.10.22"
      node_type: worker
    - name: wg-wrk02
      ip: "10.50.10.23"
      node_type: worker
  dashboard:
    - name: wg-dash01
      ip: "10.50.10.31"
    - name: wg-dash02
      ip: "10.50.10.32"
```

```bash
bash wazuh-install.sh --generate-config-files
chmod 600 wazuh-install-files.tar
```

此壓縮檔含金鑰、憑證與密碼，以安全通道分送至各中央節點的 `/root/wazuh-deploy`，與同一份 `wazuh-install.sh` 放一起；保存加密離線副本，不上傳 Git、不貼到工單。安裝完成後清理不需要的分發副本，仍保留受控復原材料。

### 6.3 安裝三台 Indexer

在對應 VM 的 `/root/wazuh-deploy` 各執行一行，不是在同一台跑三次：

```bash
# 10.50.10.11
bash wazuh-install.sh --wazuh-indexer wg-idx01
# 10.50.10.12
bash wazuh-install.sh --wazuh-indexer wg-idx02
# 10.50.10.13
bash wazuh-install.sh --wazuh-indexer wg-idx03
```

全部完成後，僅在其中一台執行一次：

```bash
bash wazuh-install.sh --start-cluster
```

在每台 `/etc/wazuh-indexer/jvm.options` 將既有 heap 值改為 `-Xms16g`、`-Xmx16g`，不要重複追加。依官方 tuning 啟用 memory locking：

```yaml
# 合併至 /etc/wazuh-indexer/opensearch.yml
bootstrap.memory_lock: true
```

`/etc/systemd/system/wazuh-indexer.service.d/wazuh-indexer.conf`：

```ini
[Service]
LimitMEMLOCK=infinity
```

先建立 drop-in 目錄；逐台套用並恢復健康後才處理下一台：

```bash
systemctl daemon-reload
systemctl restart wazuh-indexer
```

以下 `-u admin` 會提示輸入密碼，不把密碼放進 shell history。CA 檔案路徑需對應實際部署：

```bash
curl --fail --cacert /etc/wazuh-indexer/certs/root-ca.pem -u admin \
  'https://10.50.10.11:9200/_cluster/health?pretty'
curl --fail --cacert /etc/wazuh-indexer/certs/root-ca.pem -u admin \
  'https://10.50.10.11:9200/_cat/nodes?v'
```

確認三台節點、quorum、磁碟與 heap 正常。告警索引建立後，要檢查實際 replica，不能只依賴節點數或假設預設值：

```bash
curl --fail --cacert /etc/wazuh-indexer/certs/root-ca.pem -u admin \
  'https://10.50.10.11:9200/_cat/indices/wazuh-*?v'
```

對本方案負載，告警索引可先規劃 3 primary shards、1 replica，實際依每日大小調整，避免大量小 shard。依官方「Indexer tuning」流程匯出完整 Wazuh template 後修改並載入較高優先序的自訂 template，保留原 mapping；不要以只含三個設定欄位的新檔覆蓋原 template。若使用 `auto_expand_replicas`，需確認不會覆蓋手動副本政策。

已建立的告警索引可依核定範圍更新 replica（先檢查空間與目前設定）：

```bash
curl --fail --cacert /etc/wazuh-indexer/certs/root-ca.pem -u admin \
  -X PUT 'https://10.50.10.11:9200/wazuh-alerts-4.x-*/_settings' \
  -H 'Content-Type: application/json' \
  -d '{"index":{"number_of_replicas":1,"auto_expand_replicas":"false"}}'
```

新索引仍須透過 template 持續套用；archive、inventory、vulnerability 等其他重要索引也逐一確認其支援政策，不把上述更新誤認為已涵蓋整個系統。

### 6.4 安裝 Manager master 與兩台 workers

在各 VM 的相同工作目錄執行：

```bash
# 10.50.10.21
bash wazuh-install.sh --wazuh-server wg-mgr01
# 10.50.10.22
bash wazuh-install.sh --wazuh-server wg-wrk01
# 10.50.10.23
bash wazuh-install.sh --wazuh-server wg-wrk02
```

確認 `/var/ossec/etc/ossec.conf` 的 cluster name、32 字元共享 cluster key、master／worker 角色與 master 位址一致。`ossec.conf` 不會由 master 自動全檔同步到 workers，應以受控設定管理分發各節點需要的差異。

確認 Filebeat 及 Manager indexer connector 都設定可用的多個 Indexer endpoint、正確 CA 與各自憑證；不能只改 Filebeat 就忽略其他 Indexer 整合。

```bash
/var/ossec/bin/cluster_control -l
systemctl status wazuh-manager filebeat --no-pager
filebeat test config
filebeat test output
```

預期清單顯示一台 master、兩台 worker，Filebeat 能成功與 Indexer 建立經驗證連線。

### 6.5 安裝雙 Dashboard

```bash
# 10.50.10.31
bash wazuh-install.sh --wazuh-dashboard wg-dash01
# 10.50.10.32
bash wazuh-install.sh --wazuh-dashboard wg-dash02
```

檢查 `/etc/wazuh-dashboard/opensearch_dashboards.yml` 的 Indexer 多節點連線。Manager API 連線設定位於 `/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml`，採該版本支援的 API 節點配置；測試 master 故障時哪些管理畫面可用，不把任意 API 負載平衡當成完整 master 備援。

UI 使用正式服務名稱的憑證，SAN 包含 `wazuh-ui.example.internal`，兩台 backend 設定相容的認證／session 加密參數。建議先用 TCP 443 passthrough 並啟用一致的 LB persistence，實測是否需重新登入；若採 TLS termination，另設正確公開 URL 與 backend 憑證驗證。

建立個人帳號、管理／查詢／稽核 RBAC 群組，依所用 IdP 驗證 SSO／MFA；不要所有人共用 admin。

### 6.6 HAProxy 與 Keepalived

兩台 LB 安裝 OS 套件：

```bash
apt-get update
apt-get install -y haproxy keepalived
```

把以下段落合併至 `/etc/haproxy/haproxy.cfg`，保留並檢查既有 global 設定。綁定 `*` 是為避免備機未持有 VIP 時無法啟動；以防火牆限制入口與管理介面。

```cfg
defaults
    mode tcp
    timeout connect 5s
    timeout client 1h
    timeout server 1h

frontend wazuh_events
    bind *:1514
    default_backend wazuh_workers

backend wazuh_workers
    balance leastconn
    option tcp-check
    server wrk01 10.50.10.22:1514 check inter 3s fall 3 rise 2
    server wrk02 10.50.10.23:1514 check inter 3s fall 3 rise 2

frontend wazuh_enrollment
    bind *:1515
    default_backend wazuh_master

backend wazuh_master
    server mgr01 10.50.10.21:1515 check

frontend wazuh_ui
    bind *:443
    default_backend wazuh_dashboards

backend wazuh_dashboards
    balance source
    server dash01 10.50.10.31:443 check
    server dash02 10.50.10.32:443 check
```

TCP check 僅檢查埠可連，不代表事件分析或查詢健康；另設端到端事件探針與 Dashboard/API 檢查。

Keepalived 使用五股 VIP `10.50.10.40/24`，依實際 NIC 設定 interface，以 unicast peer（`.41`／`.42`）、不同 priority 與相同 virtual_router_id 設定同一組 VRRP。健康腳本以 root 擁有且不可由非特權帳號修改，使用 `track_script` 偵測 HAProxy 不健康並進入 FAULT；檢查兩台實際不會同時宣告 VIP。先完成網路與 VRRP ACL，再啟動。

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
# 依安裝版本的 help 確認配置檢查選項
keepalived --config-test
systemctl enable --now haproxy keepalived
ip address show
```

兩台設定不同 NIC／管理 IP，不能整份未修改就複製。這部分需依 PVE bridge、VLAN、實際 NIC 名稱及網路允許的 VRRP 模式定案，沒有通用可直接貼上的 VIP 設定。

### 6.7 部署 Agent 與四地群組

先在 master 建立各站的複合群組：`taipei-workstations`／`taipei-servers`／`taipei-network`，五股改用 `wugu-` 前綴、台中用 `taichung-`、高雄用 `kaohsiung-`，共十二個群組。每站每類選代表來源試點；使用者電腦、主機與網路設備使用不同收集與偵測政策。網路設備多以 Syslog 來源分類，network 群組可指派專用 relay，不能當成設備逐台 Agent 註冊證明。可從 Dashboard 的 Deploy new agent 產生符合所選 OS／版本的官方命令，接收地址填固定 DNS，註冊地址也用固定 DNS。

台北一般使用者 Linux 電腦的 Debian／Ubuntu Agent 範例；若為伺服器則改用 `taipei-servers`，其他站改用對應前綴：先依官方流程加入 Wazuh 簽章 key 與 signed-by APT repo，核對 key fingerprint 後執行：

```bash
# 版本僅作範例；部署前核對實際可用套件與 Manager 版本
apt-cache policy wazuh-agent
WAZUH_MANAGER='wazuh-ingest.example.internal' \
WAZUH_REGISTRATION_SERVER='wazuh-enroll.example.internal' \
WAZUH_AGENT_GROUP='taipei-workstations' \
apt-get install -y wazuh-agent='<核定完整套件版本>'
systemctl daemon-reload
systemctl enable --now wazuh-agent
```

有認證註冊需求時，依官方流程透過安全管道配置 enrollment secret／憑證；不要把密碼寫進本文件或共用安裝命令。所有 Agent 名稱與 ID 必須唯一，VM template 不可帶入已註冊的 `client.keys`。

PVE 宿主先測試 Debian 相容性與資源影響，分批安裝 Agent，保留既有 PVE 套件來源與核心。Windows 使用已簽章官方 MSI 與相同接收／註冊原則；重要來源測試 Event Channel、Sysmon（若有部署）、Linux auth／audit／journald 與 FIM。

若使用直接 Manager 清單 failover，必須是同一個已同步身分的 Manager 叢集；不要把獨立、尚未同步 keys 的 DR master 當成普通清單項目自動切換。本方案 Agent 使用固定服務 DNS，由災難決策切換。

### 6.8 網路設備 Syslog 與 WAN 暫存

在台北／台中／高雄 relay 使用 rsyslog 或 syslog-ng，接收設備日誌，配置持久磁碟佇列、容量上限、落盤政策、佇列監控與 logrotate；以 TCP／TLS 或經核定的私網傳輸至中心受控接收端。可採 relay 上的 Agent 讀本機落地檔傳送，但其傳送路徑不等同有端到端耐久佇列，必須另驗證停機、游標、輪替與補送。

一種可落地的 Syslog 路徑：分站 relay → 帶磁碟佇列的 rsyslog TCP／TLS forwarding → 五股 worker 上的 rsyslog receiver（例如內部 TCP 6514）→ 各自本機檔案 → 該 worker Manager 的 `localfile` 分析。接收端限制來源與 TLS 身分，按來源分檔並保存原始設備資訊；外層 relay 也必須保存足夠的原始來源欄位，避免只看到 relay IP。兩個接收端與分站兩個 relay 的主備／分流及重複控制需測試。原生 Manager syslog listener 不是 TLS listener，不可直接把 6514 TLS 指向 514 明文 listener。

若設備支援兩個 Syslog 目的地，需確認是主備還是同時雙送；同時雙送通常造成重複事件。UDP 在來源到 relay 的第一段即可能丟包，後面加 queue 也無法補回。可靠 TCP forwarding 仍可能有重送／重複，不能保證 exactly-once。

Agent `client_buffer` 預設僅 5,000 events、發送上限預設 500 events/s，不能把這個緩衝當成 72 小時持久保存。端點須配置來源日誌保留、輪替與經驗證的補送／額外 durable collector 流程；例如斷線兩小時後比對來源事件 ID 與中央筆數，不能只看 Agent 重新變綠。

relay 容量例：單站 20 GB／日 × 3 日 × 2 倍餘裕＝120 GB；200 GB 資料碟只在實際流量符合此假設時合理。中心中斷後仍要能在保留窗口內排空 backlog，需預留 WAN 及中心處理能力。

### 6.9 設定保存與升級控制

為告警索引建立經核定的 ISM／retention policy，例：90 天刪除，依實際每日 index／rollover 模式調整。對 archives、庫存、弱點狀態等索引分別規劃，不能全部套同一個刪除政策。刪除政策先在測試索引驗證，確保 snapshot 保留期與法遵需求。

安裝完成後依官方文件停用自動 Wazuh repo 更新或設套件 pin／hold；中央元件以維護窗口同版本升級，Agent 分批。Filebeat 使用 Wazuh 支援版本，不自行改成最新版 Elastic 套件。保留 OS 安全更新政策，但測試核心重啟及 PVE 相容性。

### 6.10 三類資產的詳細安裝與偵測

完成中央平台後，依序閱讀：

- [共通前置、Agent 安裝與規則發布](安裝設定-共通前置與規則發布.md)
- [一般使用者電腦：Windows／Linux／macOS 安裝與偵測](安裝設定-一般使用者電腦.md)
- [伺服器／PVE：安裝、稽核與偵測](安裝設定-伺服器與PVE主機.md)
- [網路設備：Syslog TLS、來源分類與偵測](安裝設定-網路設備.md)

詳細步驟涵蓋 Windows 稽核／PowerShell、Linux auditd、PVE 專用來源、網路設備 Syslog TLS、持久佇列與來源保留。所有範例先於試點驗證，不因文件存在而視為已部署。

## 7. 備份設定與還原驗證

### 7.1 備份範圍

| 層級 | 頻率起點 | 內容／說明 |
|---|---|---|
| Manager 設定與身分 | 每 15 分鐘；重要變更後立即 | Agent keys、群組／指派狀態、規則、decoder、CDB、SCA、自訂整合、必要 DB、API 設定與憑證 |
| Indexer 原生 snapshot | 每小時 | 告警與依需求選定其他資料索引，監控 snapshot 成功與異地完成 |
| Dashboard／LB／OS 設定 | 每日及變更後 | Dashboard app/API 設定、安全整合、HAProxy、Keepalived、systemd、mount／sysctl |
| PVE VM → PBS | 每日 | VM 映像補充；Guest Agent quiesce 不代表跨 VM 應用一致備份 |
| 異地同步 | snapshot／設定成功後 | 由隔離備份端同步／拉取，保留 last-good 與離線／不可變副本 |

Manager 常見路徑：`/var/ossec/etc`、`/var/ossec/queue/db`、`/var/ossec/queue/agent-groups`、自訂 integrations／active-response、`/etc/filebeat` 與 keystore、憑證／API security 設定。實際需依版本完整備份清單核對；對 SQLite 等執行中 DB 使用支援的 consistent backup，或在可接受維護窗口停止相關服務後備份。不能在寫入時隨意 tar DB 就宣稱一致。

Indexer 的 `/etc/wazuh-indexer`、憑證與安全設定另外備份。原生 snapshot 不等於完整裸機復原，也不應期待自動還原所有 security plugin 內容。不得用逐檔複製執行中的 `/var/lib/wazuh-indexer` 取代 snapshot。

### 7.2 Indexer snapshot 範例

使用受控 NFSv4 repository 或經版本驗證的受支援後端。若選 NFS，同一個 repository 必須在所有相關 Indexer 節點以同一路徑可用，且 `wazuh-indexer` 有必要權限；限制來源與 export 權限。各節點 `/etc/wazuh-indexer/opensearch.yml` 加入：

```yaml
path.repo: ["/mnt/wazuh-snapshots"]
```

逐台重啟並恢復健康後註冊 repository。以下可在 Dashboard 的 Indexer Dev Tools，使用具 snapshot 管理權限的帳號操作：

```http
PUT /_snapshot/wazuh_repo
{
  "type": "fs",
  "settings": {"location": "/mnt/wazuh-snapshots", "compress": true}
}

POST /_snapshot/wazuh_repo/_verify

PUT /_snapshot/wazuh_repo/manual-validation-001?wait_for_completion=true
{
  "indices": "wazuh-alerts-4.x-*",
  "ignore_unavailable": false,
  "include_global_state": false
}

GET /_snapshot/wazuh_repo/manual-validation-001
```

名稱每次需唯一，確認結果 `SUCCESS`，不能只看到 API accepted。此範例只備份告警索引，不代表完整備份；其他資料、Dashboard saved objects／安全設定需依版本選定備份與復原方式，ISM／templates 等以受控設定另存。

正式排程使用受限服務帳號與受控憑證／secret store，例每小時一份、近端保留 48 小時加每日／每週版本；歷史及法遵保留時間另核定。備份儲存消耗須實測，不直接累乘每份完整索引大小，也不假設去重一定有效。

不要在 snapshot 或 repository 清理進行中隨意逐檔複製 repository。異地複製須使用後端支援的一致性快照／同步流程，或在停止 repository 寫入的控制窗口取得完整一致副本。repository 只能有一個寫入叢集；DR 驗證時以唯讀方式註冊異地副本：

```http
PUT /_snapshot/wazuh_repo_dr
{
  "type": "fs",
  "settings": {"location": "/mnt/wazuh-snapshots", "readonly": true}
}
```

在隔離、相容版本的 DR 測試環境，使用唯一測試名稱還原告警索引，避免與現有索引衝突：

```http
POST /_snapshot/wazuh_repo_dr/manual-validation-001/_restore
{
  "indices": "wazuh-alerts-4.x-*",
  "include_global_state": false,
  "rename_pattern": "(.+)",
  "rename_replacement": "drtest-$1"
}

GET /_cat/recovery?v
GET /_cat/indices/drtest-*?v
```

等 recovery 完成，比對文件數、時間範圍與抽樣事件，保存還原耗時。此為還原測試，正式 DR 的索引命名與新資料合流另依演練程序處理。DR 需保持與備份相容的元件版本，不能未驗證就跨大版本還原。

PBS 至少排程備份、同步、verify、prune／garbage collection，備份帳號與正式管理員分權，保存加密金鑰與還原憑證的離線副本，監控可還原時間而不僅備份工作 exit code。

## 8. 驗收與分階段上線

先完成五股基礎建置，再四地三類資產試點、分類／權限驗收、HA 測試、台中 DR 還原與切換，最後分批上線。正式流量未移轉前完成以下驗收：

| 測試 | 操作 | 通過條件 |
|---|---|---|
| 四地三類分類 | 每站分別測試使用者電腦、主機與網路設備，確認分類、規則、通知與權限 | 十二類清冊可追蹤；Syslog 保留設備來源；直接 API 也無越權 |
| 中央健康 | 檢查 manager cluster／Indexer nodes | 1 master＋2 workers、3 Indexers、重要索引 replica 已分配 |
| 端到端偵測 | 測試機產生經核定登入失敗／FIM 測試事件 | 本機事件 → Agent → worker → alert → Indexer → UI 全鏈可追蹤 |
| worker HA | 維護窗口停一台 worker | Agent 改連，事件恢復並量測缺口／積壓，另一台負載可承受 |
| Indexer HA | 停一台 Indexer | 剩餘兩台可寫可查，無 red／遺失 primary，空間未超標 |
| master 故障 | 停 master／模擬 PVE 重啟 | 明確記錄既有事件仍可處理、註冊中斷及復原時間 |
| LB／UI HA | 停主 LB 與一台 Dashboard，分開測試 | VIP 正確移轉、可登入查詢並接收事件 |
| 分站 WAN | 限制測試來源到中心的鏈路 | 比對來源事件 ID、queue、輪替及補送筆數，記錄不可補回情境 |
| 備份還原 | 由異地副本還原 | 索引可查、既有 Agent 身分可用、規則與 API 權限正確 |
| 全站 DR | fencing 五股、台中接管固定 DNS | 四地新事件可查、通知正常，RTO／RPO 有實測記錄 |

不要同時停兩台 Indexer 做一般 HA 測試。測試失敗先診斷，不以「服務 active」代替功能通過。

## 9. 異常排除說明

建議順序：先確認影響範圍 → DNS／NTP／路由 → 系統資源／儲存 → 服務日誌 → Agent／Manager → Filebeat／Indexer → Dashboard。先蒐證，避免立即重裝或清除資料。

| 現象 | 優先檢查 | 處理方向 |
|---|---|---|
| Agent disconnected | DNS、VIP、VPN、1514、防火牆、Agent `ossec.log` | 修復連線，核對 unique ID／keys；不要直接重註冊造成重複 Agent |
| 新 Agent 註冊失敗 | 1515、master、群組是否存在、enrollment 認證 | master 故障先復原；不要只改連 worker 期待解決 |
| Agent 在線但無新告警 | 來源有無事件、採集設定、規則是否應產生 alert、worker alerts | 用受控測試事件定位，不把「沒 alert」直接當作收集失敗 |
| 本機有 alert、UI 無資料 | Filebeat output、CA、9200、憑證、索引權限、UI 時區／時間範圍 | 查 Filebeat／Indexer 日誌，修復傳輸或查詢；不隨意關閉 TLS 驗證 |
| Indexer yellow | 未分配 replica、離線節點、磁碟／allocation 規則 | 查 allocation explain、恢復節點或容量；不能直接把 replica 改 0 當作修復 HA |
| Indexer red | primary 不可用、節點／磁碟故障、quorum | 先保護現有資料並恢復節點；必要時從已驗證 snapshot 還原 |
| 寫入 429／reject | CPU、heap、GC、IOPS、backlog、過多 shards | 擴容、減少無必要負載、調整 shard／採集；不要只放大所有 queue |
| 磁碟滿／read-only | Indexer watermarks、retention、archives、logrotate | 先擴容或依核定政策釋放索引；容量恢復後再檢查／解除 index block |
| Manager events dropped | analysisd／remoted state、CPU、採集量 | 調整事件來源與規則／擴 worker，驗證下游也能處理 |
| Manager cluster 不同步 | 1516、key、node name、版本、master 位址、時間 | 檢查 cluster.log；master 的 ossec.conf 不會自動全檔同步 |
| Dashboard 502／not ready | 443 backend、9200、55000、憑證及帳密 | 分別驗證 Indexer 與 API；LB 有回應不代表整體健康 |
| 漏洞資料沒更新 | cti.wazuh.com、feed 日誌、Indexer connector、時鐘 | 修復出站存取或設定官方離線資料流程 |
| Syslog backlog 增長 | relay disk queue、WAN、receiver、磁碟使用率 | 先避免佇列滿，再排除下游瓶頸；避免雙送造成重複與加倍負載 |
| VIP 不移轉／雙主 | VRRP ACL／unicast peer、VLAN、priority、track_script | 驗證兩台互通與故障腳本，禁止跨 WAN 延伸 VIP |
| PBS 備份成功但無法還原 | verify、加密金鑰、異地副本、版本與權限 | 以隔離環境實際還原，修復缺漏，不能只靠備份成功紀錄 |

常用檢查命令，依角色執行：

```bash
systemctl status wazuh-manager filebeat --no-pager
systemctl status wazuh-indexer --no-pager
systemctl status wazuh-dashboard --no-pager
systemctl status haproxy keepalived --no-pager
journalctl -u wazuh-indexer -n 100 --no-pager
journalctl -u filebeat -n 100 --no-pager
/var/ossec/bin/cluster_control -l
tail -n 100 /var/ossec/logs/ossec.log
tail -n 100 /var/ossec/logs/cluster.log
filebeat test output
df -h
free -h
ss -lntup
```

Indexer Dev Tools：

```http
GET /_cluster/health
GET /_cat/nodes?v
GET /_cat/shards?v
GET /_cat/allocation?v
GET /_cat/indices/wazuh-*?v
POST /_cluster/allocation/explain
{}
```

不要手動刪 `/var/lib/wazuh-indexer`、以 `allocate_stale_primary` 強制接受資料遺失，或在缺少多數節點時重建 cluster bootstrap 來讓燈號變綠。這些都可能讓可復原問題變成永久資料損失，需按經核定的資料救援流程處理。

## 10. 例行維護說明

| 頻率 | 工作 | 檢查證據 |
|---|---|---|
| 每日 | 按據點與三類資產分別檢查，網路設備另看最後日誌時間；四地 Agent 在線率、事件延遲、嚴重告警、Indexer 健康、磁碟、relay queue、備份 | 值班紀錄、缺線清單、最後成功索引與異地備份時間 |
| 每週 | 事件／告警成長、掉事件計數、規則誤報、未知設備、弱點情報更新、PBS verify | 趨勢圖、異常修正工單、verify 結果 |
| 每月 | 隔離還原抽測、帳號／RBAC、憑證到期、ISM／retention、容量預測 | 可查的還原事件、權限覆核、剩餘 90 天容量預測 |
| 每季 | worker／LB／單 Indexer 故障演練、五股→台中 DR、回切與通知測試 | 實測 RTO／RPO、缺口清單、復原後對帳 |
| 變更前 | 相容性、release notes、安全修補、完整備份及復原驗證 | 變更計畫、版本清單、rollback 判準 |
| 變更後 | 偵測／查詢／通知、版本一致、備援與備份重驗 | 新事件全鏈與新一輪成功備份 |

監控門檻建議起點：磁碟 70% 預警、80% 升級處理，並在預估 N−1 無法維持時提前擴容；這些是管理門檻，不是宣稱 Indexer 的預設 watermarks。heap 長期超過約 75%、GC／寫入 reject 持續、來源到索引延遲超過核定值、queue 持續增長均須調查。snapshot／異地設定備份若超過各自 RPO 目標便告警；「備份主機仍在線」不足。

升級依選定版本的官方順序與支援矩陣：先測試與 snapshot，再按官方次序升級中央元件，Indexer 逐台且每台恢復健康才繼續；workers 逐台、保留足夠接收能力，master 安排管理功能影響窗口；DR 也要維持可還原的相容版本。重大版本變更不預設支援 rolling upgrade。Manager 完成後才分批升級 Agent，不能讓 Agent 超過 Manager 支援版本。

新版本已改寫索引或 DB 後，不保證可直接 downgrade 套件。回復方案應包含相容版本與維護前 snapshot／設定復原，而不只是 `apt install` 舊版。

PVE／Ceph 核心或韌體維護逐台進行，每次先驗證剩餘容量與叢集健康，再 drain／遷移與重啟；不要同時維護承載兩台 Indexer 的多台宿主。通知通道與健康監控需有一份位於 Wazuh 故障域外，避免主控故障時連告警都消失。

## 11. 參考文件與本次核對範圍

本次以官方 Wazuh 文件 GitHub 儲存庫的 `4.14` 分支核對安裝助理參數、元件通訊、Manager 角色與同步限制、Agent failover／buffer、Indexer replica／tuning 及 snapshot 遷移流程。官方文件網站在本工作環境的連線被代理政策拒絕，因此透過可讀取的官方原始文件核對；沒有把未取得的網頁當成已閱讀內容。

- [Wazuh 官方文件原始碼：4.14](https://github.com/wazuh/wazuh-documentation/tree/4.14/source)
- [架構與通訊埠](https://documentation.wazuh.com/4.14/getting-started/architecture.html)
- [Indexer 安裝助理](https://documentation.wazuh.com/4.14/installation-guide/wazuh-indexer/installation-assistant.html)
- [Manager 安裝助理](https://documentation.wazuh.com/4.14/installation-guide/wazuh-server/installation-assistant.html)
- [Dashboard 安裝助理](https://documentation.wazuh.com/4.14/installation-guide/wazuh-dashboard/installation-assistant.html)
- [Manager 叢集角色](https://documentation.wazuh.com/4.14/user-manual/wazuh-server-cluster/types-of-nodes.html)
- [Manager 叢集設定](https://documentation.wazuh.com/4.14/user-manual/wazuh-server-cluster/cluster-nodes-configuration.html)
- [Agent 連線／failover](https://documentation.wazuh.com/4.14/user-manual/wazuh-server-cluster/agent-connections.html)
- [負載平衡](https://documentation.wazuh.com/4.14/user-manual/wazuh-server-cluster/load-balancers.html)
- [Agent client buffer](https://documentation.wazuh.com/4.14/user-manual/reference/ossec-conf/client-buffer.html)
- [Indexer tuning](https://documentation.wazuh.com/4.14/user-manual/wazuh-indexer/wazuh-indexer-tuning.html)
- [以 snapshot 遷移索引](https://documentation.wazuh.com/4.14/user-manual/wazuh-indexer/migrating-wazuh-indices.html)

PVE HA／PBS 的具體 UI 與命令依你目前版本核對，以下作為實施時參考入口，本次未驗證你的 PVE 設定或執行下列平台操作：

- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox Backup Server 文件](https://pbs.proxmox.com/docs/)

一般使用者電腦、主機與網路分類的補充設計、部署步驟、容量影響與驗收，見同目錄的分類偵測文件；仍待實機套用與測試。

本文件已檢查容量公式與 VM 資源加總；所有實機功能、安裝命令與故障演練仍待在你的測試／正式 PVE 環境執行。沒有因文件完成而宣告環境已部署、備份可還原或已達成 SLA。
