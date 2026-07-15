# student-portal
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Orion University Portal</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#edf2f8;
}

header{
background:#fff;
height:75px;
display:flex;
align-items:center;
justify-content:space-between;
padding:0 18px;
box-shadow:0 2px 8px rgba(0,0,0,.08);
position:sticky;
top:0;
}

.logo{
font-size:22px;
font-weight:700;
color:#0043ce;
}

.avatar{
width:46px;
height:46px;
border-radius:50%;
background:#ddd;
}

.container{
padding:18px;
}

.summary{
background:white;
border-radius:18px;
padding:20px;
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:20px;
box-shadow:0 10px 30px rgba(0,0,0,.08);
}

.summary h2{
font-size:24px;
color:#0f9d58;
}

.summary p{
color:#666;
margin-top:5px;
}

.gpa{
text-align:right;
}

.gpa h1{
font-size:48px;
color:#0f9d58;
}

.card{
background:white;
border-radius:18px;
overflow:hidden;
box-shadow:0 10px 30px rgba(0,0,0,.08);
}

.table-header,
.row{
display:grid;
grid-template-columns:1fr 2fr .7fr .7fr;
padding:16px;
align-items:center;
}

.table-header{
font-weight:600;
background:#f7f9fc;
font-size:14px;
}

.row{
border-top:1px solid #ececec;
}

.course{
font-weight:500;
color:#0a57d5;
}

.grade{
font-weight:700;
color:#12a150;
font-size:20px;
}

.unit{
text-align:center;
}

footer{
margin:30px 0;
text-align:center;
color:#666;
font-size:14px;
}

.fab{
position:fixed;
right:20px;
bottom:20px;
background:#0057ff;
width:62px;
height:62px;
border-radius:50%;
display:flex;
justify-content:center;
align-items:center;
color:white;
font-size:28px;
box-shadow:0 12px 30px rgba(0,0,0,.3);
}

@media(max-width:600px){

.summary{
flex-direction:column;
align-items:flex-start;
gap:15px;
}

.gpa{
text-align:left;
}

.gpa h1{
font-size:40px;
}

.table-header{
display:none;
}

.row{
grid-template-columns:1fr;
gap:8px;
padding:18px;
}

.row div::before{
font-weight:600;
display:block;
color:#999;
margin-bottom:3px;
}

.code::before{
content:"Course Code";
}

.course::before{
content:"Course";
}

.grade::before{
content:"Grade";
}

.unit::before{
content:"Unit";
}

}

</style>
</head>

<body>

<header>

<div class="logo">
ORION UNIVERSITY
</div>

<div class="avatar"></div>

</header>

<div class="container">

<div class="summary">

<div>

<h2>RESULT SUMMARY</h2>

<p>Academic Session: 2025/2026</p>

<p>Status: Complete</p>

</div>

<div class="gpa">

<h1>4.00</h1>

<p>CGPA</p>

</div>

</div>

<div class="card">

<div class="table-header">

<div>CODE</div>
<div>COURSE</div>
<div>GRADE</div>
<div>UNIT</div>

</div>

<div class="row">

<div class="code">CSC101</div>
<div class="course">Programming Fundamentals</div>
<div class="grade">A</div>
<div class="unit">3</div>

</div>

<div class="row">

<div class="code">MAT102</div>
<div class="course">Calculus II</div>
<div class="grade">A</div>
<div class="unit">3</div>

</div>

<div class="row">

<div class="code">CYB201</div>
<div class="course">Cyber Security Basics</div>
<div class="grade">A</div>
<div class="unit">2</div>

</div>

<div class="row">

<div class="code">INS204</div>
<div class="course">Systems Analysis</div>
<div class="grade">A</div>
<div class="unit">3</div>

</div>

<div class="row">

<div class="code">GST212</div>
<div class="course">Logic & Human Existence</div>
<div class="grade">A</div>
<div class="unit">2</div>

</div>

</div>

<footer>

© 2026 Orion University Student Portal

</footer>

</div>

<div class="fab">

🏆

</div>

</body>
</html>