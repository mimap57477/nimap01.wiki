自動化監控、手動監控和任務保護機制三大方向，以下是具體實施方案：

## 自動化監控配置

1. **CloudWatch 核心指標監控**
    - 設置 CPU 和記憶體使用率閾值警報，建議設定以下關鍵指標：
        - CPUUtilization > 80% 持續 5 分鐘
        - MemoryUtilization > 90% 持續 3 分鐘
    - 針對 Fargate 任務啟用自動擴展，根據請求延遲(ALBRequestCountPerTarget)進行任務數調整[^1]
    - 對 EC2 啟動類型叢集監控 MemoryReservation，當叢集剩餘資源低於 20% 時觸發擴容[^1]
2. **服務健康檢查整合**
    - 在任務定義中設定容器健康檢查，包含應用層(HTTP/HTTPS)和指令層(CMD)雙重驗證
    - 搭配 ELB 健康檢查，當連續 3 次檢查失敗時自動替換異常任務[^1]

## 手動監控強化措施

- **多維度儀表板建置**
在 CloudWatch 建立自訂儀表板，需包含：
    - 服務部署事件時間軸
    - 任務生命周期狀態分佈圖
    - API 請求成功率與延遲百分位數
    - 容器實例的磁碟 I/O 和網絡吞吐量[^1]
- **日誌分析策略**
使用 CloudWatch Logs Insights 進行：

```sql
fields @timestamp, @message
| filter @logStream like /web-api/
| stats count(*) as ErrorCount by bin(5m)
| sort @timestamp desc
```

設定錯誤日誌模式匹配警報，當 5 分鐘內錯誤次數超過 50 次時觸發通知[^1]


## 當機預防機制

**任務縮減保護實作**

```bash
# 透過容器代理啟用保護
curl -X POST \
  "${ECS_AGENT_URI}/task-protection/v1/state" \
  -H 'Content-Type: application/json' \
  -d '{"ProtectionEnabled":true, "ExpiresInMinutes":120}'
```

- 應用場景設定建議：


| 情境類型 | 保護時間 | 解除條件 |
| :-- | :-- | :-- |
| 批次處理 | 6-8 小時 | 工作佇列清空時 |
| 遊戲服務 | 30 分鐘 | 玩家連線數歸零 |
| 資料處理 | 任務時長+10% | 輸出結果確認寫入 |

- 混合使用 API 與代理端點控制：

1. 部署時透過 API 批量設置初期保護
2. 任務運行中由容器自管理保護狀態
3. 外部監控系統定期掃描閒置任務解除保護[^2]

**基礎架構層加固**

- 啟用 Trusted Advisor 的「多 AZ 部署檢查」和「放置策略檢查」，確保服務分散在至少 3 個可用區[^1]
- 每月執行 Compute Optimizer 分析，調整任務規格至最佳化建議的 90% 利用率區間[^1]

實務操作時應建立分級警報機制，將指標分為緊急(立即介入)、警告(觀察追蹤)、資訊(趨勢記錄)三個等級。同時建議每季進行故障注入測試，驗證監控系統與保護機制的有效性。[^1][^2]

<div style="text-align: center">⁂</div>

[^1]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/monitoring-automated-manual.html

[^2]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/task-scale-in-protection.html

[^3]: https://docs.aws.amazon.com/zh_tw/guardduty/latest/ug/how-runtime-monitoring-works-ecs-fargate.html

[^4]: https://docs.aws.amazon.com/zh_cn/AmazonECS/latest/developerguide/monitoring-automated-manual.html

[^5]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/clusters.html

[^6]: https://docs.aws.amazon.com/zh_tw/prescriptive-guidance/latest/implementing-logging-monitoring-cloudwatch/amazon-ecs-logging-monitoring.html

[^7]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/container-restart-policy.html

[^8]: https://aws.amazon.com/tw/builders-library/using-load-shedding-to-avoid-overload/

[^9]: https://docs.aws.amazon.com/zh_cn/AmazonECS/latest/developerguide/capacity-availability.html

[^10]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/viewing_cloudwatch_metrics.html

[^11]: https://www.ithome.com.tw/news/132802

[^12]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/cloudwatch-metrics.html

[^13]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/ecs-logging-monitoring.html

[^14]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/ecs-exec.html

[^15]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/ecs_monitoring.html

[^16]: https://docs.aws.amazon.com/zh_cn/AmazonECS/latest/developerguide/cloudwatch-metrics.html

[^17]: https://docs.aws.amazon.com/zh_tw/AmazonECS/latest/developerguide/capacity-availability.html

[^18]: https://www.ithome.com.tw/pr/165675

[^19]: https://docs.aws.amazon.com/zh_tw/fis/latest/userguide/ecs-task-actions.html

[^20]: https://docs.aws.amazon.com/zh_tw/whitepapers/latest/aws-outposts-high-availability-design/aws-outposts-high-availability-design.pdf

[^21]: https://docs.aws.amazon.com/zh_cn/eks/latest/best-practices/reliability.html

[^22]: https://aws-oncloudai.com/syafwsxgkyxjg/

[^23]: https://blog.csdn.net/weixin_46812959/article/details/144592161

