# 🔖 Realtime Bookmark Manager

A **Realtime Bookmark Manager** built using **Next.js (App Router)** and **Supabase**.  
This application allows users to **add and delete bookmarks with instant real-time synchronization across multiple browser tabs**.

---

## 🚀 Features

- 🔐 User authentication using Supabase
- ➕ Add bookmarks (Title & URL)
- ❌ Delete bookmarks
- 🔄 Realtime updates across multiple tabs
- 📱 Responsive UI
- ⚡ Fast and simple interface

---

## 🛠️ Tech Stack

- **Frontend:** Next.js (App Router)
- **Backend:** Supabase
- **Database:** PostgreSQL
- **Realtime:** Supabase Realtime
- **Styling:** Tailwind CSS

---

## 📂 Database Table

**Table Name:** `bookmarks`

| Column | Description |
|------|------------|
| id | Primary key |
| title | Bookmark title |
| url | Website URL |
| user_id | Logged-in user ID |
| created_at | Timestamp |

---

## 🧠 Realtime Functionality

- Uses Supabase **Postgres Realtime subscriptions**
- Automatically syncs changes when a bookmark is added or deleted
- No manual refresh required across tabs

---

## 🔑 Environment Variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
