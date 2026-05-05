<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>GitHub UI Clone</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #0d1117;
    color: #c9d1d9;
}

/* Navbar */
.navbar {
    display: flex;
    align-items: center;
    padding: 10px 20px;
    background-color: #161b22;
}

.navbar h2 {
    margin: 0;
    color: white;
}

/* Profile Section */
.profile {
    text-align: center;
    padding: 40px;
    animation: fadeIn 2s ease-in-out;
}

.profile img {
    width: 150px;
    border-radius: 50%;
    border: 3px solid #30363d;
    transition: transform 0.3s;
}

.profile img:hover {
    transform: scale(1.1) rotate(5deg);
}

/* Repo Cards */
.repos {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 20px;
}

.repo {
    background-color: #161b22;
    padding: 20px;
    border-radius: 10px;
    transition: transform 0.3s, box-shadow 0.3s;
}

.repo:hover {
    transform: translateY(-10px);
    box-shadow: 0 10px 20px rgba(0,0,0,0.5);
}

/* Button */
.btn {
    padding: 10px 20px;
    background-color: #238636;
    border: none;
    color: white;
    border-radius: 6px;
    cursor: pointer;
    transition: background 0.3s;
}

.btn:hover {
    background-color: #2ea043;
}

/* Animation */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}
</style>
</head>

<body>

<div class="navbar">
    <h2>GitHub UI</h2>
</div>

<div class="profile">
    <!-- GIF Profile -->
    <img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" alt="Profile GIF">
    
    <h1>Username</h1>
    <p>Frontend Developer | Open Source Lover</p>
    
    <button class="btn" onclick="follow()">Follow</button>
</div>

<div class="repos">
    <div class="repo">
        <h3>Project One</h3>
        <p>Simple GitHub UI Clone</p>
    </div>

    <div class="repo">
        <h3>Project Two</h3>
        <p>Animated Website</p>
    </div>

    <div class="repo">
        <h3>Project Three</h3>
        <p>JavaScript Game</p>
    </div>
</div>

<script>
function follow() {
    alert("Followed!");
}
</script>

</body>
</html>
