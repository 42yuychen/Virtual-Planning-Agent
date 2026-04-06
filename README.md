# Advanced Planning Agent

## English Version

### Overview
Advanced Planning Agent is a simple browser-based planning tool built with HTML, CSS, and JavaScript. It provides a chat-style planner interface and a Calendar Timesheet page, allowing users to add tasks, generate a simple schedule, and manage saved tasks more easily.

This project is designed to be beginner-friendly. Users can interact with the planner using simple text commands, and they can also edit or delete tasks directly from the Calendar page.

---

### Features
- Chat-style task planning interface
- Beginner-friendly command guide
- Add tasks with or without a fixed time
- Generate an optimized schedule automatically
- View all saved tasks
- Clear all tasks
- Separate Calendar tab
- Timesheet-style task list
- Edit tasks directly in Calendar
- Delete tasks directly in Calendar
- Local storage support using the browser's `localStorage`

---

### Tabs
#### 1. Smart Planning Agent
This is the main planner page. Users can:
- type commands
- add tasks
- view tasks
- generate a plan
- clear all tasks

It also includes a **Beginner Commands** panel to help new users understand how to use the app.

#### 2. Calendar
This page shows tasks in a simple timesheet-style table.

Each task includes:
- **Time**
- **Task name**
- **Action buttons**

Users can:
- click **訂正 / Edit** to modify the task name or time
- click **刪除 / Delete** to remove a task

Tasks without a fixed time are shown as **Auto-scheduled** items.

---

### Supported Commands
Users can type the following commands in the planner chat:

- `add gym at 18:00`  
  Add a task with a specific time

- `add drink water`  
  Add a task without a fixed time

- `show`  
  Show all saved tasks

- `plan`  
  Generate an optimized schedule

- `clear`  
  Delete all saved tasks

- `help`  
  Show the beginner command list

- `commands`  
  Also shows the beginner command list

---

### Example Commands
- `add study C at 20:00`
- `add buy groceries`
- `show my tasks`
- `make a plan`

---

### How It Works
1. Open the HTML file in a browser.
2. Use the planner page to type commands.
3. Added tasks are saved in browser local storage.
4. Open the **Calendar** tab in the top-right corner to manage tasks visually.
5. Edit or delete tasks from the Calendar page.
6. Return to the planner page any time to continue using chat commands.

---

### Storage
This project uses browser **localStorage** to save tasks.

That means:
- tasks stay saved after refreshing the page
- tasks are stored only in the same browser on the same device
- tasks are not synced online

---

### Edit Rules in Calendar
When editing a task:
- task name cannot be empty
- time should use `HH:MM` format
- leaving the time blank makes the task auto-scheduled
- only the hour is currently used in the timesheet logic

---

### Technologies Used
- HTML
- CSS
- JavaScript
- Browser localStorage

---

### Future Improvements
Possible future upgrades:
- real date support
- start time and end time
- full monthly calendar view
- task categories
- priority labels
- search and filter
- export / import tasks
- dark/light theme switch
- mobile layout improvements

---

## Traditional Chinese Version

### 專案概述
Advanced Planning Agent 是一個使用 HTML、CSS 與 JavaScript 製作的瀏覽器規劃工具。它提供聊天式規劃介面，以及一個 Calendar Timesheet 頁面，讓使用者可以新增任務、產生簡單排程，並更方便地管理已儲存的任務。

這個專案特別偏向初學者友善設計。使用者可以透過簡單文字指令操作規劃工具，也可以直接在 Calendar 頁面中編輯或刪除任務。

---

### 功能特色
- 聊天式任務規劃介面
- 初學者指令教學區塊
- 可新增有指定時間或無指定時間的任務
- 可自動產生簡易最佳化排程
- 可查看所有已儲存任務
- 可一鍵清空所有任務
- 獨立的 Calendar 分頁
- Timesheet 風格的任務列表
- 可直接在 Calendar 中編輯任務
- 可直接在 Calendar 中刪除任務
- 使用瀏覽器 `localStorage` 儲存資料

---

### 分頁說明
#### 1. Smart Planning Agent
這是主要的規劃頁面。使用者可以：
- 輸入指令
- 新增任務
- 查看任務
- 產生排程
- 清空所有任務

此外，頁面中也有 **Beginner Commands** 區塊，方便新手快速理解怎麼使用這個工具。

#### 2. Calendar
這個頁面會用簡單的 timesheet 表格方式顯示任務。

每個任務會顯示：
- **時間**
- **任務名稱**
- **操作按鈕**

使用者可以：
- 點擊 **訂正 / Edit** 來修改任務名稱或時間
- 點擊 **刪除 / Delete** 來移除任務

沒有固定時間的任務，會顯示在 **Auto-scheduled** 區域。

---

### 支援的指令
使用者可以在 planner 聊天區輸入以下指令：

- `add gym at 18:00`  
  新增一個有指定時間的任務

- `add drink water`  
  新增一個沒有固定時間的任務

- `show`  
  顯示所有已儲存任務

- `plan`  
  產生一份最佳化排程

- `clear`  
  清除所有已儲存任務

- `help`  
  顯示新手指令清單

- `commands`  
  也會顯示新手指令清單

---

### 指令範例
- `add study C at 20:00`
- `add buy groceries`
- `show my tasks`
- `make a plan`

---

### 使用方式
1. 用瀏覽器打開這個 HTML 檔案。
2. 在 planner 頁面輸入指令。
3. 新增的任務會自動儲存在瀏覽器 local storage 中。
4. 點選右上角的 **Calendar** 分頁，以視覺化方式管理任務。
5. 可在 Calendar 頁面中直接編輯或刪除任務。
6. 也可以隨時回到 planner 頁面，繼續使用聊天式指令操作。

---

### 資料儲存方式
這個專案使用瀏覽器的 **localStorage** 來儲存任務資料。

這代表：
- 重新整理頁面後，任務仍然會保留
- 資料只會保存在同一個裝置、同一個瀏覽器中
- 不會自動同步到網路上

---

### Calendar 編輯規則
在編輯任務時：
- 任務名稱不能是空的
- 時間格式需使用 `HH:MM`
- 如果時間留白，任務就會變成自動排程
- 目前 timesheet 邏輯實際上只使用「小時」部分

---

### 使用技術
- HTML
- CSS
- JavaScript
- 瀏覽器 localStorage

---

### 未來可擴充功能
之後可以考慮加入：
- 真正的日期功能
- 開始時間與結束時間
- 完整月曆檢視
- 任務分類
- 優先級標籤
- 搜尋與篩選
- 匯出 / 匯入任務
- 深色 / 淺色主題切換
- 手機版介面優化