---
title: Moj račun / Account Profile
layout: default
nav_order: 92
---

{% include firebase.html %}

<div id="profileBox" style="max-width:520px;">
  <h2 id="dispName" style="margin-bottom:4px;">Nalaganje... / Loading...</h2>
  <div id="roleBadge" style="margin-bottom:16px;"></div>

  <form id="editProfileForm" style="display:flex; flex-direction:column; gap:12px;">
    <label>Kaj počnem na wikiju / About Me & What I Do:
      <textarea id="bioInput" rows="4" style="width:100%; padding:8px;" placeholder="Npr. Zbiratelj slovenskih PC iger, skeniranje ovitkov..."></textarea>
    </label>
    <button type="submit" style="padding:10px; cursor:pointer; font-weight:bold;">Shrani profil / Save Profile</button>
    <p id="saveMsg"></p>
  </form>

  <button id="logoutBtn" style="margin-top:16px; padding:8px 14px; cursor:pointer;">Odjava / Log Out</button>
</div>

<script type="module">
  const waitFb = setInterval(() => {
    if (!window.fbFns || !window.fbAuth || !window.fbDb) return;
    clearInterval(waitFb);
    const { onAuthStateChanged, signOut, doc, getDoc, setDoc, updateDoc } = window.fbFns;

    onAuthStateChanged(window.fbAuth, async (user) => {
      if (!user) {
        window.location.href = "login.html";
        return;
      }
      try {
        const userRef = doc(window.fbDb, "users", user.uid);
        let snap = await getDoc(userRef);
        if (!snap.exists()) {
          await setDoc(userRef, {
            username: "dready2004",
            usernameLower: "dready2004",
            email: user.email || "",
            bio: "",
            role: "user"
          });
          snap = await getDoc(userRef);
        }
        const data = snap.data();
        document.getElementById("dispName").textContent = data.username;
        document.getElementById("bioInput").value = data.bio || "";

        const badge = document.getElementById("roleBadge");
        if (data.role === "admin") {
          badge.innerHTML = '<span style="background:#d32f2f; color:#fff; padding:3px 10px; border-radius:4px; font-weight:bold; font-size:0.85em;">ADMIN</span>';
        } else if (data.role === "moderator") {
          badge.innerHTML = '<span style="background:#1976d2; color:#fff; padding:3px 10px; border-radius:4px; font-weight:bold; font-size:0.85em;">MODERATOR</span>';
        }

        document.getElementById("editProfileForm").addEventListener("submit", async (e) => {
          e.preventDefault();
          await updateDoc(userRef, { bio: document.getElementById("bioInput").value.trim() });
          document.getElementById("saveMsg").textContent = "Profil shranjen! / Profile saved!";
        });
      } catch (err) {
        document.getElementById("dispName").textContent = "Napaka / Error: " + err.message;
      }

      document.getElementById("logoutBtn").addEventListener("click", async () => {
        await signOut(window.fbAuth);
        window.location.href = "login.html";
      });
    });
  }, 100);
</script>
