---
title: Strani skupnosti / Wiki Pages
layout: default
nav_order: 4
---

{% include firebase.html %}

<div id="singlePageView" style="display:none;">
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
  <p>Vse igre in DVD-ji, ki so jih dodali uporabniki neposredno na wikiju:</p>
  <ul id="pagesList"><li>Nalaganje... / Loading...</li></ul>
</div>

<script type="module">
  const params = new URLSearchParams(window.location.search);
  const slug = params.get("slug");

  const waitPages = setInterval(() => {
    if (!window.fbFns || !window.fbDb) return;
    clearInterval(waitPages);
    const { doc, getDoc, collection, getDocs } = window.fbFns;

    (async () => {
      if (slug) {
        const snap = await getDoc(doc(window.fbDb, "pages", slug));
        if (snap.exists()) {
          const d = snap.data();
          document.getElementById("allPagesView").style.display = "none";
          document.getElementById("singlePageView").style.display = "block";
          document.getElementById("dynTitle").textContent = d.title;
          document.getElementById("ibHead").textContent = d.title;
          document.getElementById("dynBody").textContent = d.content;
          document.getElementById("dynMeta").textContent = "Zadnja sprememba / Last edited by: " + (d.updatedBy || "");

          const rows = [
            ["Izvirni naslov", d.original_title],
            ["Razvijalec", d.developer],
            ["Lokalizator", d.localizer],
            ["Leto", d.year],
            ["Platforma", d.platform],
            ["Jeziki", d.languages],
            ["Status", d.status]
          ].filter(r => r[1]);
          document.getElementById("ibBody").innerHTML = rows.map(r => `<tr><th style="padding:6px 9px; text-align:left; border-bottom:1px solid #333;">${r[0]}</th><td style="padding:6px 9px; border-bottom:1px solid #333;">${r[1]}</td></tr>`).join("");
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
            li.innerHTML = `<a href="/slogaming/strani.html?slug=${encodeURIComponent(d.slug)}"><b>${d.title}</b></a> ${d.year ? "(" + d.year + ")" : ""} ${d.status ? "— <i>" + d.status + "</i>" : ""}`;
            ul.appendChild(li);
          });
        }
      }
    })();
  }, 100);
</script>
