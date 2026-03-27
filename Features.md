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
