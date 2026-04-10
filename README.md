📄 Real-Time Collaborative Document Editor

A simple real-time collaborative text editor built using:

React.js (Frontend)
Node.js + Socket.io (Backend)
MongoDB (Database)

🚀 Features
✍️ Real-time text editing
👥 Multiple users can edit simultaneously
🔄 Live synchronization across tabs
💾 Auto document saving
🌐 Full-stack implementation
📁 Project Structure
collab-editor
 ├── client      # React frontend
 └── server      # Node.js backend

⚙️ Installation & Setup
🔹 1. Clone / Download Project
git clone <your-repo-link>
cd collab-editor
🔹 2. Setup Backend
cd server
npm install
🔹 3. Setup Frontend
cd ../client
npm install

▶️ Running the Project
🔹 Start Backend
cd server
node server.js

👉 Runs on:
http://localhost:3001
🔹 Start Frontend
cd client
npm start

👉 Runs on:
http://localhost:3000
🧪 How to Test
Open the app in browser
Open same URL in another tab
Start typing in one tab
See changes reflect in real-time ✨

⚠️ Important Notes
Ensure MongoDB is running locally
Backend must be running before frontend
If port 3000 is busy, React may run on another port

🛠️ Technologies Used
Frontend: React.js
Backend: Node.js, Express
Real-time: Socket.io
Database: MongoDB
Editor: Quill

🚀 Future Improvements
🔐 User Authentication (Login/Signup)
📄 Multiple documents support
🧠 Conflict resolution (CRDT / OT)
👀 User cursors and presence
🌙 Dark mode

👨‍💻 Author
 Rajan Gupta
