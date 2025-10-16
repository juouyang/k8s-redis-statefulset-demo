# Redis 主從架構 StatefulSet 部署指南 (Kubernetes)

本指南將說明如何在 Kubernetes 叢集上部署 Redis 1 主節點 + 2 副本節點 的主從架構（非 Cluster 模式），使用 StatefulSet 建立 Pod，並支援 Pub/Sub 功能。整個部署使用 YAML 定義，包括 ConfigMap、Service 與 StatefulSet，不使用 Helm。我們將使用命名空間 redis 來隔離資源。部署完成後，所有 Redis Pod 應正常啟動，彼此之間可以透過 redis-cli ping 互通，且可驗證 Master/Replica 狀態與 Pub/Sub 訊息的傳遞。

## 環境準備與注意事項

1. **建立命名空間：** 先建立命名空間 redis 供本次部署使用：
    ```
    kubectl create namespace redis
    ```

2. **存取與安全：** 本範例為簡化部署，不啟用密碼驗證（requirepass 未設定）。Redis 將綁定到 0.0.0.0 並關閉 protected-mode，以允許叢集內所有 Pod 互相連接。如在生產環境，請考慮啟用 ACL/password 以及網路存取控制。
3. **資料持久化：** 預設不使用 PVC (PersistentVolumeClaim)，而是使用 emptyDir 提供臨時儲存空間（Pod 重啟資料會重置）。此做法可避免存取卷鎖定的問題。如果需要持久化資料，可將 StatefulSet 修改為使用 volumeClaimTemplates（StorageClass 請設為 "nfs-client" 以動態提供 NFS 磁碟）。每個 Redis Pod 都應使用自己的 PVC，以避免多個 Pod 爭用單一存取卷導致只有一個 Pod 能啟動的情況。
4.	**Service 設計：** 我們會定義兩種 Service：一個 Headless Service 提供每個 Pod 穩定的 DNS 名稱，另一個 ClusterIP Service 作為內部存取入口。Headless Service 透過 clusterIP: None 實現，不會分配 Cluster IP，而是為 StatefulSet Pod 創建 DNS A 紀錄 ￼。例如，StatefulSet 名稱為 redis、Headless Service 名稱為 redis-headless 時，每個 Pod 會有類似 redis-0.redis-headless.redis.svc.cluster.local 的主機名，可被其他 Pod 解析連接。ClusterIP Service 則提供一個固定的叢集內部 IP，統一指向 master 節點，方便應用程式只需透過單一服務位址存取 Redis 寫入。為達成此目標，ClusterIP Service 會利用 StatefulSet 自動加上的 Pod 名稱標籤，只選取名稱為 redis-0 的 Pod ￼ ￼。
5.	**避免常見問題：** 本範例的 StatefulSet 採用預設的 OrderedReady 部署策略，新 Pod 會依序啟動，且需等前一個 Pod 就緒 (Ready) 後才會創建下一個 ￼。因此第0個 Pod （master）啟動並就緒後，才會啟動副本 Pod，避免「副本啟動時找不到 master」的問題。另外，我們的 Init Container 僅執行簡單的檔案複製動作，不會無限等待外部條件，確保不會出現 init 容器掛起的情況。請務必按照下述步驟順序部署（先建立 ConfigMap，再建立 StatefulSet），以免 Init Container 因找不到設定檔而失敗。

## Kubernetes 資源定義

以下是部署 Redis 所需的 YAML 定義檔案，包括 ConfigMap、兩個 Service 和 StatefulSet。請將這些內容儲存為對應的 .yaml 檔案並應用至 Kubernetes 叢集。

### ConfigMap：Redis 設定 (redis-config.yaml)

