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


[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/40)  

Created by: Elin  
[Emoji.js](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/blob/main/script/emoji.js)  

[Pull Request](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/pull/40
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


## Favorites  
---
## Features  
---
## Fireworks animation  
---
## Like-button  
---
## Mouse-sparkle  
---
## Pop-sound  
---
## Profanity Filter  
---
## Sign-in  
---
## Sort by User  
---
## Terms & Conditions  
---
## Replies
---
## Search by User
---
## Edit Messages
