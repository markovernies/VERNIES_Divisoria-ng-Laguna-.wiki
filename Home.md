Welcome to the VERNIES_Divisoria-ng-Laguna- wiki!
<img width="500" height="500" alt="logo" src="https://github.com/user-attachments/assets/4b653958-c4d6-424b-a841-dbf2abe566c9" />
<style>
  :root {
    --vernies-blue: #1c3f70;
    --vernies-orange: #f94f0d;
    --vernies-yellow: #ffb116;
    --text-light: #f5f5f5;
    --bg-dark: #111;
    --bg-card: #222;
    --border-card: #333;
  }
  #overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.95);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 9999;
    color: white;
    flex-direction: column;
  }
  #overlay input {
    padding: 0.5rem;
    font-size: 1.2rem;
    margin-bottom: 1rem;
  }
  #overlay button {
    padding: 0.5rem 1rem;
    background: var(--vernies-yellow);
    border: none;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  #overlay button:hover {
    background: var(--vernies-orange);
    transform: scale(1.05);
    box-shadow: 0 0 10px var(--vernies-orange);
  }

  button,
  .interactive-button {
    transition: all 0.3s ease;
    cursor: pointer;
  }
  button:hover,
  .interactive-button:hover {
    transform: scale(1.05);
    background-color: var(--vernies-orange);
    color: white;
    box-shadow: 0 4px 12px rgba(0,0,0,0.4);
  }
  .delete-btn {
    background: red;
    color: white;
    border: none;
    padding: 0.3rem 0.6rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  .delete-btn:hover {
    background: darkred;
    transform: rotate(10deg) scale(1.1);
  }
</style>

<div id="overlay">
  <h2>Enter Passcode</h2>
  <input type="password" id="passcode" placeholder="Enter passcode" />
  <button onclick="checkPasscode()">Enter</button>
</div>

<header style="display: none;">
  <a href="/"><img src="logo.png" alt="Vernie's Logo" style="height: 50px; margin-right: 1rem;"></a>
  <h1 style="color: var(--vernies-yellow)">VERNIE'S</h1>
  <nav>
    <a href="#">Home</a>
    <a href="#pricelist">Pricelist</a>
  </nav>
</header>

<script>
  function checkPasscode() {
    const input = document.getElementById('passcode').value;
    if (input === '1118') {
      document.getElementById('overlay').style.display = 'none';
      document.querySelector('header').style.display = 'block';
    } else {
      alert('Incorrect passcode');
    }
  }

  function confirmDelete(button) {
    if (confirm("Are you sure you want to delete this product?")) {
      button.parentElement.remove();
    }
  }

  function addProduct() {
    const grid = document.getElementById("productGrid");
    const card = document.createElement("div");
    card.className = "price-card fade-in";
    card.innerHTML = `
      <button class='delete-btn' onclick='confirmDelete(this)'>×</button>
      <input type='text' placeholder='Product Name'>
      <input type='text' placeholder='Price'>
      <input type='text' placeholder='Category'>
      <input type='text' placeholder='Barcode'>
    `;
    grid.appendChild(card);
  }
</script>

<!-- Site content starts after passcode validation -->
