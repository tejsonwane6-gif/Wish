<!DOCTYPE html>
<html>
<head>
<title>For Someone Special ❤️</title>
<style>
body {
    background: linear-gradient(to right, #ff758c, #ff7eb3);
    text-align: center;
    font-family: Arial;
    color: white;
    padding-top: 100px;
}
h1 {
    font-size: 40px;
}
p {
    font-size: 20px;
}
button {
    padding: 10px 20px;
    font-size: 18px;
    background-color: white;
    color: #ff4d6d;
    border: none;
    border-radius: 10px;
    cursor: pointer;
}
button:hover {
    background-color: #ffe6ec;
}
</style>
</head>
<body>

<h1>Hey My Love ❤️</h1>
<p>Click the button for a surprise...</p>

<button onclick="showMessage()">Click Me 💌</button>

<p id="hiddenMessage" style="display:none; margin-top:20px;">
You are the most beautiful part of my life 💕  
I am lucky to have you forever ❤️  
– Yours Always 💖
</p>

<script>
function showMessage() {
    document.getElementById("hiddenMessage").style.display = "block";
}
</script>

</body>
</html>
