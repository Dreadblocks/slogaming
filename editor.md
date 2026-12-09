---
title: Urejevalnik strani / Page Editor
layout: default
nav_exclude: true
---

{% include firebase.html %}

<h1 id="editorHeading">➕ Ustvari novo stran / Create New Page</h1>

<form id="wikiEditorForm" style="display:flex; flex-direction:column; gap:14px; max-width:800px;">
  <div style="display:grid; grid-template-columns:1fr 1fr; gap:12px;">
    <label>🇸🇮 Slovenski naslov / Slovenian Title *
      <input type="text" id="pgTitleSl" required placeholder="Npr. Vike Viking 2: Zviti načrt" style="width:100%; padding:8px;">
    </label>
    <label>🇬🇧 Angleški naslov / English Title *
      <input type="text" id="pgTitleEn" required placeholder="e.g. Vicky the Viking 2: A Clever Plan" style="width:100%; padding:8px;">
    </label>
  </div>

  <div id="moveBox" style="display:none; padding:10px; border:1px dashed #666; border-radius:6px; background:#1b1d24;">
    <label style="font-weight:bold; cursor:pointer;">
      <input type="checkbox" id="movePageCheck"> 🔀 Premakni / preimenuj stran pod nov naslov (Move page to new URL slug & leave redirect)
    </label>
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

  <button type="submit" style="padding:11px; background:#2ea44f; color:#fff; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">
    💾 Objavi / Shrani stran (Publish / Save)
  </button>
</form>

<script type="module">
  const params = new URLSearchParams(window.location.search);
  const editSlug = params.get("slug");
  const returnLang = params.get("lang") || "sl";

  function slugify(str) {
    return str.toLowerCase().replace(/[^a-z0-9čšž]+/g, "-").replace(/^-|-$/g, "");
  }

  const waitEd = setInterval(() => {
    if (!window.fbFns || !window.fbAuth || !window.fbDb) return;
    clearInterval(waitEd);
    const { onAuthStateChanged, doc, getDoc, setDoc } = window.fbFns;

    onAuthStateChanged(window.fbAuth, async (user) => {
      if (!user) { window.location.href = "/slogaming/login.html"; return; }
      const userSnap = await getDoc(doc(window.fbDb, "users", user.uid));
      const uData = userSnap.exists() ? userSnap.data() : {};
      if (uData.blocked) { alert("Vaš račun je blokiran / Your account is blocked."); return; }
      const editorUsername = uData.username || "Uporabnik";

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
        }
      }

      document.getElementById("wikiEditorForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const titleSl = document.getElementById("pgTitleSl").value.trim();
        const titleEn = document.getElementById("pgTitleEn").value.trim();
        const shouldMove = editSlug && document.getElementById("movePageCheck").checked;
        const targetSlug = (!editSlug || shouldMove) ? slugify(titleSl) : editSlug;

        await setDoc(doc(window.fbDb, "pages", targetSlug), {
          slug: targetSlug,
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

        // If moved to a new slug, leave an automatic redirect at the old slug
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

        const targetPage = returnLang === "en" ? "/slogaming/en/pages.html" : "/slogaming/strani.html";
        window.location.href = targetPage + "?slug=" + encodeURIComponent(targetSlug);
      });
    });
  }, 100);
</script>
