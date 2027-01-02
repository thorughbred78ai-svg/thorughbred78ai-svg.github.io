# Zenodo DOI 評估 / Zenodo DOI assessment

評估日期：2027-01-02。狀態：僅評估，未註冊、未授權、未建立 DOI。

## 結論

值得做，但只挑 3-4 套旗艦，不要 77 套全上。DOI 的價值在學術引用與長期保存，
對工具型 repo 是加分而非流量來源；維護成本低（Zenodo 與 GitHub 連結後，
每次 GitHub Release 自動封存並發 DOI）。

## 適合的旗艦（優先序）

1. taiwan-water-hub — 水資源 GIS + OGC/STAC，研究引用場景明確。
2. taiwan-geosecure — 資料完整性/證據紀錄模型，方法論可引用。
3. taiwan-seismic-design — 耐震規範計算，工程研究引用。
4. taiwan-gov-data-mcp — MCP 工具集，AI 工具引用。
其餘旗艦（gov-application、visitor、ai-knowledge-base、qc、taoyuan-impact、gis-ai）
可第二批；維護層/凍結層不建議。

## 流程（需 Frank 本人操作授權）

1. 以 GitHub 帳號登入 zenodo.org，Settings → GitHub 連結並授權。
2. 在 Zenodo 的 GitHub 頁面開啟要封存的 repo 開關。
3. 之後在 GitHub 發 Release，Zenodo 自動封存該版本並產生 DOI
   （concept DOI 指向最新版，version DOI 指向特定版）。
4. 把 DOI badge 加回 README（Muse 可代做，badge 連結用 Zenodo 給的 DOI）。
注意：已發過的舊 Release 不會自動補封存，要新發一個 Release 才觸發；
封存內容公開且不可撤回（只能新版取代），發版前確認無秘密/個資（既有掃描流程涵蓋）。

## 利弊

利：學術引用正式管道、長期保存（CERN 基礎設施）、README badge 信任訊號、
Google Scholar/DataCite 索引被動發現。
弊：多一個帳號授權關係；DOI 一旦發出不可刪；對一般使用者流量幫助有限；
版本頻繁發 Release 會產生多個 version DOI（正常，concept DOI 統一引用）。

## 建議

先以 water-hub + geosecure 試行，確認流程與 badge 呈現後再擴到 seismic/gov-data-mcp。
執行需 Frank 登入 Zenodo 授權 GitHub，Muse 不代註冊、不代授權。
