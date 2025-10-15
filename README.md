<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>متجر الملابس StyleShop</title>
  <style>
    body {
      font-family: "Tahoma", sans-serif;
      background-color: #fafafa;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #222;
      color: white;
      text-align: center;
      padding: 20px;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .product {
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      padding: 10px;
      text-align: center;
    }
    .product img {
      width: 100%;
      border-radius: 10px;
    }
    .price {
      color: #e63946;
      font-weight: bold;
    }
    .btn {
      background-color: #2a9d8f;
      color: white;
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
    }
    footer {
      text-align: center;
      background: #222;
      color: white;
      padding: 15px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

<header>
  <h1>متجر StyleShop للملابس 👗</h1>
  <p>أفضل الملابس بأسعار مناسبة</p>
</header>

<div class="container">
  <div class="product">
    <img src="https://i.imgur.com/J5LVHEL.jpg" alt="فستان">
    <h3>فستان صيفي</h3>
    <p class="price">2490 ₽</p>
    <button class="btn">اطلب الآن</button>
  </div>

  <div class="product">
    <img src="https://i.imgur.com/NH1t3nY.jpg" alt="قميص">
    <h3>قميص أبيض</h3>
    <p class="price">990 ₽</p>
    <button class="btn">اطلب الآن</button>
  </div>

  <div class="product">
    <img src="https://i.imgur.com/bzqU1FJ.jpg" alt="جاكيت">
    <h3>جاكيت خريفي</h3>
    <p class="price">5490 ₽</p>
    <button class="btn">اطلب الآن</button>
  </div>
</div>

<footer>
  <p>© 2025 StyleShop | للتواصل: <a href="mailto:info@styleshop.ru" style="color:white;">info@styleshop.ru</a></p>
</footer>

</body>
</html>
