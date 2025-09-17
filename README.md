# -<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>موقع عشيرة آل جناح | Al Janah Tribe</title>
<style>
  body {
    font-family: 'Cairo', sans-serif;
    margin: 0; padding: 0;
    background-color: #f9f9f9; color: #333;
  }
  header {
    background-color: #2c7a7b; color: white;
    padding: 20px; text-align: center;
  }
  nav a {
    color: white; margin: 0 10px; text-decoration: none; font-weight: bold;
  }
  nav a:hover { text-decoration: underline; }
  main { padding: 20px; }
  h1, h2 { color: #2c7a7b; }
  footer {
    background-color: #2c7a7b; color: white;
    text-align: center; padding: 10px; margin-top: 20px;
  }
  .lang-switch {
    margin-top: 10px;
    cursor: pointer;
    font-weight: bold;
    display: inline-block;
    background: #fff;
    color: #2c7a7b;
    padding: 5px 10px;
    border-radius: 5px;
  }
  /* تصميم متجاوب */
  @media (max-width: 600px) {
    nav a { display: block; margin: 5px 0; }
  }
</style>
<script>
  function switchLang(lang) {
    document.querySelectorAll(".lang").forEach(el => {
      el.style.display = (el.classList.contains(lang)) ? "block" : "none";
    });
  }
</script>
</head>
<body onload="switchLang('ar')">

<header>
  <h1 class="lang ar">🌿 عشيرة آل جناح</h1>
  <h1 class="lang en">🌿 Al Janah Tribe</h1>
  <nav>
    <a href="#" onclick="switchLang('ar')">العربية</a>
    <a href="#" onclick="switchLang('en')">English</a>
  </nav>
</header>

<main>
  <!-- الصفحة الرئيسية -->
  <section class="lang ar">
    <h2>نبذة عن العشيرة</h2>
    <p>عشيرة آل جناح من أشهر العشائر العربية في العراق، لها تاريخ طويل وعريق، وتتفرع إلى عدة فروع في مناطق متعددة.</p>
    <h2>الأخبار</h2>
    <ul>
      <li>احتفال العشيرة السنوي</li>
      <li>مشاركة أبناء العشيرة في المناسبات الوطنية</li>
      <li>مشاريع خيرية قادمة</li>
    </ul>
    <h2>شخصيات بارزة</h2>
    <p>من بين أبناء العشيرة عدد من الشيوخ، الوجهاء، وأصحاب الكلمة المؤثرة في المجتمع.</p>
    <h2>اتصل بنا</h2>
    <p>يمكنكم التواصل معنا عبر البريد الإلكتروني: <a href="mailto:info@aljanah.com">info@aljanah.com</a></p>
  </section>

  <section class="lang en">
    <h2>About the Tribe</h2>
    <p>The Al Janah Tribe is one of the most famous Arab tribes in Iraq, with a long and rich history, and several branches across different regions.</p>
    <h2>News</h2>
    <ul>
      <li>Annual Tribal Celebration</li>
      <li>Members participating in national events</li>
      <li>Upcoming charity projects</li>
    </ul>
    <h2>Notable Members</h2>
    <p>The tribe includes respected sheikhs, leaders, and influential figures in society.</p>
    <h2>Contact Us</h2>
    <p>You can reach us via email: <a href="mailto:info@aljanah.com">info@aljanah.com</a></p>
  </section>
</main>

<footer>
  <p class="lang ar">© 2025 عشيرة آل جناح</p>
  <p class="lang en">© 2025 Al Janah Tribe</p>
</footer>

</body>
</html>
