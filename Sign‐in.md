# Sign-in  
Created by: Henrik

The Sign-in feature allows you to sign in to your google-account and post messages under your own name.
By clicking the "Sign in with Google"-button you open a popup-window that let's you log in.
Once logged in the "Username" field disappears, and your Google name is used as username.

**auth.js:**

import { auth } from "./firebaseInit.js";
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