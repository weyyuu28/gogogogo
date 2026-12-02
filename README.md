# gogogogo


<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>安心購物商城</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Microsoft JhengHei", sans-serif;
  background: #f3f7ff;
  color: #203454;
}

header {
  background: white;
  padding: 20px 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
  box-shadow: 0 2px 10px #dce6f5;
}

.logo {
  color: #246bc4;
  font-size: 25px;
  font-weight: bold;
}

header input {
  width: 250px;
  padding: 12px;
  border: 1px solid #cbdcf5;
  border-radius: 25px;
}

.banner {
  margin: 25px auto;
  width: 90%;
  padding: 35px;
  border-radius: 18px;
  background: linear-gradient(120deg, #d9edff, #e8e6ff);
}

.banner h1 {
  color: #205a9c;
  font-size: 32px;
}

.banner p {
  font-size: 17px;
}

.container {
  width: 90%;
  margin: auto;
}

.filter {
  background: white;
  padding: 22px;
  border-radius: 15px;
  margin-bottom: 25px;
  box-shadow: 0 3px 12px #dce6f5;
}

.filter h2 {
  margin-top: 0;
}

select, button {
  padding: 12px;
  border-radius: 9px;
  border: 1px solid #cbdcf5;
  font-size: 15px;
}

select {
  margin: 5px;
  min-width: 160px;
  background: white;
}

button {
  background: #2875d1;
  color: white;
  border: none;
  cursor: pointer;
}

button:hover {
  background: #175aa9;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 20px;
}

.product {
  background: white;
  padding: 15px;
  border-radius: 15px;
  box-shadow: 0 3px 12px #dce6f5;
}

.product img {
  width: 100%;
  height: 165px;
  object-fit: cover;
  border-radius: 10px;
}

.product h3 {
  margin-bottom: 5px;
}

.price {
  color: #ed761b;
  font-size: 21px;
  font-weight: bold;
}

.origin {
  color: #26865d;
  font-size: 14px;
  margin: 10px 0;
}

.cart {
  background: white;
  margin: 35px 0;
  padding: 22px;
  border-radius: 15px;
  box-shadow: 0 3px 12px #dce6f5;
}

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  border-bottom: 1px solid #e5eaf2;
  padding: 12px 0;
}

.cart-item button {
  padding: 7px 11px;
}

.total {
  text-align: right;
  font-size: 23px;
  color: #ed761b;
  font-weight: bold;
}

footer {
  text-align: center;
  padding: 25px;
  background: #203f6b;
  color: white;
  margin-top: 40px;
}

@media (max-width: 600px) {
  header {
    flex-direction: column;
    align-items: stretch;
  }

  header input {
    width: 100%;
  }

  .banner h1 {
    font-size: 24px;
  }

  .cart-item {
    flex-wrap: wrap;
  }
}
</style>
</head>

<body>

<!-- 網站上方標題 -->
<header>
  <div class="logo">🛍️ 安心購物商城</div>
  <input id="searchInput"
         type="text"
         placeholder="搜尋商品名稱..."
         oninput="showProducts()">
  <div>🛒 購物車：<span id="cartCount">0</span> 件</div>
</header>

<!-- 網站介紹 -->
<section class="banner">
  <h1>🛡️ 安心購物・來源透明</h1>
  <p>選擇你信任的出貨地，買得更放心！</p>
  <p>商品出貨資訊清楚呈現，讓購物更安心。</p>
</section>

<main class="container">

  <!-- 縣市及行政區篩選 -->
  <section class="filter">
    <h2>📍 選擇商品出貨地</h2>

    <label for="citySelect">縣市：</label>
    <select id="citySelect" onchange="updateDistricts()">
      <option value="">全部縣市</option>
    </select>

    <label for="districtSelect">區域：</label>
    <select id="districtSelect" onchange="showProducts()">
      <option value="">全部區域</option>
    </select>

    <button onclick="resetFilter()">清除篩選</button>

    <p id="filterText">目前顯示：全部商品</p>
  </section>

  <!-- 商品列表 -->
  <h2>🔥 熱門商品</h2>
  <section class="products" id="productList"></section>

  <!-- 購物車 -->
  <section class="cart" id="shoppingCart">
    <h2>🛒 我的購物車</h2>
    <div id="cartList">目前購物車是空的。</div>
    <p class="total" id="totalPrice">總金額：$0</p>
    <button onclick="checkout()">前往結帳</button>
  </section>

