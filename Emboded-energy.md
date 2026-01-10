<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Embodied Energy Calculator - Bubble Blowing Machine</title>
  <style>
    body{font-family:Arial, sans-serif; margin:20px; line-height:1.4;}
    h1{margin-bottom:5px;}
    .note{color:#444; font-size:14px;}
    table{width:100%; border-collapse:collapse; margin-top:15px;}
    th, td{border:1px solid #ccc; padding:8px; text-align:left; font-size:14px;}
    th{background:#f2f2f2;}
    input{width:110px; padding:4px;}
    .section{margin-top:20px; padding:12px; border:1px solid #ddd; border-radius:8px;}
    .totalBox{margin-top:18px; font-size:18px; font-weight:bold; padding:12px; background:#f9f9f9; border:1px solid #ccc; border-radius:8px;}
    .btn{padding:10px 14px; border:none; background:#333; color:white; border-radius:6px; cursor:pointer;}
    .btn:hover{background:#000;}
    .small{font-size:13px; color:#555;}
    .error{color:#b00020; font-weight:bold; margin-top:10px;}
  </style>
</head>
<body>

<h1>Embodied Energy Calculator</h1>
<div class="note">
  Project: <b>Automatic Bubble Blowing Machine</b> <br/>
  Units: Length in <b>m</b>, Thickness in <b>m</b>, Mass in <b>kg</b>, Energy in <b>MJ</b>
</div>

<div class="section">
  <h2>Material Constants (Editable)</h2>
  <table>
    <tr><th>Material</th><th>Density (kg/m³)</th><th>Embodied Energy (MJ/kg)</th></tr>
    <tr>
      <td>Acrylic (PMMA)</td>
      <td><input type="number" step="any" id="rhoAcrylic" value="1180"></td>
      <td><input type="number" step="any" id="eeAcrylic" value="100"></td>
    </tr>
    <tr>
      <td>Steel</td>
      <td><input type="number" step="any" id="rhoSteel" value="7850"></td>
      <td><input type="number" step="any" id="eeSteel" value="25"></td>
    </tr>
    <tr>
      <td>Foam Board</td>
      <td><input type="number" step="any" id="rhoFoam" value="250"></td>
      <td><input type="number" step="any" id="eeFoam" value="90"></td>
    </tr>
    <tr>
      <td>PLA</td>
      <td><input type="number" step="any" id="rhoPLA" value="1250"></td>
      <td><input type="number" step="any" id="eePLA" value="55"></td>
    </tr>
    <tr>
      <td>Aluminium</td>
      <td><input type="number" step="any" id="rhoAl" value="2700"></td>
      <td><input type="number" step="any" id="eeAl" value="200"></td>
    </tr>
    <tr>
      <td>Motor (assumed)</td>
      <td class="small">Not needed</td>
      <td><input type="number" step="any" id="eeMotor" value="70"></td>
    </tr>
    <tr>
      <td>Adapter (assumed)</td>
      <td class="small">Not needed</td>
      <td><input type="number" step="any" id="eeAdapter" value="100"></td>
    </tr>
  </table>
</div>

<div class="section">
  <h2>Inputs (Editable)</h2>
  <p class="small">All lengths in meters (m). Example: 4 cm = 0.04 m, 8 mm = 0.008 m</p>

  <h3>1) Acrylic Container</h3>
  <table>
    <tr><th>Part</th><th>L</th><th>B</th><th>Thickness</th></tr>
    <tr>
      <td>Base</td>
      <td><input type="number" step="any" id="cBaseL" value="0.04"></td>
      <td><input type="number" step="any" id="cBaseB" value="0.20"></td>
      <td><input type="number" step="any" id="cThick" value="0.004"></td>
    </tr>
    <tr>
      <td>Left/Right wall (each)</td>
      <td><input type="number" step="any" id="cLRL" value="0.10"></td>
      <td><input type="number" step="any" id="cLRB" value="0.04"></td>
      <td><input type="number" step="any" id="cThick2" value="0.004"></td>
    </tr>
    <tr>
      <td>Front/Back wall (each)</td>
      <td><input type="number" step="any" id="cFBL" value="0.20"></td>
      <td><input type="number" step="any" id="cFBB" value="0.10"></td>
      <td><input type="number" step="any" id="cThick3" value="0.004"></td>
    </tr>
  </table>

  <h3>2) Motors</h3>
  <table>
    <tr><th>Motor</th><th>Mass (kg)</th></tr>
    <tr><td>100 RPM Gear Motor</td><td><input type="number" step="any" id="mMotor1" value="0.20"></td></tr>
    <tr><td>Fan DC Motor (no gear)</td><td><input type="number" step="any" id="mMotor2" value="0.06"></td></tr>
  </table>

  <h3>3) Adapters</h3>
  <table>
    <tr><th>Adapter</th><th>Mass (kg)</th></tr>
    <tr><td>5V 2A</td><td><input type="number" step="any" id="mAd1" value="0.12"></td></tr>
    <tr><td>12V 2A</td><td><input type="number" step="any" id="mAd2" value="0.18"></td></tr>
  </table>

  <h3>4) Foam Board</h3>
  <table>
    <tr><th>Part</th><th>L</th><th>B</th><th>Thickness</th></tr>
    <tr>
      <td>Base</td>
      <td><input type="number" step="any" id="fBaseL" value="0.30"></td>
      <td><input type="number" step="any" id="fBaseB" value="0.35"></td>
      <td><input type="number" step="any" id="fBaseT" value="0.008"></td>
    </tr>
    <tr>
      <td>Frame strip width (assumed)</td>
      <td colspan="3"><input type="number" step="any" id="frameStripW" value="0.08"> (m)</td>
    </tr>
    <tr>
      <td>Frame size</td>
      <td><input type="number" step="any" id="frameL" value="0.32"></td>
      <td><input type="number" step="any" id="frameB" value="0.10"></td>
      <td><input type="number" step="any" id="frameT" value="0.008"></td>
    </tr>
    <tr>
      <td>Stand (each)</td>
      <td><input type="number" step="any" id="standL" value="0.11"></td>
      <td><input type="number" step="any" id="standB" value="0.08"></td>
      <td><input type="number" step="any" id="standT" value="0.008"></td>
    </tr>
  </table>

  <h3>5) Gears (PLA)</h3>
  <table>
    <tr><th>Gear</th><th>Diameter (m)</th><th>Thickness (m)</th><th>Solid factor</th></tr>
    <tr>
      <td>Small Gear</td>
      <td><input type="number" step="any" id="gSmallD" value="0.08"></td>
      <td><input type="number" step="any" id="gT" value="0.005"></td>
      <td><input type="number" step="any" id="gSolid" value="0.70"></td>
    </tr>
    <tr>
      <td>Big Gear</td>
      <td><input type="number" step="any" id="gBigD" value="0.1176"></td>
      <td><input type="number" step="any" id="gT2" value="0.005"></td>
      <td><input type="number" step="any" id="gSolid2" value="0.70"></td>
    </tr>
  </table>

  <h3>6) Wand (PLA)</h3>
  <table>
    <tr><th>Parameter</th><th>Value</th></tr>
    <tr><td>No. of arms</td><td><input type="number" step="1" id="wArms" value="6"></td></tr>
    <tr><td>Arm length (m)</td><td><input type="number" step="any" id="wArmL" value="0.07"></td></tr>
    <tr><td>Arm width (m)</td><td><input type="number" step="any" id="wArmW" value="0.01"></td></tr>
    <tr><td>Thickness (m)</td><td><input type="number" step="any" id="wT" value="0.005"></td></tr>
    <tr><td>Ring radius (m)</td><td><input type="number" step="any" id="wRingR" value="0.02"></td></tr>
    <tr><td>Ring band width (m)</td><td><input type="number" step="any" id="wBand" value="0.003"></td></tr>
  </table>

  <h3>7) Aluminium Shaft</h3>
  <table>
    <tr><th>Length (m)</th><th>Diameter (m)</th></tr>
    <tr>
      <td><input type="number" step="any" id="sL" value="0.07"></td>
      <td><input type="number" step="any" id="sD" value="0.008"></td>
    </tr>
  </table>

</div>

<button class="btn" id="calcBtn">Calculate Total Energy</button>
<div id="errorBox" class="error"></div>

<div class="section">
  <h2>Results</h2>
  <table id="resultTable">
    <tr><th>Component</th><th>Mass (kg)</th><th>EE (MJ/kg)</th><th>Energy (MJ)</th></tr>
  </table>
  <div class="totalBox" id="totalBox">Total Embodied Energy: -- MJ</div>
</div>

<script>
  // Safely get numeric values (prevents NaN killing output)
  function num(id){
    const el = document.getElementById(id);
    if(!el) throw new Error("Missing input id: " + id);
    const v = parseFloat(el.value);
    if(Number.isNaN(v)) throw new Error("Invalid number in: " + id);
    return v;
  }

  function addRow(table, name, mass, ee, energy){
    const row = table.insertRow(-1);
    row.insertCell(0).innerText = name;
    row.insertCell(1).innerText = mass.toFixed(4);
    row.insertCell(2).innerText = ee.toFixed(2);
    row.insertCell(3).innerText = energy.toFixed(3);
  }

  function calculate(){
    const errorBox = document.getElementById("errorBox");
    errorBox.innerText = "";

    const table = document.getElementById("resultTable");
    table.innerHTML = "<tr><th>Component</th><th>Mass (kg)</th><th>EE (MJ/kg)</th><th>Energy (MJ)</th></tr>";

    try {
      const rhoA = num("rhoAcrylic"), eeA = num("eeAcrylic");
      const rhoF = num("rhoFoam"), eeF = num("eeFoam");
      const rhoPLA = num("rhoPLA"), eePLA = num("eePLA");
      const rhoAl = num("rhoAl"), eeAl = num("eeAl");
      const eeMotor = num("eeMotor");
      const eeAdapter = num("eeAdapter");

      let totalEnergy = 0;

      // Acrylic container
      const Vbase = num("cBaseL") * num("cBaseB") * num("cThick");
      const VLR = 2 * (num("cLRL") * num("cLRB") * num("cThick2"));
      const VFB = 2 * (num("cFBL") * num("cFBB") * num("cThick3"));
      const Vcontainer = Vbase + VLR + VFB;
      const mContainer = rhoA * Vcontainer;
      const eContainer = mContainer * eeA;
      addRow(table, "Acrylic Container", mContainer, eeA, eContainer);
      totalEnergy += eContainer;

      // Motors
      const mMotor1 = num("mMotor1"), mMotor2 = num("mMotor2");
      const eMotor1 = mMotor1 * eeMotor;
      const eMotor2 = mMotor2 * eeMotor;
      addRow(table, "Motor 1 (100 RPM Gear)", mMotor1, eeMotor, eMotor1);
      addRow(table, "Motor 2 (Fan DC)", mMotor2, eeMotor, eMotor2);
      totalEnergy += (eMotor1 + eMotor2);

      // Adapters
      const mAd1 = num("mAd1"), mAd2 = num("mAd2");
      const eAd1 = mAd1 * eeAdapter;
      const eAd2 = mAd2 * eeAdapter;
      addRow(table, "Adapter 5V 2A", mAd1, eeAdapter, eAd1);
      addRow(table, "Adapter 12V 2A", mAd2, eeAdapter, eAd2);
      totalEnergy += (eAd1 + eAd2);

      // Foam base
      const VfBase = num("fBaseL") * num("fBaseB") * num("fBaseT");
      const mfBase = rhoF * VfBase;
      const efBase = mfBase * eeF;
      addRow(table, "Foam Base", mfBase, eeF, efBase);
      totalEnergy += efBase;

      // Foam frame
      const Pframe = 2 * (num("frameL") + num("frameB"));
      const Aframe = num("frameStripW") * num("frameT");
      const VfFrame = Aframe * Pframe;
      const mfFrame = rhoF * VfFrame;
      const efFrame = mfFrame * eeF;
      addRow(table, "Foam Frame", mfFrame, eeF, efFrame);
      totalEnergy += efFrame;

      // Foam stands
      const Vstand = num("standL") * num("standB") * num("standT");
      const V2stands = 2 * Vstand;
      const mStands = rhoF * V2stands;
      const eStands = mStands * eeF;
      addRow(table, "Foam Stands (2)", mStands, eeF, eStands);
      totalEnergy += eStands;

      // Gears
      const solid1 = num("gSolid"), solid2 = num("gSolid2");
      const Vsmall = Math.PI * Math.pow(num("gSmallD")/2, 2) * num("gT") * solid1;
      const Vbig = Math.PI * Math.pow(num("gBigD")/2, 2) * num("gT2") * solid2;
      const mSmall = rhoPLA * Vsmall;
      const mBig = rhoPLA * Vbig;
      const eSmall = mSmall * eePLA;
      const eBig = mBig * eePLA;
      addRow(table, "Small Gear (PLA)", mSmall, eePLA, eSmall);
      addRow(table, "Big Gear (PLA)", mBig, eePLA, eBig);
      totalEnergy += (eSmall + eBig);

      // Wand
      const arms = num("wArms");
      const Varm = arms * (num("wArmL") * num("wArmW") * num("wT"));
      const Cring = 2 * Math.PI * num("wRingR");
      const Aring = num("wBand") * num("wT");
      const Vring = arms * (Cring * Aring);
      const Vwand = Varm + Vring;
      const mwand = rhoPLA * Vwand;
      const ewand = mwand * eePLA;
      addRow(table, "Wand (PLA)", mwand, eePLA, ewand);
      totalEnergy += ewand;

      // Aluminium shaft
      const r = num("sD") / 2;
      const Vshaft = Math.PI * r * r * num("sL");
      const mshaft = rhoAl * Vshaft;
      const eshaft = mshaft * eeAl;
      addRow(table, "Aluminium Shaft", mshaft, eeAl, eshaft);
      totalEnergy += eshaft;

      document.getElementById("totalBox").innerText =
        "Total Embodied Energy: " + totalEnergy.toFixed(3) + " MJ";

    } catch (err) {
      errorBox.innerText = "ERROR: " + err.message;
      document.getElementById("totalBox").innerText = "Total Embodied Energy: -- MJ";
    }
  }

  // ✅ WORKS ON GITHUB PAGES: calculate on load and on input change
  document.addEventListener("DOMContentLoaded", () => {
    document.getElementById("calcBtn").addEventListener("click", calculate);
    document.querySelectorAll("input").forEach(inp => {
      inp.addEventListener("input", calculate);
    });
    calculate(); // auto-run once
  });
</script>

</body>
</html>
