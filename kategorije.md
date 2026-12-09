---
title: Kategorije
layout: default
nav_order: 6
---

{% include firebase.html %}

<div id="catSingleView" style="display:none;">
  <p><a id="catEnLink" href="/slogaming/en/categories.html">🇬🇧 English Category</a></p>
  <h1 id="catTitle"></h1>
  <p id="catDesc"></p>

  <div id="catEditPanel" style="display:none; margin:14px 0; padding:12px; border:1px solid #444; border-radius:6px; background:#1b1d24;">
    <b>✏️ Uredi opis kategorije:</b>
    <input type="text" id="editCatNameSl" placeholder="Ime kategorije (SLO)" style="width:100%; padding:6px; margin-top:6px;">
    <input type="text" id="editCatNameEn" placeholder="Category Name (ENG)" style="width:100%; padding:6px; margin-top:6px;">
    <textarea id="editCatDescSl" rows="3" placeholder="Opis kategorije v slovenščini..." style="width:100%; padding:6px; margin-top:6px;"></textarea>
    <button id="saveCatBtn" style="margin-top:6px; padding:6px 12px; background:#2ea44f; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">Shrani kategorijo</button>
  </div>

  <h3>📄 Končane strani v tej kategoriji:</h3>
  <ul id="catPagesList"><li>Nalaganje...</li></ul>
  <p><a href="/slogaming/kategorije.html">← Nazaj na vse kategorije</a></p>
</div>

<div id="catAllView">
  <h1>🏷️ Kategorije na wikiju</h1>
  <p><a href="/slogaming/en/categories.html">🇬🇧 English Categories</a></p>

  <div id="createCatPanel" style="display:none; margin:14px 0; padding:12px; border:1px solid #444; border-radius:6px; background:#1b1d24;">
    <b>➕ Ustvari novo kategorijo neposredno na wikiju:</b>
    <div style="display:flex; gap:8px; flex-wrap:wrap; margin-top:8px;">
      <input type="text" id="newCatTitleSl" placeholder="Ime kategorije (SLO) npr. DZS Multimedija" style="padding:7px; flex:1;">
      <input type="text" id="newCatTitleEn" placeholder="Category Name (ENG) e.g. DZS Multimedia" style="padding:7px; flex:1;">
      <button id="createCatBtn" style="padding:7px 14px; background:#8957e5; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">Ustvari kategorijo</button>
    </div>
  </div>

  <ul id="allCatsList"><li>Nalaganje kategorij...</li></ul>
</div>

<script type="module">
  const catSlug = new URLSearchParams(window.location.search).get("cat");
  function slugify(s) { return s.toLowerCase().replace(/[^a-z0-9čšž]+/g, "-").replace(/^-|-$/g, ""); }

  const waitCat = setInterval(() => {
    if (!window.fbFns || !window.fbDb || !window.fbAuth) return;
    clearInterval(waitCat);
    const { doc, getDoc, setDoc, collection, getDocs, onAuthStateChanged } = window.fbFns;

    onAuthStateChanged(window.fbAuth, (user) => {
      if (user) {
        document.getElementById("createCatPanel").style.display = "block";
        document.getElementById("catEditPanel").style.display = "block";
      }
    });

    (async () => {
      if (catSlug) {
        const cSnap = await getDoc(doc(window.fbDb, "categories", catSlug));
        if (cSnap.exists()) {
          const c = cSnap.data();
          document.getElementById("catAllView").style.display = "none";
          document.getElementById("catSingleView").style.display = "block";
          document.getElementById("catEnLink").href = "/slogaming/en/categories.html?cat=" + encodeURIComponent(catSlug);
          document.getElementById("catTitle").textContent = "🏷️ Kategorija: " + c.title_sl;
          document.getElementById("catDesc").textContent = c.description_sl || "";
          document.getElementById("editCatNameSl").value = c.title_sl || "";
          document.getElementById("editCatNameEn").value = c.title_en || "";
          document.getElementById("editCatDescSl").value = c.description_sl || "";

          document.getElementById("saveCatBtn").addEventListener("click", async () => {
            await setDoc(doc(window.fbDb, "categories", catSlug), {
              ...c,
              title_sl: document.getElementById("editCatNameSl").value.trim(),
              title_en: document.getElementById("editCatNameEn").value.trim(),
              description_sl: document.getElementById("editCatDescSl").value.trim()
            });
            location.reload();
          });

          const pSnap = await getDocs(collection(window.fbDb, "pages"));
          const ul = document.getElementById("catPagesList");
          ul.innerHTML = "";
          let count = 0;
          pSnap.forEach(pDoc => {
            const p = pDoc.data();
            if (!p.isSandbox && !p.redirectTo && (p.categories || []).includes(catSlug)) {
              count++;
              const li = document.createElement("li");
              li.innerHTML = `<a href="/slogaming/strani.html?slug=${encodeURIComponent(p.slug)}"><b>${p.title_sl || p.title}</b></a>`;
              ul.appendChild(li);
            }
          });
          if (count === 0) ul.innerHTML = "<li>V tej kategoriji še ni končanih strani.</li>";
        }
      } else {
        document.getElementById("createCatBtn").addEventListener("click", async () => {
          const tSl = document.getElementById("newCatTitleSl").value.trim();
          const tEn = document.getElementById("newCatTitleEn").value.trim() || tSl;
          if (!tSl) return;
          const s = slugify(tSl);
          await setDoc(doc(window.fbDb, "categories", s), { slug: s, title_sl: tSl, title_en: tEn, description_sl: "", description_en: "" });
          location.reload();
        });

        const snap = await getDocs(collection(window.fbDb, "categories"));
        const ul = document.getElementById("allCatsList");
        if (snap.empty) {
          ul.innerHTML = "<li>Še ni ustvarjenih kategorij.</li>";
        } else {
          ul.innerHTML = "";
          snap.forEach(cDoc => {
            const c = cDoc.data();
            const li = document.createElement("li");
            li.innerHTML = `<a href="/slogaming/kategorije.html?cat=${encodeURIComponent(c.slug)}"><b>${c.title_sl}</b></a> (${c.title_en})`;
            ul.appendChild(li);
          });
        }
      }
    })();
  }, 100);
</script>
