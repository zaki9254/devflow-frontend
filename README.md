# DevFlow — Frontend

Next.js frontend for DevFlow, an AI-powered project management SaaS.

## 🔗 Links
- **Live App:** https://devflow-frontend-five.vercel.app
- **Backend:** https://github.com/zaki9254/devflow-backend

## ⚙️ Tech Stack
- **Framework:** Next.js 16 (App Router)
- **State:** Zustand + persist middleware
- **HTTP:** Axios with request/response interceptors
- **Real-time:** Socket.io-client
- **Drag & Drop:** @hello-pangea/dnd
- **Styling:** Tailwind CSS 4
- **Notifications:** react-hot-toast
- **Icons:** lucide-react

## 📁 Key Files
src/
app/
(auth)/login        → /login page
(auth)/register     → /register page
(dashboard)/        → Protected dashboard pages
dashboard/        → Workspace selector
workspace/[slug]/ → Project listing
workspace/[slug]/project/[id]/ → Kanban board
lib/
axios.js    → Configured API client with auto-token interceptor
socket.js   → Socket.io singleton with connect/disconnect
store/
authStore.js  → User, token, workspaces — persisted to localStorage
boardStore.js → Tasks, boards, real-time Socket.io handlers
## 🏗️ Key Features
- JWT auth persisted via Zustand + localStorage
- Axios interceptor auto-attaches token to every request
- Global 401 handler redirects to login on token expiry
- Real-time Kanban updates via Socket.io rooms
- Drag and drop task management with optimistic updates
- AI task generation with instant board broadcast

## 🚀 Run Locally
```bash
git clone https://github.com/zaki9254/devflow-frontend
cd devflow-frontend
npm install
# create .env.local with NEXT_PUBLIC_API_URL and NEXT_PUBLIC_SOCKET_URL
npm run dev
```
