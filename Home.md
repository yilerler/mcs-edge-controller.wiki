# Welcome to MCS Edge Controller Wiki

本 Wiki 是 MCS Edge Controller 工程系統的 **「知識展示介面 (Knowledge Presentation Interface)」**。

核心任務是幫助開發者理解、使用、除錯與維護這套系統。如果您需要查閱系統的「絕對邊界」或「歷史決策脈絡」，請直接前往主儲存庫的架構正典：

### 🏛️ 架構正典 (Authoritative Sources)
本 Wiki 不生產架構真理，所有規範性定義皆以下列主儲存庫工件（Artifacts）為準：
* 📜 **[Architecture Canon (全域架構憲法)](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/01_Architecture_Glossary.md)**
* 🧱 **[Architecture Knowledge Base (AKB 邊界與約束)](https://github.com/yilerler/mcs-edge-controller/tree/master/docs/AKB)**
* ⚖️ **[Architecture Decision Records (ADR 決策歷史)](https://github.com/yilerler/mcs-edge-controller/tree/master/docs/ADR)**

---

## 🧭 知識導航目錄 (Wiki Directory)

以下是本系統的領域知識與開發指南導覽，點擊連結進入對應的子頁面：

### [01. 系統宏觀視角 (System Overview)](01-System-Overview)
* 介紹 MCS Edge Controller 解決的核心問題，並透過「全域約束拓樸圖」快速理解 L0 到 L3 的權力與邊界關係。

### [02. 架構深潛 (Architecture Dive)](02-Architecture-Dive)
* 深入解析各層級的運作邏輯（OT 防禦層、靜態合約、核心大腦、防腐閘道、微服務孤島），以及它們如何映射到程式碼。

### [03. 權力與安全模型 (Authority & Safety Model)](03-Authority-and-Safety)
* 解釋系統如何實施「意圖否決權 (Intent Veto)」、「狀態剝奪 (State Stripping)」以及在極端狀況下的「失效安全與實體自保」。

### [04. 資料與通訊流 (Data & Communication)](04-Data-and-Communication)
* 解析 ROS 2 DDS 的星型拓樸通訊策略，以及底層 12 Bytes 被動 IOCTL 輪詢的實作細節。

### [05. 系統開發與維運 (Development & Operations)](05-Development-and-Operations)
* 日常開發的實戰指南，包含：本地環境建置、交叉編譯 LKM 與 User Space 的 Build Pipeline、以及模擬感測器的執行方法。

### [06. 驗證與壓力測試 (Verification & Chaos)](06-Verification-and-Chaos)
* 如何利用 M3 節點進行 10Hz 亂碼注入的混沌工程，以及如何驗證程式碼變更是否符合 AKB 約束。

### [07. 系統演進 (Evolution)](07-Evolution)
* 未來的硬體整合計畫 (HIL)、已知的架構限制，以及觸發下一版架構變更的條件。