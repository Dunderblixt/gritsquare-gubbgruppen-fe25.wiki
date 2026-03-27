# Features  
---

## Darkmode
Created by: Adam  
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
