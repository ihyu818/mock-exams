flowchart TB
    subgraph Client["前端層（GitHub Pages）"]
        UI["index.html<br/>篩選 / 排序 / 三模式操作"]
        GIS["Google Identity Services<br/>登入取得 idToken"]
    end

    subgraph GAS["後端與管理層（Apps Script）"]
        API["程式碼.gs<br/>Web App API（GET / POST）"]
        AUTH["會員與權限.gs<br/>AUTH_CONFIG / 開通 / 同步 / 收回"]
        MENU["試算表選單<br/>🌐 題庫網管理"]
    end

    subgraph Storage["資料與檔案層（Google Workspace）"]
        SHEET[("Google 試算表<br/>索引資料 + 會員名單 + 申請紀錄")]
        DRIVE[("Google Drive 總根資料夾<br/>受限制・權限往下繼承")]
        MAIL["Gmail 通知信<br/>介紹人確認 / 核准 / 歡迎信"]
    end

    User(["使用者 / 老師"]) --> UI
    User --> GIS
    GIS -- "idToken（sessionStorage）" --> UI
    UI -- "GET 讀取目錄與授權狀態" --> API
    UI -- "POST action=apply 提交申請" --> API
    API --> SHEET
    API --> AUTH
    AUTH -- "寄送審核與歡迎信" --> MAIL
    MAIL -. "一鍵核准連結" .-> API
    AUTH -- "Drive API v3（不寄通知信）" --> DRIVE
    UI -- "已授權：預覽 / 隱藏 iframe 下載" --> DRIVE
    Admin(["管理員"]) --> MENU
    MENU -- "追加掃描 / 建表 / 同步 / 收回" --> API
    MENU --> AUTH
