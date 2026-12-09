---
title: Sandbox (Drafts)
layout: default
nav_order: 5
---

{% include firebase.html %}

<div id="sandboxSingle" style="display:none;">
  <div style="padding:8px 12px; background:#3b2e13; border:1px solid #d4a72c; border-radius:6px; margin-bottom:14px;">
    🧪 <b>Sandbox Draft:</b> This entry is still a work in progress and cannot have categories assigned until published as a finished page.
  </div>
  <div style="margin-bottom:14px; display:flex; gap:10px;">
    <a id="sbEditBtn" href="/slogaming/editor.html" style="padding:5px 11px; background:#2ea44f; color:#fff; border-radius:4px; text-decoration:none; font-weight:bold;">✏️ Edit or Publish</a>
    <a id="sbSlLink" href="/slogaming/peskovnik.html">🇸🇮 Slovenski peskovnik</a>
  </div>
  <h1 id="sbTitle"></h1>
  <div id="sbBody" style="white-space:pre-wrap; line-height:1.6;"></div>
  <p style="margin-top:20px; font-size:0.85em; color:#aaa;" id="sbMeta"></p>
  <p><a href="/slogaming/en/sandbox.html">← Back to All Sandbox Drafts</a></p>
</div>

<div id="sandboxListView">
  <h1>🧪 Sandbox (Page Drafts)</h1>
  <p><a href="/slogaming/peskovnik.html">🇸🇮 Slovenski peskovnik</a> | <a href="/slogaming/editor.html?mode=sandbox&lang=en"><b>➕ Create New Sandbox Draft</b></a></p>
  <p>Work-in-progress game and DVD drafts (categories are disabled until the page is finished):</p>
  <ul id="sbList"><li>Loading...</li></ul>
</div>

<script type="module">
  const slug = new URLSearchParams(window.location.search).get("slug");
  const waitSb = setInterval(() => {
    if (!window.fbFns || !window.fbDb) return;
    clearInterval(waitSb);
    const { doc, getDoc, collection, getDocs } = window.fbFns;

    (async () => {
      if (slug) {
        const snap = await getDoc(doc(window.fbDb, "pages", slug));
        if (snap.exists()) {
          const d = snap.data();
          document.getElementById("sandboxListView").style.display = "none";
          document.getElementById("sandboxSingle").style.display = "block";
          document.getElementById("sbEditBtn").href = "/slogaming/editor.html?slug=" + encodeURIComponent(slug) + "&lang=en";
          document.getElementById("sbSlLink").href = "/slogaming/peskovnik.html?slug=" + encodeURIComponent(slug);
          document.getElementById("sbTitle").textContent = d.title_en || d.title_sl || d.title;
          document.getElementById("sbBody").textContent = d.content_en || d.content_sl || d.content;
          document.getElementById("sbMeta").textContent = "Last edited by: " + (d.updatedBy || "User");
        }
      } else {
        const snap = await getDocs(collection(window.fbDb, "pages"));
        const ul = document.getElementById("sbList");
        ul.innerHTML = "";
        let count = 0;
        snap.forEach(docSnap => {
          const d = docSnap.data();
          if (d.isSandbox && !d.redirectTo) {
            count++;
            const li = document.createElement("li");
            li.innerHTML = `<a href="/slogaming/en/sandbox.html?slug=${encodeURIComponent(d.slug)}"><b>${d.title_en || d.title}</b></a> — <i>${d.updatedBy || ""}</i>`;
            ul.appendChild(li);
          }
        });
        if (count === 0) ul.innerHTML = "<li>No sandbox drafts right now.</li>";
      }
    })();
  }, 100);
</script>
