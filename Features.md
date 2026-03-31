# Features  
---
## Color-Picker  
Created by: [Elin](https://github.com/ElinmK)  
Allows user to choose text color for their messages.  
[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/41)  

**in postForm.js_**
```js
const colorPicker = document.getElementById("textColorPicker");

   colorPicker.addEventListener("input", () => {
    messageInput.style.color = colorPicker.value;
  });

  postBtn.addEventListener("click", async (e) => {
    e.preventDefault();
      owner: window.currentUserId || "anonymous",
      name: censoredName,
      message: censoredMessage,
      color: document.getElementById("textColorPicker").value,
      createdAt: Date.now(),
    };

        usernameInput.value = "";
      }
      messageInput.value = "";
       messageInput.style.color = "#000000";
       colorPicker.value = "#000000";
    } else {
      alert("Failed to post message, please try again");
    }
```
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
Allows users to delete messages by dragging them to a delete box.  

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
## Edit Messages  
Created by: [Adam](github.com/AdamTimrell)
Allows signed in users to edit their messages.  
[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/45)

The code sits within the function displayAllUsers, :
```js
        const editBtn = div.querySelector(".edit-btn");
        if (editBtn && messageTitle) {
            editBtn.addEventListener("click", (e) => {
                e.stopPropagation();
                if (div.classList.contains("is-editing")) return;
                div.classList.add("is-editing");
                div.setAttribute("draggable", "false");

                const currentText = messageTitle.querySelector(".message-text")?.textContent || "";
                const editForm = document.createElement("form");
                editForm.className = "edit-form";
                editForm.innerHTML = `
                    <input class="edit-input" type="text" value="${currentText.replace(/\"/g, "&quot;")}" />
                    <div class="edit-actions">
                        <button type="submit" class="btn btn-burnt-peach btn-sm">Save</button>
                        <button type="button" class="btn btn-outline-secondary btn-sm edit-cancel">Cancel</button>
                    </div>
                `;

                const textSpan = messageTitle.querySelector(".message-text");
                if (textSpan) textSpan.replaceWith(editForm);

                const input = editForm.querySelector(".edit-input");
                if (input) {
                    input.focus();
                    input.setSelectionRange(input.value.length, input.value.length);
                }

                const cancelBtn = editForm.querySelector(".edit-cancel");
                if (cancelBtn) {
                    cancelBtn.addEventListener("click", () => {
                        const restored = document.createElement("span");
                        restored.className = "message-text";
                        restored.style.color = user.color || "#000";
                        restored.textContent = currentText || "Inget meddelande";
                        editForm.replaceWith(restored);
                        div.classList.remove("is-editing");
                        div.setAttribute("draggable", "true");
                    });
                }

                editForm.addEventListener("submit", async (event) => {
                    event.preventDefault();
                    const nextRaw = input ? input.value.trim() : "";
                    if (!nextRaw) {
                        alert("Message cannot be empty");
                        return;
                    }
                    const nextValue = censorBadWords(nextRaw);
                    const ok = await updateUser(key, {
                        message: nextValue,
                        editedAt: Date.now(),
                    });
                    if (!ok) {
                        alert("Failed to update message");
                        return;
                    }

                    const updated = document.createElement("span");
                    updated.className = "message-text";
                    updated.style.color = user.color || "#000";
                    updated.textContent = nextValue;
                    editForm.replaceWith(updated);

                    let edited = messageTitle.querySelector(".message-edited");
                    if (!edited) {
                        edited = document.createElement("small");
                        edited.className = "message-edited";
                        edited.textContent = "(edited)";
                        messageTitle.append(" ", edited);
                    }
                    div.classList.remove("is-editing");
                    div.setAttribute("draggable", "true");
                });
            });
        }
```
---
## Emojis

Created by: [Elin](https://github.com/ElinmK)  
Choose emojis to add to your messages.  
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
Allows users to mark messages as favorites. If you are not signed in, favorites are stored locally, if you then log in, you are asked if you want to merge the locally stored items to your account's favorites, stored in firebase.  
Filter-button hides all non-favorites. 
 and sort favorites first.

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
## Like-reaction  
Created by: [Salma](https://github.com/salmaharastani)  
Allows users to like messages. Likes are shown with a counter.  
[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/29)  
Edited to link to firebase: SHA: [[8798c44abd824bd849f02423cb02cbfd43b7f72d]]  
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
Shows fireworks every 10 likes.  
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
Adds a darkmode/lightmode-fitting sparkle to mouse-movements.  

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
```
---
## Pop-sound  
Created by: [Mohammed](https://github.com/mohammed-alpha91)  
Plays a pop-sound when a message is sent.  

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
Hides most common bad words  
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
Allows users to sign in with their Google account. Signed in users get special features.  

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
Allows users to sort messages by username instead of latest first.  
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
## Replies
Created by: [Eddie](github.com/eddiwn)  
[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/44/)  

```js
export async function postReply(reply) {
  const url = "https://flaskpost-8adcc-default-rtdb.europe-west1.firebasedatabase.app/replies.json";
  try {
    const res = await fetch(url, {
      method: "POST",
      body: JSON.stringify(reply),
      headers: { "Content-Type": "application/json" },
    });
    if (!res.ok) throw new Error(`Failed to post reply: ${res.status}`);
    return await res.json();
  } catch (error) {
    console.error("Error posting reply:", error);
    return null;
  }
}

export async function getAllReplies() {
  const url = "https://flaskpost-8adcc-default-rtdb.europe-west1.firebasedatabase.app/replies.json";
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`Failed to fetch users: ${res.status} ${res.statusText}`);
    return await res.json();
  } catch (error) {
    console.error("Error fetching users:", error);
    return null;
  }
}
let replies = await getAllReplies();
function getSortFunction() {
  if (currentSortMode === "name") return sortUsersByName;
      currentFavorites = await getFavoritesForCurrentUser(window.currentUserId);
      renderUsers();
    },
    replies: replies,
  });
}
function renderUsers(nextUsers = currentUsers) {
  currentUsers = nextUsers;
  displayAllUsers(currentUsers, getSortFunction(), {
    favoritesSet: currentFavorites,
    onFavoriteToggle: async (messageKey) => {
      const success = await toggleFavoriteForCurrentUser(messageKey, window.currentUserId);
      if (!success) {
        alert("Kunde inte uppdatera favorit");
        return;
      }

      currentFavorites = await getFavoritesForCurrentUser(window.currentUserId);
      renderUsers();
    },
    replies: replies,
  });
}
export const renderReplies = async (replies, parent_id, repliesDiv) => {

    for (const key in replies) {
        if (!Object.hasOwn(replies, key)) return;

        const element = replies[key];
        console.log(element);
        // console.log(element.parent_id)
        if (element.parent_id === parent_id) {
            console.log(`${element.message} is a reply to ${parent_id}`);
            const replyDiv = document.createElement("div");

            replyDiv.classList.add(
                "message",
                "reply",
                "list-group-item",
                "list-group-item-action",
                "bg-white",
                "text-dark",
                "border-secondary",
                "rounded-3",
                "mb-2",
            );

            replyDiv.innerHTML = `
            <p>${element.message}</p>
                </div>
                <div class="message-time-div rounded">
                <small class="message-time">${new Date(element.createdAt).toLocaleString("sv-SE")}</small>
                </div>
            `;

            repliesDiv.appendChild(replyDiv);
        }
    }
};
export const sendReply = async (messageKey, text = "") => {

    if (!text || !text.trim()) {
        return alert("Skriv ett svar först.");
    }

    let safeMessage = text;
    try {
        safeMessage = censorBadWords(text);
    } catch (error) {
        console.error("Censur-fel vid svar:, skickar obehandlat svar:", error);
        safeMessage = text;
    }

    const replyData = {
        message: safeMessage,
        parent_id: messageKey,
        user_id: 0,
        createdAt: Date.now(),
    };

    try {
        const response = await postReply(replyData)
        if(response){
                  const users = await getAllUsers();
                  const replies = await getAllReplies();
                  displayAllUsers(users, undefined, {replies});

        }
    } catch (error) {
        console.error("Kunde inte skicka svaret:", error);
        alert("Fel vid skickning av svaret. Försök igen.");
    }
};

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
## Search by User
Created by [Isak](github.com/Isakgit24)
[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/39)

