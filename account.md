---
title: Moj račun / Account Profile
layout: default
nav_order: 92
---

{% include firebase.html %}

<div id="profileBox" style="max-width:520px;">
  <div style="display:flex; align-items:center; gap:16px; margin-bottom:16px;">
    <img id="pfpPreview" src="data:image/svg+xml,%3Csvg xmlns='http://w3.org' width='96' height='96' viewBox='0 0 96 96'%3E%3Crect width='96' height='96' rx='48' fill='%232b2d3a'/%3E%3Ctext x='50%25' y='54%25' dominant-baseline='middle' text-anchor='middle' fill='%23aaa' font-family='sans-serif' font-size='36'%3E%3F%3C/text%3E%3C/svg%3E" alt="Avatar" style="width:96px; height:96px; border-radius:50%; object-fit:cover; border:2px solid #444;">
    <div>
      <h2 id="dispName" style="margin:0 0 6px 0;">Nalaganje... / Loading...</h2>
      <div id="roleBadge"></div>
    </div>
  </div>

  <form id="editProfileForm" style="display:flex; flex-direction:column; gap:12px;">
    <label>Profilna slika / Profile Picture (PNG / JPEG — samodejno obrezano v kvadrat 256×256 / auto-cropped to 256×256 square):
      <input type="file" id="pfpFile" accept="image/png, image/jpeg" style="width:100%; padding:6px;">
    </label>
    <p id="pfpStatus" style="margin:0; font-size:0.85em; color:#aaa;"></p>
    <label>Kaj počnem na wikiju / About Me & What I Do:
      <textarea id="bioInput" rows="4" style="width:100%; padding:8px;" placeholder="Npr. Zbiratelj slovenskih PC iger, skeniranje ovitkov..."></textarea>
    </label>
    <button type="submit" style="padding:10px; cursor:pointer; font-weight:bold;">Shrani profil / Save Profile</button>
    <p id="saveMsg"></p>
  </form>

  <button id="logoutBtn" style="margin-top:16px; padding:8px 14px; cursor:pointer;">Odjava / Log Out</button>
</div>

<script type="module">
  let pendingPfpDataUrl = null;

  function processSquareAvatar(file, size = 256) {
    return new Promise((resolve, reject) => {
      const objectUrl = URL.createObjectURL(file);
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement("canvas");
        canvas.width = size;
        canvas.height = size;
        const ctx = canvas.getContext("2d");
        const minSide = Math.min(img.width, img.height);
        const sx = (img.width - minSide) / 2;
        const sy = (img.height - minSide) / 2;
        ctx.drawImage(img, sx, sy, minSide, minSide, 0, 0, size, size);
        URL.revokeObjectURL(objectUrl);
        resolve(canvas.toDataURL("image/jpeg", 0.85));
      };
      img.onerror = (err) => {
        URL.revokeObjectURL(objectUrl);
        reject(err);
      };
      img.src = objectUrl;
    });
  }

  document.getElementById("pfpFile").addEventListener("change", async (e) => {
    const file = e.target.files[0];
    const status = document.getElementById("pfpStatus");
    if (!file) return;
    status.textContent = "Obdelujem sliko v 256×256 kvadrat... / Resizing to 256×256 square...";
    try {
      pendingPfpDataUrl = await processSquareAvatar(file, 256);
      document.getElementById("pfpPreview").src = pendingPfpDataUrl;
      status.textContent = "Pripravljeno (256×256 px)! Kliknite Shrani profil / Ready (256×256 px)! Click Save Profile.";
    } catch (err) {
      status.textContent = "Napaka pri branju slike / Error reading image.";
    }
  });

  const waitFb = setInterval(() => {
    if (!window.fbFns || !window.fbAuth || !window.fbDb) return;
    clearInterval(waitFb);
    const { onAuthStateChanged, signOut, doc, getDoc, updateDoc } = window.fbFns;

    onAuthStateChanged(window.fbAuth, async (user) => {
      if (!user) {
        window.location.href = "login.html";
        return;
      }
      const userRef = doc(window.fbDb, "users", user.uid);
      const snap = await getDoc(userRef);
      if (snap.exists()) {
        const data = snap.data();
        document.getElementById("dispName").textContent = data.username;
        document.getElementById("bioInput").value = data.bio || "";
        if (data.pfp) {
          document.getElementById("pfpPreview").src = data.pfp;
        }

        const badge = document.getElementById("roleBadge");
        if (data.role === "admin") {
          badge.innerHTML = '<span style="background:#d32f2f; color:#fff; padding:3px 10px; border-radius:4px; font-weight:bold; font-size:0.85em;">ADMIN</span>';
        } else if (data.role === "moderator") {
          badge.innerHTML = '<span style="background:#1976d2; color:#fff; padding:3px 10px; border-radius:4px; font-weight:bold; font-size:0.85em;">MODERATOR</span>';
        }
      }

      document.getElementById("editProfileForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        const updates = { bio: document.getElementById("bioInput").value.trim() };
        if (pendingPfpDataUrl) {
          updates.pfp = pendingPfpDataUrl;
        }
        await updateDoc(userRef, updates);
        document.getElementById("saveMsg").textContent = "Profil shranjen! / Profile saved!";
      });

      document.getElementById("logoutBtn").addEventListener("click", async () => {
        await signOut(window.fbAuth);
        window.location.href = "login.html";
      });
    });
  }, 100);
</script>
