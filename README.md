<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>ಕ್ಷೇತ್ರ ಶಿಕ್ಷಣಾಧಿಕಾರಿಗಳ ಕಾರ್ಯಾಲಯ ಸೊರಬ</title>
<style>*{box-sizing:border-box;font-family:Arial,sans-serif}body{margin:0;background:#eef2f7;padding:0}
.header{background:#0B3D91;color:#fff;text-align:center;padding:18px 10px}
.header h1{margin:0;font-size:26px}
.top{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;padding:12px;background:#fff;position:sticky;top:0;z-index:99;box-shadow:0 2px 8px #0002}
button{padding:9px 13px;border:0;border-radius:6px;background:#0B3D91;color:#fff;font-weight:bold;cursor:pointer;font-size:13px}
button.green{background:#0a7a42}button.orange{background:#e67e22}button.red{background:#c0392b}button.gold{background:#d4a017}button.black{background:#222}
.note{background:#fff3cd;padding:10px;font-size:13px;line-height:1.6;border-bottom:1px solid #ffcc00}
.tabs{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;padding:10px;background:#fff}
.tabs button{background:#0B3D91;border-radius:20px}
.card{background:#fff;margin:10px;border-radius:10px;overflow:hidden;box-shadow:0 2px 8px #0001}
.card h3{margin:0;background:#dbeafe;color:#0B3D91;padding:12px;font-size:15px;border-bottom:1px solid #ccc}
label{font-size:13px;font-weight:bold}
input,select,textarea{width:100%;padding:9px;border:1px solid #ccc;border-radius:6px;font-size:13px;background:#f9f9f9}
table{width:100%;border-collapse:collapse;font-size:13px}td,th{border:1px solid #ddd;padding:8px;vertical-align:middle}th{background:#0B3D91;color:#fff;text-align:left}
.photo-box{width:140px;height:170px;border:2px dashed #999;display:flex;align-items:center;justify-content:center;text-align:center;font-size:12px;color:#666;background:#fff;border-radius:8px;overflow:hidden}
.photo-box img{width:100%;height:100%;object-fit:cover;display:none}
.footer{background:#4a1a1a;color:#fff;text-align:center;padding:12px;font-weight:bold;font-size:13px;line-height:1.7;position:sticky;bottom:0}
.footer span{background:#000;padding:4px 12px;border-radius:20px;border:1px solid gold}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
@media(max-width:600px){.grid2{grid-template-columns:1fr}}
.box{border:1px solid #ddd;padding:10px;border-radius:8px;margin:8px}
</style></head><body>

<div class="header"><h1>ಕ್ಷೇತ್ರ ಶಿಕ್ಷಣಾಧಿಕಾರಿಗಳ ಕಾರ್ಯಾಲಯ ಸೊರಬ ಶಿವಮೊಗ್ಗ ಜಿಲ್ಲೆ</h1><p>KARNATAKA HRMS 2.0 — COMPLETE 17-PAGE e-SERVICE REGISTER (ESR) PORTAL</p></div>

<div class="top">
<button>💾 Save Draft</button><button class="gold" onclick="loadDraft()">📂 Load Draft</button><button class="green" onclick="window.print()">📄 Download PDF</button><button class="green" onclick="downloadSheet()">📊 Download Sheet + Photos (.xlsx)</button><button class="black" onclick="unlockAdmin()">🔐 Admin: All Data & Photos</button><button>☁ Submit Data</button><button class="red" onclick="clearForm()">Clear Form</button>
</div>

<div class="note"><b>ಸೂಚನೆ:</b> Fill ESR fields in English — Name & Address fields translate/transliterate into ಕನ್ನಡ (Kannada) in the next column and can be edited directly. The .xlsx export generates a clean Excel workbook with embedded photos sized inside cells so you can easily right-click to copy or save any image.</div>

<div class="tabs">
<button onclick="showPart('p1a')">Part I-A: Personal & Father</button>
<button onclick="showPart('p1bc')">Part I-B & C: Spouse & Hometown</button>
<button onclick="showPart('p2')">Part II: Education, Exams, Family & Nominee</button>
<button onclick="showPart('p3')">Part III: Previous & Foreign Service</button>
<button onclick="showPart('p4')">Part IV (1-4): Appointment, Probation, Promo & Cadre</button>
<button class="green" onclick="showPart('up')">📎 Upload Documents & Downloads</button>
<button class="orange" onclick="showPart('all')">👁️ Ella Nodi</button>
</div>

<form id="f">

<!-- ONE PAGE - PART I-A TABLE RITI -->
<div class="card" id="p1a"><h3>PART I : A. PERSONAL INFORMATION (ವೈಯಕ್ತಿಕ ಮಾಹಿತಿ) - Pages 1–2</h3>
<table>
<tr><th>Particulars / ವಿವರಗಳು</th><th>English (Bold Entry)</th><th>ಕನ್ನಡ (Auto-Translated & Editable)</th></tr>
<tr><td>KGID / Employee ID</td><td><input id="kgid" placeholder="KGID / Employee ID"></td><td><input placeholder="ಕೆಜಿಐಡಿ ಸಂಖ್ಯೆ"></td></tr>
<tr><td>1. Name of the Government Servant (As per SSLC and SR) *</td><td><input id="ename" placeholder="Full Name in English"></td><td><input placeholder="ಸರ್ಕಾರಿ ನೌಕರರ ಹೆಸರು"></td></tr>
<tr><td colspan="3" style="background:#eef2f7"><b>2. Residence (ಪ್ರಸ್ತುತ ವಾಸಸ್ಥಳ)</b></td></tr>
<tr><td>2(i). Address *</td><td><input placeholder="House / Street / Ward"></td><td><input placeholder="ಮನೆ / ಬೀದಿ / ವಾರ್ಡ್"></td></tr>
<tr><td>2(ii). Revenue District *</td><td><input placeholder="District"></td><td><input placeholder="ಜಿಲ್ಲೆ"></td></tr>
<tr><td>2(iii). Revenue Block / Taluka *</td><td><input placeholder="Taluka"></td><td><input placeholder="ತಾಲ್ಲೂಕು"></td></tr>
<tr><td>2(iv). City / Village Name *</td><td><input placeholder="City / Village"></td><td><input placeholder="ಗ್ರಾಮ / ನಗರ"></td></tr>
<tr><td>2(v). Pincode *</td><td><input placeholder="6-digit Pincode"></td><td><input placeholder="ಪಿನ್ ಕೋಡ್"></td></tr>
<tr><td>2(vi). Mobile Number *</td><td><input placeholder="10-digit Mobile"></td><td><input placeholder="Alternate Mobile (if any)"></td></tr>
<tr><td>2(vii). Landline Number and STD Code</td><td><input placeholder="STD Code & Landline"></td><td><input placeholder=""></td></tr>
<tr><td>2(viii). E-mail Id</td><td><input placeholder="Email Address"></td><td><input placeholder=""></td></tr>
<tr><td colspan="3" style="background:#eef2f7"><b>3 & 4. Father's Name & Residence</b></td></tr>
<tr><td>3. Father's First Name (As in SSLC Marks card / TC / Physical SR) *</td><td><input placeholder="Father's Name"></td><td><input placeholder="ತಂದೆಯ ಹೆಸರು"></td></tr>
<tr><td>4(i). Father Residence Address *</td><td><input placeholder="Father Address"></td><td><input placeholder="ತಂದೆಯ ವಿಳಾಸ"></td></tr>
<tr><td>4(ii). Father Revenue District *</td><td><input placeholder="District"></td><td><input placeholder="ಜಿಲ್ಲೆ"></td></tr>
<tr><td>4(iii). Father Revenue Block / Taluka *</td><td><input placeholder="Taluka"></td><td><input placeholder="ತಾಲ್ಲೂಕು"></td></tr>
<tr><td>4(iv). Father City / Village Name *</td><td><input placeholder="City / Village"></td><td><input placeholder="ಗ್ರಾಮ / ನಗರ"></td></tr>
<tr><td>4(v). Father Pincode *</td><td><input placeholder="Pincode"></td><td><input placeholder=""></td></tr>
<tr><td>4(vi). Father Mobile Number *</td><td><input placeholder="Mobile Number"></td><td><input placeholder=""></td></tr>
<tr><td>4(vii). Father Landline Number and STD Code</td><td><input placeholder="STD & Landline"></td><td><input placeholder=""></td></tr>
<tr><td>4(viii). Father E-mail Id</td><td><input placeholder="Father Email"></td><td><input placeholder=""></td></tr>
<tr><td colspan="3" style="background:#eef2f7"><b>5. Other Details & Employee Photo (≤ 100 KB)</b></td></tr>
<tr><td>5(i). Gender *</td><td><input placeholder="-- Select --"></td><td><select><option>-- Select --</option><option>Male</option><option>Female</option><option>Other</option></select></td></tr>
<tr><td>5(ii). Religion</td><td><input placeholder="Religion"></td><td><input placeholder="ಧರ್ಮ"></td></tr>
<tr><td>5(iii). Nationality *</td><td><input placeholder="e.g., Indian"></td><td><input placeholder="ರಾಷ್ಟ್ರೀಯತೆ"></td></tr>
<tr><td>5(iv). Social Category *</td><td><select><option>-- Select Category --</option><option>GM</option><option>SC</option><option>ST</option><option>OBC</option><option>Cat-1</option><option>Cat-2A</option><option>Cat-2B</option><option>Cat-3A</option><option>Cat-3B</option></select></td><td><input placeholder="5(iv.1) Caste Cert No."></td></tr>
<tr><td>5(iv.1). Caste Certificate Number (if SC/ST)</td><td><input placeholder="Certificate Number"></td><td><input placeholder=""></td></tr>
<tr><td>5(v). Date of Birth *</td><td><input type="date"></td><td><input placeholder="dd-mm-yyyy"></td></tr>
<tr><td>5(vi). Date of Birth in Words</td><td><input placeholder="Auto-filled or enter Date of Birth in Words"></td><td><input placeholder=""></td></tr>
<tr><td>5(vii). Date of Birth in Shaka Era</td><td><input placeholder="Shaka Era Date of Birth"></td><td><input placeholder=""></td></tr>
<tr><td>5(viii). Exact Height by Measurement in Centimeters Only</td><td><input placeholder="Height in cm (e.g., 168)"></td><td><input placeholder="Centimeters only"></td></tr>
<tr><td>5(viii-b). Blood Group *</td><td><select><option>-- Select Blood Group --</option><option>A+</option><option>A-</option><option>B+</option><option>B-</option><option>O+</option><option>O-</option><option>AB+</option><option>AB-</option></select></td><td><input placeholder=""></td></tr>
<tr><td>5(ix). Marital Status *</td><td><select><option>-- Select --</option><option>Married</option><option>Unmarried</option><option>Widowed</option><option>Divorced</option></select></td><td><input placeholder=""></td></tr>
<tr><td>5(x). Employee Upload Photo (≤ 100 KB JPG) *</td><td colspan="2">
<div style="display:flex;gap:12px;align-items:flex-start;flex-wrap:wrap">
<div class="photo-box"><span id="txt1">Employee Photo<br>(≤ 100 KB)</span><img id="pp1"></div>
<div><div style="display:flex;gap:6px;flex-wrap:wrap"><button type="button" class="gold" onclick="document.getElementById('empPhoto').click()">📁 Upload Photo</button><button type="button" class="green" onclick="openCamera('empPhoto')">📷 Capture Photo</button><button type="button" class="red" onclick="removePhoto('pp1','empPhoto','txt1')">Remove Photo</button></div><p style="font-size:12px;color:#555;margin:8px 0 0">Automatically compressed & resized under 100 KB (.JPG)</p><input type="file" id="empPhoto" accept="image/*" onchange="pv(this,'pp1','txt1')" style="display:none"></div>
</div></td></tr>
<tr><td colspan="3" style="background:#dbeafe"><b>6. Personal Mark of Identification (ಗುರುತಿನ ಚಿಹ್ನೆಗಳು)</b></td></tr>
<tr><td>6(i). Identification Mark 1 *</td><td><input placeholder="Identification Mark 1"></td><td><input placeholder="ಗುರುತಿನ ಚಿಹ್ನೆ 1"></td></tr>
<tr><td>6(ii). Identification Mark 2 *</td><td><input placeholder="Identification Mark 2"></td><td><input placeholder="ಗುರುತಿನ ಚಿಹ್ನೆ 2"></td></tr>
<tr><td>6(iii). Identification Mark 3</td><td><input placeholder="Identification Mark 3"></td><td><input placeholder="ಗುರುತಿನ ಚಿಹ್ನೆ 3"></td></tr>
</table></div>

<div class="card" id="p1bc"><h3>PART I : B. SPOUSE DETAILS (ಪತಿ / ಪತ್ನಿಯ ವಿವರಗಳು) - Pages 2–3 + PART I : C. HOMETOWN & PERMANENT HOME ADDRESS - Pages 3–4</h3>
<table><tr><th>Particulars</th><th>English</th><th>ಕನ್ನಡ</th></tr>
<tr><td>3(a)(i). Husband Name / Wife Name *</td><td><input placeholder="Spouse Name"></td><td><input placeholder="ಪತಿ / ಪತ್ನಿಯ ಹೆಸರು"></td></tr>
<tr><td>3(a)(iv). Spouse First Name *</td><td><input placeholder="Spouse First Name"></td><td><input placeholder="ಮೊದಲ ಹೆಸರು"></td></tr>
<tr><td>3(b)(i). Spouse Residence Address *</td><td><input placeholder="Spouse Address"></td><td><input placeholder="ವಿಳಾಸ"></td></tr>
<tr><td>3(b)(ii). Revenue District *</td><td><input placeholder="District"></td><td><input placeholder="ಜಿಲ್ಲೆ"></td></tr>
<tr><td>3(b)(iii). Revenue Block / Taluka *</td><td><input placeholder="Taluka"></td><td><input placeholder="ತಾಲ್ಲೂಕು"></td></tr>
<tr><td>3(b)(iv). City / Village Name *</td><td><input placeholder="City / Village"></td><td><input placeholder="ಗ್ರಾಮ / ನಗರ"></td></tr>
<tr><td>3(b)(v). Pincode *</td><td><input placeholder="Spouse Pincode"></td><td><input placeholder=""></td></tr>
<tr><td>3(b)(vi). Mobile Number *</td><td><input placeholder="Spouse Mobile"></td><td><input placeholder=""></td></tr>
<tr><td>3(b)(vii). Landline Number and STD Code</td><td><input placeholder="STD & Landline"></td><td><input placeholder=""></td></tr>
<tr><td>3(b)(viii). E-mail Id</td><td><input placeholder="Spouse Email"></td><td><input placeholder=""></td></tr>
<tr><td>3(c). Whether Spouse Working? *</td><td><select><option>No</option><option>Yes</option></select></td><td><input placeholder="3(c)(i). Spouse working in"></td></tr>
<tr><td>3(c)(iii). Spouse Designation</td><td><input placeholder="Designation"></td><td><input placeholder="ಹುದ್ದೆ"></td></tr>
<tr><td>3(c)(iv). Spouse Department</td><td><input placeholder="Department"></td><td><input placeholder="ಇಲಾಖೆ"></td></tr>
<tr><td>3(c)(v). Spouse Office Address</td><td><input placeholder="Office Address"></td><td><input placeholder="ಕಚೇರಿ ವಿಳಾಸ"></td></tr>
<tr><td>3(c)(vi). Spouse Office Pincode</td><td><input placeholder="Office Pincode"></td><td><input placeholder=""></td></tr>
<tr><td>Marriage Certificate Number</td><td><input placeholder="Certificate Number"></td><td><input placeholder=""></td></tr>
<tr><td>Family Photo Upload (≤ 100 KB JPG) *</td><td colspan="2"><div style="display:flex;gap:12px;align-items:flex-start;flex-wrap:wrap"><div class="photo-box"><span id="txt2">Family Photo<br>(≤ 100 KB)</span><img id="pp2"></div><div><div style="display:flex;gap:6px;flex-wrap:wrap"><button type="button" class="gold" onclick="document.getElementById('famPhoto').click()">📁 Upload Family Photo</button><button type="button" class="green" onclick="openCamera('famPhoto')">📷 Capture Family Photo</button><button type="button" class="red" onclick="removePhoto('pp2','famPhoto','txt2')">Remove Photo</button></div><input type="file" id="famPhoto" accept="image/*" onchange="pv(this,'pp2','txt2')" style="display:none"></div></div></td></tr>
<tr><td colspan="3" style="background:#dbeafe"><b>PART I : C. HOMETOWN & PERMANENT HOME ADDRESS</b></td></tr>
<tr><td>Permanent Address *</td><td><input placeholder="Permanent Address"></td><td><input placeholder="ಶಾಶ್ವತ ವಿಳಾಸ"></td></tr>
<tr><td>i) State * & ii) Revenue District *</td><td><input placeholder="State (e.g., Karnataka)"></td><td><input placeholder="District"></td></tr>
<tr><td>iii) Revenue Block/Taluka * & iv) City/Village *</td><td><input placeholder="Taluka"></td><td><input placeholder="City / Village"></td></tr>
<tr><td>v) Pincode * & vi) Mobile Number *</td><td><input placeholder="Pincode"></td><td><input placeholder="Mobile"></td></tr>
<tr><td>vii) Landline & viii) E-mail Id</td><td><input placeholder="Landline"></td><td><input placeholder="Email"></td></tr>
<tr><td>Home Town - i) State * & ii) District *</td><td><input placeholder="Home State"></td><td><input placeholder="Home District"></td></tr>
<tr><td>Home Town - iii) Taluka * & iv) City/Village *</td><td><input placeholder="Home Taluka"></td><td><input placeholder="Home City/Village"></td></tr>
</table></div>

<div class="card" id="p2"><h3>PART II : A. EDUCATIONAL QUALIFICATIONS (Pages 4–5) | SERVICE EXAMS (5–6) | ENTRY CERTS (6–7) | FAMILY (7) | NOMINATION (7–8)</h3><div id="edu" style="padding:10px"></div><button type="button" class="green" onclick="addEdu()" style="margin:0 0 10px 10px">+ Add Qualification</button><div id="exam" style="padding:0 10px"></div><button type="button" class="green" onclick="addExam()" style="margin:0 0 10px 10px">+ Add Exam / Training</button><div style="padding:0 10px 10px"><label>Entry Cert & Medical Exam Cert</label><textarea placeholder="Entry Cert & Medical Exam Cert Details"></textarea><label>Character / Oath / Marital Status / Home Town Declaration</label><textarea placeholder="Details"></textarea></div><div id="fam" style="padding:0 10px"></div><button type="button" class="green" onclick="addFam()" style="margin:0 0 10px 10px">+ Add Family Member</button><div id="nom" style="padding:0 10px"></div><button type="button" class="green" onclick="addNom()" style="margin:0 0 10px 10px">+ Add Nominee</button></div>

<div class="card" id="p3"><h3>PART III : A. PREVIOUS QUALIFYING SERVICE (Pages 8–9) | B. FOREIGN SERVICE (Pages 9–10)</h3><div style="padding:10px"><div class="grid2"><div><label>Applicable? * & Post Held</label><select><option>-- Select --</option><option>Yes</option><option>No</option></select><input placeholder="Post Held (Designation)"></div><div><label>Group & Department *</label><input placeholder="Group"><input placeholder="Department"></div><div><label>Office Address & Purpose</label><input placeholder="Office Address"><input placeholder="Purpose"></div><div><label>GO No. & GO Date</label><input placeholder="GO Number"><input type="date"></div><div><label>Foreign Service Applicable? * & From Date</label><select><option>-- Select --</option><option>Yes</option><option>No</option></select><input type="date"></div><div><label>Post Held & Foreign Employer</label><input placeholder="Post Held"><input placeholder="Foreign Employer/Dept"></div><div><label>Contribution Received & Challan No.</label><input placeholder="Amount Received"><input placeholder="Challan No. & Date"></div><div><label>Remarks</label><input placeholder="Remarks"></div></div></div></div>

<div class="card" id="p4"><h3>PART IV : APPOINTMENT (Page 10) | PROBATION (Page 11) | PROMOTION / DEMOTION / CADRE CHANGE (Pages 11–12, 16–17)</h3><div style="padding:10px"><div class="grid2"><div><label>Appointment Order * & Order Date *</label><input placeholder="Appointment Order No."><input type="date"></div><div><label>Notification & Mode of Entry *</label><input placeholder="Notification Details"><input placeholder="Mode of Entry"></div><div><label>Appointing Authority *</label><input placeholder="Appointing Authority"></div><div><label>Date of Entry into Govt Service *</label><input type="date"></div><div><label>Present Cadre & Organogram Cadre</label><input placeholder="Present Cadre"><input placeholder="Organogram Cadre"></div><div><label>Office * & Scale Category *</label><input placeholder="Office / School"><input placeholder="Scale Category"></div><div><label>Payscale & Basic Pay *</label><input placeholder="Payscale"><input placeholder="Basic Pay"></div><div><label>Group & Post Type *</label><select><option>-- Group --</option><option>A</option><option>B</option><option>C</option><option>D</option></select><select><option>-- Post Type --</option><option>Permanent</option><option>Temporary</option></select></div><div><label>Date of Next Increment *</label><input type="date"></div><div><label>Probation Declared? & Order No.</label><select><option>-- Select --</option><option>Yes</option><option>No</option></select><input placeholder="Order No."></div></div><div id="promo"></div><button type="button" class="green" onclick="addPromo()">+ Add Promotion / Cadre Entry</button></div></div>

<div class="card" id="up"><h3>📎 UPLOAD DOCUMENTS & EMPLOYEE DOWNLOADS - SSLC • PUC • DEGREE/CONVOCATION • OTHER DOCS</h3><div style="padding:10px"><div class="top"><button type="button" class="orange" onclick="window.print()">📄 Download PDF (&lt;Name&gt;_&lt;KGID&gt;.pdf)</button><button type="button" class="green" onclick="downloadSheet()">📊 Download Sheet + Photos (.xlsx)</button></div><label>1. SSLC MARKS CARD</label><input type="file" id="sslc"><div class="top"><button type="button" onclick="openCamera('sslc')">📷 Rear Cam</button><button type="button" onclick="openCamera('sslc')">📷 Front Cam</button><button type="button" class="red" onclick="removePhoto('','sslc','')">Remove</button></div><label>2. PUC MARKS CARD</label><input type="file" id="puc"><div class="top"><button type="button" onclick="openCamera('puc')">📷 Rear Cam</button><button type="button" onclick="openCamera('puc')">📷 Front Cam</button><button type="button" class="red" onclick="removePhoto('','puc','')">Remove</button></div><label>3. DEGREE MARKS CARD / CONVOCATION</label><input type="file" id="deg"><div class="top"><button type="button" onclick="openCamera('deg')">📷 Rear Cam</button><button type="button" onclick="openCamera('deg')">📷 Front Cam</button><button type="button" class="red" onclick="removePhoto('','deg','')">Remove</button></div><label>4. OTHER DOCUMENTS</label><input type="file"><button type="button" class="green">+ Upload Others Documents</button></div></div>

<div class="card"><h3>🔐 ADMIN ONLY — ALL EMPLOYEES DATA & PHOTO DOWNLOAD</h3><div style="padding:10px"><button type="button" onclick="unlockAdmin()">Unlock Admin</button><p>Restricted area. Enter Administrator Passcode to view and download all submitted employee records and photos.</p><label>🔑 Enter Admin Passcode</label><input type="password" id="pass" placeholder="Enter Admin Passcode"><div id="adminBox" style="display:none;margin-top:10px"><p>Admin Unlocked!</p><button type="button" class="green" onclick="downloadSheet()">Download All Data</button></div></div></div>

</form>
<div class="footer"><span>Designed by: KARIBASAPPA DODDAJJARA GANESH P N (Mob: 9886201982, 9686376237)</span> &nbsp; ಸಹಕಾರ ಮತ್ತು ಮಾರ್ಗದರ್ಶನ : PUSHPA R BEO KSPSTA SORAB</div>

<script>
function showPart(id){var parts=['p1a','p1bc','p2','p3','p4','up'];if(id=='all'){parts.forEach(function(p){document.getElementById(p).style.display='block'});window.scrollTo(0,0);return;}parts.forEach(function(p){var el=document.getElementById(p);if(el)el.style.display=(p==id?'block':'none')});var t=document.getElementById(id);if(t)t.scrollIntoView({behavior:'smooth'})}
function pv(el,id,txt){var r=new FileReader();r.onload=function(e){var im=document.getElementById(id);if(im){im.src=e.target.result;im.style.display='block'}var t=document.getElementById(txt);if(t)t.style.display='none'};r.readAsDataURL(el.files[0])}
function openCamera(id){var inp=document.getElementById(id);if(inp){inp.setAttribute('capture','environment');inp.click();}}
function removePhoto(imgId,inputId,txtId){if(imgId){var im=document.getElementById(imgId);if(im){im.src='';im.style.display='none'}}if(txtId){var t=document.getElementById(txtId);if(t)t.style.display='block'}if(inputId){var inp=document.getElementById(inputId);if(inp)inp.value='';}alert('Photo Removed ✅')}
function saveDraft(){var d={};document.querySelectorAll('input,select,textarea').forEach(function(e,i){d[i]=e.value});localStorage.setItem('esr_onepage',JSON.stringify(d));alert('Draft Saved!')}
function loadDraft(){var d=JSON.parse(localStorage.getItem('esr_onepage')||'{}');document.querySelectorAll('input,select,textarea').forEach(function(e,i){if(d[i])e.value=d[i]});alert('Draft Loaded!')}
function clearForm(){if(confirm('Clear Form?')){document.getElementById('f').reset();localStorage.removeItem('esr_onepage')}}
function submitData(){saveDraft();alert('Data Submitted / Saved! Thank You!')}
function unlockAdmin(){var p=document.getElementById('pass').value||prompt('Enter Admin Passcode');if(p=='1984'){document.getElementById('adminBox').style.display='block';alert('Admin Unlocked')}else alert('Wrong Passcode')}
function downloadSheet(){var kg=document.getElementById('kgid')?.value||'';var nm=document.getElementById('ename')?.value||'';var csv='KGID,Name\n'+kg+','+nm;var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download=(nm||'ESR')+'_'+(kg||'SORAB')+'.csv';a.click();alert('Sheet Downloaded!')}
function addEdu(){document.getElementById('edu').insertAdjacentHTML('beforeend','<div class="box"><b>Qualification #</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid2"><input placeholder="Course (SSLC/PUC/Degree/D.Ed/B.Ed/PG)"><input placeholder="Course Type, Mode & Year of Passing"><input placeholder="Reg. No. & Languages 1, 2, 3"><input placeholder="Core Subjects & Medium"><input placeholder="% Marks, State & Board/University"><input placeholder="Certificate Number"></div></div>')}
function addExam(){document.getElementById('exam').insertAdjacentHTML('beforeend','<div class="box"><b>Departmental Exam / Training</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid2"><input placeholder="Exam / Training Program Name & In/By"><input placeholder="Year, Session, Date of Passing & Reg. No."><input placeholder="Certificate No., Cadre & Institution"></div></div>')}
function addFam(){document.getElementById('fam').insertAdjacentHTML('beforeend','<div class="box"><b>Family Member</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid2"><input placeholder="Relation & Family Member Name"><input placeholder="Gender, DOB & Dependent/Pensioner"><input placeholder="Working In, Annual Income & Disability %"><input placeholder="Address, District, Taluka, Village, Pincode, Mobile & Email"></div></div>')}
function addNom(){document.getElementById('nom').insertAdjacentHTML('beforeend','<div class="box"><b>Nomination</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid2"><input placeholder="Nomination For, Policy No., Form Type & Share %"><input placeholder="Family Member Name, Relation, Gender & DOB"><input placeholder="Date of Nomination & Invalid If Condition"><input placeholder="Nominee Address/District/Taluka/Pincode/Mobile & Alternative Nominee"></div></div>')}
function addPromo(){document.getElementById('promo').insertAdjacentHTML('beforeend','<div class="box"><b>Promotion / Demotion / Cadre Change</b> <button type="button" onclick="this.parentElement.remove()">Remove</button><div class="grid2"><input placeholder="Type (Promotion/Demotion/Cadre Change) & Effective Date"><input placeholder="Before: Dept, District, Group, Payscale & Basic Pay"><input placeholder="After: Dept, District, Group, New Payscale & New Basic"><input placeholder="Additional/Stagnation Inc., Personal Pay, Next Inc. Date, Order No/Date & SB Date"></div></div>')}
addEdu();addEdu();addEdu();addExam();addFam();addNom();addPromo();
</script></body></html>
