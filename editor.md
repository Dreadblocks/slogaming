---
title: Urejevalnik strani / Page Editor
layout: default
nav_exclude: true
---

{% include firebase.html %}

<h1 id="editorHeading">➕ Ustvari novo stran / Create New Page</h1>

<form id="wikiEditorForm" style="display:flex; flex-direction:column; gap:14px; max-width:800px;">
  <div style="padding:10px; border:1px solid #444; border-radius:6px; background:#1b1d24; display:flex; gap:16px; flex-wrap:wrap;">
    <label style="cursor:pointer; font-weight:bold;">
      <input type="radio" name="pageMode" value="published" checked> 📄 Končana stran / Finished Page (z kategorijami / with categories)
    </label>
    <label style="cursor:pointer; font-weight:bold;">
      <input type="radio" name="pageMode" value="sandbox"> 🧪 Peskovnik / Sandbox Draft (brez kategorij / no categories)
    </label>
  </div>

  <div style="display:grid; grid-template-columns:1fr 1fr; gap:12px;">
    <label>🇸🇮 Slovenski naslov / Slovenian Title *
      <input type="text" id="pgTitleSl" required placeholder="Npr. Detektiv: Domišljijska pustolovščina" style="width:100%; padding:8px;">
    </label>
    <label>🇬🇧 Angleški naslov / English Title *
      <input type="text" id="pgTitleEn" required placeholder="e.g. I Spy Fantasy (only if an official English release exists)" style="width:100%; padding:8px;">
    </label>
  </div>

  <div id="moveBox" style="display:none; padding:10px; border:1px dashed #666; border-radius:6px; background:#1b1d24;">
    <label style="font-weight:bold; cursor:pointer;">
      <input type="checkbox" id="movePageCheck"> 🔀 Premakni / preimenuj stran pod nov naslov (Move page to new URL slug & leave redirect)
    </label>
  </div>

  <div id="categoryBox" style="padding:12px; border:1px solid #444; border-radius:6px; background:#181a20;">
    <div style="font-weight:bold; margin-bottom:8px;">🏷️ Kategorije / Categories (samo za končane strani / finished pages only):</div>
    <div id="existingCatsList" style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:10px;">Nalaganje kategorij...</div>
    <div style="display:flex; gap:8px; flex-wrap:wrap;">
      <input type="text" id="newCatSl" placeholder="Nova kategorija (SLO) npr. PC igre" style="padding:6px; flex:1; min-width:160px;">
      <input type="text" id="newCatEn" placeholder="New Category (ENG) e.g. PC Games" style="padding:6px; flex:1; min-width:160px;">
      <button type="button" id="addNewCatBtn" style="padding:6px 12px; background:#1f6feb; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">➕ Dodaj kategorijo / Add Category</button>
    </div>
  </div>

  <details open style="border:1px solid #444; padding:10px; border-radius:6px;">
    <summary style="cursor:pointer; font-weight:bold;">📋 Podatki za Infobox / Infobox Metadata</summary>
    <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-top:10px;">
      <input type="text" id="ibOrig" placeholder="Izvirni naslov / Original Title" style="padding:7px;">
      <input type="text" id="ibDev" placeholder="Razvijalec / Developer" style="padding:7px;">
      <input type="text" id="ibLoc" placeholder="Lokalizator / Localizer (DZS, MK, Videotop...)" style="padding:7px;">
      <input type="text" id="ibYear" placeholder="Leto izida / Year (npr. 2000)" style="padding:7px;">
      <input type="text" id="ibPlat" placeholder="Platforma / OS (Windows 98 / XP / 7)" style="padding:7px;">
      <input type="text" id="ibLang" placeholder="Jeziki na disku / Disc Languages" style="padding:7px;">
      <input type="text" id="ibStatusSl" placeholder="Status (SLO) — npr. V lasti (Preverjeno)" style="padding:7px;">
      <input type="text" id="ibStatusEn" placeholder="Status (ENG) — e.g. Owned (Verified)" style="padding:7px;">
    </div>
  </details>

  <label>🇸🇮 Vsebina v slovenščini / Slovenian Content *
    <textarea id="pgContentSl" rows="9" required style="width:100%; padding:10px; font-family:monospace;"></textarea>
  </label>

  <label>🇬🇧 Vsebina v angleščini / English Content *
    <textarea id="pgContentEn" rows="9" required style="width:100%; padding:10px; font-family:monospace;"></textarea>
  </label>

  <div style="padding:12px; border:1px solid #444; border-radius:6px; background:#1b1d24;">
    <label style="font-weight:bold; display:block; margin-bottom:6px;">📝 Povzetek urejanja / Edit Summary (kaj ste spremenili in zakaj / what did you do and why) *</label>
    <input type="text" id="editSummaryInput" required placeholder="Npr. Ustvarjena nova stran z opisom igranja in razlikami / Created new page with gameplay & regional differences" style="width:100%; padding:8px;">
  </div>

  <button type="submit" style="padding:11px; background:#2ea44f; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">
    💾 Objavi / Shrani stran (Publish / Save)
  </button>
