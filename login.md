---
title: Prijava / Sign In
layout: default
nav_order: 91
---

{% include firebase.html %}

# Prijava / Sign In

<form id="loginForm" style="max-width:420px; display:flex; flex-direction:column; gap:12px;">
  <label>E-pošta ali uporabniško ime / Email or Username *
    <input type="text" id="loginId" required style="width:100%; padding:8px;">
  </label>
  <label>Geslo / Password *
    <input type="password" id="loginPass" required style="width:100%; padding:8px;">
  </label>
  <button type="submit" style="padding:10px; cursor:pointer; font-weight:bold;">Prijava / Sign In</button>
  <p id="loginMsg"></p>
</form>

<p>Nimate računa? / Don't have an account? <a href="register.html">Registracija / Register</a></p>

<script type="module">
  function waitForFirebase() {
    return new Promise((resolve) => {
      const check = setInterval(() => {
        if (window.fbFns && window.fbAuth && window.fbDb) {
          clearInterval(check);
          resolve();
        }
      }, 100);
    });
  }

  document.getElementById("loginForm").addEventListener("submit", async (e) => {
    e.preventDefault();
    const msg = document.getElementById("loginMsg");
    msg.textContent = "Prijavljanje... / Signing in...";
    let identifier = document.getElementById("loginId").value.trim();
    const pass = document.getElementById("loginPass").value;

    try {
      await waitForFirebase();
      const { signInWithEmailAndPassword, collection, query, where, getDocs } = window.fbFns;
      if (!identifier.includes("@")) {
        const q = query(collection(window.fbDb, "users"), where("usernameLower", "==", identifier.toLowerCase()));
        const snap = await getDocs(q);
        if (snap.empty) throw new Error("Uporabniško ime ne obstaja / Username not found.");
        identifier = snap.docs[0].data().email;
      }
      await signInWithEmailAndPassword(window.fbAuth, identifier, pass);
      window.location.href = "account.html";
    } catch (err) {
      msg.textContent = "Napaka / Error: " + err.message;
    }
  });
</script>
