<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QR Code Scanner & Link Opener</title>

<!-- Fast QR Scanner Library -->
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
body { background-color: #121212; color: #ffffff; min-height: 100vh; display: flex; flex-direction: column; align-items: center; padding: 20px 15px; }

header { text-align: center; margin-bottom: 20px; }
h1 { color: #0266ff; font-size: 1.6rem; margin-bottom: 5px; }
p.subtitle { color: #aaa; font-size: 0.85rem; }

.card { background-color: #1e1e1e; max-width: 450px; width: 100%; border-radius: 16px; padding: 20px; border: 1px solid #333; box-shadow: 0 10px 30px rgba(0,0,0,0.5); }

/* Camera Scanner Box */
#reader { width: 100%; border-radius: 12px; overflow: hidden; background: #000; border: 2px dashed #0266ff; min-height: 220px; }
#reader video { object-fit: cover; border-radius: 10px; }

/* Controls & Buttons */
.controls { display: flex; flex-direction: column; gap: 10px; margin-top: 15px; }
button, .btn-upload { width: 100%; padding: 12px; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; transition: 0.2s; font-size: 0.95rem; text-align: center; }
.btn-start { background-color: #0266ff; color: white; }
.btn-start:hover { background-color: #0052cc; }
.btn-stop { background-color: #dc3545; color: white; display: none; }
.btn-file { background-color: #3c3c3c; color: #fff; display: block; }
.btn-file:hover { background-color: #505050; }

#qrFileInput { display: none; }

.toggle-box { display: flex; align-items: center; gap: 10px; margin-top: 15px; font-size: 0.85rem; color: #ccc; }
.toggle-box input { width: 16px; height: 16px; cursor: pointer; }

/* Result Box */
.result-box { display: none; margin-top: 20px; background-color: #2a2a2a; padding: 15px; border-radius: 12px; border-left: 4px solid #28a745; word-break: break-all; }
.result-title { font-size: 0.75rem; text-transform: uppercase; color: #28a745; font-weight: bold; margin-bottom: 5px; }
.result-url { font-size: 0.95rem; color: #fff; margin-bottom: 15px; }

.action-buttons { display: flex; gap: 10px; }
.btn-open { background-color: #28a745; color: white; text-decoration: none; text-align: center; display: block; flex: 1; padding: 10px; border-radius: 6px; font-weight: bold; }
.btn-open:hover { background-color: #218838; }
.btn-copy { background-color: #495057; color: white; flex: 1; }
</style>
</head>
<body>

<header>
<h1>ðŸ“· QR Code Scanner</h1>
<p class="subtitle">Scan karein ya QR Image Upload karein</p>
</header>

<div class="card">
<div id="reader"></div>

<div class="controls">
<button id="startBtn" class="btn-start" onclick="startScanner()">Start Camera ðŸŽ¥</button>
<button id="stopBtn" class="btn-stop" onclick="stopScanner()">Stop Camera â¹ï¸</button>

<!-- Fallback Option for Local Files -->
<label for="qrFileInput" class="btn-file">Upload Image / Take Photo ðŸ–¼ï¸</label>
<input type="file" id="qrFileInput" accept="image/*" onchange="scanImageFile(event)">
</div>

<div class="toggle-box">
<input type="checkbox" id="autoOpen" checked>
<label for="autoOpen">Scan hote hi direct link Auto-Open karein</label>
</div>

<!-- Scanned Result Output -->
<div id="resultBox" class="result-box">
<div class="result-title">Scanned Link:</div>
<div id="resultUrl" class="result-url">https://example.com</div>
<div class="action-buttons">
<a id="openLinkBtn" href="#" target="_blank" class="btn-open">Open Link ðŸ”—</a>
<button class="btn-copy" onclick="copyLink()">Copy ðŸ“‹</button>
</div>
</div>
</div>

<script>
let html5QrcodeScanner = null;
let lastScannedUrl = "";

function startScanner() {
document.getElementById('startBtn').style.display = 'none';
document.getElementById('stopBtn').style.display = 'block';
document.getElementById('resultBox').style.display = 'none';

html5QrcodeScanner = new Html5Qrcode("reader");

const config = { fps: 10, qrbox: { width: 220, height: 220 } };

// Request Camera Access
html5QrcodeScanner.start(
{ facingMode: "environment" },
config,
onScanSuccess,
onScanError
).catch(err => {
alert("Camera Blocked! Kripya browser me Camera Permission allow karein, YA niche 'Upload Image' button ka istemal karein.");
stopScanner();
});
}

// Scan via Selected File/Photo
async function scanImageFile(e) {
const file = e.target.files[0];
if (!file) return;

if (!html5QrcodeScanner) {
html5QrcodeScanner = new Html5Qrcode("reader");
}

try {
const decodedText = await html5QrcodeScanner.scanFile(file, true);
onScanSuccess(decodedText);
} catch (err) {
alert("Is photo me QR Code nahi mila! Kripya saaf photo upload karein.");
}
}

function onScanSuccess(decodedText) {
let scannedUrl = decodedText.trim();
if (!scannedUrl.startsWith('http://') && !scannedUrl.startsWith('https://')) {
scannedUrl = 'https://' + scannedUrl;
}

lastScannedUrl = scannedUrl;

document.getElementById('resultUrl').innerText = scannedUrl;
document.getElementById('openLinkBtn').href = scannedUrl;
document.getElementById('resultBox').style.display = 'block';

if (document.getElementById('autoOpen').checked) {
window.open(scannedUrl, '_blank');
}

stopScanner();
}

function onScanError(errorMessage) {}

function stopScanner() {
if (html5QrcodeScanner && html5QrcodeScanner.isScanning) {
html5QrcodeScanner.stop().then(() => {
html5QrcodeScanner.clear();
document.getElementById('startBtn').style.display = 'block';
document.getElementById('stopBtn').style.display = 'none';
}).catch(err => console.error(err));
} else {
document.getElementById('startBtn').style.display = 'block';
document.getElementById('stopBtn').style.display = 'none';
}
}

function copyLink() {
if (lastScannedUrl) {
navigator.clipboard.writeText(lastScannedUrl);
alert("Link copy ho gaya hai!");
}
}
</script>
</body>
</html>
