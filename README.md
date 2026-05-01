# TalkLoop

This is the TalkLoop project.
git add .
git commit -m "message"
git push


This is the file structure:

video-call-app/
│
├── client/                    # React Frontend
│   ├── public/
│   │   └── index.html
│   │
│   ├── src/
│   │   ├── assets/           # images, icons
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   │   ├── Login.jsx
│   │   │   │   ├── Signup.jsx
│   │   │   │   ├── ForgotPassword.jsx
│   │   │   │   └── OTPVerification.jsx
│   │   │   │
│   │   │   ├── Dashboard/
│   │   │   │   ├── Home.jsx
│   │   │   │   ├── JoinRoom.jsx
│   │   │   │   └── Navbar.jsx
│   │   │   │
│   │   │   ├── VideoCall/
│   │   │   │   ├── VideoRoom.jsx
│   │   │   │   ├── VideoPlayer.jsx
│   │   │   │   ├── Controls.jsx
│   │   │   │   └── Timer.jsx
│   │   │   │
│   │   │   ├── Chat/
│   │   │   │   ├── ChatBox.jsx
│   │   │   │   ├── Message.jsx
│   │   │   │   └── InputBox.jsx
│   │   │   │
│   │   │   └── UI/
│   │   │       ├── Button.jsx
│   │   │       ├── Input.jsx
│   │   │       └── Modal.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── LoginPage.jsx
│   │   │   ├── SignupPage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   └── VideoPage.jsx
│   │   │
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── SocketContext.jsx
│   │   │
│   │   ├── services/
│   │   │   ├── api.js        # axios config
│   │   │   ├── authService.js
│   │   │   └── socket.js
│   │   │
│   │   ├── hooks/
│   │   │   └── useWebRTC.js
│   │   │
│   │   ├── utils/
│   │   │   ├── generateRoomCode.js
│   │   │   └── formatTime.js
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── routes.jsx
│   │
│   └── package.json
│
├── server/                    # Backend (Node.js)
│   ├── config/
│   │   ├── db.js             # MongoDB connection
│   │   └── otpConfig.js      # OTP setup (email/SMS)
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   └── roomController.js
│   │
│   ├── models/
│   │   └── User.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── roomRoutes.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── sockets/
│   │   ├── socketHandler.js   # main socket logic
│   │   ├── videoSocket.js     # WebRTC signaling
│   │   └── chatSocket.js      # real-time chat
│   │
│   ├── utils/
│   │   ├── generateOTP.js
│   │   └── sendOTP.js
│   │
│   ├── server.js
│   └── package.json
│
├── .env
├── README.md
└── package.json