```js
import { getAllUsers } from "./userApi.js"
import { displayAllUsers } from "./uiMessages.js"
const all = await getAllUsers()
console.log(all)
const searchForm = document.querySelector('#searchForm')
const input = document.querySelector('#searchBar')
console.log(searchForm)
export const search = async () => {
    searchForm.addEventListener('submit', e => {
        e.preventDefault()
        const filteredUsers = {}
        const searchValue = input.value.trim().toLowerCase()
        console.log(searchValue)
        for (const key in all) {
            const users = all[key]
            //console.log(users)
            if (users.name.toLowerCase().includes(searchValue)) {
                console.log('matches')
                filteredUsers[key] = users
                input.value = ''
            }
        }
  if (Object.keys(filteredUsers).length === 0) {
            alert('there is no user with that name')
        } else {
            displayAllUsers(filteredUsers)
        }
         input.value = ''
    })
}
search()
```
---
## Terms & Conditions  
  
Created by: [Zarak](https://github.com/syedzarak3238)  
Shows terms and conditions modal if you haven't accepted before.

**termsConditions.js:**  
```js
document.addEventListener('DOMContentLoaded', function() {
  const termsModal = document.getElementById('termsModal');
  const acceptTermsBtn = document.getElementById('acceptTermsBtn');
  const declineTermsBtn = document.getElementById('declineTermsBtn');
  const declineBtn = document.getElementById('declineBtn');
  const agreeCheckbox = document.getElementById('agreeCheckbox');
  
  const TERMS_ACCEPTED_KEY = 'gubbChat_termsAccepted';

  function hasUserAcceptedTerms() {
    return localStorage.getItem(TERMS_ACCEPTED_KEY) === 'true';
  }

  function showTermsModal() {
    if (termsModal) {
      termsModal.classList.remove('hidden');
    }
  }

  function hideTermsModal() {
    if (termsModal) {
      termsModal.classList.add('hidden');
    }
  }

  function acceptTerms() {
    localStorage.setItem(TERMS_ACCEPTED_KEY, 'true');
    hideTermsModal();
  }

  function declineTerms() {
    hideTermsModal();
  }

  if (!hasUserAcceptedTerms()) {
    showTermsModal();
  } else {
    hideTermsModal();
  }

  
  if (agreeCheckbox) {
    agreeCheckbox.addEventListener('change', function() {
      acceptTermsBtn.disabled = !this.checked;
    });
  }

  if (acceptTermsBtn) {
    acceptTermsBtn.addEventListener('click', acceptTerms);
  }

  if (declineTermsBtn) {
    declineTermsBtn.addEventListener('click', declineTerms);
  }

  if (declineBtn) {
    declineBtn.addEventListener('click', declineTerms);
  }
});
```
---
## Timestamp on Hover  
Created by [Eddie](https://github.com/eddiewn)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/26/)  

**in style.css:**
```css
.message-time-div{
    background-color: #f6f7fb;
    padding: 10px;
    display: flex;
    position: absolute;
    bottom: -32px;
    left: 10px;
    opacity: 0;
}

.message:hover > .message-content > .message-time-div,
.reply:hover .message-time-div {
    opacity: 1;
    transition: opacity 0.5s ease;
    transition-delay: 0.5s;
}

.message:has(.reply:hover) > .message-content > .message-time-div {
    opacity: 0;
}
```

---
## Translator  
Created by: [Ali]()

**translate.js:**  
```js
let currentLang = 'sv';  
let googleReady = false;  


window.googleTranslateElementInit = function () {  
  new google.translate.TranslateElement({  
    pageLanguage: 'sv,en',  
    includedLanguages: 'sv,en',  
    layout: google.translate.TranslateElement.InlineLayout.SIMPLE  
  }, 'google_translate_element');  

  googleReady = true;  
  removeGoogleBar();  
};  


function loadGoogleScript() {  
  const script = document.createElement('script');  

  script.src = "https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit";  
  script.async = true;  
  script.defer = true;  

  document.body.appendChild(script);  
}  


function removeGoogleBar() {  
  const interval = setInterval(() => {  
    const frame = document.querySelector('.goog-te-banner-frame');  
    if (frame) {  
      frame.remove();  
      clearInterval(interval);  
    }  
  }, 500);  
}  

document.addEventListener("DOMContentLoaded", () => {  
  const btn = document.getElementById("langBtn");  

  btn.addEventListener("click", () => {  

    if (!googleReady) {  
      console.log("⏳ Google not ready yet");  
      return;  
    }  

    const targetLang = currentLang === 'sv' ? 'en' : 'sv';  

    const select = document.querySelector(".goog-te-combo");  

    if (select) {  
      select.value = targetLang;  
      select.dispatchEvent(new Event("change"));  

      currentLang = targetLang;  
      btn.textContent = currentLang === 'sv' ? "English" : "Svenska";  
    }  
  });  
});
```
---

---

