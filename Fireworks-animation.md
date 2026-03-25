# Fireworks  
created by: Salma

**uiMessages.js:**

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
