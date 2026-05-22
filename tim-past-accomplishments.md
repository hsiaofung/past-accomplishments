# 主要工作成果與貢獻

### 2025（AMEX Web 前端開發）

**1. 主要功能與工作項目**

- **擔任前端 Leader，主導 AMEX 前端團隊開發流程與架構**：
  - 被任命為前端 Leader，帶領 Eric、Connie 等團隊成員進行 AMEX Web 前端開發。
  - 建立 GitLab 前端專用儲存庫，制定並推行 AMEX 前端 Scrum 流程（包含 Daily Report 機制）。
  - 負責前端任務分配、規劃與追蹤，確保多條 Feature Branch 順利並行開發與合併。
  - 撰寫多份 API 規格文件，並與後端團隊密切溝通，協調 API 提供時程，解決大量整合問題，加速整體開發進度。

- **自訂角色管理系統（Custom Role）完整開發**：主導 Admin 模組中 RBAC 核心功能的開發，包含：
  - Custom Role 的建立、編輯、刪除、權限指派、角色名稱驗重、顯示優化（大小寫、顏色標記、描述長度限制等）。
  - Wizard 流程、API 整合與權限樹管理。
  - 相關票項：#969、#952、#945、#888、#877、#895 等。

- **跨頁全選機制（Select-all across pages）**：實作並優化多處列表功能：
  - 支援 Compute System、Discovery/Template、Log/BMC Event 等跨頁選擇與狀態維持。
  - 將傳統 Input/Output 通訊重構為 Signal-based 反應式流程。
  - 相關票項：#1089、#1125、#1112、#1103 等。

- **Header Notification 系統優化**：大幅改善通知體驗，包含 MarkID 機制、最近 10 筆限制、上傳狀態標記、View All 按鈕、Tooltip 行為等（#1061 ~ #1040 等）。

- **Dashboard 可自訂 Widget 功能**：參與開發動態 Widget 新增、編輯、跳轉關聯頁籤與 Event Timeline 優化（#848、#846 等）。

- **Alert Management 完整 CRUD 與 API 整合**：開發 BMC Policies 的建立、編輯、刪除、啟用、Detail 與 Test Service 功能（#695 ~ #691、#728 等）。

- **Artifacts / Firmware 管理模組優化**：Firmware Profile、Configuration Repository 的上傳、下載、顯示與通知強化。

- **其他核心模組開發與優化**：Backup & Restore、LDAP 登入流程、Compute System 群組管理、實體資產檢視等。

- **Refactor 與程式碼品質提升**：
  - 主導全專案 ESLint 大規模修正、元件重新命名、命名標準化。
  - Wizard Footer 邏輯可設定化、傳統變更偵測改為 Signal-based 重構。
  - 提煉可重用元件與模式供團隊使用。

- **Bug Fix**：解決大量「Oops something went wrong」崩潰、權限顯示不一致、分頁狀態遺失、搜尋篩選問題等。

**2. Impact**

- 成功建立 AMEX 前端開發規範與團隊協作流程，大幅提升團隊開發效率與程式碼一致性。
- 透過領導角色與後端緊密配合，加速 API 整合時程，確保多個重要版本（3.9.0 系列）如期交付。
- 顯著提升平台 RBAC 彈性、通知體驗、任務操作效率與整體使用者滿意度，同時降低技術債務與後續維護成本。

**3. Senior-level 能力總結**  
在 AMEX 專案中展現優秀的領導力，不僅親自開發核心功能，更擔任前端 Leader，負責團隊任務規劃、流程建立、API 規格撰寫與跨團隊溝通。具備強烈的 Ownership、系統思考能力與問題解決深度，能同時兼顧技術實現與團隊管理，推動專案高效前進。

### 2022（superMEC 前端開發）

**1. 主要功能與工作項目**

- **擔任 superMEC 前端核心開發者與整合 Leader**：
  - 從零負責專案前端架構建立與開發，同時整合外包廠商 Trigen（UI/UX）、Msys（前端）及公司內部後端（Jim Yang）。
  - 分派任務給 Msys 前端工程師，並與 Trigen 密切討論 UI/UX 設計、調整與確認。
  - 與後端 Jim Yang 協調 API 規格與整合時程，解決跨團隊溝通問題。
  - 安排整體前端開發時程，確保專案能如期滿足 PM Kevin 前往拉斯維加斯 MWC 參展的需求。

