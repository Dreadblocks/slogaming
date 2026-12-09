---
title: Community Discussions
layout: default
nav_order: 8
---

{% include firebase.html %}

<div id="topicView" style="display:none;">
  <p><a href="/slogaming/en/discussions.html">← Back to All Discussions</a> | <a id="topicSlLink" href="/slogaming/razprave.html">🇸🇮 Slovenske razprave</a></p>
  <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
    <h1 id="tTitle" style="margin:0;"></h1>
    <button id="btnDeleteTopic" style="display:none; margin-left:auto; padding:5px 11px; background:#d32f2f; color:#fff; border:none; border-radius:4px; cursor:pointer; font-weight:bold;">🗑️ Delete Topic</button>
  </div>
  <p id="tMeta" style="color:#aaa; font-size:0.88em;"></p>
  <div id="tBody" style="padding:14px; border:1px solid #333; border-radius:6px; background:#181a20; white-space:pre-wrap; line-height:1.6;"></div>
  <h3 style="margin-top:22px;">💬 Replies (<span id="replyCount">0</span>)</h3>
  <div id="repliesList" style="display:flex; flex-direction:column; gap:10px;"></div>
  <form id="replyForm" style="display:none; margin-top:16px; flex-direction:column; gap:8px; max-width:700px;">
    <textarea id="replyInput" rows="4" required placeholder="Write a reply to this discussion..." style="width:100%; padding:9px;"></textarea>
    <button type="submit" style="width:fit-content; padding:8px 16px; background:#2ea44f; color:#fff; border:none; border-radius:5px; font-weight:bold; cursor:pointer;">💬 Post Reply</button>
  </form>
  <p id="loginToReplyMsg" style="margin-top:14px; color:#aaa;">Please <a href="/slogaming/login.html">sign in</a> or <a href="/slogaming/register.html">register</a> to join the discussion.</p>
</div>

<div id="boardView">
  <h1>💬 Community Discussions</h1>
  <p><a href="/slogaming/razprave.html">🇸🇮 Slovenske razprave</a> — Discuss new page proposals, rare Slovenian PC games & dubbed DVDs, cover scans, and preservation tips:</p>
  <form id="newTopicForm" style="display:none; margin:16px 0; padding:14px; border:1px solid #444; border-radius:6px; background:#1b1d24; flex-direction:column; gap:10px; max-width:750px;">
    <b>➕ Start a New Discussion Topic:</b>
    <input type="text" id="newTopicTitle" required placeholder="Topic title (e.g. Verifying Slovenian voice cast for Zvonko Telefonko)" style="width:100%; padding:8px;">
    <textarea id="newTopicBody" rows="4" required placeholder="Describe your question, proposal, or discovery..." style="width:100%; padding:8px;"></textarea>
    <button type="submit" style="width:fit-content; padding:8px 16px; background:#8957e5; color:#fff; border:none; border-radius:5px; font-weight:bold; cursor:pointer;">🚀 Post Topic</button>
  </form>
  <p id="loginToPostMsg" style="color:#aaa;">Please <a href="/slogaming/login.html">sign in</a> or <a href="/slogaming/register.html">register</a> to start a new topic.</p>
  <div id="topicsList" style="display:flex; flex-direction:column; gap:10px; margin-top:14px;">Loading discussions...</div>
</div>

