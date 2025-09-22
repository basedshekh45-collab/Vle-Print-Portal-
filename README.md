# Vle-Print-Portal-
Vle Print Portal 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Baset Print Portal</title>
<style>
  body{font-family:sans-serif;margin:0;background:#f7f7fb;color:#111;}
  header{padding:16px;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,0.1);}
  header h1{margin:0;font-size:24px;color:#0f6efd;}
  .container{max-width:1040px;margin:0 auto;padding:16px;}
  input,select,textarea,button{padding:8px;border-radius:6px;border:1px solid #ccc;}
  button{background:#0f6efd;color:#fff;border:none;cursor:pointer;}
  .card{background:#fff;padding:12px;border-radius:10px;box-shadow:0 4px 12px rgba(0,0,0,0.05);margin-bottom:12px;}
  .services{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px;}
</style>
</head>
<body>
<header class="container"><h1>Baset Print Portal</h1></header>
<div class="container">
  <div style="margin-bottom:12px;">
    <input id="searchService" placeholder="Search service..." style="width:60%;">
    <select id="categoryFilter">
      <option value="all">All Categories</option>
      <option value="aadhaar">Aadhaar Services</option>
      <option value="pan">PAN Card Services</option>
      <option value="vehicle">Vehicle & Driving</option>
      <option value="ration">Ration Card</option>
      <option value="voter">Voter Card</option>
      <option value="electricity">Electricity Bill</option>
      <option value="farmer">Farmer Services</option>
      <option value="other">Other Digital Services</option>
    </select>
  </div>
  <div id="servicesList" class="services"></div>

  <div class="card" id="orderSection">
    <h2>Quick Order / Demo Print</h2>
    <form id="orderForm">
      <label>Name</label><input type="text" id="name" required><br>
      <label>Mobile</label><input type="text" id="phone" required><br>
      <label>Service</label><select id="product"></select><br>
      <label>Additional Info</label><textarea id="info"></textarea><br>
      <button type="button" onclick="submitOrder()">Place Order & Demo Print</button>
    </form>
    <div id="printDemo" style="margin-top:12px;color:#555;font-size:13px;"></div>
  </div>
</div>

<script>
const SERVICES=[
  {cat:'aadhaar',title:'Fingerprint 1',code:'aad_fp1'},
  {cat:'aadhaar',title:'Aadhaar OTP',code:'aad_otp'},
  {cat:'pan',title:'PAN Details',code:'pan_details'},
  {cat:'vehicle',title:'Vehicle RC PDF',code:'rc_pdf'},
  {cat:'ration',title:'Ration Card Print',code:'ration_pdf'},
  {cat:'voter',title:'Voter ID PDF',code:'voter_pdf'},
  {cat:'electricity',title:'Electricity Bill PDF',code:'bill_pdf'},
  {cat:'farmer',title:'PM Kisan Status',code:'pmkisan'},
  {cat:'other',title:'e-Shram Card',code:'eshram'}
];
const servicesList=document.getElementById('servicesList');
const searchInput=document.getElementById('searchService');
const categoryFilter=document.getElementById('categoryFilter');
const productSelect=document.getElementById('product');

function renderServices(){
  const q=searchInput.value.toLowerCase();
  const cat=categoryFilter.value;
  servicesList.innerHTML='';
  const filtered=SERVICES.filter(s=>{
    if(cat!=='all' && s.cat!==cat) return false;
    if(q && !s.title.toLowerCase().includes(q)) return false;
    return true;
  });
  filtered.forEach(s=>{
    const div=document.createElement('div');
    div.className='card';
    div.innerHTML=`<strong>${s.title}</strong><br>
      <button onclick="requestService('${s.title}','${s.code}')">Request / Print</button>`;
    servicesList.appendChild(div);
  });
}
function requestService(title,code){
  // add to order form
  let opt=Array.from(productSelect.options).find(o=>o.value===code);
  if(!opt){opt=document.createElement('option');opt.value=code;opt.text=title;productSelect.add(opt);}
  productSelect.value=code;
  document.getElementById('name').focus();
}
function submitOrder(){
  const name=document.getElementById('name').value;
  const phone=document.getElementById('phone').value;
  const service=productSelect.value;
  if(!name || !phone || !service){alert('Fill all required fields'); return;}
  const appId='BP'+Date.now().toString().slice(-6);
  document.getElementById('printDemo').innerHTML=`<strong>Demo Print Ready</strong><br>
    Application ID: ${appId}<br>
    Name: ${name}<br>Service: ${service}<br>
    <button onclick="window.print()">Print This Page</button>`;
}
searchInput.addEventListener('input',renderServices);
categoryFilter.addEventListener('change',renderServices);
renderServices();
</script>
</body>
</html>
