# my-all-in-one
all in one delivery service
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JKS Group of Business</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f0f8ff;
    color: #003366;
    margin: 0; padding: 0;
  }
  nav {
    background: #00aaff;
    padding: 1rem;
    display: flex; justify-content: space-around;
  }
  nav button {
    background: white; border: none; padding: 0.5rem 1rem; cursor: pointer;
    font-weight: bold;
    border-radius: 5px;
  }
  nav button:hover {
    background: #0077cc; color: white;
  }
  section {
    display: none;
    padding: 1rem;
  }
  section.active {
    display: block;
  }
  .category {
    margin: 1rem 0;
  }
  .category button {
    background: #0077cc; color: white; border: none; padding: 0.5rem 1rem; margin: 0.5rem;
    border-radius: 5px;
    cursor: pointer;
  }
  .category button:hover {
    background: #005fa3;
  }
  form label {
    display: block;
    margin: 0.5rem 0 0.3rem 0;
  }
  form input, form textarea {
    width: 100%; padding: 0.5rem; font-size: 1rem;
    box-sizing: border-box;
    margin-bottom: 1rem;
  }
  form button {
    background: #00aaff; color: white; border: none; padding: 0.7rem 1.2rem; font-size: 1rem;
    cursor: pointer;
    border-radius: 5px;
  }
  form button:hover {
    background: #0077cc;
  }
  #map {
    height: 400px;
    width: 100%;
    margin-bottom: 1rem;
  }
  video, canvas {
    display: block;
    margin: 1rem auto;
  }
</style>
</head>
<body>

<nav>
  <button onclick="showSection('home')">Home</button>
  <button onclick="showSection('ecommerce')">E-Commerce</button>
  <button onclick="showSection('food')">Food</button>
  <button onclick="showSection('medicines')">Medicines</button>
  <button onclick="showMap()">Google Maps</button>
  <button onclick="openCamera()">Camera</button>
</nav>

<section id="home" class="active">
  <h2>Welcome to JKS Group of Business</h2>
  <p>Click the sections above to explore our services.</p>
</section>

<section id="ecommerce">
  <h2>E-Commerce Categories</h2>
  <div class="category">
    <button onclick="showOrderForm('Fruits')">Fruits</button>
    <button onclick="showOrderForm('Vegetables')">Vegetables</button>
    <button onclick="showOrderForm('Milk')">Milk</button>
    <button onclick="showOrderForm('Meat')">Meat</button>
    <button onclick="showOrderForm('Flowers')">Flowers</button>
    <button onclick="showOrderForm('Others')">Others</button>
  </div>
</section>

<section id="food">
  <h2>Food Section</h2>
  <p>Food items will be listed here soon.</p>
</section>

<section id="medicines">
  <h2>Medicines Section</h2>
  <p>Medicines and medical products will be listed here soon.</p>
</section>

<section id="orderForm">
  <h3>Place your order for <span id="productCategory"></span></h3>
  <form id="orderFormElement" onsubmit="sendOrder(event)">
    <label for="name">Name:</label>
    <input type="text" id="name" required/>

    <label for="phone">Phone Number:</label>
    <input type="tel" id="phone" required pattern="[0-9]{10}" placeholder="10-digit number"/>

    <label for="address">Delivery Address:</label>
    <textarea id="address" rows="3" required></textarea>

    <label for="orderDetails">Order Details:</label>
    <textarea id="orderDetails" rows="3" placeholder="Include quantity, preferences" required></textarea>

    <button type="submit">Send Order via WhatsApp</button>
    <button type="button" onclick="cancelOrder()">Cancel</button>
  </form>
</section>

<section id="mapSection">
  <h3>Select Delivery Location</h3>
  <div id="map"></div>
  <button onclick="confirmLocation()">Confirm Location</button>
  <button onclick="backToHome()">Back</button>
</section>

<section id="cameraSection">
  <h3>Camera</h3>
  <video id="video" width="320" height="240" autoplay></video><br/>
  <button onclick="takePhoto()">Capture Photo</button>
  <canvas id="canvas" width="320" height="240" style="display:none;"></canvas><br/>
  <button onclick="closeCamera()">Close Camera</button>
</section>

<script>
  // Navigation between sections
  function showSection(sectionId) {
    document.querySelectorAll('section').forEach(s => s.classList.remove('active'));
    document.getElementById(sectionId).classList.add('active');
  }

  // Show order form with category
  function showOrderForm(category) {
    showSection('orderForm');
    document.getElementById('productCategory').innerText = category;
  }

  // Cancel order and reset form
  function cancelOrder() {
    showSection('ecommerce');
    document.getElementById('orderFormElement').reset();
  }

  // Send order via WhatsApp
  function sendOrder(event) {
    event.preventDefault();
    const category = document.getElementById('productCategory').innerText;
    const name = document.getElementById('name').value.trim();
    const phone = document.getElementById('phone').value.trim();
    const address = document.getElementById('address').value.trim();
    const details = document.getElementById('orderDetails').value.trim();

    const message = `JKS Order:\nCategory: ${category}\nName: ${name}\nPhone: ${phone}\nAddress: ${address}\nOrder Details: ${details}`;

    const whatsappNumber = '9198771145013'; // Your WhatsApp number with country code without '+'
    const whatsappUrl = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;
    window.open(whatsappUrl, '_blank');
  }

  // Google Maps
  let map, marker;

  function showMap() {
    showSection('mapSection');
    if (!map) {
      initMap();
    }
  }

  function initMap() {
    const initialPos = { lat: 17.3850, lng: 78.4867 }; // Hyderabad coordinates example
    map = new google.maps.Map(document.getElementById("map"), {
      center: initialPos,
      zoom: 12,
    });
    marker = new google.maps.Marker({
      position: initialPos,
      map: map,
      draggable: true,
    });
  }

  function confirmLocation() {
    const pos = marker.getPosition();
    alert(`Location selected: ${pos.lat().toFixed(6)}, ${pos.lng().toFixed(6)}`);
    backToHome();
  }

  function backToHome() {
    showSection('home');
  }

  // Camera
  const video = document.getElementById('video');
  const canvas = document.getElementById('canvas');
  let stream;

  async function openCamera() {
    showSection('cameraSection');
    try {
      stream = await navigator.mediaDevices.getUserMedia({ video: true });
      video.srcObject = stream;
    } catch (error) {
      alert('Camera access denied or not available.');
      backToHome();
    }
  }

  function takePhoto() {
    const ctx = canvas.getContext('2d');
    ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
    const imgData = canvas.toDataURL('image/png');
    alert('Photo captured');
    // You may add logic to save or display imgData
  }

  function closeCamera() {
    if (stream) {
      stream.getTracks().forEach(track => track.stop());
    }
    backToHome();
  }
</script>

<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_MAPS_API_KEY&callback=initMap" async defer></script>

</body>
</html>