</form>

<script type="module">
  const params = new URLSearchParams(window.location.search);
  const editSlug = params.get("slug");
  const returnLang = params.get("lang") || "sl";
  const initialMode = params.get("mode") || "published";

  function slugify(str) {
    return str.toLowerCase().replace(/[^a-z0-9čšž]+/g, "-").replace(/^-|-$/g, "");
  }

  function updateModeVisibility() {
    const mode = document.querySelector('input[name="pageMode"]:checked').value;
    document.getElementById("categoryBox").style.display = mode === "sandbox" ? "none" : "block";
  }
  document.querySelectorAll('input[name="pageMode"]').forEach(r => r.addEventListener("change", updateModeVisibility));

  if (initialMode === "sandbox") {
    document.querySelector('input[name="pageMode"][value="sandbox"]').checked = true;
    updateModeVisibility();
  }

  const waitEd = setInterval(() => {
    if (!window.fbFns || !window.fbAuth || !window.fbDb) return;
    clearInterval(waitEd);
    const { onAuthStateChanged, doc, getDoc, setDoc, collection, getDocs } = window.fbFns;

    onAuthStateChanged(window.fbAuth, async (user) => {
      if (!user) { window.location.href = "/slogaming/login.html"; return; }
      const userSnap = await getDoc(doc(window.fbDb, "users", user.uid));
      const uData = userSnap.exists() ? userSnap.data() : {};
      if (uData.blocked) { alert("Vaš račun je blokiran / Your account is blocked."); return; }
      const editorUsername = uData.username || "Uporabnik";

      let selectedCats = [];
      let wasSandbox = false;
      async function loadCategoriesCheckboxes() {
        const catSnap = await getDocs(collection(window.fbDb, "categories"));
        const box = document.getElementById("existingCatsList");
        if (catSnap.empty) {
          box.innerHTML = '<span style="color:#aaa; font-size:0.85em;">Še ni kategorij — ustvarite prvo spodaj! / No categories yet — add one below!</span>';
          return;
        }
        box.innerHTML = "";
        catSnap.forEach(cDoc => {
          const c = cDoc.data();
          const lbl = document.createElement("label");
          lbl.style.cssText = "background:#252834; padding:4px 9px; border-radius:4px; cursor:pointer; font-size:0.9em;";
          lbl.innerHTML = `<input type="checkbox" class="catCheck" value="${c.slug}" ${selectedCats.includes(c.slug) ? "checked" : ""}> ${c.title_sl} / ${c.title_en}`;
          box.appendChild(lbl);
        });
      }

      document.getElementById("addNewCatBtn").addEventListener("click", async () => {
        const cSl = document.getElementById("newCatSl").value.trim();
        const cEn = document.getElementById("newCatEn").value.trim() || cSl;
        if (!cSl) return;
        const cSlug = slugify(cSl);
        await setDoc(doc(window.fbDb, "categories", cSlug), {
          slug: cSlug,
          title_sl: cSl,
          title_en: cEn,
          description_sl: "",
          description_en: "",
          updatedBy: editorUsername
        });
        if (!selectedCats.includes(cSlug)) selectedCats.push(cSlug);
        document.getElementById("newCatSl").value = "";
        document.getElementById("newCatEn").value = "";
        await loadCategoriesCheckboxes();
      });

      if (editSlug) {
        document.getElementById("editorHeading").textContent = "✏️ Uredi ali premakni stran / Edit or Move Page";
        document.getElementById("moveBox").style.display = "block";
        const snap = await getDoc(doc(window.fbDb, "pages", editSlug));
        if (snap.exists()) {
          const d = snap.data();
          document.getElementById("pgTitleSl").value = d.title_sl || d.title || "";
          document.getElementById("pgTitleEn").value = d.title_en || d.title || "";
          document.getElementById("pgContentSl").value = d.content_sl || d.content || "";
          document.getElementById("pgContentEn").value = d.content_en || d.content || "";
          document.getElementById("ibOrig").value = d.original_title || "";
          document.getElementById("ibDev").value = d.developer || "";
          document.getElementById("ibLoc").value = d.localizer || "";
          document.getElementById("ibYear").value = d.year || "";
          document.getElementById("ibPlat").value = d.platform || "";
          document.getElementById("ibLang").value = d.languages || "";
          document.getElementById("ibStatusSl").value = d.status_sl || d.status || "";
          document.getElementById("ibStatusEn").value = d.status_en || d.status || "";
          selectedCats = d.categories || [];
          if (d.isSandbox) {
            wasSandbox = true;
            document.querySelector('input[name="pageMode"][value="sandbox"]').checked = true;
            updateModeVisibility();
          }
        }
      }
      await loadCategoriesCheckboxes();

      document.getElementById("wikiEditorForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const isSandbox = document.querySelector('input[name="pageMode"]:checked').value === "sandbox";
        const titleSl = document.getElementById("pgTitleSl").value.trim();
const titleEn = document.getElementById("pgTitleEn").value.trim();
const summary = document.getElementById("editSummaryInput").value.trim();
const shouldMove = editSlug && document.getElementById("movePageCheck").checked;
const targetSlug = (!editSlug || shouldMove) ? slugify(titleSl) : editSlug;
const finalCats = isSandbox
? []
: Array.from(document.querySelectorAll(".catCheck:checked")).map(cb => cb.value);
await setDoc(doc(window.fbDb, "pages", targetSlug), {
slug: targetSlug,
isSandbox,
categories: finalCats,
title: titleSl,
title_sl: titleSl,
title_en: titleEn,
content_sl: document.getElementById("pgContentSl").value,
content_en: document.getElementById("pgContentEn").value,
original_title: document.getElementById("ibOrig").value.trim(),
developer: document.getElementById("ibDev").value.trim(),
localizer: document.getElementById("ibLoc").value.trim(),
year: document.getElementById("ibYear").value.trim(),
platform: document.getElementById("ibPlat").value.trim(),
languages: document.getElementById("ibLang").value.trim(),
status_sl: document.getElementById("ibStatusSl").value.trim(),
status_en: document.getElementById("ibStatusEn").value.trim(),
redirectTo: null,
updatedBy: editorUsername,
updatedAt: new Date().toISOString()
});
let actionType = "edit";
if (!editSlug) actionType = isSandbox ? "create_sandbox" : "create";
else if (shouldMove && targetSlug !== editSlug) actionType = "move";
else if (wasSandbox && !isSandbox) actionType = "publish_sandbox";
if (shouldMove && targetSlug !== editSlug) {
await setDoc(doc(window.fbDb, "pages", editSlug), {
slug: editSlug,
title_sl: titleSl,
title_en: titleEn,
redirectTo: targetSlug,
updatedBy: editorUsername,
updatedAt: new Date().toISOString()
});
}
const logId = Date.now() + "_" + targetSlug;
await setDoc(doc(window.fbDb, "logs", logId), {
action: actionType,
slug: targetSlug,
oldSlug: shouldMove ? editSlug : null,
title_sl: titleSl,
title_en: titleEn,
isSandbox,
summary,
user: editorUsername,
timestamp: new Date().toISOString()
});
if (isSandbox) {
window.location.href = (returnLang === "en" ? "/slogaming/en/sandbox.html" : "/slogaming/peskovnik.html") + "?slug=" + encodeURIComponent(targetSlug);
} else {
window.location.href = (returnLang === "en" ? "/slogaming/en/pages.html" : "/slogaming/strani.html") + "?slug=" + encodeURIComponent(targetSlug);
}
});
});
}, 100);
