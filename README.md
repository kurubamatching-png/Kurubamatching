
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kuruba Matching | Find Your Perfect Match</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#fffaf3;color:#35211e}
header{background:#651b2a;color:white;padding:17px 5%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
.logo{font-size:23px;font-weight:bold;color:#f5d68c}
nav a{color:white;text-decoration:none;margin:0 8px;font-size:14px}
.hero{text-align:center;padding:65px 18px;background:linear-gradient(135deg,#651b2a,#922f40);color:white}
.hero h1{font-size:36px;margin-bottom:15px}
.hero p{font-size:17px;line-height:1.6;margin-bottom:25px}
.btn{display:inline-block;background:#e8c77e;color:#451521;padding:13px 22px;border-radius:7px;text-decoration:none;font-weight:bold;border:0;cursor:pointer}
section{padding:45px 6%;text-align:center}
section h2{color:#721f31;margin-bottom:15px;font-size:27px}
.intro{max-width:650px;margin:auto;line-height:1.7}
.search{background:#fff;padding:22px;border-radius:12px;max-width:850px;margin:25px auto;box-shadow:0 3px 15px #00000012}
.search input,.search select{padding:13px;margin:6px;border:1px solid #ddd;border-radius:6px;max-width:100%}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px;margin-top:25px}
.card{background:white;border-radius:12px;padding:24px;box-shadow:0 3px 15px #00000012}
.avatar{font-size:55px;margin-bottom:12px}
.card h3{color:#721f31;margin-bottom:10px}
.card p{line-height:1.7;font-size:14px}
.features{background:#f6ecdf}
footer{background:#451521;color:white;text-align:center;padding:28px;line-height:2}
footer a{color:#f5d68c}
.small{font-size:12px;color:#806b65;margin-top:15px}
@media(max-width:600px){
.hero h1{font-size:29px}
nav{width:100%;line-height:2}
.search input,.search select{width:100%;margin:5px 0}
}
</style>
</head>
<body>
<header>
<div class="logo">♥ Kuruba Matching</div>
<nav>
<a href="#home">Home</a>
<a href="#matches">Matches</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>
</nav>
</header>

<div class="hero" id="home">
<h1>Find Your Perfect Life Partner</h1>
<p>A trusted matrimonial platform for the Hindu Kuruba community.</p>
<p>ನಿಮ್ಮ ಜೀವನ ಸಂಗಾತಿಯನ್ನು ಹುಡುಕಿ</p>
<a class="btn" href="#register">Create Your Profile</a>
</div>

<section>
<h2>Find Your Match</h2>
<p class="intro">Start your search for a compatible life partner.</p>
<div class="search">
<select id="gender">
<option value="">Looking for</option>
<option>Bride</option>
<option>Groom</option>
</select>
<select id="location">
<option value="">Select district</option>
<option>Bengaluru</option>
<option>Mysuru</option>
<option>Mandya</option>
<option>Hassan</option>
<option>Shivamogga</option>
<option>Other</option>
</select>
<button class="btn" onclick="searchMatches()">Search Profiles</button>
<p id="searchResult" class="small"></p>
</div>
</section>

<section id="matches">
<h2>Featured Profiles</h2>
<p class="intro">Sample profiles for website demonstration only.</p>
<div class="cards">
<div class="card">
<div class="avatar">👩</div>
<h3>Sample Bride 01</h3>
<p>Age: 25 years</p>
<p>Education: Graduate</p>
<p>Location: Bengaluru</p>
<p class="small">Demo profile – not a real member</p>
</div>
<div class="card">
<div class="avatar">👨</div>
<h3>Sample Groom 01</h3>
<p>Age: 29 years</p>
<p>Education: Engineer</p>
<p>Location: Mysuru</p>
<p class="small">Demo profile – not a real member</p>
</div>
<div class="card">
<div class="avatar">👩</div>
<h3>Sample Bride 02</h3>
<p>Age: 24 years</p>
<p>Education: Postgraduate</p>
<p>Location: Mandya</p>
<p class="small">Demo profile – not a real member</p>
</div>
</div>
</section>

<section class="features" id="about">
<h2>Why Kuruba Matching?</h2>
<div class="cards">
<div class="card"><h3>✓ Verified Profiles</h3><p>Member verification and admin approval.</p></div>
<div class="card"><h3>♥ Community Focus</h3><p>A matrimonial platform for the Hindu Kuruba community.</p></div>
<div class="card"><h3>★ Premium Membership</h3><p>Additional features for Premium members.</p></div>
</div>
</section>

<section id="register">
<h2>Start Your Matrimony Journey</h2>
<p class="intro">Create your profile and begin your search for a life partner.</p>
<br>
<a class="btn" href="mailto:contact@kurubamatching.com?subject=Registration%20Enquiry">Register Interest</a>
<p class="small">Demo button only. Online registration will be connected later.</p>
</section>

<footer id="contact">
<h3>♥ Kuruba Matching</h3>
<p>Connecting hearts and families</p>
<p>Kannada | English</p>
<p>Contact: Add your official email before launch</p>
<p>© 2026 Kuruba Matching. All rights reserved.</p>
</footer>

<script>
function searchMatches(){
const gender=document.getElementById('gender').value;
const location=document.getElementById('location').value;
document.getElementById('searchResult').textContent=
"Your search: "+(gender||"All profiles")+" | "+(location||"All districts")+". Demo search only.";
}
</script>
</body>
</html>
