# Features  
---

## Darkmode
Created by: [Adam](https://github.com/AdamTimrell)  
  
Allows user to flip between Lightmode and Darkmode.  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/10)  

**themes.js:**
```js
const THEME_STORAGE_KEY = "theme";  

const root = document.documentElement;  
const toggleBtn = document.getElementById("themeToggle");  

function applyTheme(theme) {  
  if (theme === "light") {  
    root.setAttribute("data-theme", "light");  
  } else {  
    root.removeAttribute("data-theme");  
  }  
}  

function updateToggleLabel() {  
  if (!toggleBtn) return;  
  const isLight = root.getAttribute("data-theme") === "light";  
  toggleBtn.textContent = isLight ? "Dark mode" : "Light mode";  
}  

const savedTheme = localStorage.getItem(THEME_STORAGE_KEY);  
if (savedTheme) {  
  applyTheme(savedTheme);  
}  
updateToggleLabel();  

if (toggleBtn) {  
  toggleBtn.addEventListener("click", () => {  
    const isLight = root.getAttribute("data-theme") === "light";  
    const nextTheme = isLight ? "dark" : "light";  
    applyTheme(nextTheme);  
    localStorage.setItem(THEME_STORAGE_KEY, nextTheme);  
    updateToggleLabel();  
  });  
}
```
---

## Drag to Delete  


