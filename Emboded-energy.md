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
    input{width:90px; padding:4px;}
    .section{margin-top:20px; padding:12px; border:1px solid #ddd; border-radius:8px;}
    .totalBox{margin-top:18px; font-size:18px; font-weight:bold; padding:12px; background:#f9f9f9; border:1px solid #ccc; border-radius:8px;}
    .btn{padding:10px 14px; border:none; background:#333; color:white; border-radius:6px; cursor:pointer;}
    .btn:hover{background:#000;}
    .small{font-size:13px; color:#555;}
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
      <td><input id="rhoAcrylic" value="1180"></td>
      <td><input id="eeAcrylic" value="100"></td>
    </tr>
    <tr>
      <td>Steel</td>
      <td><input id="rhoSteel" value="7850"></td>
      <td><input id="eeSteel" value="25"></td>
    </tr>
    <tr>
      <td>Foam Board</td>
      <td><input id="rhoFoam" value="250"></td>
      <td><input id="eeFoam" value="90"></td>
    </tr>
    <tr>
      <td>PLA</td>
      <td><input id="rhoPLA" value="1250"></td>
      <td><input id="eePLA" value="55"></td>
    </tr>
    <tr>
      <td>Aluminium</td>
      <td><input id="rhoAl" value="2700"></td>
      <td><input id="eeAl" value="200"></td>
    </tr>
    <tr>
      <td>Motor (assumed)</td>
      <td class="small">Not needed</td>
      <td><input id="eeMotor" value="70"></td>
    </tr>
    <tr>
      <td>Adapter (assumed)</td>
      <td class="small">Not needed</td>
      <td><input id="eeAdapter" value="100"></td>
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
      <td><input id="cBaseL" value="0.04"></td>
      <td><input id="cBaseB" value="0.20"></td>
      <td><input id="cThick" value="0.004"></td>
    </tr>
    <tr>
      <td>Left/Right wall (each)</td>
      <td><input id="cLRL" value="0.10"></td>
      <td><input id="cLRB" value="0.04"></td>
      <td><input id="cThick2" value="0.004"></td>
    </tr>
    <tr>
      <td>Front/Back wall (each)</td>
      <td><input id="cFBL" value="0.20"></td>
      <td><input id="cFBB" value="0.10"></td>
      <td><input id="cThick3" value="0.004"></td>
    </tr>
  </table>

  <h3>2) Motors</h3>
  <table>
    <tr><th>Motor</th><th>Mass (kg)</th></tr>
    <tr><td>100 RPM Gear Motor</td><td><input id="mMotor1" value="0.20"></td></tr>
    <tr><td>Fan DC Motor (no gear)</td><td><input id="mMotor2" value="0.06"></td></tr>
  </table>

  <h3>3) Adapters</h3>
  <table>
    <tr><th>Adapter</th><th>Mass (kg)</th></tr>
    <tr><td>5V 2A</td><td><input id="mAd1" value="0.12"></td></tr>
    <tr><td>12V 2A</td><td><input id="mAd2" value="0.18"></td></tr>
  </table>

  <h3>4) Foam Board</h3>
  <table>
    <tr><th>Part</th><th>L</th><th>B</th><th>Thickness</th></tr>
    <tr>
      <td>Base</td>
      <td><input id="fBaseL" value="0.30"></td>
      <td><input id="fBaseB" value="0.35"></td>
      <td><input id="fBaseT" value="0.008"></td>
    </tr>
    <tr>
      <td>Frame strip width (assumed)</td>
      <td colspan="3"><input id="frameStripW" value="0.08"> (m)</td>
    </tr>
    <tr>
      <td>Frame size</td>
      <td><input id="frameL" value="0.32"></td>
      <td><input id="frameB" value="0.10"></td>
      <td><input id="frameT" value="0.008"></td>
    </tr>
    <tr>
      <td>Stand (each)</td>
      <td><input id="standL" value="0.11"></td>
      <td><input id="standB" value="0.08"></td>
      <td><input id="standT" value="0.008"></td>
    </tr>
  </table>

  <h3>5) Gears (PLA)</h3>
  <table>
    <tr><th>Gear</th><th>Diameter (m)</th><th>Thickness (m)</th><th>Solid factor</th></tr>
    <tr>
      <td>Small Gear</td>
      <td><input id="gSmallD" value="0.08"></td>
      <td><input id="gT" value="0.005"></td>
      <td><input id="gSolid" value="0.70"></td>
    </tr>
    <tr>
      <td>Big Gear</td>
      <td><input id="gBigD" value="0.1176"></td>
      <td><input id="gT2" value="0.005"></td>
      <td><input id="gSolid2" value="0.70"></td>
    </tr>
  </table>

  <h3>6) Wand (PLA)</h3>
  <table>
    <tr><th>Parameter</th><th>Value</th></tr>
    <tr><td>No. of arms</td><td><input id="wArms" value="6"></td></tr>
    <tr><td>Arm length (m)</td><td><input id="wArmL" value="0.07"></td></tr>
    <tr><td>Arm width (m)</td><td><input id="wArmW" value="0.01"></td></tr>
    <tr><td>Thickness (m)</td><td><input id="wT" value="0.005"></td></tr>
    <tr><td>Ring radius (m)</td><td><input id="wRingR" value="0.02"></td></tr>
    <tr><td>Ring band width (m)</td><td><input id="wBand" value="0.003"></td></tr>
  </table>

  <h3>7) Aluminium Shaft</h3>
  <table>
    <tr><th>Length (m)</th><th>Diameter (m)</th></tr>
    <tr>
      <td><input id="sL" value="0.07"></td>
      <td><input id="sD" value="0.008"></td>
    </tr>
  </table>

