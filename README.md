# Volume-Screener
Institutional Accumulation Screener – Description  This screener is designed to identify stocks that may be under institutional accumulation by combining price strength, bullish candles, sustained buying behavior, and minimum liquidity requirements.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Advanced Website</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f4f4f4;
}

header{
    background:#0d6efd;
    color:#fff;
    padding:20px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 10px;
    font-weight:bold;
}

.hero{
    height:80vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
    background:linear-gradient(135deg,#4facfe,#00f2fe);
    color:white;
}

.hero h1{
    font-size:50px;
}

.hero p{
    margin:20px;
    font-size:20px;
}

button{
    padding:15px 30px;
    border:none;
    background:#fff;
    color:#0d6efd;
    border-radius:5px;
    cursor:pointer;
    font-size:18px;
}

button:hover{
    background:#222;
    color:#fff;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:50px;
}

.card{
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 5px 10px rgba(0,0,0,.2);
    transition:.3s;
}

.card:hover{
    transform:translateY(-10px);
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:20px;
}
</style>

</head>
<body>

<header>
<h2>My Website</h2>

<nav>
<a href="#">Home</a>
<a href="#">About</a>
<a href="#">Services</a>
<a href="#">Contact</a>
</nav>

</header>

<section class="hero">

<h1>Welcome</h1>

<p>Advanced Website using HTML, CSS & JavaScript</p>

<button onclick="welcome()">Get Started</button>

</section>

<section class="cards">

<div class="card">
<h2>HTML</h2>
<p>Build website structure.</p>
</div>

<div class="card">
<h2>CSS</h2>
<p>Create beautiful designs.</p>
</div>

<div class="card">
<h2>JavaScript</h2>
<p>Add interactivity.</p>
</div>

</section>

<footer>

<p>© 2026 My Website</p>

</footer>

<script>

function welcome(){

alert("Welcome to My Advanced Website!");

}

</script>

</body>
</html>
