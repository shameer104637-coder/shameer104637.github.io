<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Winter Themed Interfaces with Snowflakes</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background-color: #e0f7fa;
    margin: 0;
    padding: 20px;
    background-image: url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80');
    background-size: cover;
    background-position: center;
    position: relative;
    overflow: hidden;
  }

  /* Snowflake styles */
  .snowflake {
    position: fixed;
    top: -2px;
    font-size: 24px;
    color: #fff;
    opacity: 0.8;
    user-select: none;
    pointer-events: none;
    z-index: 9999;
    animation-name: fall;
    animation-timing-function: linear;
  }

  @keyframes fall {
    0% {
      transform: translateY(0) rotate(0deg);
      opacity: 0.8;
    }
    100% {
      transform: translateY(100vh) rotate(360deg);
      opacity: 0;
    }
  }

  /* Generate multiple snowflakes with different durations and sizes */
  /* Using JavaScript for dynamic snowflake creation */

  .interface {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 40px;
    border-radius: 15px;
    background-color: rgba(255, 255, 255, 0.8);
    box-shadow: 0 4px 20px rgba(0,0,0,0.3);
    max-width: 400px;
    margin: auto;
  }

  #interface2 {
    display: none; /* Hidden initially */
  }

  .title {
    font-size: 28px;
    font-weight: bold;
    margin-bottom: 20px;
    color: #006064;
    text-align: center;
    text-shadow: 2px 2px 4px #aaa;
  }

  .decor {
    font-size: 40px;
    margin-bottom: 30px;
    text-align: center;
  }

  button {
    padding: 12px 24px;
    font-size: 16px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    background-color: #0288d1;
    color: white;
    box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    transition: background-color 0.3s, transform 0.2s;
  }

  button:hover {
    background-color: #0277bd;
    transform: scale(1.05);
  }
</style>
</head>
<body>

<!-- Snowflakes container -->
<div id="snowflakes-container"></div>

<!-- First interface -->
<div id="interface1" class="interface">
  <h2 style="color:#006064; text-shadow: 1px 1px 2px #aaa;">Welcome guys</h2>
  <button id="openButton">Open Message</button>
</div>

<!-- Second interface -->
<div id="interface2" class="interface">
  <div class="title">Advance Happy New Year!</div>
  <div class="decor">❄️⛄️🎉</div>
  <button id="backButton">Back</button>
</div>

<script>
  // Generate snowflakes
  const snowContainer = document.getElementById('snowflakes-container');

  function createSnowflake() {
    const snowflake = document.createElement('div');
    snowflake.className = 'snowflake';
    snowflake.innerHTML = '❄️';

    // Random position
    snowflake.style.left = Math.random() * 100 + 'vw';

    // Random size
    const size = Math.random() * 10 + 10; // 10px to 20px
    snowflake.style.fontSize = size + 'px';

    // Random animation duration
    const duration = Math.random() * 10 + 10; // 10s to 20s
    snowflake.style.animationDuration = duration + 's';

    // Optional: add rotation speed
    // Append to container
    snowContainer.appendChild(snowflake);

    // Remove snowflake after animation ends to prevent buildup
    setTimeout(() => {
      snowflake.remove();
    }, duration * 1000);
  }

  // Continuously generate snowflakes
  setInterval(createSnowflake, 300);

  // Get elements for interface toggling
  const interface1 = document.getElementById('interface1');
  const interface2 = document.getElementById('interface2');
  const openButton = document.getElementById('openButton');
  const backButton = document.getElementById('backButton');

  // Show second interface
  openButton.addEventListener('click', () => {
    interface1.style.display = 'none';
    interface2.style.display = 'flex';
  });

  // Back to first interface
  backButton.addEventListener('click', () => {
    interface2.style.display = 'none';
    interface1.style.display = 'flex';
  });
</script>

</body>
</html>
