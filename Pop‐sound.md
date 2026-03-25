# Pop-sound  
Created by: Mohammed  
part of the "SetupPostForm"-function, pop-sound code starting at row 31 in **postForm.js:**  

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