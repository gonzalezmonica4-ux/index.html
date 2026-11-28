# index.html
calculadora de cobro 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora de Cobro Multimoneda</title>
<style>
  :root {
    --bg: #0f172a;
    --card: #1e293b;
    --accent: #38bdf8;
    --text: #e2e8f0;
    --muted: #94a3b8;
    --ok: #22c55e;
    --err: #ef4444;
  }
  * { box-sizing: border-box; }
  body {
    font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    background: var(--bg);
    color: var(--text);
    margin: 0;
    padding: 20px;
  }
  .container { max-width: 900px; margin: auto; }
  h1 { font-size: 1.6rem; margin-bottom: 4px; }
  h2 { font-size: 1.1rem; margin: 24px 0 12px; color: var(--accent); }
  .sub { color: var(--muted); font-size: .9rem; margin-bottom: 20px; }
  .card {
    background: var(--card);
    border-radius: 12px;
    padding: 18px;
    margin-bottom: 16px;
    box-shadow: 0 4px 12px rgba(0,0,0,.3);
  }
  label { display: block; font-size: .85rem; color: var(--muted); margin: 8px 0 4px; }
  input, select {
    width: 100%;
    padding: 10px;
    border-radius: 8px;
    border: 1px solid #334155;
    background: #0f172a;
    color: var(--text);
    font-size: 1rem;
  }
  .row { display: flex; gap: 10px; flex-wrap: wrap; }
  .row > div { flex: 1; min-width: 140px; }
  button {
    background: var(--accent);
    color: #0f172a;
    border: none;
    padding: 12px 18px;
    border-radius: 8px;
    font-weight: 600;
    font-size: 1rem;
    cursor: pointer;
    margin-top: 12px;
  }
  button.secondary {
    background: transparent;
    color: var(--accent);
    border: 1px solid var(--accent);
  }
  button.danger {
    background: transparent;
    color: var(--err);
    border: 1px solid var(--err);
    padding: 6px 10px;
    font-size: .8rem;
    margin: 0;
  }
  .item {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr auto;
    gap: 8px;
    align-items: end;
    margin-bottom: 10px;
  }
  .resultado {
    background: #0f172a;
    border-radius: 10px;
    padding: 16px;
    margin-top: 12px;
  }
  .resultado .linea {
    display: flex;
    justify-content: space-between;
    padding: 6px 0;
    border-bottom: 1px dashed #334155;
    font-size: .95rem;
  }
  .resultado .total {
    font-size: 1.3rem;
    font-weight: 700;
    color: var(--ok);
    border-bottom: none;
    margin-top: 8px;
  }
  .historial-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px;
    border-bottom: 1px solid #334155;
    font-size: .9rem;
  }
  .tasa-info { font-size: .75rem; color: var(--muted); margin-top: 6px; }
  .error { color: var(--err); font-size: .85rem; }
  @media print {
    body { background: white; color: black; }
    .card { box-shadow: none; border: 1px solid #ccc; }
    button { display: none; }
  }
</style>
</head>
<body>
<div class="container">
  <h1>💱 Calculadora de Cobro Multimoneda</h1>
  <p class="sub">Convierte, suma comisiones e impuestos, y guarda el historial de cotizaciones.</p>

  <!-- Moneda destino + configuración -->
  <div class="card">
    <h2>1. Configuración del cobro</h2>
    <div class="row">
      <div>
        <label>Moneda de cobro (destino)</label>
        <select id="monedaDestino"></select>
      </div>
      <div>
        <label>Comisión pasarela (%)</label>
        <select id="pasarela">
          <option value="0">Sin pasarela</option>
          <option value="paypal">PayPal (3.49% + 0.49 USD)</option>
          <option value="stripe">Stripe (2.9% + 0.30 USD)</option>
          <option value="custom">Personalizada</option>
        </select>
      </div>
      <div id="customComisionWrap" style="display:none;">
        <label>% comisión personalizada</label>
        <input id="comisionCustom" type="number" step="0.01" value="0">
      </div>
      <div>
        <label>Impuesto (%)</label>
        <input id="impuesto" type="number" step="0.01" value="0">
      </div>
    </div>
    <div class="row" style="margin-top:8px;">
      <div>
        <label>Redondeo</label>
        <select id="redondeo">
          <option value="0.01">2 decimales</option>
          <option value="0.1">1 decimal</option>
          <option value="1">Entero</option>
        </select>
      </div>
    </div>
  </div>

  <!-- Ítems -->
  <div class="card">
    <h2>2. Ítems a cobrar</h2>
    <div id="items"></div>
    <button class="secondary" onclick="agregarItem()">+ Añadir ítem</button>
  </div>

  <!-- Resultado -->
  <div class="card">
    <h2>3. Resultado</h2>
    <button onclick="calcular()">Calcular cobro</button>
    <div id="resultado"></div>
    <div id="tasaInfo" class="tasa-info"></div>
    <button class="secondary" onclick="window.print()">🖨️ Exportar / Imprimir</button>
  </div>

  <!-- Historial -->
  <div class="card">
    <h2>Historial de cotizaciones</h2>
    <div id="historial"></div>
    <button class="danger" onclick="limpiarHistorial()">Borrar historial</button>
  </div>
</div>

<script>
// ---------- Estado ----------
let tasas = { USD: 1 };
let monedas = ["USD", "EUR", "MXN", "COP", "ARS", "BRL", "CLP", "PEN", "GBP", "JPY", "CAD"];
let ultimaActualizacionTasas = null;

const pasarelas = {
  paypal: { pct: 3.49, fijo: 0.49, monedaFijo: "USD" },
  stripe: { pct: 2.9, fijo: 0.30, monedaFijo: "USD" }
};

// ---------- Utilidades ----------
const fmt = (n, moneda) =>
  new Intl.NumberFormat("es-ES", { style: "currency", currency: moneda }).format(n);

function redondear(valor, paso) {
  const p = parseFloat(paso);
  return Math.ceil(valor / p) * p;
}

function convertir(monto, desde, hacia) {
  if (desde === hacia) return monto;
  const enUSD = monto / (tasas[desde] ?? 1);
  return enUSD * (tasas[hacia] ?? 1);
}

// ---------- API de tasas ----------
async function obtenerTasas(base = "USD") {
  try {
    const res = await fetch(`https://api.frankfurter.app/latest?from=${base}`);
    if (!res.ok) throw new Error("API error");
    const data = await res.json();
    tasas = { [base]: 1, ...data.rates };
    ultimaActualizacionTasas = data.date;
  } catch (e) {
    console.warn("No se pudieron obtener tasas, usando valores de respaldo", e);
    tasas = { USD: 1, EUR: 0.92, MXN: 17.05, COP: 4100, ARS: 1000, BRL: 5.1,
              CLP: 950, PEN: 3.7, GBP: 0.79, JPY: 150, CAD: 1.36 };
  }
  renderSelectMonedas();
}

// ---------- UI ----------
function renderSelectMonedas() {
  const destino = document.getElementById("monedaDestino");
  const valorPrevio = destino.value;
  destino.innerHTML = monedas.map(m => `<option value="${m}">${m}</option>`).join("");
  if (valorPrevio) destino.value = valorPrevio;

  document.querySelectorAll(".item-moneda").forEach(sel => {
    const prev = sel.value;
    sel.innerHTML = monedas.map(m => `<option value="${m}">${m}</option>`).join("");
    if (prev) sel.value = prev;
  });
}

function agregarItem() {
  const cont = document.getElementById("items");
  const div = document.createElement("div");
  div.className = "item";
  div.innerHTML = `
    <div>
      <label>Descripción</label>
      <input class="item-desc" placeholder="Ej: Servicio de diseño">
    </div>
    <div>
      <label>Monto</label>
      <input class="item-monto" type="number" step="0.01" value="0">
    </div>
    <div>
      <label>Moneda</label>
      <select class="item-moneda">
        ${monedas.map(m => `<option value="${m}">${m}</option>`).join("")}
      </select>
    </div>
    <button class="danger" onclick="this.parentElement.remove()">✕</button>
  `;
  cont.appendChild(div);
}

// ---------- Cálculo principal ----------
function calcular() {
  const destino = document.getElementById("monedaDestino").value;
  const pasarelaSel = document.getElementById("pasarela").value;
  const comisionCustom = parseFloat(document.getElementById("comisionCustom").value) || 0;
  const impuestoPct = parseFloat(document.getElementById("impuesto").value) || 0;
  const pasoRedondeo = document.getElementById("redondeo").value;

  const items = [...document.querySelectorAll(".item")].map(el => ({
    desc: el.querySelector(".item-desc").value || "Ítem",
    monto: parseFloat(el.querySelector(".item-monto").value) || 0,
    moneda: el.querySelector(".item-moneda").value
  })).filter(i => i.monto > 0);

  if (items.length === 0) {
    document.getElementById("resultado").innerHTML =
      '<p class="error">Añade al menos un ítem con monto mayor a 0.</p>';
    return;
  }

  // Convertir cada ítem a la moneda destino
  const itemsConvertidos = items.map(i => ({
    ...i,
    enDestino: convertir(i.monto, i.moneda, destino)
  }));

  const subtotal = itemsConvertidos.reduce((s, i) => s + i.enDestino, 0);

  // Comisión
  let comision = 0;
  if (pasarelaSel === "custom") {
    comision = subtotal * comisionCustom / 100;
  } else if (pasarelas[pasarelaSel]) {
    const p = pasarelas[pasarelaSel];
    comision = subtotal * p.pct / 100
             + convertir(p.fijo, p.monedaFijo, destino);
  }

  // Impuesto sobre (subtotal + comisión)
  const baseImpuesto = subtotal + comision;
  const impuesto = baseImpuesto * impuestoPct / 100;

  const totalBruto = subtotal + comision + impuesto;
  const totalFinal = redondear(totalBruto, pasoRedondeo);

  // Render resultado
  const lineas = itemsConvertidos.map(i => `
    <div class="linea">
      <span>${i.desc} (${i.monto} ${i.moneda})</span>
      <span>${fmt(i.enDestino, destino)}</span>
    </div>
  `).join("");

  document.getElementById("resultado").innerHTML = `
    <div class="resultado">
      ${lineas}
      <div class="linea"><span>Subtotal</span><span>${fmt(subtotal, destino)}</span></div>
      <div class="linea"><span>Comisión</span><span>${fmt(comision, destino)}</span></div>
      <div class="linea"><span>Impuesto (${impuestoPct}%)</span><span>${fmt(impuesto, destino)}</span></div>
      <div class="linea total"><span>TOTAL A COBRAR</span><span>${fmt(totalFinal, destino)}</span></div>
    </div>
  `;

  document.getElementById("tasaInfo").textContent =
    `Tasas actualizadas: ${ultimaActualizacionTasas ?? "respaldo local"} · Base USD`;

  // Guardar en historial
  guardarHistorial({
    fecha: new Date().toISOString(),
    destino,
    items: itemsConvertidos,
    subtotal,
    comision,
    impuesto,
    total: totalFinal
  });
}

// ---------- Historial ----------
const HIST_KEY = "historial_cobros";

function guardarHistorial(entrada) {
  const hist = JSON.parse(localStorage.getItem(HIST_KEY) || "[]");
  hist.unshift(entrada);
  localStorage.setItem(HIST_KEY, JSON.stringify(hist.slice(0, 20)));
  renderHistorial();
}

function renderHistorial() {
  const hist = JSON.parse(localStorage.getItem(HIST_KEY) || "[]");
  const cont = document.getElementById("historial");
  if (hist.length === 0) {
    cont.innerHTML = '<p class="tasa-info">Sin cotizaciones guardadas aún.</p>';
    return;
  }
  cont.innerHTML = hist.map(h => `
    <div class="historial-item">
      <div>
        <strong>${fmt(h.total, h.destino)}</strong>
        <div class="tasa-info">${new Date(h.fecha).toLocaleString("es-ES")}</div>
      </div>
      <div class="tasa-info">${h.items.length} ítem(s)</div>
    </div>
  `).join("");
}

function limpiarHistorial() {
  if (confirm("¿Borrar todo el historial?")) {
    localStorage.removeItem(HIST_KEY);
    renderHistorial();
  }
}

// ---------- Eventos ----------
document.getElementById("pasarela").addEventListener("change", e => {
  document.getElementById("customComisionWrap").style.display =
    e.target.value === "custom" ? "block" : "none";
});

// ---------- Inicio ----------
(async function init() {
  await obtenerTasas();
  agregarItem();
  renderHistorial();
})();
</script>
</body>
</html>