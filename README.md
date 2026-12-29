
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QuickBuy - Shop, Bid & Sell</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
  body{background:#f7f7f7;color:#191919}
  a{color:#3665f3;text-decoration:none}
  .topbar{background:#fff;border-bottom:1px solid #ddd;font-size:13px}
  .topbar-inner{max-width:1280px;margin:auto;display:flex;justify-content:space-between;padding:8px 16px}
  .topbar-inner span{margin-right:16px}
  header{background:#fff;position:sticky;top:0;z-index:10;border-bottom:1px solid #ddd}
  .header-inner{max-width:1280px;margin:auto;display:flex;align-items:center;gap:20px;padding:14px 16px;flex-wrap:wrap}
  .logo{font-size:32px;font-weight:800;letter-spacing:-1px}
  .logo b:nth-child(1){color:#e53238}.logo b:nth-child(2){color:#0064d2}
  .logo b:nth-child(3){color:#f5af02}.logo b:nth-child(4){color:#86b817}
  .search{flex:1;display:flex;height:44px;min-width:260px}
  .search input{flex:1;border:2px solid #191919;border-right:0;border-radius:20px 0 0 20px;padding:0 16px;font-size:15px;outline:none}
  .search select{border:2px solid #191919;border-left:1px solid #ddd;padding:0 10px;background:#fff}
  .search button{background:#3665f3;color:#fff;border:0;border-radius:0 20px 20px 0;padding:0 28px;font-size:15px;cursor:pointer}
  .sell-btn{background:#fff;border:1px solid #191919;border-radius:20px;padding:9px 18px;font-weight:600;cursor:pointer}
  .cats{background:#fff;border-bottom:1px solid #ddd;overflow-x:auto;white-space:nowrap}
  .cats-inner{max-width:1280px;margin:auto;display:flex;gap:22px;padding:10px 16px;font-size:13px}
  .cats-inner a{color:#191919}
  .cats-inner a:hover{text-decoration:underline}
  .hero{max-width:1280px;margin:16px auto;padding:0 16px;display:grid;grid-template-columns:2fr 1fr;gap:16px}
  .hero-main{background:#3665f3;color:#fff;border-radius:12px;padding:32px;display:flex;flex-direction:column;justify-content:center;min-height:260px}
  .hero-main h1{font-size:38px;line-height:1.1;margin-bottom:12px}
  .hero-main p{font-size:16px;opacity:.9;margin-bottom:18px}
  .hero-main button{background:#fff;border:0;border-radius:20px;padding:11px 22px;font-weight:700;cursor:pointer;width:fit-content}
  .hero-side{background:#fff;border-radius:12px;padding:20px;border:1px solid #eee}
  .hero-side h3{margin-bottom:12px}
  .deal{border:1px solid #eee;border-radius:10px;padding:12px;margin-bottom:10px;display:flex;gap:12px;align-items:center}
  .deal img{width:60px;height:60px;object-fit:cover;border-radius:8px;background:#eee}
  .section{max-width:1280px;margin:20px auto;padding:0 16px}
  .section-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
  .section-head h2{font-size:22px}
  .grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
  .card{background:#fff;border-radius:12px;overflow:hidden;border:1px solid #eee;cursor:pointer}
  .card:hover{box-shadow:0 6px 20px rgba(0,0,0,.08)}
  .card img{width:100%;height:180px;object-fit:cover;background:#f0f0f0}
  .card-body{padding:12px}
  .card-body h4{font-size:14px;font-weight:400;line-height:1.4;min-height:40px}
  .price{font-size:18px;font-weight:800;margin:6px 0 2px}
  .old{font-size:13px;color:#707070;text-decoration:line-through}
  .meta{font-size:12px;color:#707070}
  .bid{color:#e53238;font-size:12px;font-weight:700}
  .btns{display:flex;gap:8px;margin-top:10px}
  .btns button{flex:1;border-radius:20px;padding:8px;border:1px solid #3665f3;cursor:pointer;font-weight:600}
  .buy{background:#3665f3;color:#fff}
  .bid-btn{background:#fff;color:#3665f3}
  .cat-grid{display:grid;grid-template-columns:repeat(6,1fr);gap:14px}
  .cat-item{background:#fff;border:1px solid #eee;border-radius:12px;padding:16px;text-align:center}
  .cat-item div{font-size:32px;margin-bottom:8px}
  footer{background:#fff;margin-top:30px;border-top:1px solid #ddd}
  .footer-inner{max-width:1280px;margin:auto;padding:24px 16px;display:grid;grid-template-columns:repeat(4,1fr);gap:20px;font-size:13px;color:#555}
  .footer-inner h4{color:#191919;margin-bottom:10px}
  @media(max-width:900px){.hero{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr)}.cat-grid{grid-template-columns:repeat(3,1fr)}.footer-inner{grid-template-columns:repeat(2,1fr)}.search select{display:none}}
</style>
</head>
<body>

<div class="topbar"><div class="topbar-inner">
  <div><span>Hi! <a href="#">Sign in</a> or <a href="#">register</a></span><span>Daily Deals</span><span>Help & Contact</span></div>
  <div><span>Sell</span><span>Watchlist ▾</span><span>My QuickBuy ▾</span><span>🔔</span><span>🛒</span></div>
</div></div>

<header><div class="header-inner">
  <div class="logo"><b>Q</b><b>u</b><b>i</b><b>c</b><b>k</b><b>B</b><b>u</b><b>y</b></div>
  <div class="search">
    <input placeholder="Search for anything">
    <select><option>All Categories</option><option>Electronics</option><option>Fashion</option><option>Home & Garden</option></select>
    <button>Search</button>
  </div>
  <button class="sell-btn">Sell Now</button>
</div></header>

<nav class="cats"><div class="cats-inner">
  <a href="#">Motors</a><a href="#">Fashion</a><a href="#">Electronics</a><a href="#">Collectibles</a><a href="#">Home & Garden</a><a href="#">Refurbished</a><a href="#">Toys</a><a href="#">Sporting Goods</a><a href="#">Jewellery</a><a href="#">Health & Beauty</a>
</div></nav>

<div class="hero">
  <div class="hero-main">
    <p style="font-size:13px;letter-spacing:1px">UP TO 50% OFF • ENDS SOON</p>
    <h1>Tech Refresh.<br>Big Savings.</h1>
    <p>Refurbished phones, laptops & audio from top sellers.</p>
    <button>Shop Tech Deals →</button>
  </div>
  <div class="hero-side">
    <h3>Trending Now</h3>
    <div class="deal"><img src="https://via.placeholder.com/60"><div><b>iPhone 13 128GB</b><br><span style="color:#e53238;font-weight:700">K2,450</span> • 12 bids</div></div>
    <div class="deal"><img src="https://via.placeholder.com/60"><div><b>Nike Air Force 1</b><br><span style="color:#e53238;font-weight:700">K385</span> • Buy It Now</div></div>
    <div class="deal"><img src="https://via.placeholder.com/60"><div><b>PS5 Slim Console</b><br><span style="color:#e53238;font-weight:700">K1,899</span> • 8 bids</div></div>
  </div>
</div>

<div class="section">
  <div class="section-head"><h2>Explore Popular Categories</h2><a href="#">See all →</a></div>
  <div class="cat-grid">
    <div class="cat-item"><div>📱</div>Phones</div>
    <div class="cat-item"><div>💻</div>Laptops</div>
    <div class="cat-item"><div>👟</div>Sneakers</div>
    <div class="cat-item"><div>⌚</div>Watches</div>
    <div class="cat-item"><div>🎮</div>Gaming</div>
    <div class="cat-item"><div>🏠</div>Home</div>
  </div>
</div>

<div class="section">
  <div class="section-head"><h2>Today's Deals - Just For You</h2><a href="#">See all →</a></div>
  <div class="grid">
    <div class="card"><img src="https://via.placeholder.com/400x300"><div class="card-body"><h4>Samsung Galaxy S22 5G 256GB - Unlocked - Very Good</h4><div class="price">K1,850.00</div><div class="old">K2,400.00</div><div class="meta">+ K45 shipping • 98.5% positive</div><div class="btns"><button class="buy">Buy It Now</button><button class="bid-btn">Add to Cart</button></div></div></div>
    <div class="card"><img src="https://via.placeholder.com/400x300"><div class="card-body"><h4>Apple MacBook Air M1 13" 8GB 256GB - Refurbished</h4><div class="price">K2,950.00</div><div class="bid">🔥 14 bids • 2d left</div><div class="meta">Free shipping • Top Rated Seller</div><div class="btns"><button class="buy">Place Bid</button><button class="bid-btn">Watch</button></div></div></div>
    <div class="card"><img src="https://via.placeholder.com/400x300"><div class="card-body"><h4>Sony WH-1000XM4 Wireless Noise Cancelling Headphones</h4><div class="price">K899.00</div><div class="old">K1,199.00</div><div class="meta">+ K25 shipping • 99.1% positive</div><div class="btns"><button class="buy">Buy It Now</button><button class="bid-btn">Add to Cart</button></div></div></div>
    <div class="card"><img src="https://via.placeholder.com/400x300"><div class="card-body"><h4>Jordan 1 Retro High OG - Size 10 - Brand New</h4><div class="price">K720.00</div><div class="bid">🔥 9 bids • 5h left</div><div class="meta">Free shipping • Authenticity Guarantee</div><div class="btns"><button class="buy">Place Bid</button><button class="bid-btn">Watch</button></div></div></div>
  </div>
</div>

<footer><div class="footer-inner">
  <div><h4>Buy</h4><p>Registration<br>Money Back Guarantee<br>Bidding & Buying Help</p></div>
  <div><h4>Sell</h4><p>Start Selling<br>Learn to Sell<br>Seller Centre</p></div>
  <div><h4>About QuickBuy</h4><p>Company Info<br>News<br>Careers</p></div>
  <div><h4>Help</h4><p>Help & Contact<br>Resolution Centre<br>Trust & Safety</p></div>
</div></footer>

</body>
</html>
