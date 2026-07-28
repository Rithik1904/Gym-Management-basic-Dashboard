# Gym-Management-basic-Dashboard
Features - Add new gym members - Calculate and display BMI automatically - Separate BMI Calculator - Search members by name - Delete member records - Dashboard showing total members and average BMI - Multiple membership plans - Stores data using Local Storage - Responsive design for desktop and mobile
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gym Management System</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,Helvetica,sans-serif;
}

body{
background:#111;
color:white;
}

header{
background:#000;
padding:20px;
text-align:center;
font-size:28px;
font-weight:bold;
letter-spacing:2px;
color:#00ff99;
}

.container{
width:90%;
margin:auto;
padding:20px;
}

.dashboard{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-bottom:30px;
}

.card{
background:#1c1c1c;
padding:20px;
border-radius:10px;
text-align:center;
box-shadow:0 0 10px #000;
transition:.3s;
}

.card:hover{
transform:scale(1.03);
}

.card h2{
font-size:35px;
color:#00ff99;
}

.card p{
margin-top:10px;
font-size:18px;
}

.form{
background:#1c1c1c;
padding:20px;
border-radius:10px;
margin-bottom:30px;
}

.form h2{
margin-bottom:15px;
color:#00ff99;
}

input,select{
width:100%;
padding:12px;
margin:10px 0;
border:none;
border-radius:6px;
font-size:16px;
}

button{
padding:12px 25px;
background:#00ff99;
border:none;
cursor:pointer;
font-size:16px;
border-radius:6px;
font-weight:bold;
}

button:hover{
background:#00cc77;
}

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
}

table th{
background:#00ff99;
color:black;
padding:12px;
}

table td{
padding:12px;
text-align:center;
border-bottom:1px solid #333;
}

.search{
margin-top:20px;
}

.deleteBtn{
background:red;
color:white;
padding:8px 15px;
}

.deleteBtn:hover{
background:darkred;
}

.footer{
text-align:center;
padding:20px;
margin-top:30px;
background:#000;
}

@media(max-width:700px){

.dashboard{
grid-template-columns:1fr;
}

}
</style>

</head>

<body>

<header>
GYM MANAGEMENT SYSTEM
</header>

<div class="container">

<div class="dashboard">

<div class="card">
<h2 id="members">0</h2>
<p>Total Members</p>
</div>

<div class="card">
<h2 id="bmiAvg">0</h2>
<p>Average BMI</p>
</div>

<div class="card">
<h2>₹499</h2>
<p>Monthly Plan</p>
</div>

<div class="card">
<h2>24/7</h2>
<p>Gym Access</p>
</div>

</div>

<div class="form">

<h2>Add Member</h2>

<input type="text" id="name" placeholder="Enter Name">

<input type="number" id="age" placeholder="Enter Age">

<input type="number" id="height" placeholder="Height (cm)">

<input type="number" id="weight" placeholder="Weight (kg)">

<select id="plan">

<option>Monthly</option>

<option>Quarterly</option>

<option>Half-Yearly</option>

<option>Yearly</option>

</select>

<button onclick="addMember()">Add Member</button>

</div>

<div class="form">

<h2>BMI Calculator</h2>

<input type="number" id="h" placeholder="Height (cm)">

<input type="number" id="w" placeholder="Weight (kg)">

<button onclick="calculateBMI()">Calculate BMI</button>

<h3 id="result" style="margin-top:15px;color:#00ff99;"></h3>

</div>

<div class="form">

<h2>Search Member</h2>

<input type="text" id="search" placeholder="Search by Name" onkeyup="searchMember()">

</div>

<table id="memberTable">

<thead>

<tr>

<th>ID</th>

<th>Name</th>

<th>Age</th>

<th>BMI</th>

<th>Plan</th>

<th>Action</th>

</tr>

</thead>

<tbody>

</tbody>

</table>

</div>

<div class="footer">
Gym Management System © 2026
</div>

<script>

let members=[];

function calculateBMI(){

let h=document.getElementById("h").value/100;

let w=document.getElementById("w").value;

if(h==0 || w==0){
alert ("Please enter height and weight to calculate BMI");
return;

}

let bmi=(w/(h*h)).toFixed(2);

let status="";

if(bmi<18.5)

status="Underweight";

else if(bmi<25)

status="Normal";

else if(bmi<30)

status="Overweight";

else

status="Obese";

document.getElementById("result").innerHTML=
"BMI : "+bmi+" ("+status+")";

}

function addMember(){

let name=document.getElementById("name").value;

let age=document.getElementById("age").value;

let height=document.getElementById("height").value;

let weight=document.getElementById("weight").value;

let plan=document.getElementById("plan").value;

if(name==""||age==""||height==""||weight==""){

alert("Fill all details");

return;

}

let bmi=(weight/((height/100)*(height/100))).toFixed(2);

let member={

id:Date.now(),

name:name,

age:age,

height:height,

weight:weight,

bmi:bmi,

plan:plan

};

members.push(member);

localStorage.setItem("gymMembers",JSON.stringify(members));

displayMembers();

clearForm();

}

function clearForm() {
    document.getElementById("name").value = "";
    document.getElementById("age").value = "";
    document.getElementById("height").value = "";
    document.getElementById("weight").value = "";
    document.getElementById("plan").selectedIndex = 0;
}



function displayMembers(){

let tbody=document.querySelector("#memberTable tbody");

tbody.innerHTML="";

members.forEach(member=>{

let row=`
<tr>
<td>${member.id}</td>
<td>${member.name}</td>
<td>${member.age}</td>
<td>${member.bmi}</td>
<td>${member.plan}</td>
<td>
<button class="deleteBtn" onclick="deleteMember(${member.id})">
Delete
</button>
</td>
</tr>
`;

tbody.innerHTML+=row;

});

updateDashboard();

}

function deleteMember(id){

if(confirm("Delete this member?")){

members=members.filter(member=>member.id!==id);

localStorage.setItem("gymMembers",JSON.stringify(members));

displayMembers();

}

}

function searchMember(){

let value=document
.getElementById("search")
.value
.toLowerCase();

let rows=document.querySelectorAll("#memberTable tbody tr");

rows.forEach(row=>{

let name=row.cells[1].innerHTML.toLowerCase();

if(name.includes(value))

row.style.display="";

else

row.style.display="none";

});

}

function updateDashboard(){

document.getElementById("members").innerHTML=members.length;

if(members.length===0){

document.getElementById("bmiAvg").innerHTML="0";

return;

}

let total=0;

members.forEach(member=>{

total+=parseFloat(member.bmi);

});

let average=(total/members.length).toFixed(2);

document.getElementById("bmiAvg").innerHTML=average;

}

function loadMembers(){

let data=localStorage.getItem("gymMembers");

if(data){

members=JSON.parse(data);

displayMembers();

}

}

loadMembers();