Created by: [Mohammed](https://github.com/mohammed-alpha91)  


[Pull request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/9)
**dragdelete.js:**  

```js
export function setupDragAndDelete(deleteUser, getAllUsers, displayAllUsers) {

const deleteZone = document.getElementById("deleteZone");

deleteZone.addEventListener("dragover", (e) => {
  e.preventDefault();
  deleteZone.classList.add("hover");
});

deleteZone.addEventListener("dragleave", () => {
  deleteZone.classList.remove("hover");
});

deleteZone.addEventListener("drop", async (e) => {
  e.preventDefault();
  deleteZone.classList.remove("hover");

  const key = e.dataTransfer.getData("text/plain");

  if (key) {
    const success = await deleteUser(key);

    if (success) {
      const users = await getAllUsers();
      displayAllUsers(users);
    } else {
      alert("Kunde inte ta bort meddelandet");
    }
  }
});
}
```
---
## Emojis

Created by: [Elin](https://github.com/ElinmK)  
[Emoji.js](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/blob/main/script/emoji.js)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/40)
```js
  const emojiCodes = [0x1F474,0x1F600, 0x1F60D, 0x1F602,0x1F44D];  
  const selectEl = document.querySelector("#emojis");  
  const messageInput = document.querySelector("#messageInput");  
  const chatForm = document.querySelector("#chatForm");  
  const messagesList = document.querySelector("#messagesList");  
  const usernameInput = document.querySelector("#usernameInput");  

 
  const defaultOption = document.createElement("option");  
  defaultOption.textContent = "👴";  
  defaultOption.value = "";  
  defaultOption.disabled = true;  
  defaultOption.selected = true;  
  selectEl.appendChild(defaultOption);  

 
  emojiCodes.forEach(code => {  
    const emoji = String.fromCodePoint(code);  
    const option = document.createElement("option");  
    option.value = emoji;  
    option.textContent = emoji;  
    selectEl.appendChild(option);  
  });  

  selectEl.addEventListener("change", () => {  
    const emoji = selectEl.value;  
    if (!emoji) return;  

    const start = messageInput.selectionStart;  
    const end = messageInput.selectionEnd;  
    messageInput.value = messageInput.value.slice(0, start) + emoji + messageInput.value.slice(end);  

    messageInput.focus();
    messageInput.selectionStart = messageInput.selectionEnd = start + emoji.length;  

    selectEl.selectedIndex = 0;  
  });  

  chatForm.addEventListener("submit", e => {  
    e.preventDefault(); 

    const username = usernameInput.value.trim() || "Anonym";  
    const text = messageInput.value.trim();  
    if (!text) return;  

    const msgItem = document.createElement("div");  
    msgItem.classList.add("list-group-item");  
    msgItem.textContent = `${username}: ${text}`;  

    messagesList.appendChild(msgItem);  

    messageInput.value = "";  
    messageInput.focus();  
    messagesList.scrollTop = messagesList.scrollHeight;  
  }); 
```
---

## Favorites and Filter Favorites (2-in-1 features)
 
Created by: [David](https://github.com/Davve420)  
Let's user add and remove favorites, and sort favorites first.

**favorites.js:**
```js
import {
  addFavoriteByUserId,  
  getFavoritesByUserId,  
  removeFavoriteByUserId,  
} from "./userApi.js";  

const GUEST_FAVORITES_KEY = "gubbChat_guestFavorites";  

function readGuestFavoritesArray() {  
  try {  
    const parsed = JSON.parse(localStorage.getItem(GUEST_FAVORITES_KEY) || "[]");  
    return Array.isArray(parsed) ? parsed : [];  
  } catch {  
    return [];  
  }  
}  

function writeGuestFavoritesArray(values) {  
  localStorage.setItem(GUEST_FAVORITES_KEY, JSON.stringify(values));  
}  

export function getGuestFavoritesSet() {  
  return new Set(readGuestFavoritesArray());  
}  

export function hasGuestFavorites() {  
  return readGuestFavoritesArray().length > 0;  
}  

export function clearGuestFavorites() {  
  localStorage.removeItem(GUEST_FAVORITES_KEY);  
}

export async function getFavoritesForCurrentUser(userId) {  
  if (!userId) return getGuestFavoritesSet();  

  const favoritesObj = await getFavoritesByUserId(userId);  
  return new Set(Object.keys(favoritesObj || {}));  
}  

export async function addFavoriteForCurrentUser(messageKey, userId) {  
  if (!messageKey) return false;  

  if (!userId) {  
    const set = getGuestFavoritesSet();  
    set.add(messageKey);  
    writeGuestFavoritesArray([...set]);  
    return true;  
  }  

  return addFavoriteByUserId(userId, messageKey);  
}  

export async function removeFavoriteForCurrentUser(messageKey, userId) {  
  if (!messageKey) return false;  

  if (!userId) {  
    const set = getGuestFavoritesSet();  
    if (!set.has(messageKey)) return true;  
    set.delete(messageKey);  
    writeGuestFavoritesArray([...set]);  
    return true;  
  }  

  return removeFavoriteByUserId(userId, messageKey);  
}  

export async function toggleFavoriteForCurrentUser(messageKey, userId) {  
  if (!messageKey) return false;  

  if (!userId) {  
    const set = getGuestFavoritesSet();  
    if (set.has(messageKey)) {  
      set.delete(messageKey);  
    } else {  
      set.add(messageKey);  
    }  
    writeGuestFavoritesArray([...set]);  
    return true;  
  }  

  const currentSet = await getFavoritesForCurrentUser(userId);  
  if (currentSet.has(messageKey)) {  
    return removeFavoriteByUserId(userId, messageKey);  
  }  

  return addFavoriteByUserId(userId, messageKey);  
}  

export async function migrateGuestFavoritesToUser(userId) {  
  if (!userId) return false;  

  const favorites = readGuestFavoritesArray();  
  if (!favorites.length) return true;  

  const results = await Promise.all(favorites.map((messageKey) => addFavoriteByUserId(userId, messageKey)));  
  const allSucceeded = results.every(Boolean);  

  if (allSucceeded) {  
    clearGuestFavorites();  
  }  

  return allSucceeded;  
}
```
---
## Like-button  
Created by: [Salma](https://github.com/salmaharastani)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/29)  

In uiMessages.js:
```js
const likeBtn = div.querySelector(".like-btn");
let likes = 0;

likeBtn.addEventListener("click", () => {
  likes++;
  likeBtn.textContent = `❤️ ${likes}`;
});
```
---
## Like-Firework-animation  
Created by: [Salma](https://github.com/salmaharastani)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/32)  

**uiMessages.js:**  
```js
function showFirework() {
  const container = document.getElementById("fireworkContainer");
  if (!container) return;
    for (let i = 0; i < 8; i++) {
    const firework = document.createElement("div");
    firework.classList.add("firework");
    firework.textContent = "🎉";

    firework.style.left = `${Math.random() * 90}%`;
    firework.style.top = `${Math.random() * 80}%`;

    container.appendChild(firework);

    setTimeout(() => {
      firework.remove();
    }, 1000);
  }
}
```
---
## Mouse-sparkle  


created by: [Elias](https://github.com/eliassjoholm)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/30)  

**trail.js:**  

```js
function getCurrentSparkleColor() {  
  const isLight = document.documentElement.getAttribute("data-theme") === "light";  
  return isLight ? "#ff7f00" : "#003554"; 
}


document.addEventListener("mousemove", function(e) {  
  const sparkle = document.createElement("div");  
  sparkle.classList.add("sparkle");  

  sparkle.style.left = e.clientX + "px";  
  sparkle.style.top = e.clientY + "px";  


  const color = getCurrentSparkleColor();  
  sparkle.style.background = `radial-gradient(circle, #fff 0%, ${color} 70%, transparent 100%)`;  

  document.body.appendChild(sparkle);  


  sparkle.addEventListener("animationend", () => {  
    sparkle.remove();  
   });  
});  

---
## Pop-sound  
Created by: [Mohammed](https://github.com/mohammed-alpha91)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/12)  

Further changed in [Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/18) nr 18  

As part of the "SetupPostForm"-function, pop-sound code starting at row 31 in **postForm.js:**  

```js
export function setupPostForm({ displayAllUsers }) {  
  const postBtn = document.getElementById("postBtn");  
  const usernameInput = document.getElementById("usernameInput");  
  const messageInput = document.getElementById("messageInput");  

  postBtn.addEventListener("click", async (e) => {  
    e.preventDefault();  

    const censoredName = censorBadWords(usernameInput.value.trim());  
    const censoredMessage = censorBadWords(messageInput.value.trim());  

    const userObj = {  
      owner: window.currentUserId || "anonymous",  
      name: censoredName,  
      message: censoredMessage,  
      createdAt: Date.now(),  
    };  

    if (!userObj.name || !userObj.message) {  
      alert("Please enter both username and message!");  
      return;  
    }  

    const response = await postUser(userObj);  
    if (response) {  
      const users = await getAllUsers();  
      displayAllUsers(users);  
      const audio = new Audio("./pop.mp3");  
      audio.play().catch((err) => console.warn("Audio playback failed:", err));  
      usernameInput.value = "";  
      messageInput.value = "";  
    } else {
      alert("Failed to post message, please try again");  
    }  
  });  
}  
```
---
## Profanity Filter  
Created by: [Mohammed](https://github.com/mohammed-alpha91)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/8)


```js

import { profanityList } from "./profanityList.js";

export function censorBadWords(text) {
  const regex = new RegExp(`\\b(${profanityList.join("|")})\\b`, "gi");
  return text.replace(regex, (match) => "*".repeat(match.length));
}
 const censoredName = censorBadWords(usernameInput.value.trim());
  const censoredMessage = censorBadWords(messageInput.value.trim());
const userObj = {
    owner: auth.currentUser ? auth.currentUser.uid : "anonymous",
    name: censoredName,      
    message: censoredMessage
  }; 
```
---
## Sign-in  
Created by: [Henrik](github.com/Dunderblixt)(Owner)

```js
import { initializeApp } from "https://www.gstatic.com/firebasejs/9.22.1/firebase-app.js";
import { getAuth } from "https://www.gstatic.com/firebasejs/9.22.1/firebase-auth.js";
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
import { onAuthStateChanged, signInWithPopup, signOut, GoogleAuthProvider } from "https://www.gstatic.com/firebasejs/9.22.1/firebase-auth.js";

export function setupAuth({ onAuthUserChange } = {}) {
  const loginBtn = document.getElementById("loginBtn");
  const logoutBtn = document.getElementById("logoutBtn");
  const logoutItem = document.getElementById("logoutItem");
  const usernameInput = document.getElementById("usernameInput");
  let previousUser;

  onAuthStateChanged(auth, (user) => {
    if (user) {
      window.currentUserId = user.uid;
      loginBtn.textContent = `Signed in as ${user.displayName || user.email}`;
      loginBtn.disabled = true;
      logoutItem.style.display = "";
      usernameInput.value = user.displayName || user.email;
      usernameInput.closest(".col-12.col-md-3").style.display = "none";
    } else {
      window.currentUserId = null;
      loginBtn.textContent = "Sign in with Google";
      loginBtn.disabled = false;
      logoutItem.style.display = "none";
      usernameInput.value = "";
      usernameInput.closest(".col-12.col-md-3").style.display = "";
    }

    const isInitial = typeof previousUser === "undefined";
    if (typeof onAuthUserChange === "function") {
      onAuthUserChange({ user, previousUser: previousUser || null, isInitial });
    }
    previousUser = user;
  });

  logoutBtn.addEventListener("click", () => {
    signOut(auth).catch((error) => console.error("Sign-out error:", error));
  });

  loginBtn.addEventListener("click", () => {
    signInWithPopup(auth, new GoogleAuthProvider())
      .then((result) => console.log("User signed in:", result.user))
      .catch((error) => {
        console.error("Error signing in:", error);
        if (error.code === "auth/unauthorized-domain") {
          alert(
            "Sign-in failed: this domain is not authorized in Firebase.\nOpen the app via a local server (e.g. Live Server) instead of opening the file directly.",
          );
        } else {
          alert(`Sign-in failed: ${error.message}`);
        }
      });
  });
}
```
---
## Sort by User  
Created by: [Bella](github.com/isabelleLj)
[Original Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/22)
Restored in [Pull Request #23](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/23/changes)  

```js
export function sortUsersByCreatedAt(users) {
    if (!users) return [];
    return Object.entries(users).sort(
        ([, a], [, b]) => (b.createdAt || 0) - (a.createdAt || 0),
    );
}

export function sortUsersByName(users) {
    if (!users) return [];
    return Object.entries(users).sort(([, a], [, b]) => {
        const nameA = (a.name || "").toLowerCase();
        const nameB = (b.name || "").toLowerCase();
        if (nameA < nameB) return -1;
        if (nameA > nameB) return 1;
        return 0;
    });
}

```

---
## Terms & Conditions  
---
## Replies
---
## Search by User
---
## Edit Messages
