<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Lark Bazaar</title>

<style>

body{
font-family:Arial,sans-serif;
margin:0;
background:#f2f2f2;
}

header{
background:#0A7C4A;
color:white;
padding:18px;
text-align:center;
font-size:28px;
font-weight:bold;
}

.container{
padding:20px;
}

button{
width:100%;
padding:15px;
margin-top:10px;
background:#0A7C4A;
color:white;
border:none;
border-radius:10px;
font-size:18px;
}

input,textarea,select{
width:100%;
padding:12px;
margin-top:10px;
border:1px solid #ccc;
border-radius:8px;
box-sizing:border-box;
}

.card{
background:white;
padding:15px;
margin-top:15px;
border-radius:10px;
box-shadow:0 2px 5px #ccc;
}

#postPage,#loginPage{
display:none;
}

img{
width:100%;
border-radius:10px;
}

</style>

</head>


<body>


<header>🛒 Lark Bazaar</header>
<p id="userShow" style="text-align:center;"></p>

<div id="homePage" class="container">


<div class="card">

<h2>خرید و فروش آنلاین افغانستان</h2>

<p>به Lark Bazaar خوش آمدید</p>


<button onclick="openPost()">➕ ثبت آگهی</button>

<button onclick="openLogin()">👤 ورود / ثبت نام</button>


</div>
<div class="card">

<h3>📂 دسته‌بندی کالاها</h3>

<button onclick="showCategory('موبایل')">📱 موبایل</button>

<button onclick="showCategory('موتر')">🚗 موتر</button>

<button onclick="showCategory('لباس')">👕 لباس</button>

<button onclick="showCategory('خانه')">🏠 خانه</button>

<button onclick="showCategory('سایر')">📦 سایر</button>

</div>


<div class="card">

<h3>🔍 جستجو</h3>

<input id="search" placeholder="نام کالا..." onkeyup="searchAds()">

</div>


<div id="ads"></div>


</div>




<div id="postPage" class="container">


<h2>ثبت آگهی</h2>


<input id="name" placeholder="نام کالا">
<select id="category">

<option>موبایل</option>
<option>موتر</option>
<option>لباس</option>
<option>خانه</option>
<option>الکترونیک</option>
<option>سایر</option>

</select>
<label>ولایت</label>

<select id="province">
<option>کابل</option>
<option>هرات</option>
<option>بلخ</option>
<option>قندهار</option>
<option>ننگرهار</option>
<option>بامیان</option>
<option>بدخشان</option>
<option>بغلان</option>
<option>دایکندی</option>
<option>فاریاب</option>
<option>غزنی</option>
<option>غور</option>
<option>هلمند</option>
<option>جوزجان</option>
<option>خوست</option>
<option>کنر</option>
<option>کندز</option>
<option>لغمان</option>
<option>لوگر</option>
<option>میدان وردک</option>
<option>پکتیا</option>
<option>پکتیکا</option>
<option>پنجشیر</option>
<option>پروان</option>
<option>سمنگان</option>
<option>سرپل</option>
<option>تخار</option>
<option>ارزگان</option>
<option>زابل</option>
<option>نورستان</option>
<option>نیمروز</option>
<option>فراه</option>
<option>کاپیسا</option>
<option>بادغیس</option>
</select>
<input id="price" placeholder="قیمت">


<input id="phone" placeholder="شماره تماس">


<textarea id="desc" placeholder="توضیحات"></textarea>


<label>عکس کالا</label>

<input type="file" id="photo" accept="image/*">



<button onclick="saveAd()">ثبت آگهی</button>


<button onclick="goHome()">بازگشت</button>


</div>




<div id="loginPage" class="container">


<h2>👤 ثبت نام</h2>


<input id="userName" placeholder="نام شما">


<input id="userPhone" placeholder="شماره تماس">


<button onclick="saveUser()">ثبت حساب</button>


<button onclick="closeLogin()">بازگشت</button>


</div>

<div id="detailPage" class="container" style="display:none;">

<h2>جزئیات آگهی</h2>

<div id="detail"></div>

<button onclick="goHome()">بازگشت</button>

</div>


<script>let savedUser=localStorage.getItem("larkUser");

if(savedUser){

let user=JSON.parse(savedUser);

document.getElementById("userShow").innerHTML="خوش آمدید "+user.name;

}


let allAds=[];
let ads=document.getElementById("ads");
  let homePage=document.getElementById("homePage");
let postPage=document.getElementById("postPage");
let loginPage=document.getElementById("loginPage");
let detailPage=document.getElementById("detailPage");

let detail=document.getElementById("detail");
let search=document.getElementById("search");
let savedAds=localStorage.getItem("larkAds");

