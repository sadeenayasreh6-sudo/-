/* ===== ألوان الموقع الأساسية ===== */
:root{
    --main:#ff914d; /* اللون البرتقالي الأساسي */
    --dark:#333; /* لون داكن للنصوص */
    --light:#f8f9fa; /* لون خلفية فاتح */
}

/* ===== تنسيق عام للصفحة ===== */
body{
    font-family: Arial, sans-serif; /* نوع الخط */
    background:var(--light); /* لون الخلفية */
}

/* ===== شريط التنقل ===== */
.navbar{
    background:var(--main) !important; /* لون الشريط */
}

/* ===== العناوين ===== */
h2{
    color:var(--main); /* لون العناوين */
    margin-bottom:20px; /* مسافة أسفل العنوان */
}

/* ===== البطاقات ===== */
.card{
    border:none; /* إزالة الحدود */
    border-radius:15px; /* حواف دائرية */
    box-shadow:0 4px 10px rgba(0,0,0,.1); /* ظل */
}

/* ===== الأزرار ===== */
.btn-main{
    background:var(--main);
    color:white;
}

/* ===== الفوتر ===== */
footer{
    background:#222;
    color:white;
    padding:15px;
    text-align:center;
}


// ===== دالة حساب السعر =====
function calculatePrice(){ // عند تغيير الخدمة أو الأيام

    let service = document.getElementById("service").value; // سعر الخدمة
    let days = document.getElementById("days").value || 1; // عدد الأيام

    let total = service * days; // حساب المجموع

    document.getElementById("price").innerText = total + " دينار"; // عرض السعر
}


// ===== حفظ الحجز =====
function saveBooking(){ // عند الضغط على إرسال

    event.preventDefault(); // منع إعادة تحميل الصفحة

    let name = document.getElementById("name").value; // اسم العميل
    let dog = document.getElementById("dog").value; // اسم الكلب
    let service = document.getElementById("service").selectedOptions[0].text; // نوع الخدمة
    let days = document.getElementById("days").value; // الأيام
    let price = document.getElementById("price").innerText; // السعر

    let booking = {name,dog,service,days,price}; // إنشاء كائن الحجز

    let bookings = JSON.parse(localStorage.getItem("bookings")) || []; // قراءة البيانات القديمة

    bookings.push(booking); // إضافة الجديد

    localStorage.setItem("bookings", JSON.stringify(bookings)); // حفظ البيانات

    alert("تم حفظ الحجز بنجاح ✅"); // رسالة نجاح
}



// ===== تسجيل دخول بسيط للإدارة =====
function login(){ // عند تسجيل الدخول

    event.preventDefault(); // منع التحديث

    let user = document.getElementById("user").value; // اسم المستخدم
    let pass = document.getElementById("pass").value; // كلمة المرور

    if(user==="admin" && pass==="1234"){ // بيانات افتراضية
        window.location="dashboard.html"; // الانتقال للوحة التحكم
    }else{
        alert("بيانات خاطئة ❌");
    }
}



// ===== عرض الحجوزات في لوحة التحكم =====
function loadBookings(){

    let table = document.getElementById("table");

    let bookings = JSON.parse(localStorage.getItem("bookings")) || [];

    bookings.forEach(b=>{
        table.innerHTML +=
        `<tr>
            <td>${b.name}</td>
            <td>${b.dog}</td>
            <td>${b.service}</td>
            <td>${b.days}</td>
            <td>${b.price}</td>
        </tr>`;
    });
}


<!-- صفحة الرئيسية -->
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8"> <!-- ترميز عربي -->
    <title>Dog Care</title>

    <!-- Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

    <!-- ملف التنسيق -->
    <link rel="stylesheet" href="style.css">
</head>

<body>

<!-- شريط التنقل -->
<nav class="navbar navbar-dark navbar-expand-lg">
    <div class="container">
        <a class="navbar-brand text-white">🐶 Dog Care</a>

        <div>
            <a href="index.html" class="text-white mx-2">الرئيسية</a>
            <a href="booking.html" class="text-white mx-2">الحجز</a>
            <a href="login.html" class="text-white mx-2">الإدارة</a>
        </div>
    </div>
</nav>


<!-- قسم ترحيبي -->
<section class="text-center p-5">
    <h2>أفضل مركز لرعاية الكلاب</h2>
    <p>راحة وأمان لحيوانك الأليف</p>
    <a href="booking.html" class="btn btn-main">احجز الآن</a>
</section>


<!-- خدمات -->
<div class="container mb-5">
    <div class="row text-center">

        <div class="col-md-4">
            <div class="card p-3">
                <h5>استحمام</h5>
                <p>تنظيف كامل وتعقيم</p>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card p-3">
                <h5>قص شعر</h5>
                <p>مظهر جميل لكلبك</p>
            </div>
        </div>

        <div class="col-md-4">
            <div class="card p-3">
                <h5>إقامة يومية</h5>
                <p>رعاية طوال اليوم</p>
            </div>
        </div>

    </div>
</div>

<footer>© Dog Care Center</footer>

</body>
</html>


<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
<script src="script.js"></script>
<title>الحجز</title>
</head>

<body>

<h2 class="text-center mt-4">حجز موعد</h2>

<form class="container" onsubmit="saveBooking()">

<input id="name" placeholder="اسمك" required class="form-control mb-2">

<input id="dog" placeholder="اسم الكلب" required class="form-control mb-2">

<select id="service" onchange="calculatePrice()" class="form-control mb-2">
<option value="10">استحمام 10</option>
<option value="15">قص شعر 15</option>
<option value="20">إقامة 20</option>
</select>

<input id="days" type="number" value="1" onchange="calculatePrice()" class="form-control mb-2">

<h4 id="price">0 دينار</h4>

<button class="btn btn-main">إرسال</button>

</form>

</body>
</html>


<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<link rel="stylesheet" href="style.css">
<script src="script.js"></script>
<title>تسجيل الدخول</title>
</head>

<body>

<form class="container mt-5" onsubmit="login()">

<input id="user" placeholder="اسم المستخدم" class="form-control mb-2">

<input id="pass" type="password" placeholder="كلمة المرور" class="form-control mb-2">

<button class="btn btn-main">دخول</button>

</form>

</body>
</html>


<!DOCTYPE html>
<html lang="ar" dir="rtl" onload="loadBookings()">
<head>
<link rel="stylesheet" href="style.css">
<script src="script.js"></script>
<title>لوحة التحكم</title>
</head>

<body>

<h2 class="text-center mt-3">لوحة الحجوزات</h2>

<table class="table container">
<thead>
<tr>
<th>الاسم</th>
<th>الكلب</th>
<th>الخدمة</th>
<th>الأيام</th>
<th>السعر</th>
</tr>
</thead>

<tbody id="table"></tbody>

</table>

</body>
</html>
















