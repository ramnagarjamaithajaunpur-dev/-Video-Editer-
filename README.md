<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI Photo, Video & Editor Studio</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
    body { background: #090d16; color: #f8fafc; padding: 14px; }
    .app { max-width: 450px; margin: 0 auto; }
    .lang-bar { display: flex; justify-content: space-between; align-items: center; background: #131b2e; padding: 8px 12px; border-radius: 12px; margin-bottom: 10px; border: 1px solid #24304d; }
    .lang-bar span { font-size: 12px; color: #94a3b8; font-weight: bold; }
    .lang-bar select { width: auto; margin: 0; padding: 6px 10px; background: #090d16; color: #fff; border: 1px solid #3b82f6; border-radius: 8px; font-size: 13px; }
    .header { background: linear-gradient(135deg, #6366f1, #ec4899); padding: 18px 14px; border-radius: 16px; text-align: center; margin-bottom: 14px; }
    .header h1 { font-size: 19px; }
    .header p { font-size: 12px; color: #fce7f3; margin-top: 4px; }
    .tabs { display: flex; background: #131b2e; padding: 5px; border-radius: 12px; margin-bottom: 14px; gap: 4px; border: 1px solid #24304d; }
    .tab-btn { flex: 1; padding: 11px 4px; background: transparent; border: none; color: #94a3b8; font-size: 13px; font-weight: bold; border-radius: 8px; cursor: pointer; }
    .tab-btn.active { background: #6366f1; color: #fff; }
    .panel { background: #131b2e; border: 1px solid #24304d; border-radius: 16px; padding: 16px; display: none; }
    .panel.active { display: block; }
    label { display: block; font-size: 12px; color: #94a3b8; margin-bottom: 6px; font-weight: bold; }
    textarea, input[type="text"], input[type="file"], select { width: 100%; padding: 11px; background: #090d16; border: 1px solid #2e3c5e; border-radius: 10px; color: #fff; font-size: 14px; margin-bottom: 12px; }
    textarea { height: 80px; resize: none; }
    .row { display: flex; gap: 8px; margin-bottom: 10px; align-items: center; }
    .btn { width: 100%; padding: 13px; border: none; border-radius: 10px; font-size: 15px; font-weight: bold; color: #fff; margin-top: 4px; cursor: pointer; }
    .btn-primary { background: linear-gradient(135deg, #6366f1, #ec4899); }
    .btn-green { background: #10b981; margin-top: 8px; }
    .btn-blue { background: #2563eb; margin-top: 8px; }
    canvas { width: 100%; max-width: 340px; height: auto; border-radius: 10px; background: #000; display: block; margin: 0 auto 10px; touch-action: none; }
    .chip-row { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 12px; }
    .chip { padding: 8px 12px; background: #1e293b; border: 1px solid #334155; color: #fff; border-radius: 8px; font-size: 12px; cursor: pointer; }
    #aiPreview, video { width: 100%; border-radius: 10px; margin-top: 10px; display: none; }
    .status-txt { text-align: center; font-size: 13px; color: #a5b4fc; margin: 10px 0; display: none; }
  </style>
</head>
<body>

<div class="app">
  <div class="lang-bar">
    <span>🌍 Language / भाषा:</span>
    <select id="uiLangSelect" onchange="changeLang(this.value)">
      <option value="en">English</option>
      <option value="hi">हिंदी (Hindi)</option>
      <option value="kn">ಕನ್ನಡ (Kannada)</option>
      <option value="ta">தமிழ் (Tamil)</option>
      <option value="te">తెలుగు (Telugu)</option>
      <option value="bn">বাংলা (Bengali)</option>
      <option value="mr">मराठी (Marathi)</option>
      <option value="ur">اردو (Urdu)</option>
      <option value="es">Español (Spanish)</option>
      <option value="ar">العربية (Arabic)</option>
    </select>
  </div>

  <div class="header">
    <h1 class="tr" data-k="t1">✨ AI Photo, Video & Editor</h1>
    <p class="tr" data-k="t2">Create AI Photos, Edit Images & Make Videos in Any Language</p>
  </div>

  <div class="tabs">
    <button type="button" class="tab-btn active tr" data-k="b1" onclick="openTab('aiTab', this)">✨ AI Photo</button>
    <button type="button" class="tab-btn tr" data-k="b2" onclick="openTab('editTab', this)">🎨 Photo Edit</button>
    <button type="button" class="tab-btn tr" data-k="b3" onclick="openTab('vidTab', this)">🎬 Video Maker</button>
  </div>

  <!-- TAB 1 -->
  <div id="aiTab" class="panel active">
    <label class="tr" data-k="l1">Write what you want to create (Any Language):</label>
    <textarea id="promptBox" placeholder="Example: Futuristic fighter jet over snowy mountains at sunset, 4k"></textarea>
    <div class="row">
      <select id="styleBox">
        <option value="ultra realistic, 4k, cinematic">Realistic Photo</option>
        <option value="anime art style, vibrant">Anime / Cartoon</option>
        <option value="3d pixar style render">3D Render</option>
      </select>
      <select id="sizeBox">
        <option value="1024x1024">Square (1:1)</option>
        <option value="1280x720">YouTube (16:9)</option>
        <option value="720x1280">Story (9:16)</option>
      </select>
    </div>
    <button type="button" class="btn btn-primary tr" data-k="g1" onclick="makeAI()">🚀 Generate AI Photo</button>
    <div class="status-txt tr" data-k="ld" id="aiLoader">⏳ Creating your AI photo... please wait</div>
    <img id="aiPreview" crossorigin="anonymous">
    <div id="aiActs" style="display:none;">
      <button type="button" class="btn btn-blue tr" data-k="ed" onclick="toEditor()">🎨 Edit This Photo</button>
      <button type="button" class="btn btn-green tr" data-k="dl" onclick="dlAI()">⬇️ Download HD Photo</button>
    </div>
  </div>

  <!-- TAB 2 -->
  <div id="editTab" class="panel">
    <canvas id="eCanvas" width="600" height="600"></canvas>
    <label class="tr" data-k="up">Choose Photo from Gallery:</label>
    <input type="file" id="eUpload" accept="image/*">
    <label class="tr" data-k="tx">Write Text on Photo (Touch & drag on photo to move):</label>
    <input type="text" id="eText" value="My Design" oninput="drawEdit()">
    <div class="row">
      <input type="color" id="eColor" value="#ffffff" oninput="drawEdit()" style="width:55px; height:42px;">
      <input type="range" id="eSize" min="20" max="90" value="45" oninput="drawEdit()" style="flex:1;">
    </div>
    <div class="chip-row">
      <button type="button" class="chip" onclick="setFilt('none')">Normal</button>
      <button type="button" class="chip" onclick="setFilt('grayscale(100%)')">B&W</button>
      <button type="button" class="chip" onclick="setFilt('contrast(135%) saturate(135%)')">HD Pop</button>
      <button type="button" class="chip" onclick="setFilt('sepia(80%)')">Vintage</button>
    </div>
    <button type="button" class="btn btn-green tr" data-k="sv" onclick="saveEdit()">⬇️ Save Edited Photo</button>
  </div>

  <!-- TAB 3 -->
  <div id="vidTab" class="panel">
    <label class="tr" data-k="vp">Select 2 to 5 Photos to Make Video:</label>
    <input type="file" id="vFiles" accept="image/*" multiple>
    <label class="tr" data-k="vt">Video Title (Optional):</label>
    <input type="text" id="vTitle" placeholder="My Video">
    <button type="button" class="btn btn-primary tr" data-k="mv" onclick="makeVid()">🎬 Create Video Now</button>
    <div class="status-txt tr" data-k="vl" id="vStatus">⏳ Creating video... please wait</div>
    <canvas id="vCanvas" width="600" height="600" style="display:none;"></canvas>
    <video id="outVid" controls></video>
    <a id="vLink" style="display:none; text-decoration:none;"><button type="button" class="btn btn-green tr" data-k="dv">⬇️ Download Video</button></a>
  </div>
</div>

<script>
  const dict = {
    t1: "✨ AI Photo, Video & Editor", t2: "Create AI Photos, Edit Images & Make Videos in Any Language",
    b1: "✨ AI Photo", b2: "🎨 Photo Edit", b3: "🎬 Video Maker",
    l1: "Write what you want to create (Any Language):", g1: "🚀 Generate AI Photo",
    ld: "⏳ Creating your AI photo... please wait", ed: "🎨 Edit This Photo", dl: "⬇️ Download HD Photo",
    up: "Choose Photo from Gallery:", tx: "Write Text on Photo (Touch & drag on photo to move):",
    sv: "⬇️ Save Edited Photo", vp: "Select 2 to 5 Photos to Make Video:", vt: "Video Title (Optional):",
    mv: "🎬 Create Video Now", vl: "⏳ Creating video... please wait", dv: "⬇️ Download Video"
  };

  async function trText(txt, lang) {
    if (lang === "en") return txt;
    try {
      const r = await fetch("https://translate.googleapis.com/translate_a/single?client=gtx&sl=auto&tl=" + lang + "&dt=t&q=" + encodeURIComponent(txt));
      const d = await r.json();
      return d[0].map(i => i[0]).join("");
    } catch (e) { return txt; }
  }

  async function changeLang(lang) {
    const els = document.querySelectorAll(".tr");
    for (let el of els) {
      const k = el.getAttribute("data-k");
      if (dict[k]) el.innerText = await trText(dict[k], lang);
    }
  }

  window.addEventListener("DOMContentLoaded", function() {
    const bl = (navigator.language || "en").split("-")[0];
    const sel = document.getElementById("uiLangSelect");
    if (!Array.from(sel.options).some(o => o.value === bl) && bl !== "en") {
      const o = document.createElement("option");
      o.value = bl; o.text = "Auto (" + bl.toUpperCase() + ")";
      sel.add(o);
    }
    sel.value = bl;
    if (bl !== "en") changeLang(bl);
    drawEdit();
  });

  function openTab(id, btn) {
    document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
    document.getElementById(id).classList.add("active");
    btn.classList.add("active");
  }

  let aiUrl = "";
  async function makeAI() {
    const raw = document.getElementById("promptBox").value.trim();
    if (!raw) { alert("Please write something first!"); return; }
    const st = document.getElementById("styleBox").value;
    const sz = document.getElementById("sizeBox").value.split("x");
    const ld = document.getElementById("aiLoader");
    const img = document.getElementById("aiPreview");
    const ac = document.getElementById("aiActs");
    ld.style.display = "block"; img.style.display = "none"; ac.style.display = "none";

    const eng = await trText(raw, "en");
    const seed = Math.floor(Math.random() * 99999);
    aiUrl = "https://image.pollinations.ai/prompt/" + encodeURIComponent(eng + ", " + st) + "?width=" + sz[0] + "&height=" + sz[1] + "&seed=" + seed + "&nologo=true";

    img.onload = function() { ld.style.display = "none"; img.style.display = "block"; ac.style.display = "block"; };
    img.onerror = function() { ld.innerText = "Network slow, please try again!"; };
    img.src = aiUrl;
  }

  function toEditor() {
    eImg = document.getElementById("aiPreview");
    openTab("editTab", document.querySelectorAll(".tab-btn")[1]);
    drawEdit();
  }

  async function dlAI() {
    try {
      const r = await fetch(aiUrl);
      const b = await r.blob();
      const a = document.createElement("a");
      a.href = URL.createObjectURL(b); a.download = "ai-photo.jpg"; a.click();
    } catch (e) { window.open(aiUrl, "_blank"); }
  }

  const ec = document.getElementById("eCanvas");
  const ectx = ec.getContext("2d");
  let eImg = null, eFilt = "none", tx = 300, ty = 300, drag = false;

  function drawEdit() {
    ectx.clearRect(0, 0, 600, 600);
    ectx.filter = eFilt;
    if (eImg) { ectx.drawImage(eImg, 0, 0, 600, 600); }
    else { ectx.fillStyle = "#1e3a8a"; ectx.fillRect(0, 0, 600, 600); }
    ectx.filter = "none";
    ectx.font = "bold " + document.getElementById("eSize").value + "px Arial";
    ectx.fillStyle = document.getElementById("eColor").value;
    ectx.textAlign = "center";
    ectx.fillText(document.getElementById("eText").value, tx, ty);
  }

  document.getElementById("eUpload").addEventListener("change", function(e) {
    const f = e.target.files[0]; if (!f) return;
    const rd = new FileReader();
    rd.onload = function(ev) { const i = new Image(); i.onload = function() { eImg = i; drawEdit(); }; i.src = ev.target.result; };
    rd.readAsDataURL(f);
  });

  function setFilt(f) { eFilt = f; drawEdit(); }
  function getPos(e) {
    const r = ec.getBoundingClientRect();
    const cx = e.touches ? e.touches[0].clientX : e.clientX;
    const cy = e.touches ? e.touches[0].clientY : e.clientY;
    return { x: (cx - r.left) * (600 / r.width), y: (cy - r.top) * (600 / r.height) };
  }

  ec.addEventListener("mousedown", () => drag = true);
  ec.addEventListener("touchstart", () => drag = true, { passive: true });
  window.addEventListener("mouseup", () => drag = false);
  window.addEventListener("touchend", () => drag = false, { passive: true });
  ec.addEventListener("mousemove", (e) => { if (drag) { const p = getPos(e); tx = p.x; ty = p.y; drawEdit(); } });
  ec.addEventListener("touchmove", (e) => {
    if (drag) {
      if (e.cancelable) e.preventDefault();
      const p = getPos(e); tx = p.x; ty = p.y; drawEdit();
    }
  }, { passive: false });

  function saveEdit() {
    const a = document.createElement("a"); a.download = "edited.png"; a.href = ec.toDataURL(); a.click();
  }

  async function makeVid() {
    const files = document.getElementById("vFiles").files;
    if (!files.length) { alert("Select photos first!"); return; }
    const st = document.getElementById("vStatus"), vc = document.getElementById("vCanvas"), vctx = vc.getContext("2d");
    const ov = document.getElementById("outVid"), vl = document.getElementById("vLink"), title = document.getElementById("vTitle").value;
    st.style.display = "block"; vc.style.display = "block"; ov.style.display = "none"; vl.style.display = "none";

    const imgs = [];
    for (let f of files) {
      imgs.push(await new Promise(res => {
        const rd = new FileReader();
        rd.onload = e => { const i = new Image(); i.onload = () => res(i); i.src = e.target.result; };
        rd.readAsDataURL(f);
      }));
    }

    const rec = new MediaRecorder(vc.captureStream(30), { mimeType: "video/webm" });
    const ch = [];
    rec.ondataavailable = e => { if (e.data.size) ch.push(e.data); };
    rec.onstop = () => {
      const u = URL.createObjectURL(new Blob(ch, { type: "video/webm" }));
      ov.src = u; ov.style.display = "block"; vc.style.display = "none"; st.style.display = "none";
      vl.href = u; vl.download = "video.webm"; vl.style.display = "block";
    };
    rec.start();
    let fr = 0, tot = imgs.length * 60;
    const iv = setInterval(() => {
      if (fr >= tot) { clearInterval(iv); rec.stop(); return; }
      const idx = Math.floor(fr / 60), zm = 1 + ((fr % 60) / 60) * 0.1;
      vctx.clearRect(0, 0, 600, 600);
      const w = 600 * zm, off = (600 - w) / 2;
      vctx.drawImage(imgs[idx], off, off, w, w);
      if (title) {
        vctx.fillStyle = "rgba(0,0,0,0.5)"; vctx.fillRect(0, 520, 600, 80);
        vctx.font = "bold 30px Arial"; vctx.fillStyle = "#fff"; vctx.textAlign = "center";
        vctx.fillText(title, 300, 570);
      }
      fr++;
    }, 33);
  }
</script>

</body>
</html>