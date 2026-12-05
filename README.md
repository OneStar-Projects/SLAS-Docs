# SLAS 文檔（給客戶版）

## 修改調整總結｜2026-12-05

[查看本次修改調整總結及文檔索引](docs/index.md)。本次以 SLAS_UI `p2`（`b7761b00`）及 SLAS_PRO `p2`（`239b7d41`）為核對基線；源碼實作不等於正式環境已部署。客戶文檔入口：[SLAS Docs](https://onestar-projects.github.io/SLAS-Docs/)。


本倉庫存放 **Student-Led Activities System（SLAS）** 對客戶開放的設計與操作文檔。

📖 **線上閱讀**：文檔已發布為網站，建議從站點瀏覽（有導航、全文搜尋，流程圖正常渲染）。

## 倉庫結構

```
docs/         所有文檔（Markdown）
mkdocs.yml    站點設定與導航
```

## 本機預覽

```bash
pip install -r requirements.txt
mkdocs serve        # http://127.0.0.1:8000
```

文檔分為**設計文檔**（功能與流程的設計邏輯）與**操作文檔**（步驟化指引），完整目錄見 [docs/index.md](docs/index.md)。
