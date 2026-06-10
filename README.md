function tick() {
    const now = new Date();
    document.getElementById('clock').textContent = now.toLocaleTimeString('en-GB', {hour12:false});
    document.getElementById('date-str').textContent = now.toLocaleDateString('en-GB', {day:'2-digit', month:'short', year:'numeric'}).toUpperCase();
  }
  tick(); setInterval(tick, 1000);