if(savedAds){

allAds=JSON.parse(savedAds);

showAds();

}


function openPost(){

homePage.style.display="none";

postPage.style.display="block";

}



function goHome(){

homePage.style.display="block";

postPage.style.display="none";

loginPage.style.display="none";

detailPage.style.display="none";

showAds();

}



function saveAd(){

let name=document.getElementById("name").value;
let category=document.getElementById("category").value;
  console.log("دسته انتخاب شده:", category);
let price=document.getElementById("price").value;
let province=document.getElementById("province").value;
let photo=document.getElementById("photo").files[0];

let seller="مهمان";

let savedUser=localStorage.getItem("larkUser");

if(savedUser){

let user=JSON.parse(savedUser);

seller=user.name;

}

let phone=document.getElementById("phone").value;


if(photo){

let reader=new FileReader();

reader.onload=function(){


let ad={

name:name,
price:price,
photo:reader.result,
seller:seller,
phone:phone,
category:category,
province:province

};

allAds.push(ad);
alert("آگهی ذخیره شد");
localStorage.setItem("larkAds", JSON.stringify(allAds));

showAds();

goHome();

};

reader.readAsDataURL(photo);


}else{

let ad={

name:name,
price:price,
photo:"",
seller:seller,
phone:phone,
category:category,
province:province

};

allAds.push(ad);
alert("آگهی ذخیره شد");
localStorage.setItem("larkAds", JSON.stringify(allAds));

showAds();

goHome();

}

}



function showAds(){


ads.innerHTML="";
console.log(allAds);

allAds.forEach(ad=>{


ads.innerHTML+=`

<div class="card">

${ad.photo ? `<img src="${ad.photo}">`:""}

<h3 onclick="openAd(${allAds.indexOf(ad)})">${ad.name}</h3>

<p>💰 قیمت: ${ad.price} افغانی</p>
<p>👤 فروشنده: ${ad.seller}</p>
<p>📍 ولایت: ${ad.province}</p>
<p>📞 تماس: ${ad.phone}</p>
</div>


`;


});


}




function searchAds(){


let text=search.value;


ads.innerHTML="";


allAds.filter(ad=>ad.name.includes(text))

.forEach(ad=>{


ads.innerHTML+=`

<div class="card">

<h3 onclick="openAd(${allAds.indexOf(ad)})">${ad.name}</h3>

<p>💰 ${ad.price} افغانی</p>

</div>

`;


});


}




function openLogin(){

homePage.style.display="none";

loginPage.style.display="block";

}



function closeLogin(){

loginPage.style.display="none";

homePage.style.display="block";

}



function saveUser(){

let name=document.getElementById("userName").value;
let phone=document.getElementById("userPhone").value;

let user={
name:name,
phone:phone
};

localStorage.setItem("larkUser", JSON.stringify(user));

alert("ثبت نام موفق شد "+name);

goHome();

}



function showCategory(cat){

homePage.style.display="block";
postPage.style.display="none";
loginPage.style.display="none";
detailPage.style.display="none";

ads.innerHTML="";

for(let i=0;i<allAds.length;i++){

if(allAds[i].category===cat){

ads.innerHTML+=`

<div class="card">

${allAds[i].photo ? `<img src="${allAds[i].photo}">` : ""}

<h3 onclick="openAd(${i})">${allAds[i].name}</h3>

<p>💰 قیمت: ${allAds[i].price} افغانی</p>

<p>📂 دسته: ${allAds[i].category}</p>

<p>👤 فروشنده: ${allAds[i].seller}</p>
<p>📍 ولایت: ${allAds[i].province}</p>
<p>📞 تماس: ${allAds[i].phone}</p>

</div>

`;

}

}

if(ads.innerHTML===""){

ads.innerHTML="<div class='card'><h3>هیچ آگهی در این دسته وجود ندارد.</h3></div>";

}

}
function openAd(index){

let ad=allAds[index];

homePage.style.display="none";

detailPage.style.display="block";

detail.innerHTML=`

<div class="card">

${ad.photo ? `<img src="${ad.photo}">`:""}

<h2>${ad.name}</h2>

<p>💰 قیمت: ${ad.price} افغانی</p>

<p>📂 دسته: ${ad.category}</p>

<p>👤 فروشنده: ${ad.seller}</p>
<p>📍 ولایت: ${ad.province}</p>
<p>📞 تماس: ${ad.phone}</p>

<button onclick="callSeller('${ad.phone}')">
📞 تماس با فروشنده
</button>

</div>

`;

}

function callSeller(phone){


window.location.href="tel:"+phone;

}
</script>


</body>

</html>