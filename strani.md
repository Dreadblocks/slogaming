---
title: Strani skupnosti / Wiki Pages
layout: default
nav_order: 4
---

{% include firebase.html %}

<div id="singlePageView" style="display:none;">
  <div style="margin-bottom:14px; display:flex; gap:8px; flex-wrap:wrap; align-items:center;">
    <button id="btnLangSl" style="padding:5px 12px; cursor:pointer; font-weight:bold;">🇸🇮 Slovenščina</button>
    <button id="btnLangEn" style="padding:5px 12px; cursor:pointer; font-weight:bold;">🇬🇧 English</button>
    <button id="btnDeletePage" style="display:none; margin-left:auto; padding:5px 12px; background:#d32f2f; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">🗑️ Izbriši stran / Delete Page</button>
  </div>

  <table id="dynInfobox" style="float:right; width:300px; max-width:100%; margin:0 0 16px 18px; border:1px solid #444; border-collapse:collapse; font-size:0.9em; background:#1e1e24;">
    <thead><tr><th id="ibHead" colspan="2" style="background:#2b2d3a; color:#fff; padding:9px;"></th></tr></thead>
    <tbody id="ibBody"></tbody>
  </table>
  <h1 id="dynTitle"></h1>
  <div id="dynBody" style="white-space:pre-wrap; line-height:1.6;"></div>
  <p style="clear:both; margin-top:24px; font-size:0.85em; color:#aaa;" id="dynMeta"></p>
  <p><a href="/slogaming/strani.html">← Nazaj na vse strani / Back to All Pages</a></p>
</div>

<div id="allPagesView">
  <h1>📚 Strani skupnosti / Wiki Pages</h1>
  <p>Vse igre in DVD-ji na wikiju (na voljo v slovenščini in angleščini / available in Slovenian & English):</p>
  <ul id="pagesList"><li>Nalaganje... / Loading...</li></ul>
</div>

<script type="module">
  const params = new URLSearchParams(window.location.search);
  const slug = params.get("slug");
  let currentLang = params.get("lang") || "sl";
  let pageData = null;

  function renderArticle(lang) {
    if (!pageData) return;
    currentLang = lang;
    const isEn = lang === "en";
    const title = isEn ? (pageData.title_en || pageData.title_sl || pageData.title) : (pageData.title_sl || pageData.title);
    const body = isEn ? (pageData.content_en || pageData.content_sl || pageData.content) : (pageData.content_sl || pageData.content);
    const status = isEn ? (pageData.status_en || pageData.status_sl || pageData.status) : (pageData.status_sl || pageData.status);

    document.getElementById("dynTitle").textContent = title;
    document.getElementById("ibHead").textContent = title;
    document.getElementById("dynBody").textContent = body;
    document.getElementById("dynMeta").textContent = (isEn ? "Last edited by: " : "Zadnja sprememba: ") + (pageData.updatedBy || "");

    const labels = isEn
      ? [["Original Title", pageData.original_title], ["Developer", pageData.developer], ["Localizer", pageData.localizer], ["Year", pageData.year], ["Platform", pageData.platform], ["Languages", pageData.languages], ["Status", status]]
      : [["Izvirni naslov", pageData.original_title], ["Razvijalec", pageData.developer], ["Lokalizator", pageData.localizer], ["Leto", pageData.year], ["Platforma", pageData.platform], ["Jeziki", pageData.languages], ["Status", status]];

    document.getElementById("ibBody").innerHTML = labels.filter(r => r[1]).map(r => `<tr><th style="padding:6px 9px; text-align:left; border-bottom:1px solid #333;">${r[0]}</th><td style="padding:6px 9px; border-bottom:1px solid #333;">${r[1]}</td></tr>`).join("");
  }

  document.getElementById("btnLangSl").addEventListener("click", () => renderArticle("sl"));
  document.getElementById("btnLangEn").addEventListener("click", () => renderArticle("en"));

  const waitPages = setInterval(() => {
    if (!window.fbFns || !window.fbDb || !window.fbAuth) return;
    clearInterval(waitPages);
    const { doc, getDoc, collection, getDocs, onAuthStateChanged } = window.fbFns;

    (async () => {
      if (slug) {
        const snap = await getDoc(doc(window.fbDb, "pages", slug));
        if (snap.exists()) {
          pageData = snap.data();
          document.getElementById("allPagesView").style.display = "none";
          document.getElementById("singlePageView").style.display = "block";
          renderArticle(currentLang);

          onAuthStateChanged(window.fbAuth, async (user) => {
            if (!user) return;
            const uSnap = await getDoc(doc(window.fbDb, "users", user.uid));
            if (uSnap.exists() && ["admin", "moderator"].includes(uSnap.data().role)) {
              const delBtn = document.getElementById("btnDeletePage");
              delBtn.style.display = "inline-block";
              delBtn.addEventListener("click", async () => {
                if (!confirm("Res želite izbrisati to stran? / Delete this page?")) return;
                const { deleteDoc } = await import("https://gstatic.com" + "/firebasejs/10.14.1/firebase-firestore.js");
                await deleteDoc(doc(window.fbDb, "pages", slug));
                window.location.href = "/slogaming/strani.html";
              });
            }
          });
        }
      } else {
        const snap = await getDocs(collection(window.fbDb, "pages"));
        const ul = document.getElementById("pagesList");
        if (snap.empty) {
          ul.innerHTML = '<li>Še ni dodanih strani. Kliknite <b>➕ Ustvari novo stran</b> na vrhu!</li>';
        } else {
          ul.innerHTML = "";
          snap.forEach(docSnap => {
            const d = docSnap.data();
            const li = document.createElement("li");
            li.innerHTML = `<a href="/slogaming/strani.html?slug=${encodeURIComponent(d.slug)}&lang=sl"><b>${d.title_sl || d.title}</b></a> / <a href="/slogaming/strani.html?slug=${encodeURIComponent(d.slug)}&lang=en">${d.title_en || d.title}</a> ${d.year ? "(" + d.year + ")" : ""}`;
            ul.appendChild(li);
          });
        }
      }
    })();
  }, 100);
</script>
