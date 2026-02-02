<!doctype html>  
<html lang="he" dir="rtl">  
<head>  
  <meta charset="utf-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1" />  
  <title>Valentine 💘</title>  
  <style>  
    body{  
      margin:0; min-height:100vh;  
      display:flex; align-items:center; justify-content:center;  
      font-family: system-ui, -apple-system, "Segoe UI", Arial;  
      background: radial-gradient(circle at top, #ffd6e8, #fff);  
      color:#111;  
    }  
    .card{  
      width:min(520px, 92vw);  
      background: rgba(255,255,255,.75);  
      border: 1px solid rgba(0,0,0,.08);  
      box-shadow: 0 10px 30px rgba(0,0,0,.10);  
      border-radius: 22px;  
      padding: 28px 22px;  
      text-align:center;  
      backdrop-filter: blur(6px);  
    }  
    h1{ margin: 6px 0 12px; font-size: 28px; }  
    p{ margin: 0 0 18px; opacity:.85; }  
    button{  
      cursor:pointer;  
      border:0;  
      padding: 14px 22px;  
      border-radius: 14px;  
      font-size: 18px;  
      font-weight: 700;  
      background: #ff2e7a;  
      color: #fff;  
      box-shadow: 0 10px 18px rgba(255,46,122,.35);  
      transition: transform .08s ease;  
    }  
    button:active{ transform: scale(.98); }  
    .small{ margin-top:14px; font-size: 13px; opacity:.65; }  
  </style>  
</head>  
<body>  
  <div class="card">  
    <div style="font-size:42px; line-height:1;">💘</div>  
    <h1>Will you be my Valentine date?</h1>  
    <p>יש רק תשובה אחת נכונה 😌</p>  
  
    <button id="yesBtn">YES ✅</button>  
  
    <div class="small">לחיצה שולחת אישור</div>  
  </div>  
  
  <script>  
    document.getElementById("yesBtn").addEventListener("click", () => {  
      // אפשר לשנות את הטקסט פה איך שבא לך  
      document.body.innerHTML = `  
        <div style="min-height:100vh;display:flex;align-items:center;justify-content:center;  
        font-family:system-ui;text-align:center;background:radial-gradient(circle at top,#d6ffe6,#fff);padding:24px">  
          <div style="max-width:520px">  
            <div style="font-size:56px">🎉💞</div>  
            <h1 style="margin:10px 0 6px;font-size:30px">Yessss! 🥰</h1>  
            <p style="margin:0;opacity:.8;font-size:18px">דייט נסגר. תשלחי לי שעה ומקום 😉</p>  
          </div>  
        </div>  
      `;  
    });  
  </script>  
</body>  
</html>  
- [ ]   