- **從零建立 superMEC 前端專案架構與基礎建設**：
  - 建立開發環境、Router Structure、Folder Structure、Main Layout、Navigation Menu 與 Submenu 行為。
  - 實作 Landing Page、Login Page、Header、Footer 等基礎頁面。
  - 整合 Design System（Typography、Color、Button 等），確保整體 UI 一致性。
  - 撰寫大量架構與行為文件（Router Structure、Use Case Diagram、Behavior & Flow）。

- **Network Packet Core / Enterprise 4G 模組開發**：
  - 實作 Header UI、System Panel（Gauge Chart）、Processes Status Card、KPI Section。
  - 開發 Throughput Statistics、Connected Mobile Device、Alarm、Device Status 等 Widget 與 API 整合。

- **Radio Access / Metro Networks 模組開發**：
  - 實作 Submenu 行為、Drag & Drop Widget 互動。
  - 開發 Throughput Statistics、Device Status、Alarm 等功能。

- **Smart Manufactory 模組開發**：
  - 建置 Layout、Header、Submenu。
  - 開發 Process Status Card、Throughput Statistics、Time Series Measurement、Alarm 等 Widget。
  - 實作 Edit / Add / Reload / Alarm 等完整互動行為。

- **Topology 與其他核心功能**：
  - 開發 Packet Core Topography（Tree Component、Click Event、Hop、Zoom）。
  - 實作 Base Station / Kiosk、Private Network Dashboard Widget 等功能。

- **Refactor 與文件化**：
  - 設計 Shared Module 與可重用元件（Chart、Card、Widget、Drag & Drop）。
  - 大量文件化工作，為外包團隊與後續開發提供清晰指引。

**2. Impact**

- 成功整合外部 UI/UX（Trigen）與前端（Msys）資源，與內部後端緊密協作，高效完成專案從零到一的開發。
- 精準掌控開發時程，確保 MWC 參展需求如期達成，大幅提升產品展示品質與專案交付速度。
- 建立良好的跨團隊協作模式，降低溝通成本並提升整體前端開發效率與品質。

**3. Senior-level 能力總結**  
在 superMEC 專案中不僅親自從零開發核心架構與多個業務模組，更展現領導力，成功整合外包廠商（Trigen、Msys）與內部後端，同時掌控專案時程以滿足業務展會需求，具備架構設計、跨團隊整合與專案推動的完整 Senior 能力。

### 2025–2026（近期主要貢獻）

**1. 主要功能與工作項目**

- **Task Workflow**：完整開發 Workflow Wizard（General Form、Schedule Type、Task Execution Order、Confirm Step）、Execution History 頁面（表格、Summary、Run Detail Modal、Status Tag、Toolbar）、Schedule Control、Target Link 跳轉、Breadcrumb 與 Navigation Tree 整合、Leave Wizard 確認 Modal、XSS 安全防護、執行狀態按鈕控制、API 完整串接、錯誤處理、Loading 狀態管理與單元測試。

- **In-Row CDU 與 Sidecar Liquid Cooling 系列**：完成多個 Level（Appliance / Rack / Sidecar）的 Components、Thermal Subsystem、Pumps、Leak Detectors、Pri./Sec. Coolant Connector、Get Data 功能與 Missing Update Time 修復。

- **Power Grid Console**：開發 Analytics（GPU-Flex、eMeter）、Overview 頁面，包含 Navigation、Data Table V1 遷移。

- **RDHx 系列**：完整開發 RDHx Level 的 Components（Leak Detectors、Pri. Coolant Connector）、Thermal Subsystem、Environment Metrics、Get Data 按鈕、Carousel、新 Navigation View、Routing 增強、Column Ordering 調整。

- **大量 UI/UX 與 Bug Fix**：修正 Node Location Indicator、Empty Box、Empty Status、Loading Indicator、Pointer Background Color 等；統一 In-Row CDU Component Pages；修復 GPU Flex、AS-2116GT-DTNF 等 SKU 顯示問題。

- **Refactor**：多次 Code Structure 改善、Carousel Component 替換、Data Table V1 遷移。

**2. Impact**  
大幅提升液冷系統（CDU / RDHx / Sidecar）的監控與管理完整性，改善資料即時性與 UI 一致性，降低後續維護成本。

### 2024（中期核心開發）

**1. 主要功能與工作項目**

