# # Like-feature 
Created by: Salma

const likeBtn = div.querySelector(".like-btn");  
let likes = 0;  

likeBtn.addEventListener("click", () => {  
  likes++;  
  likeBtn.textContent = `❤️ ${likes}`;  
});