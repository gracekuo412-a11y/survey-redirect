<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>問卷隨機分派</title>
  <meta name="robots" content="noindex" />
  <style>
    html,body{height:100%} body{display:flex;align-items:center;justify-content:center;font-family:system-ui,-apple-system,Segoe UI,Roboto,Noto Sans,Arial,sans-serif;line-height:1.6;margin:0}
    .card{max-width:600px;padding:24px;border:1px solid #ddd;border-radius:16px;box-shadow:0 6px 20px rgba(0,0,0,.06);text-align:center}
    .btn{display:inline-block;margin-top:12px;padding:10px 16px;border-radius:10px;border:1px solid #ccc;text-decoration:none}
    .small{opacity:.7;font-size:.9em}
  </style>
</head>
<body>
  <main class="card">
    <h1>正在為你分配問卷…</h1>
    <p>若未自動跳轉，請點下方按鈕：</p>
    <p><a id="jump" class="btn" href="#" rel="nofollow">前往問卷</a></p>
    <p class="small">（需要啟用 JavaScript）</p>

    <noscript>
      <p>你的瀏覽器停用 JavaScript，請手動選擇其中一份問卷：</p>
      <ul style="text-align:left">
        <li><a href="https://forms.gle/QBWanWfL75a4Wuqc7">問卷 A</a></li>
        <li><a href="https://forms.gle/uJJyBfTzLtZ6TsU26">問卷 B</a></li>
        <li><a href="https://forms.gle/SoLXV7idCTc4PshR8">問卷 C</a></li>
        <li><a href="https://forms.gle/hQUwd7uXnTu4T2vk9">問卷 D</a></li>
      </ul>
    </noscript>
  </main>

  <script>
    // 你的四份表單連結
    const LINKS = [
      "https://forms.gle/QBWanWfL75a4Wuqc7",
      "https://forms.gle/uJJyBfTzLtZ6TsU26",
      "https://forms.gle/SoLXV7idCTc4PshR8",
      "https://forms.gle/hQUwd7uXnTu4T2vk9"
    ];

    // 讓同一位使用者再次造訪時維持同一份問卷（若不想 sticky，可移除 localStorage 相關程式碼）
    const STICKY_KEY = "survey_assignment_v1";

    // 取用 query string（如想保留 UTM 等參數）
    const qs = window.location.search || "";

    function pickRandomIndex(n) {
      if (window.crypto && crypto.getRandomValues) {
        const buf = new Uint32Array(1);
        crypto.getRandomValues(buf);
        return buf[0] % n;
      }
      return Math.floor(Math.random() * n);
    }

    // 取得/決定目標連結
    let target = null;
    try {
      const saved = localStorage.getItem(STICKY_KEY);
      if (saved && LINKS.some(u => saved.startsWith(u))) {
        target = saved;
      }
    } catch (e) { /* 可能是隱私模式禁用 */ }

    if (!target) {
      target = LINKS[pickRandomIndex(LINKS.length)] + qs;
      try { localStorage.setItem(STICKY_KEY, target); } catch (e) {}
    }

    // 設定按鈕 href 並自動跳轉
    const a = document.getElementById("jump");
    a.href = target;

    // 使用 replace 以避免在瀏覽器歷史留下中介頁紀錄
    // 延遲一點點，讓使用者看得到按鈕（萬一自動跳轉失敗可手動點）
    setTimeout(() => { window.location.replace(target); }, 200);
  </script>
</body>
</html>
