# storydrawingapp
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>สตอรี่ความรู้สึกและวาดรูป</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f4f4f4; }
    .container { max-width: 600px; margin: auto; padding: 20px; background: white; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.2); margin-top: 40px; }
    h2 { text-align: center; }
    input, textarea, button { width: 100%; padding: 10px; margin: 8px 0; border-radius: 5px; border: 1px solid #ccc; }
    button { background: #007BFF; color: white; border: none; cursor: pointer; }
    button:hover { background: #0056b3; }
    .hidden { display: none; }
    canvas { border: 1px solid #333; width: 100%; height: 300px; cursor: crosshair; }
    .menu button { margin: 10px 0; }
    .history-item { background: #f0f0f0; padding: 10px; margin: 5px 0; border-radius: 5px; }
  </style>
</head>
<body>

<div class="container" id="auth">
  <h2>เข้าสู่ระบบ / สมัครสมาชิก</h2>
  <input type="text" id="username" placeholder="ชื่อผู้ใช้">
  <input type="password" id="password" placeholder="รหัสผ่าน">
  <button onclick="login()">เข้าสู่ระบบ</button>
  <button onclick="register()">สมัครสมาชิก</button>
  <p id="authMsg"></p>
</div>

<div class="container hidden" id="menu">
  <h2>สวัสดี, <span id="userDisplay"></span></h2>
  <div class="menu">
    <button onclick="showPage('write')">✍️ เขียนความรู้สึก</button>
    <button onclick="showPage('draw')">🎨 วาดรูป</button>
    <button onclick="showPage('history')">📖 ดูประวัติ</button>
    <button onclick="logout()">🚪 ออกจากระบบ</button>
  </div>
</div>

<div class="container hidden" id="write">
  <h2>✍️ เขียนความรู้สึก</h2>
  <textarea id="feelingText" placeholder="เขียนความรู้สึกของคุณ..."></textarea>
  <button onclick="saveFeeling()">บันทึก</button>
  <button onclick="backToMenu()">⬅️ กลับ</button>
</div>

<div class="container hidden" id="draw">
  <h2>🎨 วาดรูป</h2>
  <canvas id="drawCanvas"></canvas>
  <button onclick="saveDrawing()">บันทึกรูป</button>
  <button onclick="clearCanvas()">ล้าง</button>
  <button onclick="backToMenu()">⬅️ กลับ</button>
</div>

<div class="container hidden" id="history">
  <h2>📖 ประวัติ</h2>
  <div id="historyList"></div>
  <button onclick="backToMenu()">⬅️ กลับ</button>
</div>

<script>
  let users = JSON.parse(localStorage.getItem("users")) || {};
  let currentUser = null;

  function register() {
    const user = document.getElementById("username").value;
    const pass = document.getElementById("password").value;
    if (user && pass) {
      if (users[user]) {
        alert("มีชื่อผู้ใช้นี้แล้ว!");
      } else {
        users[user] = { password: pass, writings: [], drawings: [] };
        localStorage.setItem("users", JSON.stringify(users));
        alert("สมัครเรียบร้อย! เข้าสู่ระบบได้เลย");
      }
    } else {
      alert("กรอกข้อมูลให้ครบ");
    }
  }

  function login() {
    const user = document.getElementById("username").value;
    const pass = document.getElementById("password").value;
    if (users[user] && users[user].password === pass) {
      currentUser = user;
      document.getElementById("auth").classList.add("hidden");
      document.getElementById("menu").classList.remove("hidden");
      document.getElementById("userDisplay").textContent = currentUser;
    } else {
      document.getElementById("authMsg").textContent = "ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง";
    }
  }

  function logout() {
    currentUser = null;
    document.getElementById("menu").classList.add("hidden");
    document.getElementById("auth").classList.remove("hidden");
  }

  function showPage(page) {
    document.querySelectorAll(".container").forEach(div => div.classList.add("hidden"));
    document.getElementById(page).classList.remove("hidden");
  }

  function backToMenu() {
    document.querySelectorAll(".container").forEach(div => div.classList.add("hidden"));
    document.getElementById("menu").classList.remove("hidden");
  }

  function saveFeeling() {
    const text = document.getElementById("feelingText").value;
    if (text.trim()) {
      users[currentUser].writings.push({ text, date: new Date().toLocaleString() });
      localStorage.setItem("users", JSON.stringify(users));
      alert("บันทึกเรียบร้อย!");
      document.getElementById("feelingText").value = "";
    }
  }

  // Drawing
  const canvas = document.getElementById("drawCanvas");
  const ctx = canvas.getContext("2d");
  let drawing = false;

  canvas.width = 500; 
  canvas.height = 300;

  canvas.addEventListener("mousedown", () => drawing = true);
  canvas.addEventListener("mouseup", () => drawing = false);
  canvas.addEventListener("mousemove", draw);

  function draw(e) {
    if (!drawing) return;
    ctx.fillStyle = "black";
    ctx.beginPath();
    ctx.arc(e.offsetX, e.offsetY, 2, 0, Math.PI * 2);
    ctx.fill();
  }

  function clearCanvas() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
  }

  function saveDrawing() {
    const dataURL = canvas.toDataURL();
    users[currentUser].drawings.push({ image: dataURL, date: new Date().toLocaleString() });
    localStorage.setItem("users", JSON.stringify(users));
    alert("บันทึกเรียบร้อย!");
    clearCanvas();
  }

  function showPage(page) {
    document.querySelectorAll(".container").forEach(div => div.classList.add("hidden"));
    document.getElementById(page).classList.remove("hidden");
    if (page === "history") loadHistory();
  }

  function loadHistory() {
    const list = document.getElementById("historyList");
    list.innerHTML = "";
    users[currentUser].writings.forEach(item => {
      list.innerHTML += `<div class="history-item">✍️ [${item.date}] ${item.text}</div>`;
    });
    users[currentUser].drawings.forEach(item => {
      list.innerHTML += `<div class="history-item">🎨 [${item.date}] <br><img src="${item.image}" width="100%"></div>`;
    });
  }
</script>

</body>
</html>
