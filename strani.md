---
title: Strani skupnosti
layout: default
nav_order: 4
---

{% include firebase.html %}

<div id="singlePageView" style="display:none;">
  <div style="margin-bottom:14px; display:flex; gap:10px; flex-wrap:wrap; align-items:center;">
    <a id="linkEnVersion" href="/slogaming/en/pages.html" style="font-weight:bold;">🇬🇧 English version / Angleška različica</a>
    <a id="linkEditSl" href="/slogaming/editor.html" style="padding:4px 10px; background:#2ea44f; color:#fff; border-radius:4px; text-decoration:none; font-size:0.85em; font-weight:bold;">✏️ Uredi / Premakni stran</a>
    <button id="btnDeletePage" style="display:none; margin-left:auto; padding:5px 12px; background:#d32f2f; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">🗑️ Izbriši stran</button>
  </div>
  <table id="dynInfobox" style="float:right; width:300px; max-width:100%; margin:0 0 16px 18px; border:1px solid #444; border-collapse:collapse; font-size:0.9em; background:#1e1e24;">
    <thead><tr><th id="ibHead" colspan="2" style="background:#2b2d3a; color:#fff; padding:9px;"></th></tr></thead>
    <tbody id="ibBody"></tbody>
  </table>
  <h1 id="dynTitle"></h1>
  <div id="dynBody" style="white-space:pre-wrap; line-height:1.6;"></div>
  <div id="dynGallery" style="clear:both; margin-top:20px; display:flex; gap:12px; flex-wrap:wrap;"></div>
  <div id="dynCats" style="clear:both; margin-top:20px; display:flex; gap:8px; flex-wrap:wrap; align-items:center;"></div>
  <p style="margin-top:14px; font-size:0.85em; color:#aaa;" id="dynMeta"></p>
  <p><a href="/slogaming/strani.html">← Nazaj na vse slovenske strani</a></p>
</div>

<div id="allPagesView">
  <h1>📚 Strani skupnosti (Slovenščina)</h1>
  <p><a href="/slogaming/en/pages.html">🇬🇧 English Wiki Pages</a> | <a href="/slogaming/kategorije.html">🏷️ Kategorije</a> | <a href="/slogaming/peskovnik.html">🧪 Peskovnik</a></p>
  <p>Vse končane igre in DVD-ji v slovenščini, ki so jih dodali uporabniki neposredno na wikiju:</p>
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
          if (d.redirectTo) {
            window.location.replace("/slogaming/strani.html?slug=" + encodeURIComponent(d.redirectTo));
            return;
          }
          const title = d.title_sl || d.title;
          document.getElementById("allPagesView").style.display = "none";
          document.getElementById("singlePageView").style.display = "block";
          document.getElementById("linkEnVersion").href = "/slogaming/en/pages.html?slug=" + encodeURIComponent(slug);
          document.getElementById("linkEditSl").href = "/slogaming/editor.html?slug=" + encodeURIComponent(slug) + "&lang=sl";
          document.getElementById("dynTitle").textContent = title;
          document.getElementById("ibHead").textContent = title;
          document.getElementById("dynBody").textContent = d.content_sl || d.content;
          document.getElementById("dynMeta").textContent = "Zadnja sprememba: " + (d.updatedBy || "Uporabnik");
          const imgRow = `<tr><td colspan="2" style="padding:9px; text-align:center; border-bottom:1px solid #333; color:#aaa;">${d.image ? `<a href="${d.image}" target="_blank"><img src="${d.image}" alt="${title}" style="max-width:100%; max-height:280px; border-radius:4px;"></a>` : "<em>[Naslovnica še ni skenirana / 600 DPI scan pending]</em>"}</td></tr>`;
          const rows = [
            ["Izvirni naslov", d.original_title],
            ["Razvijalec", d.developer],
            ["Lokalizator", d.localizer],
            ["Leto", d.year],
            ["Platforma", d.platform],
            ["Jeziki", d.languages],
            ["Status", d.status_sl || d.status]
          ].filter(r => r[1]);
          document.getElementById("ibBody").innerHTML = imgRow + rows.map(r => `<tr><th style="padding:6px 9px; text-align:left; border-bottom:1px solid #333;">${r[0]}</th><td style="padding:6px 9px; border-bottom:1px solid #333;">${r[1]}</td></tr>`).join("");
          if (d.gallery && d.gallery.length) {
            document.getElementById("dynGallery").innerHTML = d.gallery.map(src => `<a href="${src}" target="_blank"><img src="${src}" style="max-height:180px; border-radius:6px; border:1px solid #444;"></a>`).join("");
          }
          if (!d.isSandbox && d.categories && d.categories.length) {
            const catBox = document.getElementById("dynCats");
            catBox.innerHTML = "<b>🏷️ Kategorije:</b>";
            for (const cSlug of d.categories) {
              const cSnap = await getDoc(doc(window.fbDb, "categories", cSlug));
              const cName = cSnap.exists() ? cSnap.data().title_sl : cSlug;
              catBox.innerHTML += `<a href="/slogaming/kategorije.html?cat=${encodeURIComponent(cSlug)}" style="background:#252834; padding:3px 9px; border-radius:4px; text-decoration:none; font-size:0.85em;">${cName}</a>`;
            }
          }
          onAuthStateChanged(window.fbAuth, async (user) => {
            if (!user) return;
            const uSnap = await getDoc(doc(window.fbDb, "users", user.uid));
            if (uSnap.exists() && ["admin", "moderator"].includes(uSnap.data().role)) {
              const delBtn = document.getElementById("btnDeletePage");
              delBtn.style.display = "inline-block";
              delBtn.addEventListener("click", async () => {
                if (!confirm("Res želite izbrisati to stran?")) return;
                const { deleteDoc } = await import("https://gstatic.com");
                await deleteDoc(doc(window.fbDb, "pages", slug));
                window.location.href = "/slogaming/strani.html";
              });
            }
          });
        } else {
          window.location.replace("/slogaming/strani.html");
        }
      } else {
        const snap = await getDocs(collection(window.fbDb, "pages"));
        const ul = document.getElementById("pagesList");
        ul.innerHTML = "";
        let count = 0;
        snap.forEach(docSnap => {
          const d = docSnap.data();
          if (!d.isSandbox && !d.redirectTo) {
            count++;
            const li = document.createElement("li");
            li.innerHTML = `<a href="/slogaming/strani.html?slug=${encodeURIComponent(d.slug)}"><b>${d.title_sl || d.title}</b></a> ${d.year ? "(" + d.year + ")" : ""} ${(d.status_sl || d.status) ? "— <i>" + (d.status_sl || d.status) + "</i>" : ""}`;
            ul.appendChild(li);
          }
        });
        if (count === 0) ul.innerHTML = '<li>Še ni končanih strani. Kliknite <b>➕ Ustvari novo stran</b> na vrhu!</li>';
      }
    })();
  }, 100);
</script>
