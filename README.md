# Project-baru
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Linux Network Path Dashboard (Real-Time)</title>
  <script src="https://unpkg.com/vis-network/standalone/umd/vis-network.min.js"></script>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      margin: 0;
      background: #0f172a;
      color: #f8fafc;
    }
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 24px;
    }
    .header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
      flex-wrap: wrap;
      gap: 10px;
    }
    h1 {
      margin: 0;
      font-size: 1.5rem;
    }
    .badge {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      background: #1e293b;
      border: 1px solid #334155;
      color: #94a3b8;
    }
    .badge.live {
      background: #064e3b;
      border-color: #10b981;
      color: #6ee7b7;
    }
    .controls {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 20px;
    }
    input, button {
      padding: 10px 14px;
      border-radius: 8px;
      border: 1px solid #334155;
      font-size: 0.95rem;
    }
    input {
      background: #1e293b;
      color: #f8fafc;
      flex: 1;
      min-width: 220px;
    }
    input[type="number"] {
      max-width: 110px;
      flex: none;
    }
    button {
      background: #2563eb;
      color: white;
      border: none;
      cursor: pointer;
      font-weight: 600;
    }
    button.stop {
      background: #dc2626;
    }
    button:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 12px;
      margin-bottom: 20px;
    }
    .card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 10px;
      padding: 14px;
    }
    .card-title {
      font-size: 0.8rem;
      color: #94a3b8;
      margin-bottom: 6px;
    }
    .card-val {
      font-size: 1.05rem;
      font-weight: 600;
    }
    #graph {
      width: 100%;
      height: 420px;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 10px;
      margin-bottom: 20px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      background: #1e293b;
      border-radius: 10px;
      overflow: hidden;
    }
    th, td {
      padding: 10px 14px;
      text-align: left;
      border-bottom: 1px solid #334155;
      font-size: 0.9rem;
    }
    th {
      background: #0f172a;
      color: #94a3b8;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header-bar">
      <h1>Linux Network Path &amp; Traceroute Dashboard</h1>
      <span id="statusBadge" class="badge">Idle</span>
    </div>

    <form id="traceForm" class="controls">
      <input id="targetInput" type="text" value="google.com" placeholder="Domain atau IP (contoh: 1.1.1.1 atau github.com)" required />
      <input id="hopsInput" type="number" value="15" min="3" max="30" title="Maksimum Hop" />
      <button id="runBtn" type="submit">Lacak Real-Time</button>
      <button id="stopBtn" type="button" class="stop" disabled>Stop</button>
    </form>

    <div class="cards">
      <div class="card"><div class="card-title">IP Lokal &amp; Interface</div><div class="card-val" id="localVal">-</div></div>
      <div class="card"><div class="card-title">Gateway</div><div class="card-val" id="gwVal">-</div></div>
      <div class="card"><div class="card-title">Internet (1.1.1.1)</div><div class="card-val" id="inetVal">-</div></div>
      <div class="card"><div class="card-title">Resolusi Target</div><div class="card-val" id="dnsVal">-</div></div>
    </div>

    <div id="graph"></div>

    <table>
      <thead>
        <tr>
          <th>Hop</th>
          <th>Alamat IP</th>
          <th>Latensi</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody id="hopTableBody">
        <tr><td colspan="4">Klik "Lacak Real-Time" untuk memulai pelacakan.</td></tr>
      </tbody>
    </table>
  </div>

  <script>
    let ws = null;
    let nodesDataset = null;
    let edgesDataset = null;
    let network = null;
    let lastNodeId = null;
    let nodeIndex = 0;

    function setBadge(text, isLive = false) {
      const badge = document.getElementById("statusBadge");
      badge.textContent = text;
      badge.className = isLive ? "badge live" : "badge";
    }

    function initGraph(initData) {
      const container = document.getElementById("graph");
      nodesDataset = new vis.DataSet([
        {
          id: "local",
          label: `Linux Host\n${initData.local.local_ip} (${initData.local.iface})`,
          color: { background: "#2563eb", border: "#e2e8f0" },
          font: { color: "#ffffff", size: 13 },
          shape: "box",
          x: 0,
          y: 0
        },
        {
          id: "gw",
          label: `Gateway\n${initData.local.gateway}\n(${initData.gateway_check.latency})`,
          color: { background: initData.gateway_check.ok ? "#16a34a" : "#dc2626", border: "#e2e8f0" },
          font: { color: "#ffffff", size: 13 },
          shape: "box",
          x: 210,
          y: 0
        }
      ]);

      edgesDataset = new vis.DataSet([
        {
          from: "local",
          to: "gw",
          label: "LAN",
          arrows: "to",
          color: { color: "#94a3b8" },
          font: { color: "#cbd5e1", size: 11, align: "top" }
        }
      ]);

      lastNodeId = "gw";
      nodeIndex = 2;

      network = new vis.Network(
        container,
        { nodes: nodesDataset, edges: edgesDataset },
        {
          physics: { enabled: false },
          interaction: { dragNodes: true, dragView: true, zoomView: true }
        }
      );
    }

    function appendHop(h) {
      const nodeId = `hop_${h.hop}`;
      const latLabel = h.latency ? h.latency : "Timeout";

      nodesDataset.add({
        id: nodeId,
        label: `Hop ${h.hop}\n${h.ip}\n${latLabel}`,
        color: { background: h.status === "timeout" ? "#64748b" : "#0f766e", border: "#e2e8f0" },
        font: { color: "#ffffff", size: 13 },
        shape: "box",
        x: nodeIndex * 210,
        y: 0
      });

      edgesDataset.add({
        from: lastNodeId,
        to: nodeId,
        label: h.status === "ok" ? latLabel : "*",
        arrows: "to",
        color: { color: "#94a3b8" },
        font: { color: "#cbd5e1", size: 11, align: "top" }
      });

      lastNodeId = nodeId;
      nodeIndex++;
      network.fit({ animation: { duration: 250 } });

      const tbody = document.getElementById("hopTableBody");
      const tr = document.createElement("tr");
      tr.innerHTML = `
        <td>${h.hop}</td>
        <td>${h.ip}</td>
        <td>${h.latency ?? "-"}</td>
        <td>${h.status}</td>
      `;
      tbody.appendChild(tr);
    }

    function finalizeTarget(doneData) {
      nodesDataset.add({
        id: "target",
        label: `Target: ${doneData.target}\nIP: ${doneData.resolved_ip}`,
        color: { background: doneData.dns_ok ? "#7c3aed" : "#dc2626", border: "#e2e8f0" },
        font: { color: "#ffffff", size: 13 },
        shape: "box",
        x: nodeIndex * 210,
        y: 0
      });

      edgesDataset.add({
        from: lastNodeId,
        to: "target",
        label: "Tujuan",
        arrows: "to",
        color: { color: "#94a3b8" },
        font: { color: "#cbd5e1", size: 11, align: "top" }
      });

      network.fit({ animation: { duration: 300 } });
    }

    function startStream(target, maxHops) {
      if (ws) ws.close();

      const runBtn = document.getElementById("runBtn");
      const stopBtn = document.getElementById("stopBtn");
      const tbody = document.getElementById("hopTableBody");

      runBtn.disabled = true;
      stopBtn.disabled = false;
      tbody.innerHTML = "";
      setBadge("Menghubungkan...", true);

      const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
      ws = new WebSocket(`${protocol}//${window.location.host}/ws/trace`);

      ws.onopen = () => {
        setBadge("Streaming Hop...", true);
        ws.send(JSON.stringify({ target, max_hops: parseInt(maxHops, 10) }));
      };

      ws.onmessage = (event) => {
        const msg = JSON.parse(event.data);

        if (msg.type === "init") {
          document.getElementById("localVal").textContent = `${msg.local.local_ip} (${msg.local.iface})`;
          document.getElementById("gwVal").textContent = `${msg.local.gateway} — ${msg.gateway_check.latency}`;
          document.getElementById("inetVal").textContent = msg.internet_check.ok ? `OK (${msg.internet_check.latency})` : "Gagal";
          document.getElementById("dnsVal").textContent = `${msg.target} → ${msg.resolved_ip}`;
          initGraph(msg);
        } else if (msg.type === "hop") {
          appendHop(msg.data);
        } else if (msg.type === "done") {
          finalizeTarget(msg);
          setBadge("Selesai", false);
          runBtn.disabled = false;
          stopBtn.disabled = true;
          ws.close();
        } else if (msg.type === "error") {
          alert(msg.message);
          setBadge("Error", false);
          runBtn.disabled = false;
          stopBtn.disabled = true;
        }
      };

      ws.onclose = () => {
        runBtn.disabled = false;
        stopBtn.disabled = true;
        if (document.getElementById("statusBadge").textContent.includes("Streaming")) {
          setBadge("Dihentikan", false);
        }
      };
    }

    document.getElementById("traceForm").addEventListener("submit", (e) => {
      e.preventDefault();
      startStream(
        document.getElementById("targetInput").value,
        document.getElementById("hopsInput").value
      );
    });

    document.getElementById("stopBtn").addEventListener("click", () => {
      if (ws) {
        ws.close();
        setBadge("Dihentikan oleh pengguna", false);
      }
    });

    startStream("google.com", 15);
  </script>
</body>
</html>
