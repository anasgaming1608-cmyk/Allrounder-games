let coins = 1000;

function claimReward(){
coins += 100;
alert("100 Coins Added!");
}# Allrounder-games
allrounder-games/ │ ├── index.html ├── login.html ├── signup.html ├── profile.html ├── games.html │ ├── css/ │   └── style.css │ ├── js/ │   └── app.js │ └── images/     ├── logo.png     ├── ludo.png     ├── carrom.png     ├── minifire.png     └── obby.png
<!DOCTYPE html>
<html>
<head>
<title>AllRounder Games</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>

<header>
<h1>🎮 AllRounder Games</h1>
<nav>
<a href="login.html">Login</a>
<a href="signup.html">Signup</a>
<a href="profile.html">Profile</a>
</nav>
</header>

<section class="hero">
<h2>Play All Games In One Place</h2>
<p>Ludo • Carrom • Mini Fire • Obby</p>
</section>

<section class="games">

<div class="card">
<h3>Ludo</h3>
<button>Play Now</button>
</div>

<div class="card">
<h3>Carrom</h3>
<button>Play Now</button>
</div>

<div class="card">
<h3>Mini Fire</h3>
<button>Play Now</button>
</div>

<div class="card">
<h3>Obby</h3>
<button>Play Now</button>
</div>

</section>

</body>
</html>
