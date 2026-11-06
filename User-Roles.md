# 👥 User Roles

The Emaar Tasks system uses a Role-Based Access Control (RBAC) architecture. This means that what you see and what you can do depends entirely on the email address you use to log in.

There are two main roles: **Admins** and **Engineers**.

---

## 🛡️ Admins (Project Managers)
Admins have full control over the entire system. 
*   **Who are they?** Only the specific emails authorized in the code (e.g., `hazemyt55@gmail.com` and `m.salama@emaargulf.com`).
*   **What can they do?**
    *   View the main Admin Dashboard with full statistics and charts.
    *   Create, edit, and delete tasks.
    *   Add and manage Engineers in the Team Directory.
    *   Create and organize Project Folders.
    *   Drag and drop tasks across the Kanban Board.
    *   Approve tasks that are sent for review.
    *   Generate and download Smart Reports (PDF, PPTX, Excel, MD).

---

## 🏗️ Engineers (Workers)
Engineers have a restricted view focused only on their assigned work.
*   **Who are they?** Anyone who signs up using the "Sign Up" form and selects their name from the Engineer list.
*   **What can they do?**
    *   View the **Engineer Dashboard** (they cannot see other engineers' tasks).
    *   See details of tasks assigned specifically to them.
    *   Click **"Start Work"** to change a task status to *In Progress*.
    *   Click **"Finish Task"** to send the task to the Admin for review.
    *   Update their own profile (Name & Phone number).
    *   Change the app theme (Dark, Light, Gold).

---

### 🔒 Security Note
If someone tries to access the Admin dashboard (`dashboard.html`) but their email is not in the `ADMIN_EMAILS` list, the system will automatically redirect them to the Engineer Dashboard. They cannot bypass this.

---
*[Back to Home](Home)*