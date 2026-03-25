# # Like-Button 
Created by: Salma


**uiMessages.js:**

const likeBtn = div.querySelector(".like-btn");  
let likes = 0;  

likeBtn.addEventListener("click", () => {  
  likes++;  
  likeBtn.textContent = `❤️ ${likes}`;  
});