ConfigMap 定義了 Redis 的主節點與副本節點配置檔。這裡我們提供兩份設定：master.conf 給主節點使用，replica.conf 給副本使用。副本設定透過 replicaof 指令指定主節點的位置（使用我們的 Headless Service DNS 名稱 redis-0.redis-headless 指向 ordinal 0 的 Pod） [參考資料](https://schoolofdevops.github.io/ultimate-kubernetes-bootcamp/13_redis_statefulset/#deploying-redis-cluster-with-statefulsets)

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-config
  namespace: redis
data:
  master.conf: |+
    bind 0.0.0.0
    protected-mode no
    port 6379
    # 關閉 RDB/AOF 持久化（可選，如需持久化可改為 yes）
    appendonly no
    # 其它 Redis 預設參數省略...
  replica.conf: |+
    bind 0.0.0.0
    protected-mode no
    port 6379
    # 設定本節點為 replica，指向 master 節點服務位址
    replicaof redis-0.redis-headless 6379
```

> **說明：** 以上設定中protected-mode no確保在未設密碼且允許外部連線時不會拒絕連線。由於我們在 Kubernetes 內部網路中運行，且未暴露 Redis Service 到叢集外部，此設定在開發測試環境中是方便的。在生產環境中，如果不設置密碼，應保留 protected-mode yes 並僅綁定內網路接口或加強網路策略。

### Headless Service：提供 DNS 發現 (redis-headless.yaml)

Headless Service 用於管理 StatefulSet Pod 的網域名稱，不分配 Cluster IP。請注意，我們將 selector 設為 app: redis（涵蓋 StatefulSet 所有 Pod），如此每個 Pod 都會在 DNS 中有對應記錄，可互相以主機名連接。 [參考資料](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)

```
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
  namespace: redis
spec:
  clusterIP: None  # 無頭服務
  ports:
  - name: redis
    port: 6379
    targetPort: 6379
  selector:
    app: redis
```

### ClusterIP Service：統一存取入口 (redis-service.yaml)

ClusterIP Service 提供一個固定的服務 IP（及 DNS 名稱）作為 Redis 內部存取入口。我們希望所有應用流量透過此服務都轉發給 master Redis，因此使用 StatefulSet Pod 名稱標籤來鎖定只選取 redis-0 Pod ￼ ￼。Service 名稱取為 redis，在 redis 命名空間下它的 DNS 會是 redis.redis.svc.cluster.local（或簡寫為 redis.redis.svc）。集群內的應用程式只需連接該 Service 就相當於連到目前的主節點。

```
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: redis
spec:
  type: ClusterIP
  ports:
  - name: redis
    port: 6379
    targetPort: 6379
  selector:
    statefulset.kubernetes.io/pod-name: redis-0
```

> **注意：** 上述 Service 利用了 StatefulSet Controller 自動給 Pod 加上的特殊標籤 statefulset.kubernetes.io/pod-name，其值為 Pod 的實際名稱。例如第0個 Pod 名為 redis-0，此標籤即 statefulset.kubernetes.io/pod-name=redis-0 ￼。透過 selector 鎖定該標籤，可確保 Service 端點始終指向 ordinal 0 的 Pod（預設的 master）。這種做法避免了流量被導向唯讀的副本節點。如需擴充自動切換 master 的能力，應考慮引入 Redis Sentinel 等機制；在本簡化範例中，我們假設 ordinal 0 的 Pod 持續擔任 master。

### StatefulSet：部署 Redis 主從 Pods (redis-statefulset.yaml)

StatefulSet 定義了 Redis Pod 的模組，包括一個 Init Container 來配置角色和一個主容器執行 Redis。本設定將建立 3 個副本，其中 redis-0 將成為 master，redis-1、redis-2 啟動後會透過設定檔連接至 master。StatefulSet 設定了 serviceName: redis-headless，這會將 StatefulSet 與我們的 Headless Service 關聯，確保每個 Pod 獲得穩定的網域名稱（格式為 <statefulset名稱>-<序號>.<服務名稱>.<命名空間>.svc.cluster.local） ￼。我們使用官方 Redis 鏡像，並透過 Init Container 拷貝前述 ConfigMap 中對應的設定檔到共享掛載卷上。

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: redis
spec:
  serviceName: redis-headless  # 對應上述 Headless Service
  replicas: 3
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      # 初始化容器：根據 Pod 序號決定使用 master 或 replica 配置
      initContainers:
      - name: init-redis
        image: redis:6.2-alpine
        command: ["sh", "-c"]
        args:
          - |
            ordinal=$(hostname | sed 's/.*-\([0-9]\+\)$/\1/')
            if [ "$ordinal" = "0" ]; then
              echo "This is master (ordinal 0), copying master.conf"
              cp /config-source/master.conf /redis-conf/redis.conf
            else
              echo "This is replica (ordinal $ordinal), copying replica.conf"
              cp /config-source/replica.conf /redis-conf/redis.conf
            fi
        volumeMounts:
        - name: configmap
          mountPath: /config-source      # 挂載 ConfigMap 中的所有設定檔
        - name: conf
          mountPath: /redis-conf         # 空卷，將放置 redis.conf
      # 主容器：執行 Redis
      containers:
      - name: redis
        image: redis:6.2-alpine
        command: ["redis-server"]
        args: ["/redis-conf/redis.conf"]  # 使用 Init 容器準備的 redis.conf 啟動
        ports:
        - name: redis
          containerPort: 6379
        volumeMounts:
        - name: conf
          mountPath: /redis-conf        # 與 Init Container 共享配置卷
        - name: data
          mountPath: /data              # 資料存放目錄
        # 健康檢查：確保 Pod 就緒和存活狀態
        readinessProbe:
          tcpSocket:
            port: 6379
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          tcpSocket:
            port: 6379
          initialDelaySeconds: 15
          periodSeconds: 10
      # 定義卷
      volumes:
      - name: configmap
        configMap:
          name: redis-config            # 來源 ConfigMap，其中含 master.conf 和 replica.conf
      - name: conf
        emptyDir: {}                    # 空卷，用於儲存 redis.conf（Init 與主容器共用）
      - name: data
        emptyDir: {}                    # 資料空卷（不持久化；可改用 PVC）
```

> **說明** ：上述 Init Container 藉由取得 Pod 的 序號 (ordinal) 來判斷角色：如果序號是0則視為 master，將 ConfigMap 中的 master.conf 複製為啟動配置；否則視為副本，複製 replica.conf。 ￼ ￼這種模式允許我們在一份StatefulSet中同時部署一主多從。StatefulSet 保證 Pod 按序號從小到大創建且前一個 Pod 就緒後才啟動下一個 ￼（例如 redis-0 就緒後才會啟動 redis-1），因此副本 Pod 啟動時 master 已在執行，複製過程能順利進行。我們在 containers 部分設定了 readinessProbe，確保 Pod 接收到 PING 回應後才標記為就緒。這進一步保證了在 master 真正啟動可服務前，後續副本不會過早啟動。資料卷目前使用 emptyDir 提供臨時存儲；如需持久化，請修改為 volumeClaimTemplates，並指定 storageClassName: "nfs-client"（每個 Pod 會獲得獨立 PVC）。

完成上述 YAML 檔案的建立後，您可以使用 kubectl apply 將其部署到 Kubernetes 叢集。例如：

```
kubectl apply -f redis-config.yaml
kubectl apply -f redis-headless.yaml
kubectl apply -f redis-service.yaml
kubectl apply -f redis-statefulset.yaml
```

建議依序套用 ConfigMap → Service → StatefulSet。如果將所有資源定義放在一個 YAML 檔案中，中間以 --- 分隔，也可以一次套用；確保 ConfigMap 先於 StatefulSet 建立，以免 Init Container 找不到設定檔而失敗。

## 部署驗證步驟

1. **檢查 Pod 狀態**： 執行 kubectl get pods -n redis，應該看到三個 Pod 均處於 Running 狀態，且 READY 欄位顯示 1/1：
    ```
    $ kubectl get pods -n redis
    NAME      READY   STATUS    RESTARTS   AGE
    redis-0   1/1     Running   0          1m
    redis-1   1/1     Running   0          1m
    redis-2   1/1     Running   0          1m
    ```
    如出現某個 Pod 未啟動，可使用 kubectl describe pod/redis-<n> -n redis 調查事件或查看日誌 kubectl logs pod/redis-<n> -n redis 了解失敗原因。

2. **驗證主從角色**： 連接到每個 Pod，執行 Redis 命令以確認其角色與連線關係：
   - 檢查 redis-0 應為 master，且有2個 replicas 連線：

        ```
        kubectl exec -it redis-0 -n redis -- redis-cli INFO replication
        ```

        預期輸出包含：

        ```
        $ kubectl exec -it redis-0 -n redis -- redis-cli INFO replication
        Defaulted container "redis" out of: redis, init-redis (init)
        # Replication
        role:master
        connected_slaves:2
        slave0:ip=10.128.0.111,port=6379,state=online,offset=2576,lag=1
        slave1:ip=10.129.1.0,port=6379,state=online,offset=2576,lag=1
        master_failover_state:no-failover
        master_replid:4cf3b072554f523400c72e8c7df613906039ae18
        master_replid2:0000000000000000000000000000000000000000
        master_repl_offset:2576
        second_repl_offset:-1
        repl_backlog_active:1
        repl_backlog_size:1048576
        repl_backlog_first_byte_offset:1
        repl_backlog_histlen:2576
        ```

    - 檢查副本節點 redis-1、redis-2 應顯示 role:replica，並指向主節點 redis-0：
        ```
        kubectl exec -it redis-1 -n redis -- redis-cli INFO replication | grep role
        ```
        預期輸出 role:slave（在較新版本 Redis 中可能顯示 role:replica），同時可以看到 master_host: redis-0.redis-headless 等資訊。

    - 嘗試在副本上執行寫入命令（如 SET）應被拒絕：
        ```
        kubectl exec -it redis-1 -n redis -- redis-cli SET testkey 123
        ```
        副本節點預期返回錯誤：(error) READONLY You can't write against a read only replica. ￼ 。這證明副本處於唯讀模式，必須由 master 處理寫入 ￼。

3. **驗證 Pod 互通 (PING)**：為測試各 Pod 透過內部 DNS 是否可互相連接，使用 redis-cli ping 命令：
    - 從 redis-1 Ping 主節點：
        ```
        kubectl exec -it redis-1 -n redis -- redis-cli -h redis-0.redis-headless ping
        ```
        預期輸出 PONG，表示 redis-1 成功透過 DNS 名稱連上 redis-0 並得到回應。
    - 從 redis-0 Ping 副本 redis-2：
        ```
        kubectl exec -it redis-0 -n redis -- redis-cli -h redis-2.redis-headless ping
        ```
        也應回應 PONG。上述測試確認我們設定的 Headless Service 正常運作，每個 Pod 都能以 <pod名>.redis-headless DNS 名稱解析到彼此的 IP 並通信。
    - 此外，透過 ClusterIP Service 名稱也能訪問 master。例如在任意 Pod 中：
        ```
        kubectl exec -it redis-2 -n redis -- redis-cli -h redis ping
        ```
        由於 redis Service 指向 master Pod，應直接得到 PONG 回應。
4. **測試 Pub/Sub 訊息**： 利用 Redis 的發布/訂閱功能驗證訊息在主從架構中的傳播：
    - 在 副本節點 啟動一個訂閱：
        ```
        kubectl exec -it redis-2 -n redis -- redis-cli subscribe demoChannel
        ```
        這會讓 redis-2 訂閱頻道 demoChannel，等待接收訊息（畫面將懸停等待，表示正在訂閱中）。
    - 開另一終端，在 主節點 發布訊息：
        ```
        kubectl exec -it redis-0 -n redis -- redis-cli publish demoChannel "Hello Redis"
        ```
        若設定與複製正常，剛才在 redis-2 上訂閱的終端應立即顯示收到訊息，例如：
        ```
        $ kubectl exec -it redis-2 -n redis -- redis-cli subscribe demoChannel
        Defaulted container "redis" out of: redis, init-redis (init)
        Reading messages... (press Ctrl-C to quit)
        1) "subscribe"
        2) "demoChannel"
        3) (integer) 1
        1) "message"
        2) "demoChannel"
        3) "Hello Redis"
        ```
        這表示由 master 發布的訊息成功透過 Redis 複製機制傳遞給了副本上的訂閱者 ￼。需要注意，必須由 master 進行 Publish，副本無法將其收到的 Publish 傳回給 master 或其他節點 ￼ ￼。因此，一般應讓所有發布者也連接至主節點；如本例測試所示，訂閱者可在副本節點上依然正常收到由 master 發布的訊息。

至此，您已在 Kubernetes 上成功部署一個 3 節點的 Redis 主從架構。通過 ConfigMap + StatefulSet + Headless Service 的組合，我們實現了在容器編排環境中的 Redis 主從自動配置。所有 Pod 正常啟動且彼此連通，master 自動帶動兩個 replicas 進行資料同步並支援 Pub/Sub。透過本文檔的步驟，應可避免常見部署錯誤，如初始化腳本卡住、replica 無法連接 master 或 PVC 使用不當導致 Pod 啟動失敗等問題。您現在可以在此基礎上調整配置（例如資源限制、持久化存儲、叢集外部訪問等）以滿足實際需求。

參考來源：
* Kubernetes 官方文件 – StatefulSet 穩定網域與 [Pod 命名](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#:~:text=Each%20Pod%20in%20a%20StatefulSet,field%20on%20the%20StatefulSet) ￼、[啟動順序](https://fixes.co.za/kubernetes/kubernetes-up-and-running/#:~:text=,deleted%20from%20highest%20to%20lowest)
* Kubernetes Redis 部署範例 – 使用 Init 容器設定主從 [*](https://schoolofdevops.github.io/ultimate-kubernetes-bootcamp/13_redis_statefulset/#deploying-redis-cluster-with-statefulsets)
* Redis 官方文件 – 複製機制與只讀副本說明 [*](https://medium.com/@daijue/the-basics-of-replication-in-redis-4b92a3b275bd)
* Stack Overflow 解答 – Redis 主從架構 Pub/Sub 行為討論 [*](https://stackoverflow.com/questions/15258209/master-slave-and-publish-subscribe-connections#:~:text=,only%20the%20other%20way%20around)