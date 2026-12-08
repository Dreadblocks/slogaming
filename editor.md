---
title: Urejevalnik strani / Page Editor
layout: default
nav_exclude: true
---

{% include firebase.html %}

<h1 id="editorHeading">➕ Ustvari novo stran / Create New Page</h1>

<form id="wikiEditorForm" style="display:flex; flex-direction:column; gap:12px; max-width:760px;">
  <label>Naslov strani / Page Title *
    <input type="text" id="pgTitle" required placeholder="Npr. Zvonko Telefonko" style="width:100%; padding:8px;">
  </label>

  <details open style="border:1px solid #444; padding:10px; border-radius:6px;">
    <summary style="cursor:pointer; font-weight:bold;">📋 Podatki za Infobox (neobvezno / optional)</summary>
    <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-top:10px;">
      <input type="text" id="ibOrig" placeholder="Izvirni naslov / Original Title" style="padding:7px;">
      <input type="text" id="ibDev" placeholder="Razvijalec / Developer" style="padding:7px;">
      <input type="text" id="ibLoc" placeholder="Lokalizator / Localizer (DZS, MK, Videotop...)" style="padding:7px;">
      <input type="text" id="ibYear" placeholder="Leto izida / Year (npr. 2000)" style="padding:7px;">
      <input type="text" id="ibPlat" placeholder="Platforma / OS (Windows 98 / XP / 7)" style="padding:7px;">
      <input type="text" id="ibLang" placeholder="Jeziki / Languages (Slovenščina)" style="padding:7px;">
      <input type="text" id="ibStatus" placeholder="Status (V lasti / Ohranjeno / Iskano)" style="padding:7px; grid-column:span 2;">
    </div>
  </details>

  <div style="display:flex; gap:8px; flex-wrap:wrap; background:#22252e; padding:8px; border-radius:6px;">
    <button type="button" onclick="wrapText('**','**')" style="padding:4px 10px; cursor:pointer;"><b>B</b></button>
    <button type="button" onclick="wrapText('*','*')" style="padding:4px 10px; cursor:pointer;"><i>I</i></button>
    <button type="button" onclick="insertLine('## ')" style="padding:4px 10px; cursor:pointer;">H2</button>
    <button type="button" onclick="insertLine('* ')" style="padding:4px 10px; cursor:pointer;">• Seznam</button>
    <button type="button" id="togglePreviewBtn" style="padding:4px 10px; cursor:pointer; margin-left:auto;">👁️ Predogled / Visual Preview</button>
  </div>

  <textarea id="pgContent" rows="12" required placeholder="Vpišite vsebino strani, opis, razlike z izvirnikom in vire..." style="width:100%; padding:10px; font-family:monospace;"></textarea>
  <div id="visualPreview" style="display:none; border:1px solid #444; padding:14px; border-radius:6px; background:#181a20;"></div>

  <button type="submit" style="padding:11px; background:#2ea44f; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">
    💾 Objavi stran na wikiju / Publish Page
  </button>
  <p id="editorMsg"></p>
</form>

<script>
  window.wrapText = (before, after) => {
    const ta = document.getElementById("pgContent");
    const s = ta.selectionStart, e = ta.selectionEnd;
    ta.value = ta.value.slice(0, s) + before + ta.value.slice(s, e) + after + ta.value.slice(e);
  };
  window.insertLine = (prefix) => {
    const ta = document.getElementById("pgContent");
    const s = ta.selectionStart;
    ta.value = ta.value.slice(0, s) + "\n" + prefix + ta.value.slice(s);
  };
  document.getElementById("togglePreviewBtn").addEventListener("click", () => {
    const pv = document.getElementById("visualPreview");
    const ta = document.getElementById("pgContent");
    if (pv.style.display === "none") {
      pv.innerHTML = ta.value.replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/\*\*(.*?)\*\*/g,"<b>$1</b>").replace(/\*(.*?)\*/g,"<i>$1</i>").replace(/\n/g,"<br>");
      pv.style.display = "block";
    } else {
      pv.style.display = "none";
    }
  });
</script>

<script type="module">
  const params = new URLSearchParams(window.location.search);
  const editSlug = params.get("slug");

  const waitEd = setInterval(() => {
    if (!window.fbFns || !window.fbAuth || !window.fbDb) return;
    clearInterval(waitEd);
    const { onAuthStateChanged, doc, getDoc, setDoc } = window.fbFns;

    onAuthStateChanged(window.fbAuth, async (user) => {
      if (!user) {
        window.location.href = "/slogaming/login.html";
        return;
      }
      if (editSlug) {
        document.getElementById("editorHeading").textContent = "✏️ Uredi stran / Edit Page";
        const snap = await getDoc(doc(window.fbDb, "pages", editSlug));
        if (snap.exists()) {
          const d = snap.data();
          document.getElementById("pgTitle").value = d.title || "";
          document.getElementById("pgContent").value = d.content || "";
          document.getElementById("ibOrig").value = d.original_title || "";
          document.getElementById("ibDev").value = d.developer || "";
          document.getElementById("ibLoc").value = d.localizer || "";
          document.getElementById("ibYear").value = d.year || "";
          document.getElementById("ibPlat").value = d.platform || "";
          document.getElementById("ibLang").value = d.languages || "";
          document.getElementById("ibStatus").value = d.status || "";
        }
      }

      document.getElementById("wikiEditorForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const title = document.getElementById("pgTitle").value.trim();
        const slug = editSlug || title.toLowerCase().replace(/[^a-z0-9čšž]+/g, "-").replace(/^-|-$/g, "");
        await setDoc(doc(window.fbDb, "pages", slug), {
          title,
          slug,
          content: document.getElementById("pgContent").value,
          original_title: document.getElementById("ibOrig").value.trim(),
          developer: document.getElementById("ibDev").value.trim(),
          localizer: document.getElementById("ibLoc").value.trim(),
          year: document.getElementById("ibYear").value.trim(),
          platform: document.getElementById("ibPlat").value.trim(),
          languages: document.getElementById("ibLang").value.trim(),
          status: document.getElementById("ibStatus").value.trim(),
          updatedBy: user.email,
          updatedAt: new Date().toISOString()
        });
        window.location.href = "/slogaming/strani.html?slug=" + encodeURIComponent(slug);
      });
    });
  }, 100);
</script>
