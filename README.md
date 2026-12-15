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
<p class="muted">Generated: ${new Date().toLocaleString()}</p>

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
