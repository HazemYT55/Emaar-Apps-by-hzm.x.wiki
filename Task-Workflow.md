# 🔄 Task Workflow

This document explains the lifecycle of a task in the Emaar Tasks system, from the moment it is created by the Admin until it is officially approved.

## The 4 Stages
A task moves through four specific stages, represented by the columns on the Kanban Board:

1.  **Pending (قيد الانتظار):** The task has been created and assigned, but the Engineer has not started working on it yet.
2.  **In Progress (قيد التنفيذ):** The Engineer has clicked "Start Work" and is currently working on the task.
3.  **Waiting for Review (بانتظار المراجعة):** The Engineer has clicked "Finish Task". The ball is now in the Admin's court.
4.  **Done (تم الانتهاء):** The Admin has reviewed the work and approved it. The task is officially complete.

---

## Step-by-Step Flow

### 1. Creation (Admin)
The Admin goes to the **Tasks** page, creates a task, selects the Engineers (and optionally a Reviewer), sets a due date, and clicks **Assign Task**. The task starts in the **Pending** state.

### 2. Starting Work (Engineer)
The Engineer logs in and sees the task on their Dashboard. They click **"بدء العمل" (Start Work)**. The task automatically moves to the **In Progress** column on the Admin's board.

### 3. Finishing Work (Engineer)
Once the physical work is done, the Engineer clicks **"تم الإنجاز وإرسال للمراجعة" (Finish Task)**. The task disappears from their active list and moves to the **Waiting for Review** column on the Admin's board.

### 4. Approval (Admin)
The Admin logs in, goes to the Kanban Board, and sees the task in the **Waiting for Review** column. They can either:
*   Drag it to **Done** to approve it.
*   (Coming Soon) Reject it and send it back to In Progress.

---
*[Back to Home](Home)*