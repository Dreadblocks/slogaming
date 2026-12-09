---
title: Moj račun / Account Profile
layout: default
nav_order: 92
---

{% include firebase.html %}

<div id="profileBox" style="max-width:600px;">
  <div style="display:flex; align-items:center; gap:16px; margin-bottom:16px;">
    <img id="pfpPreview" src="data:image/svg+xml,%3Csvg xmlns='http://w3.org' width='96' height='96' viewBox='0 0 96 96'%3E%3Crect width='96' height='96' rx='48' fill='%232b2d3a'/%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' fill='%23aaa' font-family='sans-serif' font-size='36'%3E%3F%3C/text%3E%3C/svg%3E" alt="Avatar" style="width:96px; height:96px; border-radius:50%; object-fit:cover; border:2px solid #444;">
    <div>
      <h2 id="dispName" style="margin:0 0 6px 0;">Nalaganje... / Loading...</h2>
      <div id="roleBadge" style="display:flex; gap:6px; flex-wrap:wrap;"></div>
    </div>
  </div>

  <form id="editProfileForm" style="display:flex; flex-direction:column; gap:12px;">
    <label>Profilna slika / Profile Picture (PNG / JPEG — 256×256):
      <input type="file" id="pfpFile" accept="image/png, image/jpeg" style="width:100%; padding:6px;">
    </label>
    <p id="pfpStatus" style="margin:0; font-size:0.85em; color:#aaa;"></p>
    <label>Kaj počnem na wikiju / About Me & What I Do:
      <textarea id="bioInput" rows="4" style="width:100%; padding:8px;"></textarea>
    </label>
    <button type="submit" style="padding:10px; cursor:pointer; font-weight:bold;">Shrani profil / Save Profile</button>
    <p id="saveMsg"></p>
  </form>

  <!-- Staff User Rights & Moderation Panel (Visible only to Admin & Moderator) -->
  <div id="staffPanel" style="display:none; margin-top:28px; padding:16px; border:1px solid #444; border-radius:8px; background:#1b1d24;">
    <h3 style="margin-top:0;">🛡️ Upravljanje uporabniških pravic / User Rights & Moderation</h3>
    <div id="usersList" style="display:flex; flex-direction:column; gap:12px;">Nalaganje uporabnikov...</div>
  </div>

  <button id="logoutBtn" style="margin-top:18px; padding:8px 14px; cursor:pointer;">Odjava / Log Out</button>
</div>