</main>

<footer>
  安心購物商城 © 2026｜透明來源・安心選購
</footer>

<script>

// ====================================
// 1. 台灣 22 個縣市及行政區資料
// ====================================

const taiwanAreas = {
  "臺北市": "中正區,大同區,中山區,松山區,大安區,萬華區,信義區,士林區,北投區,內湖區,南港區,文山區",

  "新北市": "板橋區,三重區,中和區,永和區,新莊區,新店區,土城區,蘆洲區,樹林區,汐止區,鶯歌區,三峽區,淡水區,瑞芳區,五股區,泰山區,林口區,八里區,金山區,萬里區,三芝區,石門區,雙溪區,貢寮區,平溪區,石碇區,深坑區,坪林區,烏來區",

  "桃園市": "桃園區,中壢區,大溪區,楊梅區,蘆竹區,大園區,龜山區,八德區,龍潭區,平鎮區,新屋區,觀音區,復興區",

  "臺中市": "中區,東區,南區,西區,北區,西屯區,南屯區,北屯區,豐原區,東勢區,大甲區,清水區,沙鹿區,梧棲區,后里區,神岡區,潭子區,大雅區,新社區,石岡區,外埔區,大安區,烏日區,大肚區,龍井區,霧峰區,太平區,大里區,和平區",

  "臺南市": "中西區,東區,南區,北區,安平區,安南區,永康區,歸仁區,新化區,左鎮區,玉井區,楠西區,南化區,仁德區,關廟區,龍崎區,官田區,麻豆區,佳里區,西港區,七股區,將軍區,學甲區,北門區,新營區,後壁區,白河區,東山區,六甲區,下營區,柳營區,鹽水區,善化區,大內區,山上區,新市區,安定區",

  "高雄市": "新興區,前金區,苓雅區,鹽埕區,鼓山區,旗津區,前鎮區,三民區,楠梓區,小港區,左營區,仁武區,大社區,岡山區,路竹區,阿蓮區,田寮區,燕巢區,橋頭區,梓官區,彌陀區,永安區,湖內區,鳳山區,大寮區,林園區,鳥松區,大樹區,旗山區,美濃區,六龜區,內門區,杉林區,甲仙區,桃源區,那瑪夏區,茂林區,茄萣區",

  "基隆市": "仁愛區,信義區,中正區,中山區,安樂區,暖暖區,七堵區",

  "新竹市": "東區,北區,香山區",

  "嘉義市": "東區,西區",

  "新竹縣": "竹北市,竹東鎮,新埔鎮,關西鎮,湖口鄉,新豐鄉,芎林鄉,橫山鄉,北埔鄉,寶山鄉,峨眉鄉,尖石鄉,五峰鄉",

  "苗栗縣": "苗栗市,苑裡鎮,通霄鎮,竹南鎮,頭份市,後龍鎮,卓蘭鎮,大湖鄉,公館鄉,銅鑼鄉,南庄鄉,頭屋鄉,三義鄉,西湖鄉,造橋鄉,三灣鄉,獅潭鄉,泰安鄉",

  "彰化縣": "彰化市,員林市,和美鎮,鹿港鎮,溪湖鎮,二林鎮,田中鎮,北斗鎮,花壇鄉,芬園鄉,大村鄉,永靖鄉,伸港鄉,線西鄉,福興鄉,秀水鄉,埔心鄉,埔鹽鄉,大城鄉,芳苑鄉,竹塘鄉,社頭鄉,二水鄉,田尾鄉,埤頭鄉,溪州鄉",

  "南投縣": "南投市,埔里鎮,草屯鎮,竹山鎮,集集鎮,名間鄉,鹿谷鄉,中寮鄉,魚池鄉,國姓鄉,水里鄉,信義鄉,仁愛鄉",

  "雲林縣": "斗六市,斗南鎮,虎尾鎮,西螺鎮,土庫鎮,北港鎮,古坑鄉,大埤鄉,莿桐鄉,林內鄉,二崙鄉,崙背鄉,麥寮鄉,東勢鄉,褒忠鄉,臺西鄉,元長鄉,四湖鄉,口湖鄉,水林鄉",

  "嘉義縣": "太保市,朴子市,布袋鎮,大林鎮,民雄鄉,溪口鄉,新港鄉,六腳鄉,東石鄉,義竹鄉,鹿草鄉,水上鄉,中埔鄉,竹崎鄉,梅山鄉,番路鄉,大埔鄉,阿里山鄉",

  "屏東縣": "屏東市,潮州鎮,東港鎮,恆春鎮,萬丹鄉,長治鄉,麟洛鄉,九如鄉,里港鄉,鹽埔鄉,高樹鄉,萬巒鄉,內埔鄉,竹田鄉,新埤鄉,枋寮鄉,新園鄉,崁頂鄉,林邊鄉,南州鄉,佳冬鄉,琉球鄉,車城鄉,滿州鄉,枋山鄉,三地門鄉,霧臺鄉,瑪家鄉,泰武鄉,來義鄉,春日鄉,獅子鄉,牡丹鄉",

  "宜蘭縣": "宜蘭市,羅東鎮,蘇澳鎮,頭城鎮,礁溪鄉,壯圍鄉,員山鄉,冬山鄉,五結鄉,三星鄉,大同鄉,南澳鄉",

  "花蓮縣": "花蓮市,鳳林鎮,玉里鎮,新城鄉,吉安鄉,壽豐鄉,光復鄉,豐濱鄉,瑞穗鄉,富里鄉,秀林鄉,萬榮鄉,卓溪鄉",

  "臺東縣": "臺東市,成功鎮,關山鎮,長濱鄉,池上鄉,東河鄉,鹿野鄉,卑南鄉,大武鄉,綠島鄉,太麻里鄉,海端鄉,延平鄉,金峰鄉,達仁鄉,蘭嶼鄉",

  "澎湖縣": "馬公市,湖西鄉,白沙鄉,西嶼鄉,望安鄉,七美鄉",

  "金門縣": "金城鎮,金湖鎮,金沙鎮,金寧鄉,烈嶼鄉,烏坵鄉",

  "連江縣": "南竿鄉,北竿鄉,莒光鄉,東引鄉"
};


