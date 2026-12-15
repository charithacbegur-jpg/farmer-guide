<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AgroSmart - Intelligent Farming Advisor</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f3f7f1;color:#293b2e}
.layout{display:flex;min-height:100vh}
.sidebar{width:235px;background:#123e2b;color:white;padding:25px 15px;flex-shrink:0}
.brand{font-size:24px;font-weight:bold;padding:10px}
.brand span{color:#a8d99d}
.brand small{display:block;font-size:10px;margin-top:8px;color:#c4dec9}
.nav-title{font-size:11px;color:#a8cbb2;margin:35px 12px 12px}
.nav button{display:block;width:100%;padding:14px;border:0;border-radius:8px;background:transparent;color:white;text-align:left;margin:5px 0;cursor:pointer}
.nav button:hover,.nav button.active{background:#347c52}
.side-note{margin-top:45px;padding:15px;border:1px solid #50765d;border-radius:10px;font-size:12px;line-height:1.7}
.main{flex:1;min-width:0}
.topbar{background:white;padding:20px 30px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #e0e9df}
.topbar h2{color:#174c32;font-size:20px}
.topbar p{font-size:12px;color:#788579;margin-top:5px}
.status{background:#e5f3e6;color:#23663b;padding:8px 12px;border-radius:20px;font-size:12px}
.content{padding:28px;max-width:1400px;margin:auto}
.page{display:none}
.page.active{display:block}
.hero{background:linear-gradient(120deg,#155638,#398658);color:white;padding:40px;border-radius:15px;margin-bottom:25px}
.hero h1{font-size:32px;margin-bottom:15px}
.hero p{max-width:650px;line-height:1.8;color:#e2eee4}
.hero button{background:white;color:#174c32;border:0;padding:13px 20px;border-radius:7px;margin-top:20px;cursor:pointer;font-weight:bold}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:15px;margin-bottom:25px}
.stat,.card{background:white;border:1px solid #e0e9df;border-radius:12px;padding:23px;margin-bottom:20px}
.stat strong{display:block;font-size:25px;color:#237044;margin:10px 0}
.stat small{color:#758477}
.section-head{margin-bottom:20px}
.section-head h2{color:#174c32;font-size:22px}
.muted{color:#788579;font-size:13px;line-height:1.7;margin-top:7px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px}
.feature{background:white;border:1px solid #e0e9df;border-radius:11px;padding:20px}
.feature .emoji{font-size:28px;margin-bottom:12px}
.feature h3,.card h3{color:#287449;margin-bottom:12px}
.feature p,.card p{font-size:13px;line-height:1.7;color:#637266}
label{display:block;font-weight:bold;font-size:13px;margin:15px 0 7px}
input,select{width:100%;padding:12px;border:1px solid #d2ded1;border-radius:7px;background:white;font-size:14px}
input:focus,select:focus{outline:2px solid #9ac8a2}
.hint{font-size:11px;color:#788579;line-height:1.6;margin-top:12px}
.btn{background:#287448;color:white;border:0;padding:12px 17px;border-radius:7px;margin:12px 6px 0 0;cursor:pointer;font-weight:bold}
.btn:hover{background:#174c32}
.secondary{background:#e5f1e5;color:#174c32}
.outline{background:white;color:#287448;border:1px solid #287448}
.result{display:none;margin-top:20px}
.result-section{margin-top:22px}
.result-section h3{color:#287448;margin-bottom:10px}
.result-item{background:#f3f8f1;padding:14px;border-radius:8px;margin:9px 0;font-size:13px;line-height:1.7}
.tag{display:inline-block;background:#e7f3e6;color:#27643b;padding:7px 11px;border-radius:20px;margin:4px;font-size:12px}
.good{background:#edf7ed;border-left:4px solid #4b985b;padding:15px;margin-top:15px;font-size:13px;line-height:1.7}
.warning{background:#fff7e7;border-left:4px solid #d5a13b;padding:15px;margin-top:15px;font-size:13px;line-height:1.7}
.bar-row{margin:15px 0}
.bar-label{display:flex;justify-content:space-between;font-size:13px;margin-bottom:7px}
.bar-bg{height:10px;background:#e5eee4;border-radius:10px;overflow:hidden}
.bar-fill{height:100%;background:#388454}
.empty{text-align:center;padding:25px;color:#788579;font-size:13px}
footer{text-align:center;padding:25px;color:#788579;font-size:12px;line-height:1.8}
@media(max-width:760px){
.layout{display:block}
.sidebar{width:100%;padding:12px}
.nav-title,.side-note{display:none}
.nav{display:flex;overflow-x:auto;gap:4px}
.nav button{white-space:nowrap;width:auto;font-size:12px;padding:10px}
.content{padding:15px}
.topbar{padding:15px}
.hero{padding:25px}
.hero h1{font-size:26px}
}
@media print{
.sidebar,.topbar,footer,.no-print{display:none!important}
.layout{display:block}
.main{width:100%}
.content{padding:0}
.page{display:none!important}
#reportPage{display:block!important}
body{background:white}
.card{break-inside:avoid}
}
</style>
</head>

<body>
<div class="layout">

<aside class="sidebar">
<div class="brand">🌱 Agro<span>Smart</span>
<small>INTELLIGENT FARMING ADVISOR</small></div>

<div class="nav-title">MAIN MENU</div>
<nav class="nav">
<button class="active" onclick="showPage('dashboard',this)">🏠 Dashboard</button>
<button onclick="showPage('analysis',this)">🧪 Soil Analysis</button>
<button onclick="showPage('organic',this)">🌿 Organic Solutions</button>
<button onclick="showPage('pest',this)">🐞 Pest Management</button>
<button onclick="showPage('reportPage',this)">📄 My Report</button>
</nav>

<div class="side-note">
🌍 <b>Our Mission</b><br>
Supporting sustainable agriculture through soil-based decisions and organic farming practices.
</div>
</aside>

<div class="main">

<div class="topbar">
<div>
<h2 id="pageTitle">Farming Dashboard</h2>
<p>Smart insights for healthier crops and soil</p>
</div>
<div class="language-selector">
    <label for="languageSelect">🌐 Language:</label>
    <select id="languageSelect" onchange="changeLanguage(this.value)">
        <option value="en">English</option>
        <option value="kn">ಕನ್ನಡ</option>
        <option value="hi">हिन्दी</option>
        <option value="ta">தமிழ்</option>
        <option value="te">తెలుగు</option>
        <option value="ml">മലയാളം</option>
        <option value="mr">मराठी</option>
    </select>
</div>
<div class="status">● System Ready</div>
</div>

<div class="content">

<!-- DASHBOARD -->
<section class="page active" id="dashboard">

<div class="hero">
<h1>Grow Naturally. Harvest Sustainably.</h1>
<p>Welcome to AgroSmart! Explore soil health, crop-specific farming practices, organic alternatives and responsible pest management through one smart agricultural application.</p>
<button onclick="showPage('analysis')">Start Soil Analysis →</button>
</div>

<div class="stats">
<div class="stat">🧪<small>Soil Parameters</small><strong>4</strong><small>pH and NPK</small></div>
<div class="stat">🌾<small>Supported Crops</small><strong>7</strong><small>Crop-specific guidance</small></div>
<div class="stat">🌿<small>Organic Practices</small><strong>8+</strong><small>Sustainable methods</small></div>
<div class="stat">🐞<small>Pest Categories</small><strong>6</strong><small>Management guidance</small></div>
</div>

<div class="section-head"><h2>Explore AgroSmart</h2></div>

<div class="grid">
<div class="feature"><div class="emoji">🧪</div><h3>Soil Health Analysis</h3><p>Enter soil report values and explore soil observations.</p><button class="btn" onclick="showPage('analysis')">Explore</button></div>
<div class="feature"><div class="emoji">🌱</div><h3>Organic Alternatives</h3><p>Discover organic fertilizers and sustainable practices.</p><button class="btn" onclick="showPage('organic')">Explore</button></div>
<div class="feature"><div class="emoji">🐞</div><h3>Pest Management</h3><p>Explore preventive and biological pest-management methods.</p><button class="btn" onclick="showPage('pest')">Explore</button></div>
</div>

<div class="card" style="margin-top:22px">
<h3>How AgroSmart Works</h3>
<div class="grid">
<div class="result-item">01. Enter soil test information</div>
<div class="result-item">02. Select crop information</div>
<div class="result-item">03. Analyse entered details</div>
<div class="result-item">04. Explore recommendations</div>
</div>
</div>
</section>

<!-- SOIL ANALYSIS -->
<section class="page" id="analysis">
<div class="section-head">
<h2>Soil & Crop Analysis</h2>
<p class="muted">Enter your soil test report details to explore farming recommendations.</p>
</div>

<div class="card">
<h3>🧪 Soil Test Information</h3>
<div class="grid">
<div><label for="ph">Soil pH (0–14)</label><input id="ph" type="number" min="0" max="14" step="0.1" placeholder="Example: 6.5"></div>
<div><label for="n">Nitrogen (N)</label><input id="n" type="number" min="0" placeholder="Enter value"></div>
<div><label for="p">Phosphorus (P)</label><input id="p" type="number" min="0" placeholder="Enter value"></div>
<div><label for="k">Potassium (K)</label><input id="k" type="number" min="0" placeholder="Enter value"></div>
</div>
<p class="hint">Enter NPK values using the units and testing method stated in your laboratory report. Soil fertility interpretation depends on the laboratory method and local standards.</p>
</div>

<div class="card">
<h3>🌾 Crop Information</h3>
<div class="grid">
<div><label for="crop">Select Crop</label>
<select id="crop">
<option value="">Choose crop</option>
<option>Rice</option><option>Tomato</option><option>Wheat</option>
<option>Maize</option><option>Groundnut</option>
<option>Chilli</option><option>Brinjal</option>
</select></div>

<div><label for="soil">Soil Type</label>
<select id="soil">
<option value="">Choose soil</option>
<option>Clay</option><option>Loamy</option><option>Sandy</option>
<option>Black Soil</option><option>Red Soil</option>
</select></div>

<div><label for="season">Growing Season</label>
<select id="season">
<option value="">Choose season</option>
<option>Kharif</option><option>Rabi</option><option>Summer</option>
</select></div>

<div><label for="water">Water Availability</label>
<select id="water">
<option value="">Choose availability</option>
<option>Good</option><option>Moderate</option><option>Limited</option>
</select></div>
</div>
</div>

<div class="card">
<h3>🐞 Observed Pest or Plant Problem</h3>
<label for="pestInput">Select observed problem</label>
<select id="pestInput">
<option value="">Choose if applicable</option>
<option>Chewing insects</option>
<option>Sucking insects</option>
<option>Fruit damage</option>
<option>Leaf disease symptoms</option>
<option>Yellowing leaves</option>
<option>No visible problem</option>
<option>Not sure</option>
</select>

<div class="no-print">
<button class="btn" onclick="analyze()">Generate Recommendations →</button>
<button class="btn secondary" onclick="sample()">Use Sample Data</button>
<button class="btn outline" onclick="resetForm()">Reset</button>
</div>
</div>

<div class="card result" id="analysisResult" aria-live="polite"></div>
</section>

<!-- ORGANIC SOLUTIONS -->
<section class="page" id="organic">
<div class="section-head">
<h2>Organic Farming Solutions</h2>
<p class="muted">Explore alternatives that support soil health and sustainable agriculture.</p>
</div>

<div class="grid">
<div class="feature"><div class="emoji">🌱</div><h3>Vermicompost</h3><p>Earthworm-processed organic material that can improve soil structure and provide nutrients.</p><span class="tag">Soil enrichment</span></div>
<div class="feature"><div class="emoji">🍂</div><h3>Farmyard Manure</h3><p>Well-decomposed animal manure contributes organic matter and supports soil condition.</p><span class="tag">Organic matter</span></div>
<div class="feature"><div class="emoji">♻️</div><h3>Compost</h3><p>Decomposed organic residues help improve soil structure and nutrient cycling.</p><span class="tag">Soil improvement</span></div>
<div class="feature"><div class="emoji">🌾</div><h3>Green Manure</h3><p>Suitable crops incorporated into soil can add organic matter and support nutrient cycling.</p><span class="tag">Soil fertility</span></div>
<div class="feature"><div class="emoji">🦠</div><h3>Biofertilizers</h3><p>Selected beneficial microorganisms may support nutrient availability when appropriate for the crop and soil.</p><span class="tag">Microbial support</span></div>
<div class="feature"><div class="emoji">🍃</div><h3>Organic Mulching</h3><p>Suitable crop residues can help conserve moisture and protect soil.</p><span class="tag">Water conservation</span></div>
<div class="feature"><div class="emoji">🌿</div><h3>Crop Rotation</h3><p>Rotating compatible crops can diversify production and interrupt some pest cycles.</p><span class="tag">Crop management</span></div>
<div class="feature"><div class="emoji">🌻</div><h3>Cover Crops</h3><p>Suitable cover crops protect exposed soil and contribute organic residues.</p><span class="tag">Soil protection</span></div>
</div>

<div class="card" style="margin-top:22px">
<h3>Choosing an Organic Alternative</h3>
<p>Selection depends on crop, soil-test results, local availability, maturity and nutrient content of the material.</p>
<div class="good">Use well-decomposed organic materials and avoid adding nutrients without checking crop requirements.</div>
</div>
</section>

<!-- PEST MANAGEMENT -->
<section class="page" id="pest">
<div class="section-head">
<h2>Integrated Pest Management</h2>
<p class="muted">Explore preventive, biological and physical pest-management approaches.</p>
</div>

<div class="grid">
<div class="feature"><div class="emoji">🔍</div><h3>Field Monitoring</h3><p>Inspect leaves, stems and fruits regularly to identify changes and understand pest activity.</p></div>
<div class="feature"><div class="emoji">🐞</div><h3>Beneficial Insects</h3><p>Conserve natural predators and parasitoids that help regulate pest populations.</p></div>
<div class="feature"><div class="emoji">🛡️</div><h3>Physical Protection</h3><p>Use suitable barriers, protective nets and mechanical removal where appropriate.</p></div>
<div class="feature"><div class="emoji">🌾</div><h3>Field Sanitation</h3><p>Manage affected plant material and crop residues appropriately.</p></div>
<div class="feature"><div class="emoji">🧬</div><h3>Biological Control</h3><p>Explore approved biological control agents suited to the correctly identified pest.</p></div>
<div class="feature"><div class="emoji">🌱</div><h3>Resistant Varieties</h3><p>Where available, choose locally suitable varieties with resistance to relevant pests or diseases.</p></div>
</div>

<div class="card" style="margin-top:22px">
<h3>Responsible Pesticide Decisions</h3>
<p>Correct pest identification and expert advice are important before considering any registered crop-protection product.</p>
<div class="warning">Never select a pesticide based only on leaf symptoms or an unverified diagnosis. Follow local regulations, approved product labels and qualified agricultural guidance. This prototype does not prescribe pesticide products or doses.</div>
</div>
</section>

<!-- REPORT -->
<section class="page" id="reportPage">
<div class="section-head">
<h2>Farming Recommendation Report</h2>
<p class="muted">Review and print your latest soil and crop analysis.</p>
</div>
<div class="card" id="reportResult">
<div class="empty">No report generated yet. Complete Soil Analysis to create your report.</div>
</div>
<div class="no-print">
<button class="btn" onclick="window.print()">🖨 Print / Save PDF</button>
</div>
</section>

</div>

<footer>
<b>AgroSmart – Intelligent Farming Advisor</b>
<p>Promoting Organic Agriculture and Sustainable Farming Practices.</p>
<p>Educational decision-support prototype. Not a substitute for laboratory interpretation or agricultural expert advice.</p>
</footer>

</div>
</div>

<script>

const cropInfo = {
Rice:{
practice:"Explore appropriate water management, healthy seedlings, residue composting and suitable crop rotation.",
organic:"Well-decomposed compost, farmyard manure and suitable green manure crops.",
water:"Manage water according to the rice-growing system and local agricultural guidance."
},
Tomato:{
practice:"Use healthy seedlings, suitable crop rotation, regular field monitoring and appropriate support for plants.",
organic:"Mature compost, vermicompost, suitable mulch and locally recommended biofertilizers.",
water:"Maintain consistent soil moisture and avoid unnecessary waterlogging."
},
Wheat:{
practice:"Explore crop rotation, suitable residue management and balanced soil fertility practices.",
organic:"Compost, well-decomposed manure and suitable legume rotations.",
water:"Plan irrigation around crop growth stages and local water availability."
},
Maize:{
practice:"Use suitable spacing, field scouting and compatible legume rotations.",
organic:"Compost, farmyard manure and suitable green manure crops.",
water:"Pay attention to water availability during important growth stages."
},
Groundnut:{
practice:"Use healthy seeds, crop rotation and appropriate disease monitoring.",
organic:"Mature compost, suitable organic matter and locally recommended biofertilizers.",
water:"Avoid prolonged waterlogging and manage soil moisture carefully."
},
Chilli:{
practice:"Use healthy planting material, crop rotation, field sanitation and regular pest monitoring.",
organic:"Compost, vermicompost and appropriate organic mulch.",
water:"Avoid excessive irrigation and maintain suitable soil moisture."
},
Brinjal:{
practice:"Monitor leaves, stems and fruits regularly. Use healthy planting material and crop rotation.",
organic:"Mature compost, vermicompost and suitable mulch.",
water:"Maintain even soil moisture and good field drainage."
}
};

let currentLanguage = "en";

const pageNames = {
    en: {
        dashboard: "Farming Dashboard",
        analysis: "Soil & Crop Analysis",
        organic: "Organic Farming Solutions",
        pest: "Integrated Pest Management",
        reportPage: "Recommendation Report"
    },
    kn: {
        dashboard: "ಕೃಷಿ ಡ್ಯಾಶ್‌ಬೋರ್ಡ್",
        analysis: "ಮಣ್ಣು ಮತ್ತು ಬೆಳೆ ವಿಶ್ಲೇಷಣೆ",
        organic: "ಸಾವಯವ ಕೃಷಿ ಪರಿಹಾರಗಳು",
        pest: "ಕೀಟ ನಿರ್ವಹಣೆ",
        reportPage: "ಶಿಫಾರಸು ವರದಿ"
    },
    hi: {
        dashboard: "कृषि डैशबोर्ड",
        analysis: "मिट्टी और फसल विश्लेषण",
        organic: "जैविक खेती के उपाय",
        pest: "कीट प्रबंधन",
        reportPage: "सिफारिश रिपोर्ट"
    },
    ta: {
        dashboard: "விவசாய டாஷ்போர்டு",
        analysis: "மண் மற்றும் பயிர் பகுப்பாய்வு",
        organic: "இயற்கை விவசாய தீர்வுகள்",
        pest: "பூச்சி மேலாண்மை",
        reportPage: "பரிந்துரை அறிக்கை"
    },
    te: {
        dashboard: "వ్యవసాయ డాష్‌బోర్డ్",
        analysis: "నేల మరియు పంట విశ్లేషణ",
        organic: "సేంద్రియ వ్యవసాయ పరిష్కారాలు",
        pest: "చీడపీడల నిర్వహణ",
        reportPage: "సిఫార్సు నివేదిక"
    },
    ml: {
        dashboard: "കൃഷി ഡാഷ്ബോർഡ്",
        analysis: "മണ്ണ്, വിള വിശകലനം",
        organic: "ജൈവ കൃഷി പരിഹാരങ്ങൾ",
        pest: "കീട നിയന്ത്രണം",
        reportPage: "ശുപാർശ റിപ്പോർട്ട്"
    },
    mr: {
        dashboard: "शेती डॅशबोर्ड",
        analysis: "माती आणि पीक विश्लेषण",
        organic: "सेंद्रिय शेती उपाय",
        pest: "कीड व्यवस्थापन",
        reportPage: "शिफारस अहवाल"
    }
};

function changeLanguage(language) {
    currentLanguage = language;

    const activePage = document.querySelector(".page.active");

    if (activePage) {
        document.getElementById("pageTitle").textContent =
            pageNames[currentLanguage][activePage.id];
    }
}
function showPage(id,button){
document.querySelectorAll(".page").forEach(x=>x.classList.remove("active"));
document.getElementById(id).classList.add("active");
document.querySelectorAll(".nav button").forEach(x=>x.classList.remove("active"));
if(button)button.classList.add("active");

const names={
dashboard:"Farming Dashboard",
analysis:"Soil & Crop Analysis",
organic:"Organic Farming Solutions",
pest:"Integrated Pest Management",
reportPage:"Recommendation Report"
};
document.getElementById("pageTitle").textContent =
    pageNames[currentLanguage][id] || pageNames.en[id];
}

function sample(){
document.getElementById("ph").value=6.5;
document.getElementById("n").value=120;
document.getElementById("p").value=25;
document.getElementById("k").value=150;
document.getElementById("crop").value="Tomato";
document.getElementById("soil").value="Loamy";
document.getElementById("season").value="Kharif";
document.getElementById("water").value="Good";
document.getElementById("pestInput").value="Sucking insects";
alert("Sample data loaded! Click Generate Recommendations.");
}

function resetForm(){
["ph","n","p","k","crop","soil","season","water","pestInput"].forEach(id=>{
document.getElementById(id).value="";
});
document.getElementById("analysisResult").style.display="none";
}
function getOrganicRecommendations(crop, soil, ph, water) {

    let suggestions = [];

    suggestions.push({
        name: "Vermicompost",
        reason: "Supports soil organic matter and improves soil structure."
    });

    suggestions.push({
        name: "Well-decomposed Compost",
        reason: "Helps improve soil condition and nutrient cycling."
    });

    if (soil === "Sandy") {
        suggestions.push({
            name: "Organic Mulching",
            reason: "Helps conserve moisture in sandy soil."
        });
    }

    if (soil === "Clay" || soil === "Black Soil") {
        suggestions.push({
            name: "Farmyard Manure",
            reason: "Can contribute organic matter and support soil structure."
        });
    }

    if (crop === "Rice" || crop === "Wheat" ||
        crop === "Maize" || crop === "Groundnut") {
        suggestions.push({
            name: "Green Manure",
            reason: "Suitable green manure crops can add organic matter and support nutrient cycling."
        });
    }

    if (water === "Limited") {
        suggestions.push({
            name: "Organic Mulching",
            reason: "Helps reduce moisture loss from the soil surface."
        });
    }

    if (ph < 5.5 || ph > 7.5) {
        suggestions.push({
            name: "Soil-test-based Organic Matter Management",
            reason: "Consult a soil expert to select suitable amendments for the measured pH."
        });
    }

    return suggestions;
}


function getPestRecommendations(pest, crop) {

    const recommendations = {

        "Chewing insects": [
            "Inspect leaves regularly for feeding damage.",
            "Use suitable physical barriers where appropriate.",
            "Conserve beneficial insects.",
            "Remove affected plant material when recommended."
        ],

        "Sucking insects": [
            "Inspect the undersides of leaves regularly.",
            "Encourage natural predators such as ladybird beetles.",
            "Monitor insect populations.",
            "Use suitable physical barriers where appropriate."
        ],

        "Fruit damage": [
            "Inspect damaged fruits to identify the responsible pest.",
            "Remove affected fruits when appropriate.",
            "Maintain field sanitation.",
            "Use suitable monitoring methods."
        ],

        "Leaf disease symptoms": [
            "Check whether symptoms are caused by disease or nutrient problems.",
            "Remove affected plant material when appropriate.",
            "Avoid unnecessary overhead irrigation.",
            "Consult an agricultural expert for disease identification."
        ],

        "Yellowing leaves": [
            "Check soil moisture and drainage.",
            "Inspect roots for possible problems.",
            "Review soil test results for nutrient availability.",
            "Consult an agricultural expert before applying nutrients."
        ],

        "No visible problem": [
            "Inspect crops regularly.",
            "Maintain field sanitation.",
            "Encourage beneficial insects.",
            "Continue preventive crop monitoring."
        ],

        "Not sure": [
            "Observe the affected leaves, stems and fruits.",
            "Take clear photographs of the symptoms.",
            "Seek expert help to identify the problem.",
            "Avoid applying pesticides before identifying the cause."
        ]
    };

    return recommendations[pest] || [
        "Monitor the crop regularly.",
        "Identify the problem correctly.",
        "Consult a local agricultural expert."
    ];
}
function analyze(){

const phText=document.getElementById("ph").value;
const nText=document.getElementById("n").value;
const pText=document.getElementById("p").value;
const kText=document.getElementById("k").value;

const ph=Number(phText);
const n=Number(nText);
const p=Number(pText);
const k=Number(kText);

const crop=document.getElementById("crop").value;
const soil=document.getElementById("soil").value;
const season=document.getElementById("season").value;
const water=document.getElementById("water").value;
const pest=document.getElementById("pestInput").value;

if([phText,nText,pText,kText].some(x=>x==="")||
!crop||!soil||!season||!water||!pest){
alert("Please complete all the fields.");
return;
}

if(![ph,n,p,k].every(Number.isFinite)||
ph<0||ph>14||n<0||p<0||k<0){
alert("Please enter valid soil test values.");
return;
}

let phAdvice;

if(ph<5.5){
phAdvice="The entered pH is acidic. Check crop-specific requirements and consult a soil expert before selecting soil amendments.";
}else if(ph>7.5){
phAdvice="The entered pH is alkaline. Check nutrient availability and consult a soil expert for suitable soil management.";
}else{
phAdvice="The entered pH is within a broadly common agricultural range. Crop-specific suitability still needs to be checked.";
}

const cropData=cropInfo[crop];

let waterAdvice={
Good:"Water availability is reported as good. Continue monitoring soil moisture and avoid unnecessary irrigation.",
Moderate:"Water availability is moderate. Consider mulching and efficient irrigation practices.",
Limited:"Water availability is limited. Explore moisture conservation, suitable mulching and locally appropriate water-saving practices."
}[water];

let soilAdvice={
Clay:"Clay soil can retain considerable moisture. Monitor drainage and avoid working soil when excessively wet.",
Loamy:"Loamy soil generally offers a balance of drainage and water retention. Maintain organic matter.",
Sandy:"Sandy soil may drain quickly. Organic matter and suitable mulching can help improve moisture retention.",
"Black Soil":"Black soil can retain substantial moisture. Monitor drainage and soil conditions.",
"Red Soil":"Red soil properties vary. Organic matter management and soil-test-based nutrient planning can support soil health."
}[soil];

let pestAdvice={
"Chewing insects":"Inspect plants for feeding damage. Consider suitable physical barriers, field sanitation and conservation of beneficial insects.",
"Sucking insects":"Inspect leaf undersides and monitor insect populations. Conserve natural predators and seek correct pest identification.",
"Fruit damage":"Inspect damaged fruits and check for the responsible pest. Maintain field sanitation and explore appropriate physical monitoring methods.",
"Leaf disease symptoms":"Check whether symptoms result from disease, nutrient deficiency or environmental stress before selecting treatment.",
"Yellowing leaves":"Check soil moisture, root health, nutrient availability and possible disease causes before deciding on corrective action.",
"No visible problem":"Continue regular field monitoring and encourage beneficial organisms.",
"Not sure":"Take clear photographs and consult a local agricultural expert for correct identification."
}[pest];

const result=document.getElementById("analysisResult");

const safe=value=>String(value).replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
}[c]));
const organicSuggestions = getOrganicRecommendations(
    crop, soil, ph, water
);

const pestSuggestions = getPestRecommendations(
    pest, crop
);

const organicHTML = organicSuggestions.map(item => `
    <div class="result-item">
        <b>🌿 ${safe(item.name)}</b><br>
        ${safe(item.reason)}
    </div>
`).join("");

const pestHTML = pestSuggestions.map(item => `
    <div class="result-item">
        🐞 ${safe(item)}
    </div>
`).join("");
const report=`
<h2 style="color:#174c32">🌱 AgroSmart Recommendation Report</h2>
<p class="muted">Generated: ${new Date().toLocaleString(({kn:"kn-IN",hi:"hi-IN",ta:"ta-IN",te:"te-IN",ml:"ml-IN",mr:"mr-IN"})[currentLanguage] || "en-IN")}</p>

<div class="result-section">
<h3>1. Farmer Input Summary</h3>
<div class="result-item">
<b>Crop:</b> ${safe(crop)}<br>
<b>Soil type:</b> ${safe(soil)}<br>
<b>Season:</b> ${safe(season)}<br>
<b>Water availability:</b> ${safe(water)}<br>
<b>Observed problem:</b> ${safe(pest)}
</div>
</div>

<div class="result-section">
<h3>2. Soil Test Observations</h3>
<div class="grid">
<div class="result-item"><b>Soil pH</b><br>${ph}</div>
<div class="result-item"><b>Nitrogen</b><br>${n}</div>
<div class="result-item"><b>Phosphorus</b><br>${p}</div>
<div class="result-item"><b>Potassium</b><br>${k}</div>
</div>

<div class="bar-row">
<div class="bar-label"><span>Soil pH position (0–14)</span><b>${ph}</b></div>
<div class="bar-bg"><div class="bar-fill" style="width:${ph/14*100}%"></div></div>
</div>

<p class="muted">The pH bar shows the numerical position only. It is not a crop suitability score.</p>
<p><b>pH observation:</b> ${phAdvice}</p>
<p><b>NPK information:</b> Your values have been recorded. Their low, medium or high status cannot be established without the laboratory method, units and applicable regional reference standards.</p>
</div>

<div class="result-section">
<h3>3. Crop-Specific Recommendations</h3>
<div class="result-item">${cropData.practice}</div>
</div>

<div class="result-section">
<h3>4. Personalised Organic Solutions 🌿</h3>
<p>Based on the soil and crop information you entered, explore these organic alternatives:</p>
${organicHTML}
</div>

<div class="result-section">
<h3>5. Soil Management</h3>
<div class="result-item">${soilAdvice}</div>
</div>

<div class="result-section">
<h3>6. Water Management</h3>
<div class="result-item">${waterAdvice}<br>${cropData.water}</div>
</div>

<div class="result-section">
<h3>7. Personalised Pest Management 🐞</h3>

<p><b>Selected problem:</b> ${safe(pest)}</p>

<p>Recommended management practices:</p>

${pestHTML}

<div class="good">
Integrated Pest Management (IPM) combines preventive,
physical and biological approaches to manage crop pests.
</div>
</div>

<div class="warning">
<b>Important Agricultural Advisory:</b><br>
These are educational, rule-based suggestions, not validated farm-specific prescriptions. The NPK thresholds and nutrient classifications are intentionally not inferred from raw values. Consult local agricultural experts and soil laboratories before changing nutrient inputs or crop protection practices. No pesticide product or application dose is prescribed.
</div>
`;

result.innerHTML=report;
result.style.display="block";

document.getElementById("reportResult").innerHTML=report;

result.scrollIntoView({behavior:"smooth",block:"start"});
}

</script>
<!-- AgroSmart multilingual translation system -->
<script>
/* AgroSmart – page translation layer
 * Add to your HTML just before </body>, AFTER your main <script> block:
 *   <!-- AgroSmart multilingual translation system -->
<script>
/* AgroSmart – page translation layer
 * Add to your HTML just before </body>, AFTER your main <script> block:
 *   <script src="i18n.js"><\/script>
 * Languages: en, kn, hi, ta, te, ml, mr
 * To translate more text, add a line: T("English text", kn, hi, ta, te, ml, mr);
 * Anything without an entry safely stays in English.
 */
(function () {
  const ORDER = ["kn", "hi", "ta", "te", "ml", "mr"];
  const D = {};
  const T = (en, ...v) => { D[en] = {}; ORDER.forEach((l, i) => (D[en][l] = v[i])); };

  // ---------- Sidebar / top bar ----------
  T("INTELLIGENT FARMING ADVISOR","ಬುದ್ಧಿವಂತ ಕೃಷಿ ಸಲಹೆಗಾರ","बुद्धिमान कृषि सलाहकार","அறிவார்ந்த விவசாய ஆலோசகர்","తెలివైన వ్యవసాయ సలహాదారు","ബുദ്ധിമാനായ കൃഷി ഉപദേഷ്ടാവ്","बुद्धिमान शेती सल्लागार");
  T("MAIN MENU","ಮುಖ್ಯ ಮೆನು","मुख्य मेनू","முதன்மை மெனு","ప్రధాన మెనూ","പ്രധാന മെനു","मुख्य मेनू");
  T("Dashboard","ಡ್ಯಾಶ್‌ಬೋರ್ಡ್","डैशबोर्ड","டாஷ்போர்டு","డాష్‌బోర్డ్","ഡാഷ്ബോർഡ്","डॅशबोर्ड");
  T("Soil Analysis","ಮಣ್ಣು ವಿಶ್ಲೇಷಣೆ","मिट्टी विश्लेषण","மண் பகுப்பாய்வு","నేల విశ్లేషణ","മണ്ണ് വിശകലനം","माती विश्लेषण");
  T("Organic Solutions","ಸಾವಯವ ಪರಿಹಾರಗಳು","जैविक समाधान","இயற்கை தீர்வுகள்","సేంద్రియ పరిష్కారాలు","ജൈവ പരിഹാരങ്ങൾ","सेंद्रिय उपाय");
  T("Pest Management","ಕೀಟ ನಿರ್ವಹಣೆ","कीट प्रबंधन","பூச்சி மேலாண்மை","చీడపీడల నిర్వహణ","കീട നിയന്ത്രണം","कीड व्यवस्थापन");
  T("My Report","ನನ್ನ ವರದಿ","मेरी रिपोर्ट","என் அறிக்கை","నా నివేదిక","എന്റെ റിപ്പോർട്ട്","माझा अहवाल");
  T("Our Mission","ನಮ್ಮ ಧ್ಯೇಯ","हमारा मिशन","எங்கள் நோக்கம்","మా లక్ష్యం","ഞങ്ങളുടെ ദൗത്യം","आमचे ध्येय");
  T("Supporting sustainable agriculture through soil-based decisions and organic farming practices.","ಮಣ್ಣು ಆಧಾರಿತ ನಿರ್ಧಾರಗಳು ಮತ್ತು ಸಾವಯವ ಕೃಷಿ ಪದ್ಧತಿಗಳ ಮೂಲಕ ಸುಸ್ಥಿರ ಕೃಷಿಗೆ ಬೆಂಬಲ.","मिट्टी आधारित निर्णयों और जैविक खेती के तरीकों से टिकाऊ कृषि को समर्थन।","மண் சார்ந்த முடிவுகள் மற்றும் இயற்கை விவசாய முறைகள் மூலம் நிலையான வேளாண்மைக்கு ஆதரவு.","నేల ఆధారిత నిర్ణయాలు, సేంద్రియ వ్యవసాయ పద్ధతుల ద్వారా స్థిరమైన వ్యవసాయానికి మద్దతు.","മണ്ണ് അടിസ്ഥാനമാക്കിയ തീരുമാനങ്ങളിലൂടെയും ജൈവ കൃഷിരീതികളിലൂടെയും സുസ്ഥിര കൃഷിക്ക് പിന്തുണ.","माती-आधारित निर्णय आणि सेंद्रिय शेती पद्धतींद्वारे शाश्वत शेतीला पाठबळ.");
  T("Smart insights for healthier crops and soil","ಆರೋಗ್ಯಕರ ಬೆಳೆ ಮತ್ತು ಮಣ್ಣಿಗೆ ಸ್ಮಾರ್ಟ್ ಒಳನೋಟ","स्वस्थ फसल और मिट्टी के लिए स्मार्ट जानकारी","ஆரோக்கியமான பயிர் மற்றும் மண்ணுக்கான ஸ்மார்ட் நுண்ணறிவு","ఆరోగ్యకరమైన పంట, నేల కోసం స్మార్ట్ అంతర్దృష్టులు","ആരോഗ്യമുള്ള വിളകൾക്കും മണ്ണിനുമുള്ള സ്മാർട്ട് ഉൾക്കാഴ്ചകൾ","निरोगी पीक आणि मातीसाठी स्मार्ट माहिती");
  T("Language:","ಭಾಷೆ:","भाषा:","மொழி:","భాష:","ഭാഷ:","भाषा:");
  T("System Ready","ವ್ಯವಸ್ಥೆ ಸಿದ್ಧ","सिस्टम तैयार","அமைப்பு தயார்","సిస్టమ్ సిద్ధం","സിസ്റ്റം തയ്യാർ","प्रणाली तयार");

  // ---------- Dashboard ----------
  T("Grow Naturally. Harvest Sustainably.","ಸಹಜವಾಗಿ ಬೆಳೆಯಿರಿ. ಸುಸ್ಥಿರವಾಗಿ ಕೊಯ್ಲು ಮಾಡಿ.","प्राकृतिक रूप से उगाएँ। टिकाऊ ढंग से काटें।","இயற்கையாக வளருங்கள். நிலையாக அறுவடை செய்யுங்கள்.","సహజంగా పండించండి. స్థిరంగా పంట కోయండి.","സ്വാഭാവികമായി വളർത്തൂ. സുസ്ഥിരമായി വിളവെടുക്കൂ.","नैसर्गिकपणे पिकवा. शाश्वतपणे कापणी करा.");
  T("Welcome to AgroSmart! Explore soil health, crop-specific farming practices, organic alternatives and responsible pest management through one smart agricultural application.","AgroSmartಗೆ ಸ್ವಾಗತ! ಮಣ್ಣಿನ ಆರೋಗ್ಯ, ಬೆಳೆ-ನಿರ್ದಿಷ್ಟ ಕೃಷಿ ಪದ್ಧತಿಗಳು, ಸಾವಯವ ಪರ್ಯಾಯಗಳು ಮತ್ತು ಜವಾಬ್ದಾರಿಯುತ ಕೀಟ ನಿರ್ವಹಣೆಯನ್ನು ಒಂದೇ ಸ್ಮಾರ್ಟ್ ಅಪ್ಲಿಕೇಶನ್‌ನಲ್ಲಿ ತಿಳಿಯಿರಿ.","AgroSmart में आपका स्वागत है! एक ही स्मार्ट कृषि ऐप में मिट्टी की सेहत, फसल-विशेष खेती के तरीके, जैविक विकल्प और जिम्मेदार कीट प्रबंधन जानें।","AgroSmart-க்கு வரவேற்கிறோம்! மண் ஆரோக்கியம், பயிர் சார்ந்த விவசாய முறைகள், இயற்கை மாற்றுகள், பொறுப்பான பூச்சி மேலாண்மையை ஒரே ஸ்மார்ட் செயலியில் அறியுங்கள்.","AgroSmartకు స్వాగతం! నేల ఆరోగ్యం, పంట-నిర్దిష్ట సాగు పద్ధతులు, సేంద్రియ ప్రత్యామ్నాయాలు, బాధ్యతాయుత చీడపీడల నిర్వహణను ఒకే స్మార్ట్ యాప్‌లో తెలుసుకోండి.","AgroSmart-ലേക്ക് സ്വാഗതം! മണ്ണിന്റെ ആരോഗ്യം, വിള-നിർദ്ദിഷ്ട കൃഷിരീതികൾ, ജൈവ ബദലുകൾ, ഉത്തരവാദിത്തമുള്ള കീടനിയന്ത്രണം എന്നിവ ഒരൊറ്റ സ്മാർട്ട് ആപ്പിലൂടെ അറിയൂ.","AgroSmart मध्ये आपले स्वागत! मातीचे आरोग्य, पीक-विशिष्ट शेती पद्धती, सेंद्रिय पर्याय आणि जबाबदार कीड व्यवस्थापन एकाच स्मार्ट ॲपमधून जाणून घ्या.");
  T("Start Soil Analysis →","ಮಣ್ಣು ವಿಶ್ಲೇಷಣೆ ಪ್ರಾರಂಭಿಸಿ →","मिट्टी विश्लेषण शुरू करें →","மண் பகுப்பாய்வைத் தொடங்கு →","నేల విశ్లేషణ ప్రారంభించండి →","മണ്ണ് വിശകലനം തുടങ്ങൂ →","माती विश्लेषण सुरू करा →");
  T("Soil Parameters","ಮಣ್ಣಿನ ಮಾನದಂಡಗಳು","मिट्टी के मापदंड","மண் அளவுருக்கள்","నేల ప్రమాణాలు","മണ്ണിന്റെ ഘടകങ്ങൾ","मातीचे घटक");
  T("Supported Crops","ಬೆಂಬಲಿತ ಬೆಳೆಗಳು","समर्थित फसलें","ஆதரிக்கப்படும் பயிர்கள்","మద్దతు ఉన్న పంటలు","പിന്തുണയുള്ള വിളകൾ","समर्थित पिके");
  T("Organic Practices","ಸಾವಯವ ಪದ್ಧತಿಗಳು","जैविक पद्धतियाँ","இயற்கை முறைகள்","సేంద్రియ పద్ధతులు","ജൈവ രീതികൾ","सेंद्रिय पद्धती");
  T("Pest Categories","ಕೀಟ ವರ್ಗಗಳು","कीट श्रेणियाँ","பூச்சி வகைகள்","చీడపీడల వర్గాలు","കീട വിഭാഗങ്ങൾ","कीड प्रकार");
  T("Explore AgroSmart","AgroSmart ಅನ್ವೇಷಿಸಿ","AgroSmart को जानें","AgroSmart-ஐ ஆராயுங்கள்","AgroSmart అన్వేషించండి","AgroSmart പര്യവേക്ഷണം ചെയ്യൂ","AgroSmart जाणून घ्या");
  T("Explore","ಅನ್ವೇಷಿಸಿ","देखें","ஆராய்க","చూడండి","കാണുക","पहा");
  T("Soil Health Analysis","ಮಣ್ಣಿನ ಆರೋಗ್ಯ ವಿಶ್ಲೇಷಣೆ","मिट्टी स्वास्थ्य विश्लेषण","மண் ஆரோக்கிய பகுப்பாய்வு","నేల ఆరోగ్య విశ్లేషణ","മണ്ണിന്റെ ആരോഗ്യ വിശകലനം","माती आरोग्य विश्लेषण");
  T("Organic Alternatives","ಸಾವಯವ ಪರ್ಯಾಯಗಳು","जैविक विकल्प","இயற்கை மாற்றுகள்","సేంద్రియ ప్రత్యామ్నాయాలు","ജൈവ ബദലുകൾ","सेंद्रिय पर्याय");
  T("How AgroSmart Works","AgroSmart ಹೇಗೆ ಕೆಲಸ ಮಾಡುತ್ತದೆ","AgroSmart कैसे काम करता है","AgroSmart எவ்வாறு செயல்படுகிறது","AgroSmart ఎలా పనిచేస్తుంది","AgroSmart എങ്ങനെ പ്രവർത്തിക്കുന്നു","AgroSmart कसे कार्य करते");
  T("01. Enter soil test information","01. ಮಣ್ಣು ಪರೀಕ್ಷಾ ಮಾಹಿತಿ ನಮೂದಿಸಿ","01. मिट्टी जाँच की जानकारी दर्ज करें","01. மண் பரிசோதனை தகவலை உள்ளிடுங்கள்","01. నేల పరీక్ష వివరాలు నమోదు చేయండి","01. മണ്ണ് പരിശോധന വിവരങ്ങൾ നൽകൂ","01. माती चाचणी माहिती भरा");
  T("02. Select crop information","02. ಬೆಳೆ ಮಾಹಿತಿ ಆಯ್ಕೆಮಾಡಿ","02. फसल की जानकारी चुनें","02. பயிர் தகவலைத் தேர்ந்தெடுங்கள்","02. పంట వివరాలు ఎంచుకోండి","02. വിള വിവരങ്ങൾ തിരഞ്ഞെടുക്കൂ","02. पीक माहिती निवडा");
  T("03. Analyse entered details","03. ನಮೂದಿಸಿದ ವಿವರಗಳನ್ನು ವಿಶ್ಲೇಷಿಸಿ","03. दर्ज विवरण का विश्लेषण करें","03. உள்ளிட்ட விவரங்களை பகுப்பாய்வு செய்யுங்கள்","03. నమోదు చేసిన వివరాలను విశ్లేషించండి","03. നൽകിയ വിവരങ്ങൾ വിശകലനം ചെയ്യൂ","03. भरलेल्या माहितीचे विश्लेषण करा");
  T("04. Explore recommendations","04. ಶಿಫಾರಸುಗಳನ್ನು ನೋಡಿ","04. सिफारिशें देखें","04. பரிந்துரைகளைப் பாருங்கள்","04. సిఫార్సులను చూడండి","04. ശുപാർശകൾ കാണൂ","04. शिफारशी पहा");

  // ---------- Soil analysis form ----------
  T("Soil & Crop Analysis","ಮಣ್ಣು ಮತ್ತು ಬೆಳೆ ವಿಶ್ಲೇಷಣೆ","मिट्टी और फसल विश्लेषण","மண் மற்றும் பயிர் பகுப்பாய்வு","నేల మరియు పంట విశ్లేషణ","മണ്ണ്, വിള വിശകലനം","माती आणि पीक विश्लेषण");
  T("Enter your soil test report details to explore farming recommendations.","ಕೃಷಿ ಶಿಫಾರಸುಗಳನ್ನು ಪಡೆಯಲು ನಿಮ್ಮ ಮಣ್ಣು ಪರೀಕ್ಷಾ ವರದಿಯ ವಿವರಗಳನ್ನು ನಮೂದಿಸಿ.","खेती की सिफारिशें पाने के लिए अपनी मिट्टी जाँच रिपोर्ट का विवरण दर्ज करें।","விவசாய பரிந்துரைகளுக்கு உங்கள் மண் பரிசோதனை அறிக்கை விவரங்களை உள்ளிடுங்கள்.","వ్యవసాయ సిఫార్సుల కోసం మీ నేల పరీక్ష నివేదిక వివరాలు నమోదు చేయండి.","കൃഷി ശുപാർശകൾക്കായി നിങ്ങളുടെ മണ്ണ് പരിശോധനാ റിപ്പോർട്ട് വിവരങ്ങൾ നൽകൂ.","शेती शिफारशींसाठी तुमच्या माती चाचणी अहवालातील माहिती भरा.");
  T("Soil Test Information","ಮಣ್ಣು ಪರೀಕ್ಷಾ ಮಾಹಿತಿ","मिट्टी जाँच की जानकारी","மண் பரிசோதனை தகவல்","నేల పరీక్ష సమాచారం","മണ്ണ് പരിശോധന വിവരങ്ങൾ","माती चाचणी माहिती");
  T("Soil pH (0–14)","ಮಣ್ಣಿನ pH (0–14)","मिट्टी का pH (0–14)","மண் pH (0–14)","నేల pH (0–14)","മണ്ണിന്റെ pH (0–14)","मातीचा pH (0–14)");
  T("Nitrogen (N)","ಸಾರಜನಕ (N)","नाइट्रोजन (N)","நைட்ரஜன் (N)","నత్రజని (N)","നൈട്രജൻ (N)","नायट्रोजन (N)");
  T("Phosphorus (P)","ರಂಜಕ (P)","फॉस्फोरस (P)","பாஸ்பரஸ் (P)","భాస్వరం (P)","ഫോസ്ഫറസ് (P)","स्फुरद (P)");
  T("Potassium (K)","ಪೊಟ್ಯಾಸಿಯಂ (K)","पोटैशियम (K)","பொட்டாசியம் (K)","పొటాషియం (K)","പൊട്ടാസ്യം (K)","पालाश (K)");
  T("Enter NPK values using the units and testing method stated in your laboratory report. Soil fertility interpretation depends on the laboratory method and local standards.","ನಿಮ್ಮ ಪ್ರಯೋಗಾಲಯ ವರದಿಯಲ್ಲಿರುವ ಏಕಮಾನ ಮತ್ತು ವಿಧಾನದಂತೆ NPK ಮೌಲ್ಯಗಳನ್ನು ನಮೂದಿಸಿ. ಫಲವತ್ತತೆ ವಿವರಣೆ ಪ್ರಯೋಗಾಲಯ ವಿಧಾನ ಮತ್ತು ಸ್ಥಳೀಯ ಮಾನದಂಡಗಳ ಮೇಲೆ ಅವಲಂಬಿತ.","अपनी प्रयोगशाला रिपोर्ट में दी गई इकाइयों और विधि के अनुसार NPK मान दर्ज करें। उर्वरता की व्याख्या प्रयोगशाला विधि और स्थानीय मानकों पर निर्भर करती है।","உங்கள் ஆய்வக அறிக்கையில் உள்ள அலகுகள், முறையின்படி NPK மதிப்புகளை உள்ளிடுங்கள். வளத்தின் விளக்கம் ஆய்வக முறை மற்றும் உள்ளூர் தரநிலைகளைப் பொறுத்தது.","మీ ల్యాబ్ నివేదికలోని యూనిట్లు, పద్ధతి ప్రకారం NPK విలువలు నమోదు చేయండి. సారవంతం విశ్లేషణ ల్యాబ్ పద్ధతి, స్థానిక ప్రమాణాలపై ఆధారపడుతుంది.","നിങ്ങളുടെ ലാബ് റിപ്പോർട്ടിലെ യൂണിറ്റും രീതിയും അനുസരിച്ച് NPK മൂല്യങ്ങൾ നൽകൂ. ഫലഭൂയിഷ്ഠത വ്യാഖ്യാനം ലാബ് രീതിയെയും പ്രാദേശിക മാനദണ്ഡങ്ങളെയും ആശ്രയിക്കുന്നു.","तुमच्या प्रयोगशाळा अहवालातील एकके व पद्धतीनुसार NPK मूल्ये भरा. सुपीकतेचे अर्थनिर्वचन प्रयोगशाळा पद्धत व स्थानिक मानकांवर अवलंबून असते.");
  T("Crop Information","ಬೆಳೆ ಮಾಹಿತಿ","फसल की जानकारी","பயிர் தகவல்","పంట సమాచారం","വിള വിവരങ്ങൾ","पीक माहिती");
  T("Select Crop","ಬೆಳೆ ಆಯ್ಕೆಮಾಡಿ","फसल चुनें","பயிரைத் தேர்ந்தெடுக்கவும்","పంటను ఎంచుకోండి","വിള തിരഞ്ഞെടുക്കുക","पीक निवडा");
  T("Soil Type","ಮಣ್ಣಿನ ಪ್ರಕಾರ","मिट्टी का प्रकार","மண் வகை","నేల రకం","മണ്ണിന്റെ തരം","मातीचा प्रकार");
  T("Growing Season","ಬೆಳೆಯುವ ಋತು","उगाने का मौसम","பயிர் பருவம்","పంట కాలం","കൃഷി സീസൺ","पीक हंगाम");
  T("Water Availability","ನೀರಿನ ಲಭ್ಯತೆ","पानी की उपलब्धता","நீர் கிடைப்பு","నీటి లభ్యత","ജലലഭ്യത","पाण्याची उपलब्धता");
  T("Observed Pest or Plant Problem","ಗಮನಿಸಿದ ಕೀಟ ಅಥವಾ ಸಸ್ಯ ಸಮಸ್ಯೆ","देखी गई कीट या पौध समस्या","கவனித்த பூச்சி அல்லது தாவரப் பிரச்சினை","గమనించిన చీడ లేదా మొక్క సమస్య","ശ്രദ്ധിച്ച കീട/സസ്യ പ്രശ്നം","आढळलेली कीड किंवा पीक समस्या");
  T("Select observed problem","ಗಮನಿಸಿದ ಸಮಸ್ಯೆ ಆಯ್ಕೆಮಾಡಿ","देखी गई समस्या चुनें","கவனித்த பிரச்சினையைத் தேர்ந்தெடுக்கவும்","గమనించిన సమస్యను ఎంచుకోండి","ശ്രദ്ധിച്ച പ്രശ്നം തിരഞ്ഞെടുക്കുക","आढळलेली समस्या निवडा");
  T("Generate Recommendations →","ಶಿಫಾರಸುಗಳನ್ನು ರಚಿಸಿ →","सिफारिशें बनाएँ →","பரிந்துரைகளை உருவாக்கு →","సిఫార్సులను రూపొందించండి →","ശുപാർശകൾ തയ്യാറാക്കൂ →","शिफारशी तयार करा →");
  T("Use Sample Data","ಮಾದರಿ ಡೇಟಾ ಬಳಸಿ","नमूना डेटा उपयोग करें","மாதிரி தரவைப் பயன்படுத்து","నమూనా డేటా వాడండి","സാമ്പിൾ ഡാറ്റ ഉപയോഗിക്കൂ","नमुना डेटा वापरा");
  T("Reset","ಮರುಹೊಂದಿಸಿ","रीसेट","மீட்டமை","రీసెట్","റീസെറ്റ്","रीसेट");
  T("Choose crop","ಬೆಳೆ ಆಯ್ಕೆಮಾಡಿ","फसल चुनें","பயிரைத் தேர்ந்தெடுக்கவும்","పంటను ఎంచుకోండి","വിള തിരഞ്ഞെടുക്കുക","पीक निवडा");
  T("Choose soil","ಮಣ್ಣು ಆಯ್ಕೆಮಾಡಿ","मिट्टी चुनें","மண்ணைத் தேர்ந்தெடுக்கவும்","నేలను ఎంచుకోండి","മണ്ണ് തിരഞ്ഞെടുക്കുക","माती निवडा");
  T("Choose season","ಋತು ಆಯ್ಕೆಮಾಡಿ","मौसम चुनें","பருவத்தைத் தேர்ந்தெடுக்கவும்","కాలాన్ని ఎంచుకోండి","സീസൺ തിരഞ്ഞെടുക്കുക","हंगाम निवडा");
  T("Choose availability","ಲಭ್ಯತೆ ಆಯ್ಕೆಮಾಡಿ","उपलब्धता चुनें","கிடைப்பைத் தேர்ந்தெடுக்கவும்","లభ్యతను ఎంచుకోండి","ലഭ്യത തിരഞ്ഞെടുക്കുക","उपलब्धता निवडा");
  T("Choose if applicable","ಅನ್ವಯಿಸಿದರೆ ಆಯ್ಕೆಮಾಡಿ","यदि लागू हो तो चुनें","பொருந்தினால் தேர்ந்தெடுக்கவும்","వర్తిస్తే ఎంచుకోండి","ബാധകമെങ്കിൽ തിരഞ്ഞെടുക്കുക","लागू असल्यास निवडा");
  T("Example: 6.5","ಉದಾಹರಣೆ: 6.5","उदाहरण: 6.5","எடுத்துக்காட்டு: 6.5","ఉదాహరణ: 6.5","ഉദാഹരണം: 6.5","उदाहरण: 6.5");
  T("Enter value","ಮೌಲ್ಯ ನಮೂದಿಸಿ","मान दर्ज करें","மதிப்பை உள்ளிடுங்கள்","విలువ నమోదు చేయండి","മൂല്യം നൽകൂ","मूल्य भरा");

  // ---------- Report ----------
  T("Farming Recommendation Report","ಕೃಷಿ ಶಿಫಾರಸು ವರದಿ","कृषि सिफारिश रिपोर्ट","விவசாய பரிந்துரை அறிக்கை","వ్యవసాయ సిఫార్సు నివేదిక","കൃഷി ശുപാർശ റിപ്പോർട്ട്","शेती शिफारस अहवाल");
  T("Review and print your latest soil and crop analysis.","ನಿಮ್ಮ ಇತ್ತೀಚಿನ ಮಣ್ಣು ಮತ್ತು ಬೆಳೆ ವಿಶ್ಲೇಷಣೆಯನ್ನು ವೀಕ್ಷಿಸಿ ಮತ್ತು ಮುದ್ರಿಸಿ.","अपना नवीनतम मिट्टी और फसल विश्लेषण देखें और प्रिंट करें।","உங்கள் சமீபத்திய மண் மற்றும் பயிர் பகுப்பாய்வைப் பார்த்து அச்சிடுங்கள்.","మీ తాజా నేల, పంట విశ్లేషణను చూసి ప్రింట్ చేయండి.","നിങ്ങളുടെ ഏറ്റവും പുതിയ മണ്ണ്, വിള വിശകലനം കണ്ട് പ്രിന്റ് ചെയ്യൂ.","तुमचे नवीनतम माती व पीक विश्लेषण पहा आणि प्रिंट करा.");
  T("No report generated yet. Complete Soil Analysis to create your report.","ಇನ್ನೂ ವರದಿ ರಚಿಸಿಲ್ಲ. ವರದಿ ಪಡೆಯಲು ಮಣ್ಣು ವಿಶ್ಲೇಷಣೆ ಪೂರ್ಣಗೊಳಿಸಿ.","अभी कोई रिपोर्ट नहीं बनी। रिपोर्ट के लिए मिट्टी विश्लेषण पूरा करें।","இன்னும் அறிக்கை உருவாக்கப்படவில்லை. அறிக்கைக்கு மண் பகுப்பாய்வை முடிக்கவும்.","ఇంకా నివేదిక రూపొందలేదు. నివేదిక కోసం నేల విశ్లేషణ పూర్తి చేయండి.","ഇതുവരെ റിപ്പോർട്ട് തയ്യാറായിട്ടില്ല. റിപ്പോർട്ടിനായി മണ്ണ് വിശകലനം പൂർത്തിയാക്കൂ.","अजून अहवाल तयार नाही. अहवालासाठी माती विश्लेषण पूर्ण करा.");
  T("Print / Save PDF","ಮುದ್ರಿಸಿ / PDF ಉಳಿಸಿ","प्रिंट / PDF सहेजें","அச்சிடு / PDF சேமி","ప్రింట్ / PDF సేవ్","പ്രിന്റ് / PDF സേവ്","प्रिंट / PDF जतन करा");
  T("AgroSmart Recommendation Report","AgroSmart ಶಿಫಾರಸು ವರದಿ","AgroSmart सिफारिश रिपोर्ट","AgroSmart பரிந்துரை அறிக்கை","AgroSmart సిఫార్సు నివేదిక","AgroSmart ശുപാർശ റിപ്പോർട്ട്","AgroSmart शिफारस अहवाल");
  T("1. Farmer Input Summary","1. ರೈತರ ಇನ್‌ಪುಟ್ ಸಾರಾಂಶ","1. किसान इनपुट सारांश","1. விவசாயி உள்ளீட்டு சுருக்கம்","1. రైతు ఇన్‌పుట్ సారాంశం","1. കർഷക ഇൻപുട്ട് സംഗ്രഹം","1. शेतकरी माहिती सारांश");
  T("2. Soil Test Observations","2. ಮಣ್ಣು ಪರೀಕ್ಷಾ ಅವಲೋಕನಗಳು","2. मिट्टी जाँच अवलोकन","2. மண் பரிசோதனை கவனிப்புகள்","2. నేల పరీక్ష పరిశీలనలు","2. മണ്ണ് പരിശോധനാ നിരീക്ഷണങ്ങൾ","2. माती चाचणी निरीक्षणे");
  T("3. Crop-Specific Recommendations","3. ಬೆಳೆ-ನಿರ್ದಿಷ್ಟ ಶಿಫಾರಸುಗಳು","3. फसल-विशेष सिफारिशें","3. பயிர் சார்ந்த பரிந்துரைகள்","3. పంట-నిర్దిష్ట సిఫార్సులు","3. വിള-നിർദ്ദിഷ്ട ശുപാർശകൾ","3. पीक-विशिष्ट शिफारशी");
  T("4. Personalised Organic Solutions","4. ವೈಯಕ್ತಿಕ ಸಾವಯವ ಪರಿಹಾರಗಳು","4. व्यक्तिगत जैविक समाधान","4. தனிப்பயன் இயற்கை தீர்வுகள்","4. వ్యక్తిగత సేంద్రియ పరిష్కారాలు","4. വ്യക്തിഗത ജൈവ പരിഹാരങ്ങൾ","4. वैयक्तिक सेंद्रिय उपाय");
  T("5. Soil Management","5. ಮಣ್ಣು ನಿರ್ವಹಣೆ","5. मिट्टी प्रबंधन","5. மண் மேலாண்மை","5. నేల నిర్వహణ","5. മണ്ണ് പരിപാലനം","5. माती व्यवस्थापन");
  T("6. Water Management","6. ನೀರು ನಿರ್ವಹಣೆ","6. जल प्रबंधन","6. நீர் மேலாண்மை","6. నీటి నిర్వహణ","6. ജല പരിപാലനം","6. पाणी व्यवस्थापन");
  T("7. Personalised Pest Management","7. ವೈಯಕ್ತಿಕ ಕೀಟ ನಿರ್ವಹಣೆ","7. व्यक्तिगत कीट प्रबंधन","7. தனிப்பயன் பூச்சி மேலாண்மை","7. వ్యక్తిగత చీడపీడల నిర్వహణ","7. വ്യക്തിഗത കീട നിയന്ത്രണം","7. वैयक्तिक कीड व्यवस्थापन");
  T("Crop:","ಬೆಳೆ:","फसल:","பயிர்:","పంట:","വിള:","पीक:");
  T("Soil type:","ಮಣ್ಣಿನ ಪ್ರಕಾರ:","मिट्टी का प्रकार:","மண் வகை:","నేల రకం:","മണ്ണിന്റെ തരം:","मातीचा प्रकार:");
  T("Season:","ಋತು:","मौसम:","பருவம்:","కాలం:","സീസൺ:","हंगाम:");
  T("Water availability:","ನೀರಿನ ಲಭ್ಯತೆ:","पानी की उपलब्धता:","நீர் கிடைப்பு:","నీటి లభ్యత:","ജലലഭ്യത:","पाण्याची उपलब्धता:");
  T("Observed problem:","ಗಮನಿಸಿದ ಸಮಸ್ಯೆ:","देखी गई समस्या:","கவனித்த பிரச்சினை:","గమనించిన సమస్య:","ശ്രദ്ധിച്ച പ്രശ്നം:","आढळलेली समस्या:");
  T("Soil pH","ಮಣ್ಣಿನ pH","मिट्टी का pH","மண் pH","నేల pH","മണ്ണിന്റെ pH","मातीचा pH");
  T("Nitrogen","ಸಾರಜನಕ","नाइट्रोजन","நைட்ரஜன்","నత్రజని","നൈട്രജൻ","नायट्रोजन");
  T("Phosphorus","ರಂಜಕ","फॉस्फोरस","பாஸ்பரஸ்","భాస్వరం","ഫോസ്ഫറസ്","स्फुरद");
  T("Potassium","ಪೊಟ್ಯಾಸಿಯಂ","पोटैशियम","பொட்டாசியம்","పొటాషియం","പൊട്ടാസ്യം","पालाश");
  T("Important Agricultural Advisory:","ಪ್ರಮುಖ ಕೃಷಿ ಸೂಚನೆ:","महत्वपूर्ण कृषि सलाह:","முக்கிய விவசாய அறிவுரை:","ముఖ్యమైన వ్యవసాయ సూచన:","പ്രധാന കാർഷിക നിർദ്ദേശം:","महत्त्वाचा कृषी सल्ला:");

  // ---------- Alerts ----------
  T("Please complete all the fields.","ದಯವಿಟ್ಟು ಎಲ್ಲಾ ಕ್ಷೇತ್ರಗಳನ್ನು ಪೂರ್ಣಗೊಳಿಸಿ.","कृपया सभी फ़ील्ड भरें।","அனைத்து புலங்களையும் நிரப்பவும்.","దయచేసి అన్ని ఫీల్డ్‌లను పూరించండి.","എല്ലാ ഫീൽഡുകളും പൂരിപ്പിക്കുക.","कृपया सर्व रकाने भरा.");
  T("Please enter valid soil test values.","ದಯವಿಟ್ಟು ಮಾನ್ಯ ಮಣ್ಣು ಪರೀಕ್ಷಾ ಮೌಲ್ಯಗಳನ್ನು ನಮೂದಿಸಿ.","कृपया मिट्टी जाँच के सही मान दर्ज करें।","சரியான மண் பரிசோதனை மதிப்புகளை உள்ளிடவும்.","దయచేసి సరైన నేల పరీక్ష విలువలు నమోదు చేయండి.","ശരിയായ മണ്ണ് പരിശോധനാ മൂല്യങ്ങൾ നൽകുക.","कृपया योग्य माती चाचणी मूल्ये भरा.");
  T("Sample data loaded! Click Generate Recommendations.","ಮಾದರಿ ಡೇಟಾ ಲೋಡ್ ಆಗಿದೆ! 'ಶಿಫಾರಸುಗಳನ್ನು ರಚಿಸಿ' ಕ್ಲಿಕ್ ಮಾಡಿ.","नमूना डेटा लोड हो गया! 'सिफारिशें बनाएँ' पर क्लिक करें।","மாதிரி தரவு ஏற்றப்பட்டது! 'பரிந்துரைகளை உருவாக்கு' என்பதைக் கிளிக் செய்யவும்.","నమూనా డేటా లోడ్ అయింది! 'సిఫార్సులను రూపొందించండి' క్లిక్ చేయండి.","സാമ്പിൾ ഡാറ്റ ലോഡ് ആയി! 'ശുപാർശകൾ തയ്യാറാക്കൂ' ക്ലിക്ക് ചെയ്യൂ.","नमुना डेटा लोड झाला! 'शिफारशी तयार करा' क्लिक करा.");

  // ---------- Dynamically generated recommendation content ----------
  // These entries are essential: analyze() creates this content after page load.
  T("Generated:","ರಚಿಸಿದ ದಿನಾಂಕ:","तैयार किया गया:","உருவாக்கப்பட்டது:","రూపొందించిన సమయం:","തയ്യാറാക്കിയത്:","तयार केले:");
  T("Crop:","ಬೆಳೆ:","फसल:","பயிர்:","పంట:","വിള:","पीक:");
  T("Soil type:","ಮಣ್ಣಿನ ಪ್ರಕಾರ:","मिट्टी का प्रकार:","மண் வகை:","నేల రకం:","മണ്ണിന്റെ തരം:","मातीचा प्रकार:");
  T("Season:","ಋತು:","मौसम:","பருவம்:","కాలం:","സീസൺ:","हंगाम:");
  T("Water availability:","ನೀರಿನ ಲಭ್ಯತೆ:","पानी की उपलब्धता:","நீர் கிடைப்பு:","నీటి లభ్యత:","ജലലഭ്യത:","पाण्याची उपलब्धता:");
  T("Observed problem:","ಗಮನಿಸಿದ ಸಮಸ್ಯೆ:","देखी गई समस्या:","கவனித்த பிரச்சினை:","గమనించిన సమస్య:","ശ്രദ്ധിച്ച പ്രശ്നം:","आढळलेली समस्या:");
  T("Soil pH position (0–14)","ಮಣ್ಣಿನ pH ಸ್ಥಾನ (0–14)","मिट्टी का pH स्तर (0–14)","மண் pH நிலை (0–14)","నేల pH స్థానం (0–14)","മണ്ണിന്റെ pH സ്ഥാനം (0–14)","मातीचा pH स्तर (0–14)");
  T("The pH bar shows the numerical position only. It is not a crop suitability score.","pH ಪಟ್ಟಿಯು ಸಂಖ್ಯಾತ್ಮಕ ಸ್ಥಾನವನ್ನು ಮಾತ್ರ ತೋರಿಸುತ್ತದೆ. ಇದು ಬೆಳೆ ಸೂಕ್ತತೆಯ ಅಂಕವಲ್ಲ.","pH बार केवल संख्यात्मक स्थिति दिखाता है। यह फसल उपयुक्तता का स्कोर नहीं है।","pH பட்டை எண்ணியல் நிலையை மட்டுமே காட்டுகிறது. இது பயிர் பொருத்த மதிப்பெண் அல்ல.","pH బార్ సంఖ్యా స్థానాన్ని మాత్రమే చూపిస్తుంది. ఇది పంట అనుకూలత స్కోరు కాదు.","pH पट्टी फक्त संख्यात्मक स्थिती दाखवते. हा पीक योग्यतेचा गुणांक नाही.","pH पट्टी केवळ संख्यात्मक स्थान दाखवते. हा पीक योग्यतेचा गुण नाही.");
  T("pH observation:","pH ಅವಲೋಕನ:","pH अवलोकन:","pH கவனிப்பு:","pH పరిశీలన:","pH നിരീക്ഷണം:","pH निरीक्षण:");
  T("NPK information:","NPK ಮಾಹಿತಿ:","NPK जानकारी:","NPK தகவல்:","NPK సమాచారం:","NPK വിവരം:","NPK माहिती:");
  T("Your values have been recorded. Their low, medium or high status cannot be established without the laboratory method, units and applicable regional reference standards.","ನಿಮ್ಮ ಮೌಲ್ಯಗಳನ್ನು ದಾಖಲಿಸಲಾಗಿದೆ. ಪ್ರಯೋಗಾಲಯದ ವಿಧಾನ, ಘಟಕಗಳು ಮತ್ತು ಅನ್ವಯಿಸುವ ಪ್ರಾದೇಶಿಕ ಮಾನದಂಡಗಳಿಲ್ಲದೆ ಅವು ಕಡಿಮೆ, ಮಧ್ಯಮ ಅಥವಾ ಹೆಚ್ಚು ಎಂದು ನಿರ್ಧರಿಸಲಾಗುವುದಿಲ್ಲ.","आपके मान दर्ज कर लिए गए हैं। प्रयोगशाला विधि, इकाइयों और लागू क्षेत्रीय मानकों के बिना उनका निम्न, मध्यम या उच्च स्तर निर्धारित नहीं किया जा सकता।","உங்கள் மதிப்புகள் பதிவு செய்யப்பட்டுள்ளன. ஆய்வக முறை, அலகுகள் மற்றும் பொருந்தும் பிராந்திய தரநிலைகள் இல்லாமல் அவற்றின் குறைந்த, நடுத்தர அல்லது உயர்ந்த நிலையைத் தீர்மானிக்க முடியாது.","మీ విలువలు నమోదు చేయబడ్డాయి. ప్రయోగశాల పద్ధతి, యూనిట్లు, ప్రాంతీయ ప్రమాణాలు లేకుండా వాటిని తక్కువ, మధ్యస్థం లేదా ఎక్కువగా నిర్ణయించలేము.","നിങ്ങളുടെ മൂല്യങ്ങൾ രേഖപ്പെടുത്തി. ലബോറട്ടറി രീതി, യൂണിറ്റുകൾ, പ്രാദേശിക മാനദണ്ഡങ്ങൾ എന്നിവയില്ലാതെ അവയുടെ കുറഞ്ഞ, ഇടത്തരം, ഉയർന്ന നില നിർണ്ണയിക്കാനാവില്ല.","तुमची मूल्ये नोंदवली आहेत. प्रयोगशाळेची पद्धत, एकके आणि लागू प्रादेशिक मानके नसताना ती कमी, मध्यम किंवा जास्त आहेत हे ठरवता येत नाही.");
  T("Based on the soil and crop information you entered, explore these organic alternatives:","ನೀವು ನಮೂದಿಸಿದ ಮಣ್ಣು ಮತ್ತು ಬೆಳೆ ಮಾಹಿತಿಯ ಆಧಾರದ ಮೇಲೆ, ಈ ಸಾವಯವ ಪರ್ಯಾಯಗಳನ್ನು ಪರಿಗಣಿಸಿ:","आपके द्वारा दी गई मिट्टी और फसल की जानकारी के आधार पर, इन जैविक विकल्पों पर विचार करें:","நீங்கள் உள்ளிட்ட மண் மற்றும் பயிர் தகவலின் அடிப்படையில், இந்த இயற்கை மாற்றுகளைப் பாருங்கள்:","మీరు నమోదు చేసిన నేల, పంట సమాచారం ఆధారంగా ఈ సేంద్రియ ప్రత్యామ్నాయాలను పరిశీలించండి:","നിങ്ങൾ നൽകിയ മണ്ണിന്റെയും വിളയുടെയും വിവരങ്ങളുടെ അടിസ്ഥാനത്തിൽ ഈ ജൈവ ബദലുകൾ പരിഗണിക്കൂ:","तुम्ही दिलेल्या माती व पिकाच्या माहितीच्या आधारे हे सेंद्रिय पर्याय पाहा:");
  T("Selected problem:","ಆಯ್ಕೆ ಮಾಡಿದ ಸಮಸ್ಯೆ:","चुनी गई समस्या:","தேர்ந்தெடுத்த பிரச்சினை:","ఎంచుకున్న సమస్య:","തിരഞ്ഞെടുത്ത പ്രശ്നം:","निवडलेली समस्या:");
  T("Recommended management practices:","ಶಿಫಾರಸು ಮಾಡಿದ ನಿರ್ವಹಣಾ ಪದ್ಧತಿಗಳು:","अनुशंसित प्रबंधन तरीके:","பரிந்துரைக்கப்படும் மேலாண்மை முறைகள்:","సిఫార్సు చేసిన నిర్వహణ పద్ధతులు:","ശുപാർശ ചെയ്യുന്ന പരിപാലന രീതികൾ:","शिफारस केलेल्या व्यवस्थापन पद्धती:");
  T("Integrated Pest Management (IPM) combines preventive, physical and biological approaches to manage crop pests.","ಸಮಗ್ರ ಕೀಟ ನಿರ್ವಹಣೆ (IPM) ಬೆಳೆ ಕೀಟಗಳನ್ನು ನಿಯಂತ್ರಿಸಲು ತಡೆಗಟ್ಟುವ, ಭೌತಿಕ ಮತ್ತು ಜೈವಿಕ ವಿಧಾನಗಳನ್ನು ಸಂಯೋಜಿಸುತ್ತದೆ.","एकीकृत कीट प्रबंधन (IPM) फसल के कीटों को नियंत्रित करने के लिए निवारक, भौतिक और जैविक तरीकों को जोड़ता है।","ஒருங்கிணைந்த பூச்சி மேலாண்மை (IPM) பயிர் பூச்சிகளைக் கட்டுப்படுத்த தடுப்பு, இயற்பியல் மற்றும் உயிரியல் முறைகளை இணைக்கிறது.","సమగ్ర చీడపీడల నిర్వహణ (IPM) పంట చీడపీడలను నియంత్రించడానికి నివారణ, భౌతిక, జీవ పద్ధతులను కలిపి ఉపయోగిస్తుంది.","സംയോജിത കീടനിയന്ത്രണം (IPM) വിളകളിലെ കീടങ്ങളെ നിയന്ത്രിക്കാൻ പ്രതിരോധ, ഭൗതിക, ജൈവ മാർഗങ്ങൾ സംയോജിപ്പിക്കുന്നു.","एकात्मिक कीड व्यवस्थापन (IPM) पिकांवरील किडींचे नियंत्रण करण्यासाठी प्रतिबंधात्मक, भौतिक आणि जैविक पद्धती एकत्रित करते.");
  T("These are educational, rule-based suggestions, not validated farm-specific prescriptions. The NPK thresholds and nutrient classifications are intentionally not inferred from raw values. Consult local agricultural experts and soil laboratories before changing nutrient inputs or crop protection practices. No pesticide product or application dose is prescribed.","ಇವು ಶೈಕ್ಷಣಿಕ, ನಿಯಮಾಧಾರಿತ ಸಲಹೆಗಳು ಮಾತ್ರ; ನಿರ್ದಿಷ್ಟ ಜಮೀನಿಗೆ ದೃಢೀಕರಿಸಿದ ಸೂಚನೆಗಳಲ್ಲ. ಕಚ್ಚಾ ಮೌಲ್ಯಗಳಿಂದ NPK ಮಿತಿಗಳು ಅಥವಾ ಪೋಷಕಾಂಶ ವರ್ಗಗಳನ್ನು ಊಹಿಸಲಾಗಿಲ್ಲ. ಪೋಷಕಾಂಶ ಬಳಕೆ ಅಥವಾ ಬೆಳೆ ರಕ್ಷಣಾ ಕ್ರಮಗಳನ್ನು ಬದಲಾಯಿಸುವ ಮೊದಲು ಸ್ಥಳೀಯ ಕೃಷಿ ತಜ್ಞರು ಮತ್ತು ಮಣ್ಣು ಪ್ರಯೋಗಾಲಯಗಳನ್ನು ಸಂಪರ್ಕಿಸಿ. ಯಾವುದೇ ಕೀಟನಾಶಕ ಉತ್ಪನ್ನ ಅಥವಾ ಬಳಕೆಯ ಪ್ರಮಾಣವನ್ನು ಸೂಚಿಸಲಾಗಿಲ್ಲ.","ये शैक्षिक, नियम-आधारित सुझाव हैं, किसी विशेष खेत के लिए प्रमाणित निर्देश नहीं। कच्चे मानों से NPK सीमाएँ या पोषक वर्ग निर्धारित नहीं किए गए हैं। पोषक तत्वों के उपयोग या फसल सुरक्षा तरीकों में बदलाव से पहले स्थानीय कृषि विशेषज्ञों और मिट्टी प्रयोगशालाओं से सलाह लें। किसी कीटनाशक उत्पाद या खुराक की सिफारिश नहीं की गई है।","இவை கல்வி நோக்கத்திற்கான, விதிமுறை அடிப்படையிலான பரிந்துரைகள் மட்டுமே; குறிப்பிட்ட பண்ணைக்கான சரிபார்க்கப்பட்ட வழிமுறைகள் அல்ல. மூல மதிப்புகளிலிருந்து NPK வரம்புகள் அல்லது ஊட்டச்சத்து வகைகள் கணிக்கப்படவில்லை. உரப் பயன்பாடு அல்லது பயிர் பாதுகாப்பு முறைகளை மாற்றுவதற்கு முன் உள்ளூர் வேளாண் நிபுணர்கள் மற்றும் மண் ஆய்வகங்களை அணுகவும். எந்த பூச்சிக்கொல்லி தயாரிப்போ அளவோ பரிந்துரைக்கப்படவில்லை.","ఇవి విద్యాపరమైన, నియమాల ఆధారిత సూచనలు మాత్రమే; నిర్దిష్ట వ్యవసాయ క్షేత్రానికి ధృవీకరించిన సూచనలు కావు. ముడి విలువల ఆధారంగా NPK పరిమితులు లేదా పోషక వర్గీకరణలు ఊహించలేదు. పోషకాల వినియోగం లేదా పంట రక్షణ పద్ధతులు మార్చే ముందు స్థానిక వ్యవసాయ నిపుణులు, నేల ప్రయోగశాలలను సంప్రదించండి. ఏ పురుగుమందు ఉత్పత్తి లేదా మోతాదు సూచించబడలేదు.","ഇവ വിദ്യാഭ്യാസപരവും നിയമാധിഷ്ഠിതവുമായ നിർദ്ദേശങ്ങളാണ്; പ്രത്യേക കൃഷിയിടത്തിനായി സ്ഥിരീകരിച്ച നിർദ്ദേശങ്ങളല്ല. അസംസ്കൃത മൂല്യങ്ങളിൽ നിന്ന് NPK പരിധികളോ പോഷക വർഗ്ഗീകരണങ്ങളോ അനുമാനിച്ചിട്ടില്ല. പോഷകങ്ങൾ നൽകുന്നതിലോ വിളസംരക്ഷണ രീതികളിലോ മാറ്റം വരുത്തുന്നതിന് മുമ്പ് പ്രാദേശിക കാർഷിക വിദഗ്ധരെയും മണ്ണ് ലബോറട്ടറികളെയും സമീപിക്കുക. കീടനാശിനി ഉൽപ്പന്നമോ പ്രയോഗ അളവോ നിർദ്ദേശിച്ചിട്ടില്ല.","या शैक्षणिक, नियमाधारित सूचना आहेत; विशिष्ट शेतासाठी प्रमाणित शिफारसी नाहीत. कच्च्या मूल्यांवरून NPK मर्यादा किंवा पोषक वर्ग ठरवलेले नाहीत. पोषकद्रव्यांचा वापर किंवा पीक संरक्षण पद्धती बदलण्यापूर्वी स्थानिक कृषी तज्ज्ञ आणि माती प्रयोगशाळांचा सल्ला घ्या. कोणतेही कीटकनाशक उत्पादन किंवा वापराचे प्रमाण सुचवलेले नाही.");

  // Crop names and farmer-selected values appear inside the generated report.
  T("Rice","ಅಕ್ಕಿ","धान","அரிசி","వరి","നെല്ല്","भात");
  T("Tomato","ಟೊಮೇಟೊ","टमाटर","தக்காளி","టమాటా","തക്കാളി","टोमॅटो");
  T("Wheat","ಗೋಧಿ","गेहूँ","கோதுமை","గోధుమ","ഗോതമ്പ്","गहू");
  T("Maize","ಮೆಕ್ಕೆಜೋಳ","मक्का","மக்காச்சோளம்","మొక్కజొన్న","ചോളം","मका");
  T("Groundnut","ಕಡಲೆಕಾಯಿ","मूंगफली","நிலக்கடலை","వేరుశెనగ","നിലക്കടല","भुईमूग");
  T("Chilli","ಮೆಣಸಿನಕಾಯಿ","मिर्च","மிளகாய்","మిరప","മുളക്","मिरची");
  T("Brinjal","ಬದನೆಕಾಯಿ","बैंगन","கத்தரிக்காய்","వంకాయ","വഴുതന","वांगी");
  T("Clay","ಜೇಡಿ ಮಣ್ಣು","चिकनी मिट्टी","களிமண்","బంకమట్టి","കളിമണ്ണ്","चिकणमाती");
  T("Loamy","ಲೋಮಿ ಮಣ್ಣು","दोमट मिट्टी","வண்டல் மண்","లోమీ నేల","ലോമി മണ്ണ്","पोयटायुक्त माती");
  T("Sandy","ಮರಳು ಮಣ್ಣು","रेतीली मिट्टी","மணற்பாங்கான மண்","ఇసుక నేల","മണൽ മണ്ണ്","रेताड माती");
  T("Black Soil","ಕಪ್ಪು ಮಣ್ಣು","काली मिट्टी","கரிசல் மண்","నల్ల నేల","കറുത്ത മണ്ണ്","काळी माती");
  T("Red Soil","ಕೆಂಪು ಮಣ್ಣು","लाल मिट्टी","செம்மண்","ఎర్ర నేల","ചുവന്ന മണ്ണ്","लाल माती");
  T("Kharif","ಖರೀಫ್","खरीफ","கரீஃப்","ఖరీఫ్","ഖാരിഫ്","खरीप");
  T("Rabi","ರಬಿ","रबी","ரபி","రబీ","റാബി","रब्बी");
  T("Summer","ಬೇಸಿಗೆ","ग्रीष्म","கோடை","వేసవి","വേനൽക്കാലം","उन्हाळा");
  T("Good","ಉತ್ತಮ","अच्छी","நன்று","మంచిది","നല്ലത്","चांगली");
  T("Moderate","ಮಧ್ಯಮ","मध्यम","மிதமான","మధ్యస్థం","മിതമായ","मध्यम");
  T("Limited","ಸೀಮಿತ","सीमित","குறைவு","పరిమితం","പരിമിതം","मर्यादित");
  T("Chewing insects","ಎಲೆ/ಸಸ್ಯ ಭಾಗಗಳನ್ನು ತಿನ್ನುವ ಕೀಟಗಳು","पत्तियाँ/भाग खाने वाले कीट","இலைகளை உண்ணும் பூச்சிகள்","ఆకులు తినే పురుగులు","ഇല തിന്നുന്ന കീടങ്ങൾ","पाने खाणारे कीटक");
  T("Sucking insects","ರಸ ಹೀರುವ ಕೀಟಗಳು","रस चूसने वाले कीट","சாறு உறிஞ்சும் பூச்சிகள்","రసం పీల్చే పురుగులు","നീരൂറ്റുന്ന കീടങ്ങൾ","रस शोषण करणारे कीटक");
  T("Fruit damage","ಹಣ್ಣಿನ ಹಾನಿ","फल को नुकसान","பழ சேதம்","పండ్ల నష్టం","ഫലനാശം","फळांचे नुकसान");
  T("Leaf disease symptoms","ಎಲೆ ರೋಗದ ಲಕ್ಷಣಗಳು","पत्ती रोग के लक्षण","இலை நோய் அறிகுறிகள்","ఆకు వ్యాధి లక్షణాలు","ഇലരോഗ ലക്ഷണങ്ങൾ","पानावरील रोगाची लक्षणे");
  T("Yellowing leaves","ಹಳದಿ ಬಣ್ಣಕ್ಕೆ ತಿರುಗುವ ಎಲೆಗಳು","पीली पड़ती पत्तियाँ","மஞ்சளாகும் இலைகள்","పసుపు రంగులోకి మారే ఆకులు","മഞ്ഞനിറമാകുന്ന ഇലകൾ","पिवळी पडणारी पाने");
  T("No visible problem","ಗೋಚರಿಸುವ ಸಮಸ್ಯೆ ಇಲ್ಲ","कोई दिखाई देने वाली समस्या नहीं","வெளிப்படையான பிரச்சினை இல்லை","కనిపించే సమస్య లేదు","കാണാവുന്ന പ്രശ്നമില്ല","दिसणारी समस्या नाही");
  T("Not sure","ಖಚಿತವಿಲ್ಲ","निश्चित नहीं","உறுதியாகத் தெரியவில்லை","నిశ్చయంగా తెలియదు","ഉറപ്പില്ല","खात्री नाही");

  // Crop-specific advice generated from cropInfo.
  T("Explore appropriate water management, healthy seedlings, residue composting and suitable crop rotation.","ಸೂಕ್ತ ನೀರಿನ ನಿರ್ವಹಣೆ, ಆರೋಗ್ಯಕರ ಸಸಿಗಳು, ಬೆಳೆ ಅವಶೇಷಗಳ ಕಾಂಪೋಸ್ಟಿಂಗ್ ಮತ್ತು ಸೂಕ್ತ ಬೆಳೆ ಪರಿವರ್ತನೆಯನ್ನು ಅನುಸರಿಸಿ.","उचित जल प्रबंधन, स्वस्थ पौध, फसल अवशेषों की खाद और उपयुक्त फसल चक्र अपनाएँ।","சரியான நீர் மேலாண்மை, ஆரோக்கியமான நாற்றுகள், பயிர் கழிவுகளை உரமாக்குதல் மற்றும் பொருத்தமான பயிர் சுழற்சியைப் பின்பற்றுங்கள்.","తగిన నీటి నిర్వహణ, ఆరోగ్యకరమైన నార్లు, పంట అవశేషాల కంపోస్టింగ్, అనుకూల పంట మార్పిడిని అనుసరించండి.","യോഗ്യമായ ജലപരിപാലനം, ആരോഗ്യകരമായ തൈകൾ, വിളാവശിഷ്ട കമ്പോസ്റ്റിംഗ്, അനുയോജ്യമായ വിളമാറ്റം എന്നിവ പിന്തുടരുക.","योग्य पाणी व्यवस्थापन, निरोगी रोपे, पीक अवशेषांचे कंपोस्टिंग आणि योग्य पीक फेरपालट करा.");
  T("Use healthy seedlings, suitable crop rotation, regular field monitoring and appropriate support for plants.","ಆರೋಗ್ಯಕರ ಸಸಿಗಳು, ಸೂಕ್ತ ಬೆಳೆ ಪರಿವರ್ತನೆ, ನಿಯಮಿತ ಹೊಲ ಪರಿಶೀಲನೆ ಮತ್ತು ಸಸ್ಯಗಳಿಗೆ ಅಗತ್ಯವಾದ ಆಧಾರವನ್ನು ಬಳಸಿ.","स्वस्थ पौध, उचित फसल चक्र, नियमित खेत निगरानी और पौधों को उचित सहारा दें।","ஆரோக்கியமான நாற்றுகள், பொருத்தமான பயிர் சுழற்சி, வழக்கமான வயல் கண்காணிப்பு மற்றும் தாவரங்களுக்கு தேவையான ஆதரவைப் பயன்படுத்துங்கள்.","ఆరోగ్యకరమైన నార్లు, తగిన పంట మార్పిడి, క్రమమైన పొల పరిశీలన, మొక్కలకు తగిన మద్దతు ఉపయోగించండి.","ആരോഗ്യകരമായ തൈകൾ, അനുയോജ്യമായ വിളമാറ്റം, പതിവായ വയൽ നിരീക്ഷണം, ചെടികൾക്ക് ആവശ്യമായ താങ്ങ് എന്നിവ ഉപയോഗിക്കുക.","निरोगी रोपे, योग्य पीक फेरपालट, नियमित शेत निरीक्षण आणि झाडांना योग्य आधार द्या.");
  T("Explore crop rotation, suitable residue management and balanced soil fertility practices.","ಬೆಳೆ ಪರಿವರ್ತನೆ, ಸೂಕ್ತ ಅವಶೇಷ ನಿರ್ವಹಣೆ ಮತ್ತು ಸಮತೋಲಿತ ಮಣ್ಣಿನ ಫಲವತ್ತತೆ ಪದ್ಧತಿಗಳನ್ನು ಅನುಸರಿಸಿ.","फसल चक्र, उचित अवशेष प्रबंधन और संतुलित मिट्टी उर्वरता के तरीके अपनाएँ।","பயிர் சுழற்சி, பொருத்தமான கழிவு மேலாண்மை மற்றும் சமநிலையான மண் வள நடைமுறைகளைப் பின்பற்றுங்கள்.","పంట మార్పిడి, తగిన అవశేషాల నిర్వహణ, సమతుల్య నేల సారవంతత పద్ధతులను అనుసరించండి.","വിളമാറ്റം, അനുയോജ്യമായ അവശിഷ്ട പരിപാലനം, സമതുലിത മണ്ണിന്റെ ഫലഭൂയിഷ്ഠതാ രീതികൾ പിന്തുടരുക.","पीक फेरपालट, योग्य अवशेष व्यवस्थापन आणि संतुलित मृदा सुपीकता पद्धती वापरा.");
  T("Use suitable spacing, field scouting and compatible legume rotations.","ಸೂಕ್ತ ಅಂತರ, ಹೊಲ ಪರಿಶೀಲನೆ ಮತ್ತು ಹೊಂದಾಣಿಕೆಯ ದ್ವಿದಳ ಧಾನ್ಯ ಬೆಳೆ ಪರಿವರ್ತನೆಯನ್ನು ಬಳಸಿ.","उचित दूरी, खेत निरीक्षण और अनुकूल दलहनी फसल चक्र अपनाएँ।","பொருத்தமான இடைவெளி, வயல் கண்காணிப்பு மற்றும் ஏற்ற பயறு வகை பயிர் சுழற்சியைப் பயன்படுத்துங்கள்.","తగిన మొక్కల మధ్య దూరం, పొల పరిశీలన, అనుకూల పప్పుధాన్య పంట మార్పిడిని ఉపయోగించండి.","योग्य अंतर, शेत निरीक्षण आणि सुसंगत कडधान्य पीक फेरपालट वापरा.","അനുയോജ്യമായ അകലം, വയൽ നിരീക്ഷണം, അനുയോജ്യമായ പയർവിള മാറ്റം എന്നിവ ഉപയോഗിക്കുക.");
  T("Use healthy seeds, crop rotation and appropriate disease monitoring.","ಆರೋಗ್ಯಕರ ಬೀಜಗಳು, ಬೆಳೆ ಪರಿವರ್ತನೆ ಮತ್ತು ಸೂಕ್ತ ರೋಗ ಪರಿಶೀಲನೆಯನ್ನು ಅನುಸರಿಸಿ.","स्वस्थ बीज, फसल चक्र और उचित रोग निगरानी अपनाएँ।","ஆரோக்கியமான விதைகள், பயிர் சுழற்சி மற்றும் பொருத்தமான நோய் கண்காணிப்பைப் பின்பற்றுங்கள்.","ఆరోగ్యకరమైన విత్తనాలు, పంట మార్పిడి, తగిన వ్యాధి పర్యవేక్షణను అనుసరించండి.","ആരോഗ്യകരമായ വിത്തുകൾ, വിളമാറ്റം, അനുയോജ്യമായ രോഗനിരീക്ഷണം എന്നിവ പിന്തുടരുക.","निरोगी बियाणे, पीक फेरपालट आणि योग्य रोग निरीक्षण करा.");
  T("Use healthy planting material, crop rotation, field sanitation and regular pest monitoring.","ಆರೋಗ್ಯಕರ ನಾಟಿ ಸಾಮಗ್ರಿ, ಬೆಳೆ ಪರಿವರ್ತನೆ, ಹೊಲ ಸ್ವಚ್ಛತೆ ಮತ್ತು ನಿಯಮಿತ ಕೀಟ ಪರಿಶೀಲನೆಯನ್ನು ಬಳಸಿ.","स्वस्थ रोपण सामग्री, फसल चक्र, खेत की सफाई और नियमित कीट निगरानी करें।","ஆரோக்கியமான நடவுப் பொருள், பயிர் சுழற்சி, வயல் சுத்தம் மற்றும் வழக்கமான பூச்சி கண்காணிப்பைப் பயன்படுத்துங்கள்.","ఆరోగ్యకరమైన నాటే పదార్థం, పంట మార్పిడి, పొలం పరిశుభ్రత, క్రమమైన చీడపీడల పర్యవేక్షణ చేయండి.","ആരോഗ്യകരമായ നടീൽ വസ്തുക്കൾ, വിളമാറ്റം, വയൽ ശുചിത്വം, പതിവായ കീടനിരീക്ഷണം എന്നിവ പിന്തുടരുക.","निरोगी लागवड साहित्य, पीक फेरपालट, शेत स्वच्छता आणि नियमित कीड निरीक्षण करा.");
  T("Monitor leaves, stems and fruits regularly. Use healthy planting material and crop rotation.","ಎಲೆಗಳು, ಕಾಂಡಗಳು ಮತ್ತು ಹಣ್ಣುಗಳನ್ನು ನಿಯಮಿತವಾಗಿ ಪರಿಶೀಲಿಸಿ. ಆರೋಗ್ಯಕರ ನಾಟಿ ಸಾಮಗ್ರಿ ಮತ್ತು ಬೆಳೆ ಪರಿವರ್ತನೆ ಬಳಸಿ.","पत्तियों, तनों और फलों की नियमित जाँच करें। स्वस्थ रोपण सामग्री और फसल चक्र अपनाएँ।","இலைகள், தண்டுகள் மற்றும் பழங்களைத் தொடர்ந்து கண்காணிக்கவும். ஆரோக்கியமான நடவுப் பொருள் மற்றும் பயிர் சுழற்சியைப் பயன்படுத்துங்கள்.","ఆకులు, కాండాలు, పండ్లను క్రమం తప్పకుండా పరిశీలించండి. ఆరోగ్యకరమైన నాటే పదార్థం, పంట మార్పిడిని ఉపయోగించండి.","ഇലകൾ, തണ്ടുകൾ, പഴങ്ങൾ എന്നിവ പതിവായി പരിശോധിക്കുക. ആരോഗ്യകരമായ നടീൽ വസ്തുക്കളും വിളമാറ്റവും ഉപയോഗിക്കുക.","पाने, खोडे आणि फळे नियमित तपासा. निरोगी लागवड साहित्य आणि पीक फेरपालट वापरा.");
  T("Well-decomposed compost, farmyard manure and suitable green manure crops.","ಚೆನ್ನಾಗಿ ಕೊಳೆತ ಕಾಂಪೋಸ್ಟ್, ಕೊಟ್ಟಿಗೆ ಗೊಬ್ಬರ ಮತ್ತು ಸೂಕ್ತ ಹಸಿರು ಗೊಬ್ಬರ ಬೆಳೆಗಳು.","अच्छी तरह सड़ी खाद, गोबर की खाद और उपयुक्त हरी खाद वाली फसलें।","நன்கு மக்கிய உரம், தொழு உரம் மற்றும் பொருத்தமான பசுந்தாள் உரப் பயிர்கள்.","బాగా కుళ్లిన కంపోస్ట్, పశువుల ఎరువు, తగిన పచ్చిరొట్ట పంటలు.","നന്നായി അഴുകിയ കമ്പോസ്റ്റ്, തൊഴുത്തുവളം, അനുയോജ്യമായ പച്ചിലവള വിളകൾ.","चांगले कुजलेले कंपोस्ट, शेणखत आणि योग्य हिरवळीच्या खताची पिके.");
  T("Mature compost, vermicompost, suitable mulch and locally recommended biofertilizers.","ಪಕ್ವ ಕಾಂಪೋಸ್ಟ್, ಎರೆಹುಳು ಗೊಬ್ಬರ, ಸೂಕ್ತ ಮಲ್ಚ್ ಮತ್ತು ಸ್ಥಳೀಯವಾಗಿ ಶಿಫಾರಸು ಮಾಡಿದ ಜೈವಿಕ ಗೊಬ್ಬರಗಳು.","पकी खाद, वर्मी कम्पोस्ट, उचित मल्च और स्थानीय रूप से अनुशंसित जैव उर्वरक।","முதிர்ந்த உரம், மண்புழு உரம், பொருத்தமான மூடாக்கு மற்றும் உள்ளூரில் பரிந்துரைக்கப்படும் உயிர் உரங்கள்.","పక్వమైన కంపోస్ట్, వర్మీకంపోస్ట్, తగిన మల్చ్, స్థానికంగా సిఫార్సు చేసిన జీవ ఎరువులు.","പാകമായ കമ്പോസ്റ്റ്, മണ്ണിര കമ്പോസ്റ്റ്, അനുയോജ്യമായ പുതയിടൽ, പ്രാദേശികമായി ശുപാർശ ചെയ്യുന്ന ജൈവവളങ്ങൾ.","परिपक्व कंपोस्ट, गांडूळखत, योग्य आच्छादन आणि स्थानिक शिफारस केलेली जैवखते.");
  T("Compost, well-decomposed manure and suitable legume rotations.","ಕಾಂಪೋಸ್ಟ್, ಚೆನ್ನಾಗಿ ಕೊಳೆತ ಗೊಬ್ಬರ ಮತ್ತು ಸೂಕ್ತ ದ್ವಿದಳ ಧಾನ್ಯ ಬೆಳೆ ಪರಿವರ್ತನೆ.","खाद, अच्छी तरह सड़ी गोबर खाद और उपयुक्त दलहनी फसल चक्र।","உரம், நன்கு மக்கிய தொழு உரம் மற்றும் பொருத்தமான பயறு வகை பயிர் சுழற்சி.","కంపోస్ట్, బాగా కుళ్లిన పశువుల ఎరువు, తగిన పప్పుధాన్య పంట మార్పిడి.","കമ്പോസ്റ്റ്, നന്നായി അഴുകിയ വളം, അനുയോജ്യമായ പയർവിള മാറ്റം.","कंपोस्ट, चांगले कुजलेले शेणखत आणि योग्य कडधान्य पीक फेरपालट.");
  T("Compost, farmyard manure and suitable green manure crops.","ಕಾಂಪೋಸ್ಟ್, ಕೊಟ್ಟಿಗೆ ಗೊಬ್ಬರ ಮತ್ತು ಸೂಕ್ತ ಹಸಿರು ಗೊಬ್ಬರ ಬೆಳೆಗಳು.","खाद, गोबर की खाद और उपयुक्त हरी खाद वाली फसलें।","உரம், தொழு உரம் மற்றும் பொருத்தமான பசுந்தாள் உரப் பயிர்கள்.","కంపోస్ట్, పశువుల ఎరువు, తగిన పచ్చిరొట్ట పంటలు.","കമ്പോസ്റ്റ്, തൊഴുത്തുവളം, അനുയോജ്യമായ പച്ചിലവള വിളകൾ.","कंपोस्ट, शेणखत आणि योग्य हिरवळीच्या खताची पिके.");
  T("Mature compost, suitable organic matter and locally recommended biofertilizers.","ಪಕ್ವ ಕಾಂಪೋಸ್ಟ್, ಸೂಕ್ತ ಸಾವಯವ ಪದಾರ್ಥ ಮತ್ತು ಸ್ಥಳೀಯವಾಗಿ ಶಿಫಾರಸು ಮಾಡಿದ ಜೈವಿಕ ಗೊಬ್ಬರಗಳು.","पकी खाद, उपयुक्त जैविक पदार्थ और स्थानीय रूप से अनुशंसित जैव उर्वरक।","முதிர்ந்த உரம், பொருத்தமான கரிமப் பொருள் மற்றும் உள்ளூரில் பரிந்துரைக்கப்படும் உயிர் உரங்கள்.","పక్వమైన కంపోస్ట్, తగిన సేంద్రియ పదార్థం, స్థానికంగా సిఫార్సు చేసిన జీవ ఎరువులు.","പാകമായ കമ്പോസ്റ്റ്, അനുയോജ്യമായ ജൈവവസ്തു, പ്രാദേശികമായി ശുപാർശ ചെയ്യുന്ന ജൈവവളങ്ങൾ.","परिपक्व कंपोस्ट, योग्य सेंद्रिय पदार्थ आणि स्थानिक शिफारस केलेली जैवखते.");
  T("Compost, vermicompost and appropriate organic mulch.","ಕಾಂಪೋಸ್ಟ್, ಎರೆಹುಳು ಗೊಬ್ಬರ ಮತ್ತು ಸೂಕ್ತ ಸಾವಯವ ಮಲ್ಚ್.","खाद, वर्मी कम्पोस्ट और उपयुक्त जैविक मल्च।","உரம், மண்புழு உரம் மற்றும் பொருத்தமான இயற்கை மூடாக்கு.","కంపోస్ట్, వర్మీకంపోస్ట్, తగిన సేంద్రియ మల్చ్.","കമ്പോസ്റ്റ്, മണ്ണിര കമ്പോസ്റ്റ്, അനുയോജ്യമായ ജൈവ പുതയിടൽ.","कंपोस्ट, गांडूळखत आणि योग्य सेंद्रिय आच्छादन.");

  // Organic solution names and their dynamically generated explanations.
  T("Vermicompost","ಎರೆಹುಳು ಗೊಬ್ಬರ","वर्मी कम्पोस्ट","மண்புழு உரம்","వర్మీకంపోస్ట్","മണ്ണിര കമ്പോസ്റ്റ്","गांडूळखत");
  T("Well-decomposed Compost","ಚೆನ್ನಾಗಿ ಕೊಳೆತ ಕಾಂಪೋಸ್ಟ್","अच्छी तरह सड़ी खाद","நன்கு மக்கிய உரம்","బాగా కుళ్లిన కంపోస్ట్","നന്നായി അഴുകിയ കമ്പോസ്റ്റ്","चांगले कुजलेले कंपोस्ट");
  T("Organic Mulching","ಸಾವಯವ ಮಲ್ಚಿಂಗ್","जैविक मल्चिंग","இயற்கை மூடாக்கு","సేంద్రియ మల్చింగ్","ജൈവ പുതയിടൽ","सेंद्रिय आच्छादन");
  T("Farmyard Manure","ಕೊಟ್ಟಿಗೆ ಗೊಬ್ಬರ","गोबर की खाद","தொழு உரம்","పశువుల ఎరువు","തൊഴുത്തുവളം","शेणखत");
  T("Green Manure","ಹಸಿರು ಗೊಬ್ಬರ","हरी खाद","பசுந்தாள் உரம்","పచ్చిరొట్ట ఎరువు","പച്ചിലവളം","हिरवळीचे खत");
  T("Soil-test-based Organic Matter Management","ಮಣ್ಣು ಪರೀಕ್ಷೆ ಆಧಾರಿತ ಸಾವಯವ ಪದಾರ್ಥ ನಿರ್ವಹಣೆ","मिट्टी जाँच आधारित जैविक पदार्थ प्रबंधन","மண் பரிசோதனை அடிப்படையிலான கரிமப் பொருள் மேலாண்மை","నేల పరీక్ష ఆధారిత సేంద్రియ పదార్థ నిర్వహణ","മണ്ണ് പരിശോധനയെ അടിസ്ഥാനമാക്കിയുള്ള ജൈവവസ്തു പരിപാലനം","माती परीक्षणावर आधारित सेंद्रिय पदार्थ व्यवस्थापन");
  T("Supports soil organic matter and improves soil structure.","ಮಣ್ಣಿನ ಸಾವಯವ ಪದಾರ್ಥವನ್ನು ಬೆಂಬಲಿಸಿ ಮಣ್ಣಿನ ರಚನೆಯನ್ನು ಸುಧಾರಿಸುತ್ತದೆ.","मिट्टी के जैविक पदार्थ को बढ़ाता है और मिट्टी की संरचना सुधारता है।","மண்ணின் கரிமப் பொருளை ஆதரித்து மண் அமைப்பை மேம்படுத்துகிறது.","నేలలో సేంద్రియ పదార్థాన్ని పెంచి నేల నిర్మాణాన్ని మెరుగుపరుస్తుంది.","മണ്ണിലെ ജൈവവസ്തു വർധിപ്പിക്കുകയും മണ്ണിന്റെ ഘടന മെച്ചപ്പെടുത്തുകയും ചെയ്യുന്നു.","मातीतील सेंद्रिय पदार्थ वाढवून मातीची रचना सुधारते.");
  T("Helps improve soil condition and nutrient cycling.","ಮಣ್ಣಿನ ಸ್ಥಿತಿಯನ್ನು ಮತ್ತು ಪೋಷಕಾಂಶಗಳ ಚಕ್ರಣವನ್ನು ಸುಧಾರಿಸಲು ಸಹಾಯ ಮಾಡುತ್ತದೆ.","मिट्टी की स्थिति और पोषक तत्वों के चक्रण को सुधारने में मदद करता है।","மண் நிலை மற்றும் ஊட்டச்சத்து சுழற்சியை மேம்படுத்த உதவுகிறது.","నేల పరిస్థితి, పోషకాల చక్రణాన్ని మెరుగుపరచడంలో సహాయపడుతుంది.","മണ്ണിന്റെ നിലയും പോഷകചംക്രമണവും മെച്ചപ്പെടുത്താൻ സഹായിക്കുന്നു.","मातीची स्थिती आणि पोषकद्रव्यांचे चक्र सुधारण्यास मदत करते.");
  T("Helps conserve moisture in sandy soil.","ಮರಳು ಮಣ್ಣಿನಲ್ಲಿ ತೇವಾಂಶವನ್ನು ಉಳಿಸಲು ಸಹಾಯ ಮಾಡುತ್ತದೆ.","रेतीली मिट्टी में नमी बनाए रखने में मदद करता है।","மணற்பாங்கான மண்ணில் ஈரப்பதத்தைப் பாதுகாக்க உதவுகிறது.","ఇసుక నేలలో తేమను నిలుపుకోవడంలో సహాయపడుతుంది.","മണൽ മണ്ണിൽ ഈർപ്പം നിലനിർത്താൻ സഹായിക്കുന്നു.","रेताड मातीत ओलावा टिकवून ठेवण्यास मदत करते.");
  T("Can contribute organic matter and support soil structure.","ಸಾವಯವ ಪದಾರ್ಥವನ್ನು ಸೇರಿಸಿ ಮಣ್ಣಿನ ರಚನೆಗೆ ಬೆಂಬಲ ನೀಡಬಹುದು.","जैविक पदार्थ जोड़कर मिट्टी की संरचना को सहारा दे सकता है।","கரிமப் பொருளைச் சேர்த்து மண் அமைப்பை ஆதரிக்கலாம்.","సేంద్రియ పదార్థాన్ని అందించి నేల నిర్మాణానికి తోడ్పడవచ్చు.","ജൈവവസ്തു ചേർത്ത് മണ്ണിന്റെ ഘടനയ്ക്ക് സഹായകമാകാം.","सेंद्रिय पदार्थ देऊन मातीच्या रचनेला आधार देऊ शकते.");
  T("Suitable green manure crops can add organic matter and support nutrient cycling.","ಸೂಕ್ತ ಹಸಿರು ಗೊಬ್ಬರ ಬೆಳೆಗಳು ಸಾವಯವ ಪದಾರ್ಥವನ್ನು ಸೇರಿಸಿ ಪೋಷಕಾಂಶ ಚಕ್ರಣಕ್ಕೆ ನೆರವಾಗಬಹುದು.","उपयुक्त हरी खाद वाली फसलें जैविक पदार्थ जोड़कर पोषक तत्वों के चक्रण में मदद कर सकती हैं।","பொருத்தமான பசுந்தாள் உரப் பயிர்கள் கரிமப் பொருளைச் சேர்த்து ஊட்டச்சத்து சுழற்சிக்கு உதவலாம்.","తగిన పచ్చిరొట్ట పంటలు సేంద్రియ పదార్థాన్ని జోడించి పోషకాల చక్రణానికి తోడ్పడవచ్చు.","അനുയോജ്യമായ പച്ചിലവള വിളകൾ ജൈവവസ്തു ചേർത്ത് പോഷകചംക്രമണത്തിന് സഹായിക്കാം.","योग्य हिरवळीच्या खताची पिके सेंद्रिय पदार्थ वाढवून पोषकद्रव्यांच्या चक्राला मदत करू शकतात.");
  T("Helps reduce moisture loss from the soil surface.","ಮಣ್ಣಿನ ಮೇಲ್ಮೈಯಿಂದ ತೇವಾಂಶ ನಷ್ಟವನ್ನು ಕಡಿಮೆ ಮಾಡಲು ಸಹಾಯ ಮಾಡುತ್ತದೆ.","मिट्टी की सतह से नमी की हानि कम करने में मदद करता है।","மண் மேற்பரப்பிலிருந்து ஈரப்பத இழப்பைக் குறைக்க உதவுகிறது.","నేల ఉపరితలం నుంచి తేమ నష్టాన్ని తగ్గించడంలో సహాయపడుతుంది.","മണ്ണിന്റെ ഉപരിതലത്തിൽ നിന്നുള്ള ഈർപ്പനഷ്ടം കുറയ്ക്കാൻ സഹായിക്കുന്നു.","मातीच्या पृष्ठभागावरील ओलावा कमी होण्यास मदत करते.");
  T("Consult a soil expert to select suitable amendments for the measured pH.","ಅಳತೆ ಮಾಡಿದ pHಗೆ ಸೂಕ್ತ ಮಣ್ಣಿನ ಸುಧಾರಕಗಳನ್ನು ಆಯ್ಕೆ ಮಾಡಲು ಮಣ್ಣು ತಜ್ಞರನ್ನು ಸಂಪರ್ಕಿಸಿ.","मापे गए pH के लिए उपयुक्त संशोधन चुनने हेतु मिट्टी विशेषज्ञ से सलाह लें।","அளவிடப்பட்ட pH-க்கு ஏற்ற திருத்தப் பொருட்களைத் தேர்ந்தெடுக்க மண் நிபுணரை அணுகவும்.","కొలిచిన pHకు తగిన సవరణ పదార్థాలను ఎంచుకోవడానికి నేల నిపుణుడిని సంప్రదించండి.","അളന്ന pH-ന് അനുയോജ്യമായ ഭേദഗതികൾ തിരഞ്ഞെടുക്കാൻ മണ്ണ് വിദഗ്ധനെ സമീപിക്കുക.","मोजलेल्या pH साठी योग्य सुधारक निवडण्यासाठी मृदा तज्ज्ञांचा सल्ला घ्या.");

  // Soil, water and pH advice strings.
  T("The entered pH is acidic. Check crop-specific requirements and consult a soil expert before selecting soil amendments.","ನಮೂದಿಸಿದ pH ಆಮ್ಲೀಯವಾಗಿದೆ. ಮಣ್ಣಿನ ಸುಧಾರಕಗಳನ್ನು ಆಯ್ಕೆಮಾಡುವ ಮೊದಲು ಬೆಳೆ ಅವಶ್ಯಕತೆಗಳನ್ನು ಪರಿಶೀಲಿಸಿ ಮಣ್ಣು ತಜ್ಞರನ್ನು ಸಂಪರ್ಕಿಸಿ.","दर्ज किया गया pH अम्लीय है। मिट्टी संशोधन चुनने से पहले फसल की आवश्यकताएँ जाँचें और मिट्टी विशेषज्ञ से सलाह लें।","உள்ளிடப்பட்ட pH அமிலத்தன்மை கொண்டது. மண் திருத்தப் பொருட்களைத் தேர்வுசெய்வதற்கு முன் பயிர் தேவைகளைச் சரிபார்த்து மண் நிபுணரை அணுகவும்.","నమోదు చేసిన pH ఆమ్లత్వాన్ని సూచిస్తుంది. నేల సవరణ పదార్థాలను ఎంచుకునే ముందు పంట అవసరాలు తనిఖీ చేసి నేల నిపుణుడిని సంప్రదించండి.","നൽകിയ pH അമ്ലസ്വഭാവമുള്ളതാണ്. മണ്ണ് ഭേദഗതികൾ തിരഞ്ഞെടുക്കുന്നതിന് മുമ്പ് വിളയുടെ ആവശ്യങ്ങൾ പരിശോധിച്ച് മണ്ണ് വിദഗ്ധനെ സമീപിക്കുക.","नोंदवलेला pH आम्लधर्मी आहे. माती सुधारक निवडण्यापूर्वी पिकाच्या गरजा तपासा आणि मृदा तज्ज्ञांचा सल्ला घ्या.");
  T("The entered pH is alkaline. Check nutrient availability and consult a soil expert for suitable soil management.","ನಮೂದಿಸಿದ pH ಕ್ಷಾರೀಯವಾಗಿದೆ. ಪೋಷಕಾಂಶಗಳ ಲಭ್ಯತೆಯನ್ನು ಪರಿಶೀಲಿಸಿ ಸೂಕ್ತ ಮಣ್ಣಿನ ನಿರ್ವಹಣೆಗಾಗಿ ಮಣ್ಣು ತಜ್ಞರನ್ನು ಸಂಪರ್ಕಿಸಿ.","दर्ज किया गया pH क्षारीय है। पोषक तत्वों की उपलब्धता जाँचें और उचित मिट्टी प्रबंधन के लिए विशेषज्ञ से सलाह लें।","உள்ளிடப்பட்ட pH காரத்தன்மை கொண்டது. ஊட்டச்சத்து கிடைப்பைச் சரிபார்த்து பொருத்தமான மண் மேலாண்மைக்கு நிபுணரை அணுகவும்.","నమోదు చేసిన pH క్షారత్వాన్ని సూచిస్తుంది. పోషకాల లభ్యతను తనిఖీ చేసి తగిన నేల నిర్వహణకు నిపుణుడిని సంప్రదించండి.","നൽകിയ pH ക്ഷാരസ്വഭാവമുള്ളതാണ്. പോഷക ലഭ്യത പരിശോധിച്ച് അനുയോജ്യമായ മണ്ണ് പരിപാലനത്തിന് വിദഗ്ധനെ സമീപിക്കുക.","नोंदवलेला pH क्षारीय आहे. पोषकद्रव्यांची उपलब्धता तपासा आणि योग्य माती व्यवस्थापनासाठी तज्ज्ञांचा सल्ला घ्या.");
  T("The entered pH is within a broadly common agricultural range. Crop-specific suitability still needs to be checked.","ನಮೂದಿಸಿದ pH ಸಾಮಾನ್ಯ ಕೃಷಿ ವ್ಯಾಪ್ತಿಯಲ್ಲಿದೆ. ಆದರೂ ಬೆಳೆ-ನಿರ್ದಿಷ್ಟ ಸೂಕ್ತತೆಯನ್ನು ಪರಿಶೀಲಿಸಬೇಕು.","दर्ज किया गया pH सामान्य कृषि सीमा में है। फिर भी फसल के अनुसार उपयुक्तता जाँचना आवश्यक है।","உள்ளிடப்பட்ட pH பொதுவான வேளாண் வரம்பில் உள்ளது. இருப்பினும் பயிர் சார்ந்த பொருத்தத்தைச் சரிபார்க்க வேண்டும்.","నమోదు చేసిన pH సాధారణ వ్యవసాయ పరిధిలో ఉంది. అయినప్పటికీ పంటకు అనుకూలతను తనిఖీ చేయాలి.","നൽകിയ pH പൊതുവായ കാർഷിക പരിധിയിലാണ്. എന്നിരുന്നാലും വിളയ്ക്ക് അനുയോജ്യമാണോ എന്ന് പരിശോധിക്കണം.","नोंदवलेला pH सर्वसाधारण कृषी मर्यादेत आहे. तरीही पिकानुसार योग्यतेची तपासणी आवश्यक आहे.");
  T("Water availability is reported as good. Continue monitoring soil moisture and avoid unnecessary irrigation.","ನೀರಿನ ಲಭ್ಯತೆ ಉತ್ತಮವಾಗಿದೆ ಎಂದು ವರದಿಯಾಗಿದೆ. ಮಣ್ಣಿನ ತೇವಾಂಶವನ್ನು ಪರಿಶೀಲಿಸುತ್ತಿರಿ ಮತ್ತು ಅನಗತ್ಯ ನೀರಾವರಿಯನ್ನು ತಪ್ಪಿಸಿ.","पानी की उपलब्धता अच्छी बताई गई है। मिट्टी की नमी देखते रहें और अनावश्यक सिंचाई से बचें।","நீர் கிடைப்பு நன்றாக இருப்பதாகக் குறிப்பிடப்பட்டுள்ளது. மண் ஈரப்பதத்தைக் கண்காணித்து தேவையற்ற பாசனத்தைத் தவிர்க்கவும்.","నీటి లభ్యత బాగుందని నమోదైంది. నేల తేమను పర్యవేక్షిస్తూ అనవసర నీటిపారుదల నివారించండి.","ജലലഭ്യത നല്ലതാണെന്ന് രേഖപ്പെടുത്തിയിരിക്കുന്നു. മണ്ണിലെ ഈർപ്പം നിരീക്ഷിച്ച് അനാവശ്യ ജലസേചനം ഒഴിവാക്കുക.","पाण्याची उपलब्धता चांगली असल्याचे नोंदवले आहे. मातीतील ओलावा तपासत राहा आणि अनावश्यक सिंचन टाळा.");
  T("Water availability is moderate. Consider mulching and efficient irrigation practices.","ನೀರಿನ ಲಭ್ಯತೆ ಮಧ್ಯಮವಾಗಿದೆ. ಮಲ್ಚಿಂಗ್ ಮತ್ತು ಪರಿಣಾಮಕಾರಿ ನೀರಾವರಿ ಪದ್ಧತಿಗಳನ್ನು ಪರಿಗಣಿಸಿ.","पानी की उपलब्धता मध्यम है। मल्चिंग और कुशल सिंचाई तरीकों पर विचार करें।","நீர் கிடைப்பு மிதமாக உள்ளது. மூடாக்கு மற்றும் திறமையான பாசன முறைகளைக் கருத்தில் கொள்ளுங்கள்.","నీటి లభ్యత మధ్యస్థంగా ఉంది. మల్చింగ్, సమర్థవంతమైన నీటిపారుదల పద్ధతులను పరిశీలించండి.","ജലലഭ്യത മിതമാണ്. പുതയിടലും കാര്യക്ഷമമായ ജലസേചന രീതികളും പരിഗണിക്കുക.","पाण्याची उपलब्धता मध्यम आहे. आच्छादन आणि कार्यक्षम सिंचन पद्धतींचा विचार करा.");
  T("Water availability is limited. Explore moisture conservation, suitable mulching and locally appropriate water-saving practices.","ನೀರಿನ ಲಭ್ಯತೆ ಸೀಮಿತವಾಗಿದೆ. ತೇವಾಂಶ ಸಂರಕ್ಷಣೆ, ಸೂಕ್ತ ಮಲ್ಚಿಂಗ್ ಮತ್ತು ಸ್ಥಳೀಯ ನೀರು ಉಳಿಸುವ ಪದ್ಧತಿಗಳನ್ನು ಅನುಸರಿಸಿ.","पानी सीमित है। नमी संरक्षण, उचित मल्चिंग और स्थानीय जल-बचत तरीकों पर विचार करें।","நீர் கிடைப்பு குறைவாக உள்ளது. ஈரப்பதப் பாதுகாப்பு, பொருத்தமான மூடாக்கு மற்றும் உள்ளூர் நீர் சேமிப்பு முறைகளைப் பின்பற்றுங்கள்.","నీటి లభ్యత పరిమితంగా ఉంది. తేమ సంరక్షణ, తగిన మల్చింగ్, స్థానిక నీటి పొదుపు పద్ధతులను పరిశీలించండి.","ജലലഭ്യത പരിമിതമാണ്. ഈർപ്പസംരക്ഷണം, അനുയോജ്യമായ പുതയിടൽ, പ്രാദേശിക ജലസംരക്ഷണ രീതികൾ എന്നിവ പരിഗണിക്കുക.","पाणी मर्यादित आहे. ओलावा संवर्धन, योग्य आच्छादन आणि स्थानिक पाणी-बचत पद्धती वापरा.");
  T("Clay soil can retain considerable moisture. Monitor drainage and avoid working soil when excessively wet.","ಜೇಡಿ ಮಣ್ಣು ಹೆಚ್ಚಿನ ತೇವಾಂಶವನ್ನು ಉಳಿಸಬಹುದು. ನೀರು ಹರಿಯುವಿಕೆಯನ್ನು ಗಮನಿಸಿ ಮತ್ತು ಮಣ್ಣು ಅತಿಯಾಗಿ ಒದ್ದೆಯಾಗಿರುವಾಗ ಕೆಲಸ ಮಾಡಬೇಡಿ.","चिकनी मिट्टी काफी नमी रोक सकती है। जल निकासी देखें और बहुत गीली मिट्टी में काम न करें।","களிமண் அதிக ஈரப்பதத்தைத் தக்கவைக்கலாம். வடிகாலை கண்காணித்து மண் மிக ஈரமாக இருக்கும்போது உழ வேண்டாம்.","బంకమట్టి ఎక్కువ తేమను నిలుపుకోగలదు. నీటి పారుదలను గమనించి, నేల అతిగా తడిగా ఉన్నప్పుడు పని చేయవద్దు.","കളിമണ്ണ് ധാരാളം ഈർപ്പം നിലനിർത്താം. നീർവാർച്ച നിരീക്ഷിക്കുകയും മണ്ണ് വളരെ നനഞ്ഞിരിക്കുമ്പോൾ പ്രവർത്തിക്കുന്നത് ഒഴിവാക്കുകയും ചെയ്യുക.","चिकणमाती बराच ओलावा धरून ठेवते. निचरा तपासा आणि माती अतिशय ओली असताना मशागत करू नका.");
  T("Loamy soil generally offers a balance of drainage and water retention. Maintain organic matter.","ಲೋಮಿ ಮಣ್ಣು ಸಾಮಾನ್ಯವಾಗಿ ನೀರು ಹರಿಯುವಿಕೆ ಮತ್ತು ತೇವಾಂಶ ಉಳಿಸುವಿಕೆಯ ಸಮತೋಲನ ಒದಗಿಸುತ್ತದೆ. ಸಾವಯವ ಪದಾರ್ಥವನ್ನು ಕಾಪಾಡಿ.","दोमट मिट्टी में सामान्यतः जल निकासी और नमी बनाए रखने का संतुलन होता है। जैविक पदार्थ बनाए रखें।","வண்டல் மண் பொதுவாக வடிகால் மற்றும் நீர் தக்கவைப்பில் சமநிலையை வழங்கும். கரிமப் பொருளைப் பராமரிக்கவும்.","లోమీ నేల సాధారణంగా నీటి పారుదల, తేమ నిలుపుదల మధ్య సమతుల్యతను అందిస్తుంది. సేంద్రియ పదార్థాన్ని కొనసాగించండి.","ലോമി മണ്ണ് സാധാരണയായി നീർവാർച്ചയും ഈർപ്പം നിലനിർത്തലും തമ്മിൽ സമതുലിതാവസ്ഥ നൽകുന്നു. ജൈവവസ്തു നിലനിർത്തുക.","पोयटायुक्त मातीमध्ये निचरा आणि ओलावा टिकवण्याचा समतोल असतो. सेंद्रिय पदार्थ टिकवून ठेवा.");
  T("Sandy soil may drain quickly. Organic matter and suitable mulching can help improve moisture retention.","ಮರಳು ಮಣ್ಣು ಬೇಗನೆ ನೀರನ್ನು ಹರಿಸಬಹುದು. ಸಾವಯವ ಪದಾರ್ಥ ಮತ್ತು ಸೂಕ್ತ ಮಲ್ಚಿಂಗ್ ತೇವಾಂಶ ಉಳಿಸಲು ಸಹಾಯ ಮಾಡಬಹುದು.","रेतीली मिट्टी से पानी जल्दी निकल सकता है। जैविक पदार्थ और उचित मल्चिंग नमी बनाए रखने में मदद कर सकते हैं।","மணற்பாங்கான மண் நீரை விரைவாக வடிக்கலாம். கரிமப் பொருள் மற்றும் பொருத்தமான மூடாக்கு ஈரப்பதத்தைத் தக்கவைக்க உதவும்.","ఇసుక నేలలో నీరు త్వరగా దిగిపోవచ్చు. సేంద్రియ పదార్థం, తగిన మల్చింగ్ తేమ నిలుపుదలకు సహాయపడతాయి.","മണൽ മണ്ണിൽ വെള്ളം വേഗത്തിൽ ഒഴുകിപ്പോകാം. ജൈവവസ്തുവും അനുയോജ്യമായ പുതയിടലും ഈർപ്പം നിലനിർത്താൻ സഹായിക്കും.","रेताड मातीतून पाणी लवकर निचरते. सेंद्रिय पदार्थ आणि योग्य आच्छादन ओलावा टिकवण्यास मदत करतात.");
  T("Black soil can retain substantial moisture. Monitor drainage and soil conditions.","ಕಪ್ಪು ಮಣ್ಣು ಹೆಚ್ಚಿನ ತೇವಾಂಶವನ್ನು ಉಳಿಸಬಹುದು. ನೀರು ಹರಿಯುವಿಕೆ ಮತ್ತು ಮಣ್ಣಿನ ಸ್ಥಿತಿಯನ್ನು ಗಮನಿಸಿ.","काली मिट्टी काफी नमी रोक सकती है। जल निकासी और मिट्टी की स्थिति पर नज़र रखें।","கரிசல் மண் அதிக ஈரப்பதத்தைத் தக்கவைக்கலாம். வடிகால் மற்றும் மண் நிலையை கண்காணிக்கவும்.","నల్ల నేల ఎక్కువ తేమను నిలుపుకోగలదు. నీటి పారుదల, నేల పరిస్థితులను గమనించండి.","കറുത്ത മണ്ണ് ധാരാളം ഈർപ്പം നിലനിർത്താം. നീർവാർച്ചയും മണ്ണിന്റെ അവസ്ഥയും നിരീക്ഷിക്കുക.","काळी माती भरपूर ओलावा धरू शकते. निचरा आणि मातीची स्थिती तपासा.");
  T("Red soil properties vary. Organic matter management and soil-test-based nutrient planning can support soil health.","ಕೆಂಪು ಮಣ್ಣಿನ ಗುಣಲಕ್ಷಣಗಳು ಬದಲಾಗುತ್ತವೆ. ಸಾವಯವ ಪದಾರ್ಥ ನಿರ್ವಹಣೆ ಮತ್ತು ಮಣ್ಣು ಪರೀಕ್ಷೆ ಆಧಾರಿತ ಪೋಷಕಾಂಶ ಯೋಜನೆ ಮಣ್ಣಿನ ಆರೋಗ್ಯಕ್ಕೆ ನೆರವಾಗಬಹುದು.","लाल मिट्टी के गुण अलग-अलग हो सकते हैं। जैविक पदार्थ प्रबंधन और मिट्टी जाँच आधारित पोषक योजना मिट्टी के स्वास्थ्य में मदद कर सकती है।","செம்மண்ணின் பண்புகள் மாறுபடும். கரிமப் பொருள் மேலாண்மை மற்றும் மண் பரிசோதனை அடிப்படையிலான ஊட்டச்சத்து திட்டமிடல் மண் ஆரோக்கியத்திற்கு உதவும்.","ఎర్ర నేల లక్షణాలు మారవచ్చు. సేంద్రియ పదార్థ నిర్వహణ, నేల పరీక్ష ఆధారిత పోషక ప్రణాళిక నేల ఆరోగ్యానికి తోడ్పడతాయి.","ചുവന്ന മണ്ണിന്റെ ഗുണങ്ങൾ വ്യത്യാസപ്പെടാം. ജൈവവസ്തു പരിപാലനവും മണ്ണ് പരിശോധനയെ അടിസ്ഥാനമാക്കിയുള്ള പോഷക ആസൂത്രണവും മണ്ണിന്റെ ആരോഗ്യം മെച്ചപ്പെടുത്താം.","लाल मातीचे गुणधर्म बदलू शकतात. सेंद्रिय पदार्थ व्यवस्थापन आणि माती परीक्षणावर आधारित पोषक नियोजन मातीच्या आरोग्यास मदत करू शकते.");

  // Pest guidance sentences.
  T("Inspect leaves regularly for feeding damage.","ಆಹಾರ ಸೇವನೆಯ ಹಾನಿಗಾಗಿ ಎಲೆಗಳನ್ನು ನಿಯಮಿತವಾಗಿ ಪರಿಶೀಲಿಸಿ.","खाने से हुए नुकसान के लिए पत्तियों की नियमित जाँच करें।","உணவுத் தாக்கத்தால் ஏற்பட்ட சேதத்திற்காக இலைகளைத் தொடர்ந்து பரிசோதிக்கவும்.","తినడం వల్ల కలిగిన నష్టాన్ని గుర్తించడానికి ఆకులను క్రమం తప్పకుండా పరిశీలించండి.","തീറ്റ മൂലമുള്ള നാശം കണ്ടെത്താൻ ഇലകൾ പതിവായി പരിശോധിക്കുക.","खाण्यामुळे झालेल्या नुकसानीसाठी पाने नियमित तपासा.");
  T("Use suitable physical barriers where appropriate.","ಅಗತ್ಯವಿದ್ದಲ್ಲಿ ಸೂಕ್ತ ಭೌತಿಕ ತಡೆಗಳನ್ನು ಬಳಸಿ.","जहाँ उचित हो, उपयुक्त भौतिक अवरोधों का उपयोग करें।","தேவையான இடங்களில் பொருத்தமான இயற்பியல் தடைகளைப் பயன்படுத்தவும்.","అవసరమైన చోట తగిన భౌతిక అడ్డంకులను ఉపయోగించండి.","ആവശ്യമായിടത്ത് അനുയോജ്യമായ ഭൗതിക തടസ്സങ്ങൾ ഉപയോഗിക്കുക.","योग्य ठिकाणी भौतिक अडथळे वापरा.");
  T("Conserve beneficial insects.","ಉಪಕಾರಿ ಕೀಟಗಳನ್ನು ಸಂರಕ್ಷಿಸಿ.","लाभकारी कीटों का संरक्षण करें।","நன்மை செய்யும் பூச்சிகளைப் பாதுகாக்கவும்.","ఉపయోగకరమైన పురుగులను సంరక్షించండి.","ഉപകാരപ്രദമായ കീടങ്ങളെ സംരക്ഷിക്കുക.","उपयुक्त कीटकांचे संवर्धन करा.");
  T("Remove affected plant material when recommended.","ಶಿಫಾರಸು ಮಾಡಿದಾಗ ಹಾನಿಗೊಳಗಾದ ಸಸ್ಯ ಭಾಗಗಳನ್ನು ತೆಗೆದುಹಾಕಿ.","सलाह दिए जाने पर प्रभावित पौधों के हिस्से हटाएँ।","பரிந்துரைக்கப்பட்டால் பாதிக்கப்பட்ட தாவரப் பகுதிகளை அகற்றவும்.","సిఫార్సు చేసినప్పుడు ప్రభావిత మొక్క భాగాలను తొలగించండి.","ശുപാർശ ചെയ്താൽ ബാധിച്ച ചെടിഭാഗങ്ങൾ നീക്കം ചെയ്യുക.","शिफारस केल्यास बाधित वनस्पती भाग काढून टाका.");
  T("Inspect the undersides of leaves regularly.","ಎಲೆಗಳ ಕೆಳಭಾಗವನ್ನು ನಿಯಮಿತವಾಗಿ ಪರಿಶೀಲಿಸಿ.","पत्तियों के निचले हिस्से की नियमित जाँच करें।","இலைகளின் அடிப்பகுதியைத் தொடர்ந்து பரிசோதிக்கவும்.","ఆకుల అడుగు భాగాన్ని క్రమం తప్పకుండా పరిశీలించండి.","ഇലകളുടെ അടിവശം പതിവായി പരിശോധിക്കുക.","पानांच्या खालच्या बाजूची नियमित तपासणी करा.");
  T("Encourage natural predators such as ladybird beetles.","ಲೇಡಿಬರ್ಡ್ ಜೀರುಂಡೆಗಳಂತಹ ನೈಸರ್ಗಿಕ ಪರಭಕ್ಷಕಗಳನ್ನು ಪ್ರೋತ್ಸಾಹಿಸಿ.","लेडीबर्ड बीटल जैसे प्राकृतिक शिकारी कीटों को बढ़ावा दें।","லேடிபேர்ட் வண்டுகள் போன்ற இயற்கை எதிரி உயிரினங்களை ஊக்குவிக்கவும்.","లేడీబర్డ్ బీటిల్స్ వంటి సహజ శత్రు పురుగులను ప్రోత్సహించండి.","ലേഡിബേർഡ് വണ്ടുകൾ പോലുള്ള സ്വാഭാവിക ശത്രുക്കളെ പ്രോത്സാഹിപ്പിക്കുക.","लेडीबर्ड भुंग्यांसारख्या नैसर्गिक भक्षकांना प्रोत्साहन द्या.");
  T("Monitor insect populations.","ಕೀಟಗಳ ಸಂಖ್ಯೆಯನ್ನು ಗಮನಿಸಿ.","कीटों की संख्या पर नज़र रखें।","பூச்சிகளின் எண்ணிக்கையைக் கண்காணிக்கவும்.","పురుగుల సంఖ్యను పర్యవేక్షించండి.","കീടങ്ങളുടെ എണ്ണം നിരീക്ഷിക്കുക.","कीटकांची संख्या तपासा.");
  T("Inspect damaged fruits to identify the responsible pest.","ಹಾನಿಗೊಂಡ ಹಣ್ಣುಗಳನ್ನು ಪರಿಶೀಲಿಸಿ ಕಾರಣವಾದ ಕೀಟವನ್ನು ಗುರುತಿಸಿ.","क्षतिग्रस्त फलों की जाँच करके जिम्मेदार कीट की पहचान करें।","சேதமடைந்த பழங்களைப் பரிசோதித்து காரணமான பூச்சியை அடையாளம் காணவும்.","దెబ్బతిన్న పండ్లను పరిశీలించి కారణమైన పురుగును గుర్తించండి.","नुकसान झालेली फळे तपासून कारणीभूत कीटक ओळखा.","കേടായ പഴങ്ങൾ പരിശോധിച്ച് കാരണമായ കീടത്തെ തിരിച്ചറിയുക.");
  T("Remove affected fruits when appropriate.","ಸೂಕ್ತವಾಗಿದ್ದಲ್ಲಿ ಹಾನಿಗೊಳಗಾದ ಹಣ್ಣುಗಳನ್ನು ತೆಗೆದುಹಾಕಿ.","उचित होने पर प्रभावित फल हटा दें।","தேவையானால் பாதிக்கப்பட்ட பழங்களை அகற்றவும்.","అవసరమైనప్పుడు ప్రభావిత పండ్లను తొలగించండి.","ആവശ്യമായാൽ ബാധിച്ച പഴങ്ങൾ നീക്കം ചെയ്യുക.","योग्य असल्यास बाधित फळे काढून टाका.");
  T("Maintain field sanitation.","ಹೊಲದ ಸ್ವಚ್ಛತೆಯನ್ನು ಕಾಪಾಡಿ.","खेत की स्वच्छता बनाए रखें।","வயல் சுத்தத்தைப் பராமரிக்கவும்.","పొలం పరిశుభ్రతను పాటించండి.","വയൽ ശുചിത്വം നിലനിർത്തുക.","शेताची स्वच्छता राखा.");
  T("Use suitable monitoring methods.","ಸೂಕ್ತ ಮೇಲ್ವಿಚಾರಣಾ ವಿಧಾನಗಳನ್ನು ಬಳಸಿ.","उपयुक्त निगरानी विधियों का उपयोग करें।","பொருத்தமான கண்காணிப்பு முறைகளைப் பயன்படுத்தவும்.","తగిన పర్యవేక్షణ పద్ధతులను ఉపయోగించండి.","അനുയോജ്യമായ നിരീക്ഷണ രീതികൾ ഉപയോഗിക്കുക.","योग्य निरीक्षण पद्धती वापरा.");
  T("Check whether symptoms are caused by disease or nutrient problems.","ಲಕ್ಷಣಗಳು ರೋಗದಿಂದಲೋ ಅಥವಾ ಪೋಷಕಾಂಶ ಸಮಸ್ಯೆಯಿಂದಲೋ ಉಂಟಾಗಿವೆಯೇ ಎಂದು ಪರಿಶೀಲಿಸಿ.","जाँचें कि लक्षण रोग के कारण हैं या पोषक तत्वों की समस्या से।","அறிகுறிகள் நோயால் ஏற்பட்டதா அல்லது ஊட்டச்சத்து குறைபாட்டாலா என்பதைச் சரிபார்க்கவும்.","లక్షణాలు వ్యాధి వల్లనా లేదా పోషక సమస్యల వల్లనా తనిఖీ చేయండి.","ലക്ഷണങ്ങൾ രോഗം മൂലമാണോ പോഷകപ്രശ്നമാണോ എന്ന് പരിശോധിക്കുക.","लक्षणे रोगामुळे आहेत की पोषकद्रव्यांच्या समस्येमुळे आहेत ते तपासा.");
  T("Remove affected plant material when appropriate.","ಸೂಕ್ತವಾಗಿದ್ದಲ್ಲಿ ಹಾನಿಗೊಳಗಾದ ಸಸ್ಯ ಭಾಗಗಳನ್ನು ತೆಗೆದುಹಾಕಿ.","उचित होने पर प्रभावित पौध सामग्री हटाएँ।","தேவையானால் பாதிக்கப்பட்ட தாவரப் பகுதிகளை அகற்றவும்.","అవసరమైనప్పుడు ప్రభావిత మొక్క భాగాలను తొలగించండి.","ആവശ്യമായാൽ ബാധിച്ച ചെടിഭാഗങ്ങൾ നീക്കം ചെയ്യുക.","योग्य असल्यास बाधित वनस्पती भाग काढा.");
  T("Avoid unnecessary overhead irrigation.","ಅಗತ್ಯವಿಲ್ಲದ ಮೇಲಿನಿಂದ ನೀರಾವರಿಯನ್ನು ತಪ್ಪಿಸಿ.","अनावश्यक ऊपर से सिंचाई से बचें।","தேவையற்ற மேல்நிலைப் பாசனத்தைத் தவிர்க்கவும்.","అవసరం లేని పై నుంచి నీటిపారుదల నివారించండి.","അനാവശ്യമായ മുകളിലൂടെയുള്ള ജലസേചനം ഒഴിവാക്കുക.","अनावश्यक वरून पाणी देणे टाळा.");
  T("Consult an agricultural expert for disease identification.","ರೋಗವನ್ನು ಗುರುತಿಸಲು ಕೃಷಿ ತಜ್ಞರನ್ನು ಸಂಪರ್ಕಿಸಿ.","रोग की पहचान के लिए कृषि विशेषज्ञ से सलाह लें।","நோயை அடையாளம் காண வேளாண் நிபுணரை அணுகவும்.","వ్యాధిని గుర్తించడానికి వ్యవసాయ నిపుణుడిని సంప్రదించండి.","രോഗം തിരിച്ചറിയാൻ കാർഷിക വിദഗ്ധനെ സമീപിക്കുക.","रोग ओळखण्यासाठी कृषी तज्ज्ञांचा सल्ला घ्या.");
  T("Check soil moisture and drainage.","ಮಣ್ಣಿನ ತೇವಾಂಶ ಮತ್ತು ನೀರು ಹರಿಯುವಿಕೆಯನ್ನು ಪರಿಶೀಲಿಸಿ.","मिट्टी की नमी और जल निकासी जाँचें।","மண் ஈரப்பதம் மற்றும் வடிகாலைச் சரிபார்க்கவும்.","నేల తేమ, నీటి పారుదలను తనిఖీ చేయండి.","മണ്ണിലെ ഈർപ്പവും നീർവാർച്ചയും പരിശോധിക്കുക.","मातीतील ओलावा आणि निचरा तपासा.");
  T("Inspect roots for possible problems.","ಸಂಭಾವ್ಯ ಸಮಸ್ಯೆಗಳಿಗಾಗಿ ಬೇರುಗಳನ್ನು ಪರಿಶೀಲಿಸಿ.","संभावित समस्याओं के लिए जड़ों की जाँच करें।","சாத்தியமான பிரச்சினைகளுக்காக வேர்களைப் பரிசோதிக்கவும்.","సంభావ్య సమస్యల కోసం వేర్లను పరిశీలించండి.","സാധ്യമായ പ്രശ്നങ്ങൾക്കായി വേരുകൾ പരിശോധിക്കുക.","संभाव्य समस्यांसाठी मुळे तपासा.");
  T("Review soil test results for nutrient availability.","ಪೋಷಕಾಂಶಗಳ ಲಭ್ಯತೆಗಾಗಿ ಮಣ್ಣು ಪರೀಕ್ಷಾ ಫಲಿತಾಂಶಗಳನ್ನು ಪರಿಶೀಲಿಸಿ.","पोषक तत्वों की उपलब्धता के लिए मिट्टी जाँच परिणाम देखें।","ஊட்டச்சத்து கிடைப்பை அறிய மண் பரிசோதனை முடிவுகளைப் பாருங்கள்.","పోషకాల లభ్యత కోసం నేల పరీక్ష ఫలితాలను పరిశీలించండి.","പോഷക ലഭ്യതയ്ക്കായി മണ്ണ് പരിശോധനാ ഫലങ്ങൾ പരിശോധിക്കുക.","पोषकद्रव्य उपलब्धतेसाठी माती परीक्षणाचे निष्कर्ष पाहा.");
  T("Consult an agricultural expert before applying nutrients.","ಪೋಷಕಾಂಶಗಳನ್ನು ನೀಡುವ ಮೊದಲು ಕೃಷಿ ತಜ್ಞರನ್ನು ಸಂಪರ್ಕಿಸಿ.","पोषक तत्व डालने से पहले कृषि विशेषज्ञ से सलाह लें।","ஊட்டச்சத்துகளை இடுவதற்கு முன் வேளாண் நிபுணரை அணுகவும்.","పోషకాలు వేయడానికి ముందు వ్యవసాయ నిపుణుడిని సంప్రదించండి.","പോഷകങ്ങൾ നൽകുന്നതിന് മുമ്പ് കാർഷിക വിദഗ്ധനെ സമീപിക്കുക.","पोषकद्रव्ये देण्यापूर्वी कृषी तज्ज्ञांचा सल्ला घ्या.");
  T("Inspect crops regularly.","ಬೆಳೆಗಳನ್ನು ನಿಯಮಿತವಾಗಿ ಪರಿಶೀಲಿಸಿ.","फसलों की नियमित जाँच करें।","பயிர்களைத் தொடர்ந்து பரிசோதிக்கவும்.","పంటలను క్రమం తప్పకుండా పరిశీలించండి.","വിളകൾ പതിവായി പരിശോധിക്കുക.","पिकांची नियमित तपासणी करा.");
  T("Encourage beneficial insects.","ಉಪಕಾರಿ ಕೀಟಗಳನ್ನು ಪ್ರೋತ್ಸಾಹಿಸಿ.","लाभकारी कीटों को बढ़ावा दें।","நன்மை செய்யும் பூச்சிகளை ஊக்குவிக்கவும்.","ఉపయోగకరమైన పురుగులను ప్రోత్సహించండి.","ഉപകാരപ്രദമായ കീടങ്ങളെ പ്രോത്സാഹിപ്പിക്കുക.","उपयुक्त कीटकांना प्रोत्साहन द्या.");
  T("Continue preventive crop monitoring.","ತಡೆಗಟ್ಟುವ ಉದ್ದೇಶದಿಂದ ಬೆಳೆಗಳ ಮೇಲ್ವಿಚಾರಣೆಯನ್ನು ಮುಂದುವರಿಸಿ.","फसल की निवारक निगरानी जारी रखें।","பயிர்களின் தடுப்பு கண்காணிப்பைத் தொடரவும்.","నివారణాత్మక పంట పర్యవేక్షణ కొనసాగించండి.","വിളകളുടെ പ്രതിരോധ നിരീക്ഷണം തുടരുക.","पीक प्रतिबंधात्मक निरीक्षण सुरू ठेवा.");
  T("Observe the affected leaves, stems and fruits.","ಹಾನಿಗೊಳಗಾದ ಎಲೆಗಳು, ಕಾಂಡಗಳು ಮತ್ತು ಹಣ್ಣುಗಳನ್ನು ಗಮನಿಸಿ.","प्रभावित पत्तियों, तनों और फलों का निरीक्षण करें।","பாதிக்கப்பட்ட இலைகள், தண்டுகள் மற்றும் பழங்களைக் கவனிக்கவும்.","ప్రభావిత ఆకులు, కాండాలు, పండ్లను గమనించండి.","बाधित पाने, खोडे आणि फळे पाहा.","ബാധിച്ച ഇലകൾ, തണ്ടുകൾ, പഴങ്ങൾ എന്നിവ നിരീക്ഷിക്കുക.");
  T("Take clear photographs of the symptoms.","ಲಕ್ಷಣಗಳ ಸ್ಪಷ್ಟ ಛಾಯಾಚಿತ್ರಗಳನ್ನು ತೆಗೆದುಕೊಳ್ಳಿ.","लक्षणों की स्पष्ट तस्वीरें लें।","அறிகுறிகளின் தெளிவான புகைப்படங்களை எடுக்கவும்.","లక్షణాల స్పష్టమైన ఫోటోలు తీయండి.","ലക്ഷണങ്ങളുടെ വ്യക്തമായ ചിത്രങ്ങൾ എടുക്കുക.","लक्षणांचे स्पष्ट फोटो घ्या.");
  T("Seek expert help to identify the problem.","ಸಮಸ್ಯೆಯನ್ನು ಗುರುತಿಸಲು ತಜ್ಞರ ಸಹಾಯ ಪಡೆಯಿರಿ.","समस्या की पहचान के लिए विशेषज्ञ की मदद लें।","பிரச்சினையை அடையாளம் காண நிபுணரின் உதவியைப் பெறவும்.","సమస్యను గుర్తించడానికి నిపుణుల సహాయం పొందండి.","പ്രശ്നം തിരിച്ചറിയാൻ വിദഗ്ധസഹായം തേടുക.","समस्या ओळखण्यासाठी तज्ज्ञांची मदत घ्या.");
  T("Avoid applying pesticides before identifying the cause.","ಕಾರಣವನ್ನು ಗುರುತಿಸುವ ಮೊದಲು ಕೀಟನಾಶಕಗಳನ್ನು ಬಳಸಬೇಡಿ.","कारण की पहचान से पहले कीटनाशक न डालें।","காரணத்தை அடையாளம் காணும் முன் பூச்சிக்கொல்லிகளைப் பயன்படுத்த வேண்டாம்.","కారణాన్ని గుర్తించే ముందు పురుగుమందులు వాడవద్దు.","കാരണം തിരിച്ചറിയുന്നതിന് മുമ്പ് കീടനാശിനികൾ പ്രയോഗിക്കരുത്.","कारण ओळखण्यापूर्वी कीटकनाशके वापरू नका.");
  T("Monitor the crop regularly.","ಬೆಳೆಯನ್ನು ನಿಯಮಿತವಾಗಿ ಗಮನಿಸಿ.","फसल की नियमित निगरानी करें।","பயிரைத் தொடர்ந்து கண்காணிக்கவும்.","పంటను క్రమం తప్పకుండా పర్యవేక్షించండి.","വിള പതിവായി നിരീക്ഷിക്കുക.","पिकाचे नियमित निरीक्षण करा.");
  T("Identify the problem correctly.","ಸಮಸ್ಯೆಯನ್ನು ಸರಿಯಾಗಿ ಗುರುತಿಸಿ.","समस्या की सही पहचान करें।","பிரச்சினையைச் சரியாக அடையாளம் காணவும்.","సమస్యను సరిగ్గా గుర్తించండి.","പ്രശ്നം ശരിയായി തിരിച്ചറിയുക.","समस्या योग्यरीत्या ओळखा.");
  T("Consult a local agricultural expert.","ಸ್ಥಳೀಯ ಕೃಷಿ ತಜ್ಞರನ್ನು ಸಂಪರ್ಕಿಸಿ.","स्थानीय कृषि विशेषज्ञ से सलाह लें।","உள்ளூர் வேளாண் நிபுணரை அணுகவும்.","స్థానిక వ్యవసాయ నిపుణుడిని సంప్రదించండి.","പ്രാദേശിക കാർഷിക വിദഗ്ധനെ സമീപിക്കുക.","स्थानिक कृषी तज्ज्ञांचा सल्ला घ्या.");

  // Crop-specific water guidance used in the generated recommendation report.
  T("Manage water according to the rice-growing system and local agricultural guidance.","ಭತ್ತದ ಬೆಳೆಯುವ ಪದ್ಧತಿ ಮತ್ತು ಸ್ಥಳೀಯ ಕೃಷಿ ಮಾರ್ಗದರ್ಶನದ ಪ್ರಕಾರ ನೀರನ್ನು ನಿರ್ವಹಿಸಿ.","धान की खेती की प्रणाली और स्थानीय कृषि सलाह के अनुसार पानी का प्रबंधन करें।","நெல் சாகுபடி முறைக்கும் உள்ளூர் வேளாண் வழிகாட்டுதலுக்கும் ஏற்ப நீரை நிர்வகிக்கவும்.","వరి సాగు విధానం, స్థానిక వ్యవసాయ మార్గదర్శకత్వం ప్రకారం నీటిని నిర్వహించండి.","നെൽകൃഷി രീതിക്കും പ്രാദേശിക കാർഷിക നിർദ്ദേശങ്ങൾക്കും അനുസരിച്ച് വെള്ളം നിയന്ത്രിക്കുക.","भात लागवड पद्धती आणि स्थानिक कृषी मार्गदर्शनानुसार पाण्याचे व्यवस्थापन करा.");
  T("Maintain consistent soil moisture and avoid unnecessary waterlogging.","ಮಣ್ಣಿನ ತೇವಾಂಶವನ್ನು ಸ್ಥಿರವಾಗಿರಿಸಿ ಮತ್ತು ಅನಗತ್ಯ ನೀರು ನಿಲ್ಲುವುದನ್ನು ತಪ್ಪಿಸಿ.","मिट्टी की नमी स्थिर रखें और अनावश्यक जलभराव से बचें।","மண் ஈரப்பதத்தை சீராகப் பராமரித்து தேவையற்ற நீர் தேக்கத்தைத் தவிர்க்கவும்.","నేల తేమను స్థిరంగా ఉంచి అనవసర నీరు నిల్వ ఉండకుండా చూడండి.","മണ്ണിലെ ഈർപ്പം സ്ഥിരമായി നിലനിർത്തി അനാവശ്യമായി വെള്ളം കെട്ടിനിൽക്കുന്നത് ഒഴിവാക്കുക.","मातीतील ओलावा स्थिर ठेवा आणि अनावश्यक पाणी साचणे टाळा.");
  T("Plan irrigation around crop growth stages and local water availability.","ಬೆಳೆಯ ಬೆಳವಣಿಗೆಯ ಹಂತಗಳು ಮತ್ತು ಸ್ಥಳೀಯ ನೀರಿನ ಲಭ್ಯತೆಯನ್ನು ಆಧರಿಸಿ ನೀರಾವರಿ ಯೋಜಿಸಿ.","फसल की वृद्धि अवस्थाओं और स्थानीय पानी की उपलब्धता के अनुसार सिंचाई की योजना बनाएँ।","பயிர் வளர்ச்சி நிலைகள் மற்றும் உள்ளூர் நீர் கிடைப்பை அடிப்படையாகக் கொண்டு பாசனத்தைத் திட்டமிடுங்கள்.","పంట పెరుగుదల దశలు, స్థానిక నీటి లభ్యత ఆధారంగా నీటిపారుదల ప్రణాళిక చేయండి.","വിളയുടെ വളർച്ചാഘട്ടങ്ങളും പ്രാദേശിക ജലലഭ്യതയും അനുസരിച്ച് ജലസേചനം ആസൂത്രണം ചെയ്യുക.","पीक वाढीच्या टप्प्यांनुसार आणि स्थानिक पाणी उपलब्धतेनुसार सिंचनाचे नियोजन करा.");
  T("Pay attention to water availability during important growth stages.","ಬೆಳೆಯ ಪ್ರಮುಖ ಬೆಳವಣಿಗೆಯ ಹಂತಗಳಲ್ಲಿ ನೀರಿನ ಲಭ್ಯತೆಗೆ ಗಮನ ಕೊಡಿ.","फसल की महत्वपूर्ण वृद्धि अवस्थाओं में पानी की उपलब्धता पर ध्यान दें।","முக்கிய வளர்ச்சி நிலைகளில் நீர் கிடைப்பில் கவனம் செலுத்துங்கள்.","ముఖ్యమైన పెరుగుదల దశల్లో నీటి లభ్యతపై శ్రద్ధ వహించండి.","പ്രധാന വളർച്ചാഘട്ടങ്ങളിൽ ജലലഭ്യത ശ്രദ്ധിക്കുക.","पीकाच्या महत्त्वाच्या वाढीच्या टप्प्यांत पाण्याच्या उपलब्धतेकडे लक्ष द्या.");
  T("Avoid prolonged waterlogging and manage soil moisture carefully.","ದೀರ್ಘಕಾಲ ನೀರು ನಿಲ್ಲುವುದನ್ನು ತಪ್ಪಿಸಿ ಮತ್ತು ಮಣ್ಣಿನ ತೇವಾಂಶವನ್ನು ಎಚ್ಚರಿಕೆಯಿಂದ ನಿರ್ವಹಿಸಿ.","लंबे समय तक जलभराव से बचें और मिट्टी की नमी का सावधानी से प्रबंधन करें।","நீண்ட நேர நீர் தேக்கத்தைத் தவிர்த்து மண் ஈரப்பதத்தை கவனமாக நிர்வகிக்கவும்.","ఎక్కువసేపు నీరు నిల్వ ఉండకుండా చూసి నేల తేమను జాగ్రత్తగా నిర్వహించండి.","ദീർഘനേരം വെള്ളം കെട്ടിനിൽക്കുന്നത് ഒഴിവാക്കി മണ്ണിലെ ഈർപ്പം ശ്രദ്ധയോടെ നിയന്ത്രിക്കുക.","दीर्घकाळ पाणी साचणे टाळा आणि मातीतील ओलावा काळजीपूर्वक व्यवस्थापित करा.");
  T("Avoid excessive irrigation and maintain suitable soil moisture.","ಅತಿಯಾದ ನೀರಾವರಿಯನ್ನು ತಪ್ಪಿಸಿ ಮತ್ತು ಸೂಕ್ತ ಮಣ್ಣಿನ ತೇವಾಂಶವನ್ನು ಕಾಪಾಡಿ.","अधिक सिंचाई से बचें और मिट्टी की उचित नमी बनाए रखें।","அதிகப்படியான பாசனத்தைத் தவிர்த்து பொருத்தமான மண் ஈரப்பதத்தைப் பராமரிக்கவும்.","అధిక నీటిపారుదల నివారించి తగిన నేల తేమను కొనసాగించండి.","അമിത ജലസേചനം ഒഴിവാക്കി അനുയോജ്യമായ മണ്ണിലെ ഈർപ്പം നിലനിർത്തുക.","अतिरिक्त सिंचन टाळा आणि मातीतील योग्य ओलावा राखा.");
  T("Maintain even soil moisture and good field drainage.","ಮಣ್ಣಿನ ತೇವಾಂಶವನ್ನು ಸಮವಾಗಿ ಕಾಪಾಡಿ ಮತ್ತು ಹೊಲದಲ್ಲಿ ಉತ್ತಮ ನೀರು ಹರಿಯುವಿಕೆಯನ್ನು ಖಚಿತಪಡಿಸಿ.","मिट्टी की नमी समान रखें और खेत में अच्छी जल निकासी सुनिश्चित करें।","மண் ஈரப்பதத்தைச் சீராகப் பராமரித்து வயலில் நல்ல வடிகாலை உறுதிசெய்யவும்.","నేల తేమను సమంగా ఉంచి పొలంలో మంచి నీటి పారుదల ఉండేలా చూడండి.","മണ്ണിലെ ഈർപ്പം ഒരുപോലെ നിലനിർത്തുകയും വയലിൽ നല്ല നീർവാർച്ച ഉറപ്പാക്കുകയും ചെയ്യുക.","मातीतील ओलावा समान ठेवा आणि शेतात चांगला निचरा सुनिश्चित करा.");

  // ================= Engine =================
  const RE = /^(\s*[^\p{L}\p{N}]*)([\s\S]*?)([^\p{L}\p{N}]*\s*)$/u;
  const SKIP = n => {
    const p = n.parentElement;
    return !p || p.closest("script,style,#pageTitle,#languageSelect");
  };

  function tr(raw, lang) {
    if (lang === "en") return raw;
    const m = raw.match(RE);
    if (!m || !m[2]) return raw;
    const core = m[2], suf = m[3].trim();
    const hit = D[core + suf] || D[core];
    if (!hit || !hit[lang]) return raw;
    // keep original emoji/spacing; drop suffix only if it was part of the key
    return D[core + suf] ? m[1] + hit[lang] + m[3].slice(suf.length) : m[1] + hit[lang] + m[3];
  }

  window.applyLang = function (lang) {
    lang = lang || window.currentLanguage || "en";
    const w = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
    let n;
    while ((n = w.nextNode())) {
      if (SKIP(n)) continue;
      if (!("__en" in n)) n.__en = n.nodeValue;
      const out = tr(n.__en, lang);
      if (n.nodeValue !== out) n.nodeValue = out;
    }
    document.querySelectorAll("[placeholder]").forEach(el => {
      if (!el.dataset.enPh) el.dataset.enPh = el.getAttribute("placeholder");
      el.setAttribute("placeholder", tr(el.dataset.enPh, lang));
    });
    document.documentElement.lang = lang;
  };

  // Keep <option> values in English so analyze() logic keeps working
  document.querySelectorAll("option").forEach(o => {
    if (!o.hasAttribute("value")) o.value = o.textContent.trim();
  });

  // Translate native alert() messages
  const nativeAlert = window.alert.bind(window);
  window.alert = msg => nativeAlert(tr(String(msg), window.currentLanguage || "en"));

  // Replace old changeLanguage
  window.changeLanguage = function (lang) {
    currentLanguage = lang;
    window.currentLanguage = lang;
    window.applyLang(lang);
    const active = document.querySelector(".page.active");
    if (active && typeof pageNames !== "undefined" && pageNames[lang]) {
      document.getElementById("pageTitle").textContent = pageNames[lang][active.id];
    }
    try { localStorage.setItem("agro_lang", lang); } catch (e) {}
  };

  // Translate the freshly generated report
  const origAnalyze = window.analyze;
  window.analyze = function () {
    origAnalyze.apply(this, arguments);
    window.applyLang(window.currentLanguage);
  };

  // Keep the selected language available to the translation and alert handlers.
  window.currentLanguage = currentLanguage || "en";

  // Restore saved language
  try {
    const saved = localStorage.getItem("agro_lang");
    if (saved && saved !== "en") {
      document.getElementById("languageSelect").value = saved;
      window.changeLanguage(saved);
    }
  } catch (e) {}
})();
</script>
</body>
</html>
