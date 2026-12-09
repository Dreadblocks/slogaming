---
title: Recent Changes (English)
layout: default
nav_order: 7
---

{% include firebase.html %}

<h1>🕒 Recent Changes</h1>
<p><a href="/slogaming/spremembe.html">🇸🇮 Slovenske nedavne spremembe</a> — Live log of all newly created, edited, moved, and deleted pages on the wiki:</p>

<div id="rcList" style="display:flex; flex-direction:column; gap:10px; margin-top:14px;">Loading recent changes...</div>

<script type="module">
  const BADGE = {
    create: { label: "NEW PAGE", bg: "#2ea44f" },
    create_sandbox: { label: "NEW DRAFT", bg: "#9e6a03" },
    publish_sandbox: { label: "PUBLISHED FROM SANDBOX", bg: "#8957e5" },
    edit: { label: "EDIT", bg: "#1f6feb" },
    move: { label: "MOVE", bg: "#d29922" },
    delete: { label: "DELETE", bg: "#d32f2f" }
  };

  const waitRc = setInterval(() => {
    if (!window.fbFns || !window.fbDb) return;
    clearInterval(waitRc);
    const { collection, getDocs } = window.fbFns;

    (async () => {
      const snap = await getDocs(collection(window.fbDb, "logs"));
      const box = document.getElementById("rcList");
      if (snap.empty) {
        box.innerHTML = "<p>No logged changes yet. Any new page creation or edit will appear here!</p>";
        return;
      }
      const items = [];
      snap.forEach(d => items.push(d.data()));
      items.sort((a, b) => (b.timestamp || "").localeCompare(a.timestamp || ""));

      box.innerHTML = items.map(item => {
        const b = BADGE[item.action] || BADGE.edit;
        const when = item.timestamp ? new Date(item.timestamp).toLocaleString("en-GB") : "";
        const targetUrl = item.isSandbox
          ? `/slogaming/en/sandbox.html?slug=${encodeURIComponent(item.slug)}`
          : `/slogaming/en/pages.html?slug=${encodeURIComponent(item.slug)}`;
        const titleLink = item.action === "delete"
          ? `<b>${item.title_en || item.title_sl || item.slug}</b>`
          : `<a href="${targetUrl}"><b>${item.title_en || item.title_sl || item.slug}</b></a>`;

        return `
          <div style="padding:10px 12px; border:1px solid #333; border-radius:6px; background:#181a20;">
            <div style="display:flex; gap:8px; align-items:center; flex-wrap:wrap;">
              <span style="background:${b.bg}; color:#fff; padding:2px 8px; border-radius:4px; font-size:0.75em; font-weight:bold;">${b.label}</span>
              ${titleLink}
              <span style="color:#aaa; font-size:0.85em;">• <b>${item.user || "User"}</b> • ${when}</span>
            </div>
            <div style="margin-top:6px; font-size:0.92em; color:#ddd;"><i>"${item.summary || "No edit summary"}"</i></div>
          </div>
        `;
      }).join("");
    })();
  }, 100);
</script>