<script type="module">
  const topicId = new URLSearchParams(window.location.search).get("id");
  const waitDisc = setInterval(() => {
    if (!window.fbFns || !window.fbDb || !window.fbAuth) return;
    clearInterval(waitDisc);
    const { doc, getDoc, setDoc, updateDoc, collection, getDocs, onAuthStateChanged } = window.fbFns;
    let currentUser = null;
    let currentUserName = "User";
    let isStaffUser = false;
    onAuthStateChanged(window.fbAuth, async (user) => {
      if (user) {
        const uSnap = await getDoc(doc(window.fbDb, "users", user.uid));
        const uData = uSnap.exists() ? uSnap.data() : {};
        if (!uData.blocked) {
          currentUser = user;
          currentUserName = uData.username || "User";
          isStaffUser = ["admin", "moderator"].includes(uData.role);
          document.getElementById("newTopicForm").style.display = "flex";
          document.getElementById("loginToPostMsg").style.display = "none";
          document.getElementById("replyForm").style.display = "flex";
          document.getElementById("loginToReplyMsg").style.display = "none";
          if (isStaffUser && topicId) {
            const delBtn = document.getElementById("btnDeleteTopic");
            delBtn.style.display = "inline-block";
            delBtn.addEventListener("click", async () => {
              if (!confirm("Are you sure you want to delete this entire topic?")) return;
              const { deleteDoc } = await import("https://gstatic.com");
              await deleteDoc(doc(window.fbDb, "discussions", topicId));
              window.location.href = "/slogaming/en/discussions.html";
            });
          }
        }
      }
    });
    (async () => {
      if (topicId) {
        const snap = await getDoc(doc(window.fbDb, "discussions", topicId));
        if (!snap.exists()) { window.location.replace("/slogaming/en/discussions.html"); return; }
        const t = snap.data();
        document.getElementById("boardView").style.display = "none";
        document.getElementById("topicView").style.display = "block";
        document.getElementById("topicSlLink").href = "/slogaming/razprave.html?id=" + encodeURIComponent(topicId);
        document.getElementById("tTitle").textContent = t.title;
        document.getElementById("tMeta").textContent = "Author: " + (t.author || "User") + " • " + (t.createdAt ? new Date(t.createdAt).toLocaleString("en-GB") : "");
        document.getElementById("tBody").textContent = t.body;
        const replies = t.replies || [];
        document.getElementById("replyCount").textContent = replies.length;
        const rBox = document.getElementById("repliesList");
        rBox.innerHTML = replies.length ? replies.map(r => `<div style="padding:10px 12px; border:1px solid #333; border-radius:6px; background:#14161c;"><div style="font-size:0.85em; color:#aaa; margin-bottom:4px;"><b>${r.author}</b> • ${r.createdAt ? new Date(r.createdAt).toLocaleString("en-GB") : ""}</div><div style="white-space:pre-wrap;">${r.text}</div></div>`).join("") : "<p style='color:#aaa;'>No replies yet. Be the first to reply!</p>";
        document.getElementById("replyForm").addEventListener("submit", async (e) => {
          e.preventDefault();
          if (!currentUser) return;
          const text = document.getElementById("replyInput").value.trim();
          if (!text) return;
          const updatedReplies = [...replies, { author: currentUserName, text, createdAt: new Date().toISOString() }];
          await updateDoc(doc(window.fbDb, "discussions", topicId), { replies: updatedReplies });
          location.reload();
        });
      } else {
        document.getElementById("newTopicForm").addEventListener("submit", async (e) => {
          e.preventDefault();
          if (!currentUser) return;
          const title = document.getElementById("newTopicTitle").value.trim();
          const body = document.getElementById("newTopicBody").value.trim();
          if (!title || !body) return;
          const newId = Date.now() + "_" + title.toLowerCase().replace(/[^a-z0-9čšž]+/g, "-").replace(/^-|-$/g, "");
          await setDoc(doc(window.fbDb, "discussions", newId), {
            id: newId,
            title,
            body,
            author: currentUserName,
            createdAt: new Date().toISOString(),
            replies: []
          });
          window.location.href = "/slogaming/en/discussions.html?id=" + encodeURIComponent(newId);
        });
        const snap = await getDocs(collection(window.fbDb, "discussions"));
        const list = document.getElementById("topicsList");
        if (snap.empty) {
          list.innerHTML = "<p>No discussions started yet. Sign in and post the first topic!</p>";
          return;
        }
        const items = [];
        snap.forEach(d => items.push(d.data()));
        items.sort((a, b) => (b.createdAt || "").localeCompare(a.createdAt || ""));
        list.innerHTML = items.map(t => `<div style="padding:11px 14px; border:1px solid #333; border-radius:6px; background:#181a20;"><a href="/slogaming/en/discussions.html?id=${encodeURIComponent(t.id)}" style="font-size:1.05em;"><b>${t.title}</b></a><div style="font-size:0.85em; color:#aaa; margin-top:4px;">Author: <b>${t.author}</b> • Replies: ${(t.replies || []).length} • ${t.createdAt ? new Date(t.createdAt).toLocaleString("en-GB") : ""}</div></div>`).join("");
      }
    })();
  }, 100);
</script>
