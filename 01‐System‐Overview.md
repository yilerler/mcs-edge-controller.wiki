# 01. 系統宏觀視角 (System Overview)

## 1. 什麼是 MCS Edge Controller？

MCS Edge Controller 是一個專為「IT/OT 混成環境」打造的邊緣控制器。

在現代工業與物聯網場景中，系統通常面臨一個兩難：**雲端應用 (IT) 需要極高的彈性與連網能力，但實體硬體 (OT) 卻需要絕對的安全與毫秒級的決定性 (Determinism)。**

本系統的誕生就是為了解決這個衝突。我們透過嚴格的「約束驅動設計 (Constraint-Driven Design)」，在充滿不確定性的網路微服務與攸關安全的實體硬體之間，建立了一道不可穿透的物理與邏輯防火牆。

## 2. 全域約束拓樸 (Global Constraint Topology)

這張圖表不描繪單純的「資料怎麼走」，而是揭示系統的 **「權力與約束 (Authority & Constraints)」**。

> 🏛️ **[Canonical Reference]**: 本圖表之嚴格工程定義、實體目錄證據與溯源，請參閱主儲存庫之 
> [01_Architecture_Glossary](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/01_Architecture_Glossary.md)。

```text
                 [ CLOUD / WAN ]
                       │
                 [ L2: IT ACL ]
                       │
                       ▼
                 ┌─────────┐
    [ L3 ] ─────►│   L1    │◄───── [ L3 ]
 (Stateless)     │  CORE   │    (Stateless)
    [ L3 ] ─────►│ (SSOT)  │◄───── [ L3 ]
                 └────┬────┘
                      │
                 [ L2: OT ACL ]
                      │
               [ L0.5: ABI Contract ]
                      │
               [ WRITE REJECTED ]
                      │
                 [ L0: OT Defense ]
                      │
               [ AUTONOMOUS LOOP ]

```

## 3. 權力與邊界關係 (Authority & Boundaries)

系統被嚴格劃分為五個權限層級。理解這套系統的捷徑，就是理解這五個角色的「權力」與「限制」：

###  **L1 核心大腦 (The Sovereign Brain)**
* **角色：** 全域唯一的決策中心 (Single Source of Truth)。
* **權限：** 負責融合各方狀態並發布最終安全級別。它握有「意圖否決權 (Intent Veto)」，能主動丟棄來自雲端的危險指令。
* 📖 **深入正典：** [[AKB-04: Core Runtime](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/04_Core_Runtime.md)]

### **L0 實體防禦 (The Physical Shield)**
* **角色：** 運行於 Linux Kernel 的底層防護迴圈。
* **權限：** 擁有無視上層軟體指令的自治能力 (Autonomous Loop)。即使上層系統崩潰，L0 依然能確保硬體處於安全狀態。
* 📖 **深入正典：** [[AKB-02: OT Defense Layer](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/02_OT_Defense_Layer.md)]


### **L0.5 靜態合約 (The Iron Wall)**
* **角色：** 橫跨 Kernel 與 User Space 的物理邊界。
* **權限：** 強制規定 IT 與 OT 之間只能透過 **12 Bytes 的唯讀快照**溝通，徹底阻斷任何動態記憶體跨界或向下寫入的可能 (Write Rejected)。
* 📖 **深入正典：** [[AKB-03: ICD Contract](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/03_ICD_Contract.md)]


### **L2 防腐閘道 (The Bouncers)**
* **角色：** 負責對外的網路通訊與對內的硬體 I/O 轉換。
* **權限：** 嚴禁包含任何業務決策。它只負責「過濾雲端髒資料 (Type Shield)」以及「吸收硬體崩潰 (Fallback Generator)」。
* 📖 **深入正典：** [[AKB-05: Gateway](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/05_Gateway.md)]

### **L3 無狀態孤島 (The Blind Reporters)**
* **角色：** 各式感測器或終端的應用微服務（如門禁、空品監測）。
* **權限：** 決策權被徹底剝奪 (State Stripped)。它們只能向 L1 單向匯報數據，且**絕對禁止**與其他 L3 節點進行水平通訊 (Zero Horizontal Coupling)。
* 📖 **深入正典：** [[AKB-06: Service](https://github.com/yilerler/mcs-edge-controller/blob/master/docs/AKB/06_Service.md)]