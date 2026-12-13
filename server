const http = require('http');
const WebSocket = require('ws');

const htmlPage = `<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ESP32-S3 OV2640 Live Stream</title>
  <style>
    body { margin:0; background:#0f172a; color:#f8fafc; font-family:sans-serif; display:flex; flex-direction:column; align-items:center; justify-content:center; min-height:100vh; }
    img { max-width:95vw; max-height:80vh; border-radius:12px; border:2px solid #334155; background:#000; }
    .badge { margin-top:12px; padding:6px 14px; border-radius:20px; background:#1e293b; font-size:14px; }
  </style>
</head>
<body>
  <img id="stream" alt="Waiting for camera..." />
  <div class="badge" id="status">Connecting to relay...</div>
  <script>
    const proto = location.protocol === 'https:' ? 'wss://' : 'ws://';
    const ws = new WebSocket(proto + location.host + '/view');
    ws.binaryType = 'blob';
    const img = document.getElementById('stream');
    const st = document.getElementById('status');
    let lastUrl = null;
    ws.onopen = () => st.textContent = 'LIVE (Public Stream)';
    ws.onclose = () => st.textContent = 'Disconnected - Refresh to reconnect';
    ws.onmessage = (e) => {
      if (lastUrl) URL.revokeObjectURL(lastUrl);
      lastUrl = URL.createObjectURL(e.data);
      img.src = lastUrl;
    };
  </script>
</body>
</html>`;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
  res.end(htmlPage);
});

const wss = new WebSocket.Server({ server });
const viewers = new Set();

wss.on('connection', (ws, req) => {
  if (req.url === '/cam') {
    ws.on('message', (data) => {
      for (const v of viewers) {
        if (v.readyState === WebSocket.OPEN) v.send(data, { binary: true });
      }
    });
  } else {
    viewers.add(ws);
    ws.on('close', () => viewers.delete(ws));
  }
});

server.listen(process.env.PORT || 3000);