<script type="module">
  let pendingPfpDataUrl = null;

  const BADGE_STYLES = {
    admin: { label: "ADMIN", bg: "#d32f2f" },
    moderator: { label: "MODERATOR", bg: "#1976d2" },
    autoconfirmed: { label: "AUTOCONFIRMED", bg: "#2e7d32" },
    collector: { label: "COLLECTOR", bg: "#ed6c02" },
    preservationist: { label: "PRESERVATIONIST", bg: "#7b1fa2" },
    historian: { label: "HISTORIAN", bg: "#00838f" }
  };

  function renderBadges(container, role, badges = [], blocked = false) {
    const list = [];
    if (role === "admin") list.push(BADGE_STYLES.admin);
    if (role === "moderator") list.push(BADGE_STYLES.moderator);
    (badges || []).forEach(b => { if (BADGE_STYLES[b]) list.push(BADGE_STYLES[b]); });
    if (blocked) list.push({ label: "BLOCKED", bg: "#424242" });
    container.innerHTML = list.map(x => `<span style="background:${x.bg}; color:#fff; padding:3px 9px; border-radius:4px; font-weight:bold; font-size:0.8em;">${x.label}</span>`).join("");
  }

  function processSquareAvatar(file, size = 256) {
    return new Promise((resolve, reject) => {
      const url = URL.createObjectURL(file);
      const img = new Image();
      img.onload = () => {
        const c = document.createElement("canvas");
        c.width = size; c.height = size;
        const min = Math.min(img.width, img.height);
        c.getContext("2d").drawImage(img, (img.width - min)/2, (img.height - min)/2, min, min, 0, 0, size, size);
        URL.revokeObjectURL(url);
        resolve(c.toDataURL("image/jpeg", 0.85));
      };
      img.onerror = reject;
      img.src = url;
    });
  }

  document.getElementById("pfpFile").addEventListener("change", async (e) => {
    const f = e.target.files[0];
    if (!f) return;
    pendingPfpDataUrl = await processSquareAvatar(f, 256);
    document.getElementById("pfpPreview").src = pendingPfpDataUrl;
    document.getElementById("pfpStatus").textContent = "Pripravljeno (256×256 px)!";
  });

  const waitFb = setInterval(() => {
    if (!window.fbFns || !window.fbAuth || !window.fbDb) return;
    clearInterval(waitFb);
    const { onAuthStateChanged, signOut, doc, getDoc, updateDoc, collection, getDocs } = window.fbFns;

    onAuthStateChanged(window.fbAuth, async (user) => {
      if (!user) { window.location.href = "/slogaming/login.html"; return; }
      const userRef = doc(window.fbDb, "users", user.uid);
      const snap = await getDoc(userRef);
      if (snap.exists()) {
        const data = snap.data();
        document.getElementById("dispName").textContent = data.username;
        document.getElementById("bioInput").value = data.bio || "";
        if (data.pfp) document.getElementById("pfpPreview").src = data.pfp;
        renderBadges(document.getElementById("roleBadge"), data.role, data.badges, data.blocked);

        // Load User Rights Manager if Admin or Moderator
        if (data.role === "admin" || data.role === "moderator") {
          const isAdmin = data.role === "admin";
          document.getElementById("staffPanel").style.display = "block";
          const allUsers = await getDocs(collection(window.fbDb, "users"));
          const listDiv = document.getElementById("usersList");
          listDiv.innerHTML = "";

          allUsers.forEach(uDoc => {
            const u = uDoc.data();
            const uid = uDoc.id;
            const card = document.createElement("div");
            card.style.cssText = "padding:10px; border:1px solid #333; border-radius:6px; background:#14161c;";

            const roleSelect = isAdmin
              ? `<label>Vloga / Role: <select data-role="${uid}">
                   <option value="user" ${u.role==="user"?"selected":""}>User</option>
                   <option value="moderator" ${u.role==="moderator"?"selected":""}>Moderator</option>
                   <option value="admin" ${u.role==="admin"?"selected":""}>Admin</option>
                 </select></label>`
              : `<span>Vloga / Role: <b>${u.role.toUpperCase()}</b></span>`;

            const badgeChecks = ["autoconfirmed", "collector", "preservationist", "historian"].map(b =>
              `<label style="margin-right:8px;"><input type="checkbox" data-badge="${uid}" value="${b}" ${(u.badges||[]).includes(b)?"checked":""}> ${b}</label>`
            ).join("");

            const canModerateTarget = isAdmin || u.role === "user";
            card.innerHTML = `
              <div style="font-weight:bold; margin-bottom:6px;">${u.username}</div>
              ${canModerateTarget ? `
                <div style="display:flex; flex-direction:column; gap:6px; font-size:0.9em;">
                  ${roleSelect}
                  <div>Značke / Badges: ${badgeChecks}</div>
                  <label><input type="checkbox" data-block="${uid}" ${u.blocked?"checked":""}> 🚫 Blokiran / Blocked</label>
                  <button type="button" data-save="${uid}" style="width:fit-content; padding:4px 10px; background:#2ea44f; color:#fff; border:none; border-radius:4px; cursor:pointer;">Shrani pravice / Save Rights</button>
                </div>
              ` : `<div style="font-size:0.85em; color:#aaa;">Osebje (samo Admin lahko ureja) / Staff (Admin-only)</div>`}
            `;
            listDiv.appendChild(card);

            const saveBtn = card.querySelector(`[data-save="${uid}"]`);
            if (saveBtn) {
              saveBtn.addEventListener("click", async () => {
                const newBadges = Array.from(card.querySelectorAll(`input[data-badge="${uid}"]:checked`)).map(c => c.value);
                const newBlocked = card.querySelector(`input[data-block="${uid}"]`).checked;
                const payload = { badges: newBadges, blocked: newBlocked };
                if (isAdmin) {
                  payload.role = card.querySelector(`select[data-role="${uid}"]`).value;
                }
                await updateDoc(doc(window.fbDb, "users", uid), payload);
                saveBtn.textContent = "✅ Shranjeno / Saved!";
                setTimeout(() => saveBtn.textContent = "Shrani pravice / Save Rights", 2000);
              });
            }
          });
        }
      }

      document.getElementById("editProfileForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const updates = { bio: document.getElementById("bioInput").value.trim() };
        if (pendingPfpDataUrl) updates.pfp = pendingPfpDataUrl;
        await updateDoc(userRef, updates);
        document.getElementById("saveMsg").textContent = "Profil shranjen! / Profile saved!";
      });

      document.getElementById("logoutBtn").addEventListener("click", async () => {
        await signOut(window.fbAuth);
        window.location.href = "/slogaming/login.html";
      });
    });
  }, 100);
</script>