// ====================================
// 2. 商品資料
// ====================================

// originCity 和 originDistrict 代表商品的出貨地。
// 新增商品時，記得填入這兩個欄位。

const products = [
  {
    id: 1,
    name: "藍牙無線耳機",
    price: 1990,
    originCity: "臺北市",
    originDistrict: "大安區",
    image: "https://placehold.co/400x300/e4efff/246bc4?text=Headphones"
  },
  {
    id: 2,
    name: "保濕化妝水組",
    price: 1280,
    originCity: "臺中市",
    originDistrict: "西屯區",
    image: "https://placehold.co/400x300/e4efff/246bc4?text=Skincare"
  },
  {
    id: 3,
    name: "可愛造型玩偶",
    price: 790,
    originCity: "高雄市",
    originDistrict: "左營區",
    image: "https://placehold.co/400x300/e4efff/246bc4?text=Toy"
  },
  {
    id: 4,
    name: "日本草莓餅乾禮盒",
    price: 499,
    originCity: "桃園市",
    originDistrict: "中壢區",
    image: "https://placehold.co/400x300/e4efff/246bc4?text=Cookies"
  },
  {
    id: 5,
    name: "帆布購物袋",
    price: 450,
    originCity: "新北市",
    originDistrict: "板橋區",
    image: "https://placehold.co/400x300/e4efff/246bc4?text=Bag"
  }
];


// ====================================
// 3. 購物車資料
// ====================================

let cart = [];


// ====================================
// 4. 載入縣市選單
// ====================================

function loadCities() {
  const citySelect = document.getElementById("citySelect");

  Object.keys(taiwanAreas).forEach(city => {
    const option = document.createElement("option");

    option.value = city;
    option.textContent = city;

    citySelect.appendChild(option);
  });
}


// ====================================
// 5. 根據縣市更新行政區選單
// ====================================

function updateDistricts() {
  const city = document.getElementById("citySelect").value;
  const districtSelect = document.getElementById("districtSelect");

  // 清除原本的行政區選項
  districtSelect.innerHTML =
    '<option value="">全部區域</option>';

  // 如果沒有選縣市，就顯示全部商品
  if (!city) {
    showProducts();
    return;
  }

  // 取得該縣市的行政區
  const districts = taiwanAreas[city].split(",");

  districts.forEach(district => {
    const option = document.createElement("option");

    option.value = district;
    option.textContent = district;

    districtSelect.appendChild(option);
  });

  showProducts();
}


