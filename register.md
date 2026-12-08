---
title: Registracija / Register
layout: default
nav_order: 90
---

{% include firebase.html %}

# Ustvari račun / Create Account

<form id="regForm" style="max-width:420px; display:flex; flex-direction:column; gap:12px;">
  <label>Uporabniško ime / Username *
    <input type="text" id="regUser" required style="width:100%; padding:8px;">
  </label>
  <label>E-pošta / Email *
    <input type="email" id="regEmail" required style="width:100%; padding:8px;">
  </label>
  <label>Geslo / Password *
    <input type="password" id="regPass" minlength="6" required style="width:100%; padding:8px;">
  </label>
  <label>Potrdi geslo / Confirm Password *
    <input type="password" id="regPass2" minlength="6" required style="width:100%; padding:8px;">
  </label>
  <button type="submit" style="padding:10px; cursor:pointer; font-weight:bold;">Registracija / Register</button>
  <p id="regMsg"></p>
</form>

<p>Že imate račun? / Already have an account? <a href="login.html">Prijava / Sign In</a></p>

<script type="module">
  document.getElementById("regForm").addEventListener("submit", async (e) => {
    e.preventDefault();
    const msg = document.getElementById("regMsg");
    const username = document.getElementById("regUser").value.trim();
    const email = document.getElementById("regEmail").value.trim();
    const pass = document.getElementById("regPass").value;
    const pass2 = document.getElementById("regPass2").value;

    if (pass !== pass2) {
      msg.textContent = "Gesli se ne ujemata! / Passwords do not match!";
      return;
    }

    try {
      const { createUserWithEmailAndPassword, doc, setDoc } = window.fbFns;
      const cred = await createUserWithEmailAndPassword(window.fbAuth, email, pass);
      await setDoc(doc(window.fbDb, "users", cred.user.uid), {
        username: username,
        usernameLower: username.toLowerCase(),
        email: email,
        bio: "",
        role: "user"
      });
      window.location.href = "account.html";
    } catch (err) {
      msg.textContent = "Napaka / Error: " + err.message;
    }
  });
</script>
