---
title: Strani skupnosti
layout: default
nav_order: 4
---

{% include firebase.html %}

<div id="singlePageView" style="display:none;">
  <div style="margin-bottom:14px; display:flex; gap:10px; flex-wrap:wrap; align-items:center;">
    <a id="linkEnVersion" href="/slogaming/en/pages.html" style="font-weight:bold;">🇬🇧 English version / Angleška različica</a>
    <a id="linkEditSl" href="/slogaming/editor.html" style="padding:4px 10px; background:#2ea44f; color:#fff; border-radius:4px; text-decoration:none; font-size:0.85em; font-weight:bold;">✏️ Uredi stran</a>
    <button id="btnDeletePage" style="display:none; margin-left:auto; padding:5px 12px; background:#d32f2f; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">🗑️ Izbriši stran</button>
  </div>

  <table id="dynInfobox" style="float:right; width:300px; max-width:100%; margin:0 0 16px 18px; border:1px solid #444; border-collapse:collapse; font-size:0.9em; background:#1e1e24;">
    <thead><tr><th id="ibHead" colspan="2" style="background:#2b2d3a; color:#fff; padding:9px;"></th></tr></thead>
    <tbody id="ibBody"></tbody>
  </table>
  <h1 id="dynTitle"></h1>
  <div id="dynBody" style="white-space:pre-wrap; line-height:1.6;"></div>
  <p style="clear:both; margin-top:24px; font-size:0.85em; color:#aaa;" id="dynMeta"></p>
  <p><a href="/slogaming/strani.html">← Nazaj na vse slovenske strani</a></p>
</div>

<div id="allPagesView">
  <h1>📚 Strani skupnosti (Slovenščina)</h1>
  <p><a href="/slogaming/en/pages.html">🇬🇧 English Wiki Pages / Angleške strani skupnosti</a></p>
  <p>Vse igre in DVD-ji v slovenščini, ki so jih dodali uporabniki neposredno na wikiju:</p>
  <ul id="pagesList"><li>Nalaganje...</li></ul>
</div>

<script type="module">
  const params = new URLSearchParams(window.location.search);
  const slug = params.get("slug");

  const waitPages = setInterval(() => {
    if (!window.fbFns || !window.fbDb || !window.fbAuth) return;
    clearInterval(waitPages);
    const { doc, getDoc, collection, getDocs, onAuthStateChanged } = window.fbFns;

    (async () => {
      if (slug) {
        const snap = await getDoc(doc(window.fbDb, "pages", slug));
        if (snap.exists()) {
          const d = snap.data();
          const title = d.title_sl || d.title;
          document.getElementById("allPagesView").style.display = "none";
          document.getElementById("singlePageView").style.display = "block";
          document.getElementById("linkEnVersion").href = "/slogaming/en/pages.html?slug=" + encodeURIComponent(slug);
          document.getElementById("linkEditSl").href = "/slogaming/editor.html?slug=" + encodeURIComponent(slug) + "&lang=sl";
          document.getElementById("dynTitle").textContent = title;
          document.getElementById("ibHead").textContent = title;
          document.getElementById("dynBody").textContent = d.content_sl || d.content;
          document.getElementById("dynMeta").textContent = "Zadnja sprememba: " + (d.updatedBy || "Uporabnik");

          const rows = [
            ["Izvirni naslov", d.original_title],
            ["Razvijalec", d.developer],
            ["Lokalizator", d.localizer],
            ["Leto", d.year],
            ["Platforma", d.platform],
            ["Jeziki", d.languages],
            ["Status", d.status_sl || d.status]
          ].filter(r => r[1]);
          document.getElementById("ibBody").innerHTML = rows.map(r => `<tr><th style="padding:6px 9px; text-align:left; border-bottom:1px solid #333;">${r[0]}</th><td style="padding:6px 9px; border-bottom:1px solid #333;">${r[1]}</td></tr>`).join("");

          onAuthStateChanged(window.fbAuth, async (user) => {
            if (!user) return;
            const uSnap = await getDoc(doc(window.fbDb, "users", user.uid));
            if (uSnap.exists() && ["admin", "moderator"].includes(uSnap.data().role)) {
              const delBtn = document.getElementById("btnDeletePage");
              delBtn.style.display = "inline-block";
              delBtn.addEventListener("click", async () => {
                if (!confirm("Res želite izbrisati to stran?")) return;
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
            li.innerHTML = `<a href="/slogaming/strani.html?slug=${encodeURIComponent(d.slug)}"><b>${d.title_sl || d.title}</b></a> ${d.year ? "(" + d.year + ")" : ""} ${(d.status_sl || d.status) ? "— <i>" + (d.status_sl || d.status) + "</i>" : ""}`;
            ul.appendChild(li);
          });
        }
      }
    })();
  }, 100);
</script>

