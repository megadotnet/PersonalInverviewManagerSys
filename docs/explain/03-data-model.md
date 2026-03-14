# 数据关系图：面试记录的数据结构与流转

这个系统的数据模型非常集中，核心对象只有一个：面试记录。所有的功能（新增、编辑、筛选、统计、复盘）都围绕它展开。记录的数据被保存为数组，整体存入浏览器的本地存储，因此没有数据库或服务器端表结构。但从业务角度看，它仍然具有明确的字段结构和状态变化。

### 核心数据对象：InterviewRecord
一条面试记录包含以下关键字段：  
公司名称、岗位名称、面试日期、面试轮次、面试方式、结果状态、评分、备注、标签、创建时间与更新时间。  
其中“结果状态”是业务上的核心状态字段，驱动统计与筛选；“标签”和“备注”是复盘价值的主要来源。

```mermaid
erDiagram
  INTERVIEW_RECORD {
    string id
    string company
    string position
    date date
    string round
    string interviewer
    string type
    string result
    int score
    string notes
    string[] tags
    datetime createdAt
    datetime updatedAt
  }
```

```mermaid
classDiagram
  class InterviewRecord {
    +string id
    +string company
    +string position
    +string date
    +string round
    +string interviewer
    +string type
    +string result
    +number score
    +string notes
    +string[] tags
    +string createdAt
    +string updatedAt
  }
```

### 数据流转过程
数据流转分为三步：加载、变更、保存。  
加载时，系统从本地存储读取记录数组，如果没有数据则初始化示例记录；变更时，用户新增或编辑记录；保存时，系统把最新数组再次写回本地存储，形成“浏览器内持久化”。所有这些动作在前端即可完成。

```mermaid
flowchart TD
  A[页面加载] --> B[读取本地存储]
  B --> C{是否有记录}
  C -->|有| D[解析为记录列表]
  C -->|无| E[创建示例记录]
  D --> F[展示列表与统计]
  E --> F
  F --> G[新增/编辑/删除]
  G --> H[写入本地存储]
  H --> F
```

### 字段含义与业务价值
- company、position、date：用于快速识别和定位面试对象，是最低必填信息。  
- round、type、interviewer：帮助用户回忆具体场景（第几轮、线上线下、面试官是谁）。  
- result：驱动统计卡片，决定记录是否处于“待定/通过/未通过”。  
- score、tags、notes：复盘维度字段，帮助用户分析表现与改进点。  
- createdAt、updatedAt：用于记录变更轨迹，虽然当前界面未展示，但为后续功能扩展提供可能。

### 举例说明
举例来说，你新增一条记录：  
公司=“星火科技”，岗位=“前端工程师”，日期=“2026-03-10”，轮次=“一面”，方式=“视频面试”，结果=“待定”，评分=4，标签=“Vue、协作”，备注=“重点问了组合式 API”。  
这条记录一旦保存，就会进入记录列表，并参与统计：总记录+1，待定+1。若你后来把结果改为“通过”，统计会自动变为通过+1，待定-1。  

### 数据模型的简洁性
这个数据模型的优点是极度简洁，学习成本低，也让系统运行稳定。它的局限是数据只能存储在当前浏览器内，不适合跨设备同步。但对于“个人面试记录”的产品定位，这种取舍恰到好处。