// ====================================
// 6. 顯示及篩選商品
// ====================================

function showProducts() {
  const city = document.getElementById("citySelect").value;
  const district = document.getElementById("districtSelect").value;
  const keyword = document.getElementById("searchInput").value.trim();

  const productList = document.getElementById("productList");

  // 根據縣市、行政區及商品名稱篩選
  const filteredProducts = products.filter(product => {

    const matchCity =
      city === "" || product.originCity === city;

    const matchDistrict =
      district === "" || product.originDistrict === district;

    const matchName =
      product.name.includes(keyword);

    return matchCity && matchDistrict && matchName;
  });

  productList.innerHTML = "";

  // 沒有符合的商品
  if (filteredProducts.length === 0) {
    productList.innerHTML = "<p>找不到符合條件的商品。</p>";
  }

  // 逐一顯示商品
  filteredProducts.forEach(product => {
    productList.innerHTML += `
      <article class="product">
        <img src="${product.image}" alt="${product.name}">

        <h3>${product.name}</h3>

        <div class="price">
          $${product.price.toLocaleString()}
        </div>

        <div class="origin">
          📍 出貨地：${product.originCity}
          ${product.originDistrict}
        </div>

        <button onclick="addToCart(${product.id})">
          🛒 加入購物車
        </button>
      </article>
    `;
  });

  // 更新目前篩選狀態
  document.getElementById("filterText").textContent =
    "目前顯示：" +
    (city || "全部縣市") +
    " " +
    (district || "全部區域");
}


// ====================================
// 7. 清除篩選
// ====================================

function resetFilter() {
  document.getElementById("citySelect").value = "";
  document.getElementById("districtSelect").innerHTML =
    '<option value="">全部區域</option>';

  document.getElementById("searchInput").value = "";

  showProducts();
}


// ====================================
// 8. 加入購物車
// ====================================

function addToCart(id) {
  const product = products.find(item => item.id === id);

  const existingItem = cart.find(item => item.id === id);

  if (existingItem) {
    existingItem.quantity++;
  } else {
    cart.push({
      ...product,
      quantity: 1
    });
  }

  showCart();
}


// ====================================
// 9. 顯示購物車
// ====================================

function showCart() {
  const cartList = document.getElementById("cartList");

  let total = 0;
  let count = 0;

  cartList.innerHTML = "";

  if (cart.length === 0) {
    cartList.textContent = "目前購物車是空的。";
  }

  cart.forEach(item => {
    const subtotal = item.price * item.quantity;

    total += subtotal;
    count += item.quantity;

    cartList.innerHTML += `
      <div class="cart-item">
        <div>
          <strong>${item.name}</strong>
          <br>
          <small>
            出貨地：${item.originCity}${item.originDistrict}
          </small>
          <br>
          $${item.price.toLocaleString()} × ${item.quantity}
        </div>

        <div>
          <button onclick="changeQuantity(${item.id}, -1)">－</button>
          <button onclick="changeQuantity(${item.id}, 1)">＋</button>
          <button onclick="removeItem(${item.id})">刪除</button>
        </div>
      </div>
    `;
  });

  document.getElementById("totalPrice").textContent =
    "總金額：$" + total.toLocaleString();

  document.getElementById("cartCount").textContent = count;
}


// ====================================
// 10. 修改商品數量
// ====================================

function changeQuantity(id, amount) {
  const item = cart.find(item => item.id === id);

  if (!item) return;

  item.quantity += amount;

  // 數量不能小於 1
  if (item.quantity < 1) {
    item.quantity = 1;
  }

  showCart();
}


// ====================================
// 11. 刪除商品
// ====================================

function removeItem(id) {
  cart = cart.filter(item => item.id !== id);

  showCart();
}


// ====================================
// 12. 結帳
// ====================================

function checkout() {
  if (cart.length === 0) {
    alert("購物車目前沒有商品！");
    return;
  }

  alert("這是展示版結帳功能，尚未連接真實付款系統。");
}


// ====================================
// 13. 啟動網站
// ====================================

loadCities();
showProducts();
showCart();

</script>

</body>
</html>