- **Admin / RBAC / Role 系統**：完整開發 Custom Role（Create/Edit/Delete、Privileges Assign）、User Management、LDAP/AD 整合、Policy 管理（BMC / Call Home）、Backup & Restore。
- **Alert Management**：BMC Policies 全流程（Create/Edit/Delete/Enable/Detail/TestService）。
- **Dashboard 增強**：Resource Slide、Custom Widget、Event Timeline、Physical Assets Card、Liquid Cooling Health Check。
- **Performance Metrics**：TPU / GPU / AMD 相關 Widget、Gauge、Header 功能。
- **Artifacts / Firmware**：GPU Firmware、Configuration Repository、Upload 流程與 Validation。
- **Compute / Pod View**：Firmware Update、Settings Navigation、SKU Location 處理、X14 支援。
- **大量 Bug Fix & Enhancement**：Select All Across Pages、Notification（Mark、View All）、Wizard Footer、Role Based Privileges 等。
- **Refactor**：Wizard 結構、Utility Service、Drawer Image Component、Routing & Navigation。

**2. Impact**  
建立完善的 RBAC 與 Admin 框架，大幅提升系統安全性與可擴展性，同時優化 Dashboard 與 Notification 的使用者體驗。

### 2023（基礎建設與液冷深化）

**1. 主要功能與工作項目**

- **CDU Liquid Cooling Console**：完整 Navigation View（Settings / Leak Protection / PDU / Threshold / Emergency Stop）、Firmware Update、Physical Assets、WebSocket 支援（Add/Delete In-Row CDU）、Call Home Policies。
- **Pod View / Cloud Pod View**：Oberon Rack 支援（Upload/Config/Download）、SKU Mismatch、In-Row CDU 擴展、Manual Pool、Editor/Viewer Mode。
- **Compute & Storage**：JBOD Drive Temperature、Local Storage、Physical Assets 增強。
- **Log & Notification**：CDU Leak Protection Task、Activity、Event 支援。
- **Refactor**：Routing Design、Tab Component 統一、Navigation View 清理。
- **Bug Fix**：大量位置顯示、Style、API Integration、RBAC 相關問題。

**2. Impact**  
液冷管理功能從無到有，建立完整的 CDU 監控與操作流程，同時強化 Pod View 的彈性配置能力。

### 2022（早期功能擴展與 Modernization）

**1. 主要功能與工作項目**

- **Device Management / Monitoring**：Tree View、Navigation View、Physical Assets、Processor/Memory、Thermal、Power 等多層級支援。
- **Smart Manufacturing / Private Network / Topology**：Dashboard Widget、Packet Core、Radio Access、Base Station 相關功能。
- **Switch / Network**：Switch Configuration、VLAN、Port Management。
- **Artifacts / OS Provision**：Firmware、Configuration Template、Golden Image。
- **Composed Node / Group View**：Edit Mode、Manual Pool、Discovery Pool、Allocate/Assemble。
- **Refactor & Enhancement**：Angular Upgrade、Component 統一、RWD、Code Structure 改善。
- **大量早期 Task Creation & API Spec Writing**。

**2. Impact**  
從基礎框架到領域特定功能（製造 / 5G / 液冷），逐步建立產品核心功能集，同時透過大量 Refactor 提升整體程式碼品質。

### 2021 及更早（基礎建設期）

**1. 主要功能與工作項目**

- **POD View / Compute / Storage / Network / Monitoring**：Carousel、Navigation View、Physical Assets、Local Storage、VLAN、JBOF/JBOD 支援。
- **Composed Node**：Wizard、Allocate、Deploy OS、Attach/Detach。
- **Admin / User Management**：Role、License、Backup、LDAP。
- **Dashboard / Log / Notification**：多項 UI 與行為增強。
- **大量 Style Alignment、Button Enhancement、RWD、Bug Fix**（SKU 顯示、Location Indicator、Empty State 等）。
- **Framework Update**：Angular / Ng Zorro 升級。

**2. Impact**  
奠定產品 UI/UX 一致性基礎，完成多模組核心功能架構，為後續液冷、RBAC、Advanced Analytics 等高階功能提供穩固底層。

**Senior-level 能力總結**  
長期主導多個複雜領域（液冷管理、RBAC、Pod 編輯、Performance Metrics、Task Workflow）的端到端開發，具備強大的系統思考能力、跨模組重構經驗，以及在高壓 Scrum 環境下持續交付高品質功能的執行力。擅長將需求轉化為可維護的架構，並透過系統性 Refactor 降低技術債務。