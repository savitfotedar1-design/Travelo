#   
# Htlm   
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>QuickRide — Uber Clone</title>  
  <!-- Tailwind CSS for styling -->  
  <script src="https://cdn.tailwindcss.com"></script>  
  <!-- Leaflet.js for interactive maps -->  
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />  
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>  
  <link rel="stylesheet" href="style.css" />  
</head>  
<body class="bg-gray-100 h-screen flex flex-col overflow-hidden">  
  
  <!-- Top Navbar -->  
  <header class="bg-black text-white p-4 flex justify-between items-center z-20 shadow-md">  
    <h1 class="text-xl font-bold tracking-tight">QuickRide</h1>  
    <span id="status-badge" class="text-xs bg-zinc-800 px-3 py-1 rounded-full text-green-400">  
      Ready to book  
    </span>  
  </header>  
  
  <!-- Interactive Map -->  
  <div id="map" class="flex-1 w-full z-10"></div>  
  
  <!-- Bottom Booking Drawer -->  
  <div class="bg-white rounded-t-3xl shadow-2xl p-5 z-20 max-w-lg w-full mx-auto">  
    <div id="booking-form">  
      <h2 class="text-lg font-bold mb-3">Where to?</h2>  
        
      <div class="space-y-2 mb-4">  
        <input id="pickup-input" type="text" value="Current Location (Central Station)" readonly  
          class="w-full p-3 bg-gray-100 rounded-lg text-sm font-medium text-gray-700" />  
        <select id="dropoff-select"  
          class="w-full p-3 bg-gray-100 rounded-lg text-sm font-medium text-gray-900 border border-gray-300">  
          <option value="0">Airport Terminal 1 (12.4 km)</option>  
          <option value="1">City Tech Park (6.2 km)</option>  
          <option value="2">Grand Mall & Plaza (3.5 km)</option>  
        </select>  
      </div>  
  
      <!-- Vehicle Options -->  
      <div class="grid grid-cols-3 gap-2 mb-4">  
        <button data-rate="1.5" data-name="RideGo" class="ride-option border-2 border-black bg-gray-50 p-3 rounded-xl text-left">  
          <div class="font-bold text-sm">RideGo</div>  
          <div class="text-xs text-gray-500">Affordable</div>  
          <div class="font-semibold text-sm mt-1 price-tag">$18.60</div>  
        </button>  
        <button data-rate="2.2" data-name="Comfort" class="ride-option border border-gray-200 p-3 rounded-xl text-left">  
          <div class="font-bold text-sm">Comfort</div>  
          <div class="text-xs text-gray-500">Newer cars</div>  
          <div class="font-semibold text-sm mt-1 price-tag">$27.28</div>  
        </button>  
        <button data-rate="3.0" data-name="Black XL" class="ride-option border border-gray-200 p-3 rounded-xl text-left">  
          <div class="font-bold text-sm">Black XL</div>  
          <div class="text-xs text-gray-500">6 seats</div>  
          <div class="font-semibold text-sm mt-1 price-tag">$37.20</div>  
        </button>  
      </div>  
  
      <button id="book-btn" class="w-full bg-black text-white py-3.5 rounded-xl font-bold hover:bg-zinc-800 transition">  
        Confirm RideGo  
      </button>  
    </div>  
  
    <!-- Active Ride Panel (Hidden by default) -->  
    <div id="ride-status-panel" class="hidden text-center py-2">  
      <div class="animate-pulse text-sm font-semibold text-blue-600 mb-1" id="driver-eta">  
        Driver arriving in 2 mins...  
      </div>  
      <h3 class="text-lg font-bold" id="driver-info">Alex • Toyota Camry (ABC-1234)</h3>  
      <p class="text-xs text-gray-500 mb-4" id="trip-summary">Heading to Airport Terminal 1</p>  
      <button id="cancel-btn" class="w-full bg-red-100 text-red-600 py-2.5 rounded-xl font-semibold text-sm">  
        Cancel Ride  
      </button>  
    </div>  
  </div>  
  
  <script src="app.js"></script>  
</body>  
</html>  
  
  
  
  
  
  
  
Map & custom marker styling ..  
  
#map {  
  height: 100%;  
  width: 100%;  
}  
  
.car-icon {  
  font-size: 24px;  
  text-align: center;  
  line-height: 24px;  
  transition: transform 0.3s linear;  
}  
  
  
  
Routing ,fare calculations and live driver animation  
  
// Coordinates (Centered around a sample city location)  
const pickupCoords = [28.6139, 77.2090];  
const destinations = [  
  { name: "Airport Terminal 1", coords: [28.5562, 77.1000], km: 12.4 },  
  { name: "City Tech Park", coords: [28.6304, 77.2177], km: 6.2 },  
  { name: "Grand Mall & Plaza", coords: [28.6129, 77.2295], km: 3.5 }  
];  
  