</div>

<button class="btn" onclick="calculate()">Calculate Total Energy</button>

<div class="section">
  <h2>Results</h2>
  <table id="resultTable">
    <tr><th>Component</th><th>Mass (kg)</th><th>EE (MJ/kg)</th><th>Energy (MJ)</th></tr>
  </table>

  <div class="totalBox" id="totalBox">Total Embodied Energy: -- MJ</div>
</div>

<script>
function num(id){ return parseFloat(document.getElementById(id).value); }

function addRow(table, name, mass, ee, energy){
  const row = table.insertRow(-1);
  row.insertCell(0).innerText = name;
  row.insertCell(1).innerText = mass.toFixed(4);
  row.insertCell(2).innerText = ee.toFixed(2);
  row.insertCell(3).innerText = energy.toFixed(3);
}

function calculate(){
  const table = document.getElementById("resultTable");
  table.innerHTML = "<tr><th>Component</th><th>Mass (kg)</th><th>EE (MJ/kg)</th><th>Energy (MJ)</th></tr>";

  // constants
  const rhoA = num("rhoAcrylic"), eeA = num("eeAcrylic");
  const rhoS = num("rhoSteel"), eeS = num("eeSteel");
  const rhoF = num("rhoFoam"), eeF = num("eeFoam");
  const rhoPLA = num("rhoPLA"), eePLA = num("eePLA");
  const rhoAl = num("rhoAl"), eeAl = num("eeAl");
  const eeMotor = num("eeMotor");
  const eeAdapter = num("eeAdapter");

  let totalEnergy = 0;

  // 1) Acrylic container volume
  const Vbase = num("cBaseL") * num("cBaseB") * num("cThick");
  const VLR = 2 * (num("cLRL") * num("cLRB") * num("cThick2"));
  const VFB = 2 * (num("cFBL") * num("cFBB") * num("cThick3"));
  const Vcontainer = Vbase + VLR + VFB;

  const mContainer = rhoA * Vcontainer;
  const eContainer = mContainer * eeA;
  addRow(table, "Acrylic Container", mContainer, eeA, eContainer);
  totalEnergy += eContainer;

  // 2) Motors
  const mMotor1 = num("mMotor1"), mMotor2 = num("mMotor2");
  const eMotor1 = mMotor1 * eeMotor;
  const eMotor2 = mMotor2 * eeMotor;
  addRow(table, "Motor 1 (100 RPM Gear)", mMotor1, eeMotor, eMotor1);
  addRow(table, "Motor 2 (Fan DC)", mMotor2, eeMotor, eMotor2);
  totalEnergy += (eMotor1 + eMotor2);

  // 3) Adapters
  const mAd1 = num("mAd1"), mAd2 = num("mAd2");
  const eAd1 = mAd1 * eeAdapter;
  const eAd2 = mAd2 * eeAdapter;
  addRow(table, "Adapter 5V 2A", mAd1, eeAdapter, eAd1);
  addRow(table, "Adapter 12V 2A", mAd2, eeAdapter, eAd2);
  totalEnergy += (eAd1 + eAd2);

  // 4) Foam board
  const VfBase = num("fBaseL") * num("fBaseB") * num("fBaseT");
  const mfBase = rhoF * VfBase;
  const efBase = mfBase * eeF;
  addRow(table, "Foam Base", mfBase, eeF, efBase);
  totalEnergy += efBase;

  const Pframe = 2 * (num("frameL") + num("frameB"));
  const Aframe = num("frameStripW") * num("frameT");
  const VfFrame = Aframe * Pframe;
  const mfFrame = rhoF * VfFrame;
  const efFrame = mfFrame * eeF;
  addRow(table, "Foam Frame", mfFrame, eeF, efFrame);
  totalEnergy += efFrame;

  const Vstand = num("standL") * num("standB") * num("standT");
  const V2stands = 2 * Vstand;
  const mStands = rhoF * V2stands;
  const eStands = mStands * eeF;
  addRow(table, "Foam Stands (2)", mStands, eeF, eStands);
  totalEnergy += eStands;

  // 5) Gears
  const tG = num("gT");
  const solid1 = num("gSolid"), solid2 = num("gSolid2");
  const Vsmall = Math.PI * Math.pow(num("gSmallD")/2, 2) * tG * solid1;
  const Vbig = Math.PI * Math.pow(num("gBigD")/2, 2) * num("gT2") * solid2;

  const mSmall = rhoPLA * Vsmall;
  const eSmall = mSmall * eePLA;
  const mBig = rhoPLA * Vbig;
  const eBig = mBig * eePLA;

  addRow(table, "Small Gear (PLA)", mSmall, eePLA, eSmall);
  addRow(table, "Big Gear (PLA)", mBig, eePLA, eBig);
  totalEnergy += (eSmall + eBig);

  // 6) Wand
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

  // 7) Aluminium shaft
  const r = num("sD")/2;
  const Vshaft = Math.PI * r * r * num("sL");
  const mshaft = rhoAl * Vshaft;
  const eshaft = mshaft * eeAl;

  addRow(table, "Aluminium Shaft", mshaft, eeAl, eshaft);
  totalEnergy += eshaft;

  document.getElementById("totalBox").innerText =
    "Total Embodied Energy: " + totalEnergy.toFixed(3) + " MJ";
}
</script>

</body>
</html>
