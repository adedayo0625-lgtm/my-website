<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Tesla Style Website</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
    }

    body {
      overflow-x: hidden;
    }

    header {
      position: fixed;
      width: 100%;
      padding: 20px;
      display: flex;
      justify-content: space-between;
      color: white;
      z-index: 10;
    }

    header h1 {
      font-size: 20px;
    }

    header nav a {
      margin: 0 10px;
      text-decoration: none;
      color: white;
    }

    section {
      height: 100vh;
      background-size: cover;
      background-position: center;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }

    .model1 {
      background-image: url('https://images.unsplash.com/photo-1511391034511-7c3e5f9f71b3');
    }

    .model2 {
      background-image: url('https://images.unsplash.com/photo-1503376780353-7e6692767b70');
    }

    h2 {
      font-size: 40px;
      color: white;
      margin-bottom: 10px;
    }

    p {
      color: white;
      margin-bottom: 20px;
    }

    .buttons button {
      padding: 10px 20px;
      margin: 5px;
      border: none;
      cursor: pointer;
    }

    .btn1 {
      background: black;
      color: white;
    }

    .btn2 {
      background: white;
      color: black;
    }
  </style>
</head>

<body>

<header>
  <h1>TESLA</h1>
  <nav>
    <a href="#">Model S</a>
    <a href="#">Model 3</a>
    <a href="#">Model X</a>
    <a href="#">Model Y</a>
  </nav>
</header>

<section class="model1">
  <h2>Model S</h2>
  <p>Order Online for Touchless Delivery</p>
  <div class="buttons">
    <button class="btn1">Custom Order</button>
    <button class="btn2">Existing Inventory</button>
  </div>
</section>

<section class="model2">
  <h2>Model 3</h2>
  <p>Order Online for Touchless Delivery</p>
  <div class="buttons">
    <button class="btn1">Custom Order</button>
    <button class="btn2">Existing Inventory</button>
  </div>
</section>

</body>
</html>