let selectedDest = destinations[0];  
let selectedRate = 1.5;  
let selectedTier = "RideGo";  
let routeLine = null;  
let driverMarker = null;  
let rideInterval = null;  
  
// Initialize Map  
const map = L.map('map', { zoomControl: false }).setView(pickupCoords, 13);  
L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png', {  
  attribution: '&copy; OpenStreetMap'  
}).addTo(map);  
  
// Pickup & Dropoff Markers  
const pickupMarker = L.marker(pickupCoords).addTo(map).bindPopup("Pickup Location").openPopup();  
let dropoffMarker = L.marker(selectedDest.coords).addTo(map);  
  
// Car Icon  
const carIcon = L.divIcon({  
  html: '🚖',  
  className: 'car-icon',  
  iconSize: [30, 30]  
});  
  
function updateRouteAndPrices() {  
  // Update prices on cards  
  document.querySelectorAll('.ride-option').forEach(btn => {  
    const rate = parseFloat(btn.dataset.rate);  
    const price = (selectedDest.km * rate).toFixed(2);  
    btn.querySelector('.price-tag').textContent = `$${price}`;  
  });  
  
  // Update dropoff marker and draw route line  
  dropoffMarker.setLatLng(selectedDest.coords);  
  if (routeLine) map.removeLayer(routeLine);  
  routeLine = L.polyline([pickupCoords, selectedDest.coords], {  
    color: 'black',  
    weight: 4,  
    dashArray: '8, 8'  
  }).addTo(map);  
  
  map.fitBounds(routeLine.getBounds(), { padding: [50, 50] });  
}  
  
// Destination Change Listener  
document.getElementById('dropoff-select').addEventListener('change', (e) => {  
  selectedDest = destinations[parseInt(e.target.value)];  
  updateRouteAndPrices();  
});  
  
// Vehicle Tier Selection  
document.querySelectorAll('.ride-option').forEach(btn => {  
  btn.addEventListener('click', () => {  
    document.querySelectorAll('.ride-option').forEach(b => {  
      b.classList.remove('border-2', 'border-black', 'bg-gray-50');  
      b.classList.add('border', 'border-gray-200');  
    });  
    btn.classList.remove('border', 'border-gray-200');  
    btn.classList.add('border-2', 'border-black', 'bg-gray-50');  
  
    selectedRate = parseFloat(btn.dataset.rate);  
    selectedTier = btn.dataset.name;  
    document.getElementById('book-btn').textContent = `Confirm ${selectedTier}`;  
  });  
});  
  
// Confirm Ride & Simulate Live Driver Movement  
document.getElementById('book-btn').addEventListener('click', () => {  
  document.getElementById('booking-form').classList.add('hidden');  
  document.getElementById('ride-status-panel').classList.remove('hidden');  
  document.getElementById('status-badge').textContent = "Driver En Route";  
  document.getElementById('trip-summary').textContent = `${selectedTier} • Heading to ${selectedDest.name}`;  
  
  // Spawn driver nearby  
  let driverLat = pickupCoords[0] + 0.015;  
  let driverLng = pickupCoords[1] + 0.015;  
  driverMarker = L.marker([driverLat, driverLng], { icon: carIcon }).addTo(map);  
  
  let step = 0;  
  const totalSteps = 20;  
  
  rideInterval = setInterval(() => {  
    step++;  
    const progress = step / totalSteps;  
    const currentLat = driverLat + (pickupCoords[0] - driverLat) * progress;  
    const currentLng = driverLng + (pickupCoords[1] - driverLng) * progress;  
    driverMarker.setLatLng([currentLat, currentLng]);  
  
    if (step >= totalSteps) {  
      clearInterval(rideInterval);  
      document.getElementById('driver-eta').textContent = "Driver has arrived at pickup!";  
      document.getElementById('status-badge').textContent = "Driver Arrived";  
    }  
  }, 500);  
});  
  
// Cancel Ride  
document.getElementById('cancel-btn').addEventListener('click', () => {  
  clearInterval(rideInterval);  
  if (driverMarker) map.removeLayer(driverMarker);  
  document.getElementById('ride-status-panel').classList.add('hidden');  
  document.getElementById('booking-form').classList.remove('hidden');  
  document.getElementById('status-badge').textContent = "Ready to book";  
});  
  
// Initial render  
updateRouteAndPrices();  
  
  
  
  
[Sketch](Attachments/9426E9C8-51F9-4CF8-A460-0F981BAE5EE7)  
