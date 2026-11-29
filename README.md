# gogogogo

<!DOCTYPE html>
<html lang="zh-TW">

<head>
    <!-- 設定網頁使用繁體中文 -->
    <meta charset="UTF-8">

    <!-- 讓網站能夠適應手機、平板及電腦 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- 瀏覽器分頁顯示的名稱 -->
    <title>Origin Mall｜安心購物商城</title>


    <!-- ========================= -->
    <!-- CSS：負責網站外觀及排版 -->
    <!-- ========================= -->

    <style>

        /* 所有元素都使用相同的尺寸計算方式 */
        * {
            box-sizing: border-box;
        }

        /* 設定整個網頁的基本外觀 */
        body {
            margin: 0;
            font-family: Arial, "Microsoft JhengHei", sans-serif;
            background: #f5f8fc;
            color: #333;
        }

        /* ===== 網站最上方標題區 ===== */

        header {
            background: white;
            padding: 20px 8%;

            /* 讓 LOGO 和購物車左右排列 */
            display: flex;

            /* 將兩者分別放在左右兩側 */
            justify-content: space-between;

            /* 垂直方向置中 */
            align-items: center;

            box-shadow: 0 2px 8px #ddd;
        }

        /* 網站 LOGO 的樣式 */
        .logo {
            font-size: 25px;
            font-weight: bold;
            color: #3184c7;
        }

        /* 購物車按鈕的樣式 */
        .cart-button {
            background: #3184c7;
            color: white;
            border: none;
            padding: 10px 18px;
            border-radius: 8px;

            /* 滑鼠移上去時變成手指 */
            cursor: pointer;
        }


        /* ===== 首頁介紹區 ===== */

        .banner {
            margin: 30px auto;
            width: 84%;
            padding: 45px 30px;
            background: #e3f2ff;
            border-radius: 15px;
            text-align: center;
        }

        /* 首頁標題顏色 */
        .banner h1 {
            color: #276da8;
        }


        /* ===== 商品搜尋及出貨地篩選區 ===== */

        .filter {
            width: 84%;
            margin: 25px auto;

            /* 搜尋框和下拉選單並排 */
            display: flex;

            /* 設定兩個元素之間的距離 */
            gap: 12px;

            /* 空間不足時自動換行 */
            flex-wrap: wrap;
        }

        /* 搜尋框與下拉選單的共同樣式 */
        input, select {
            padding: 12px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 15px;
        }

        /* 搜尋框會自動延伸 */
        input {
            flex: 1;
            min-width: 180px;
        }


        /* ===== 商品展示區 ===== */

        .container {
            width: 84%;
            margin: auto;
        }

        /* 商品排列方式 */
        .products {
            display: grid;

            /* 每個商品卡片至少 220px */
            /* 空間不足時自動換行 */
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));

            gap: 22px;
            margin-top: 20px;
        }

        /* 每一個商品卡片 */
        .product {
            background: white;
            padding: 18px;
            border-radius: 12px;
            box-shadow: 0 2px 8px #ddd;
        }

        /* 商品圖片 */
        .product img {
            width: 100%;
            height: 170px;

            /* 圖片自動填滿指定範圍 */
            object-fit: cover;

            border-radius: 8px;
        }

        /* 商品價格 */
        .price {
            color: #e47754;
            font-size: 21px;
            font-weight: bold;
        }

        /* 商品出貨地標籤 */
        .origin {
            background: #e9f3ff;
            color: #276da8;
            padding: 6px;
            border-radius: 5px;
            font-size: 13px;
            margin: 8px 0;
        }

        /* 商品來源提醒文字 */
        .warning {
            color: #a66b16;
            font-size: 12px;
            margin: 8px 0;
        }

        /* 加入購物車按鈕 */
        .add-button {
            width: 100%;
            padding: 11px;
            background: #3184c7;
            color: white;
            border: none;
            border-radius: 7px;
            cursor: pointer;
        }

        /* 滑鼠移到按鈕上時降低透明度 */
        button:hover {
            opacity: 0.85;
        }


        /* ===== 購物車區域 ===== */

        .cart-section {
            width: 84%;
            margin: 40px auto;
            background: white;
            padding: 25px;
            border-radius: 12px;
        }

        /* 購物車中的單項商品 */
        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            padding: 15px 0;
            border-bottom: 1px solid #eee;
            flex-wrap: wrap;
        }

        /* 購物車內的按鈕 */
        .cart-item button {
            padding: 5px 10px;
            cursor: pointer;
        }

        /* 購物車總金額 */
        .total {
            text-align: right;
            font-size: 22px;
            color: #e47754;
            font-weight: bold;
            margin-top: 20px;
        }

        /* 結帳按鈕 */
        .checkout {
            background: #3184c7;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 8px;
            cursor: pointer;
            float: right;
        }


        /* ===== 網頁最下方 ===== */

        footer {
            text-align: center;
            padding: 25px;
            color: #888;
        }


        /* ===== 手機版排版 ===== */

        /* 當螢幕寬度小於 600px 時執行 */
        @media (max-width: 600px) {

            header {
                padding: 15px 5%;
            }

            .banner, .filter, .container,
            .cart-section {
                width: 92%;
            }

            .banner {
                padding: 25px 15px;
            }
        }

    </style>

</head>


<body>

    <!-- ========================= -->
    <!-- HTML：建立網頁內容 -->
    <!-- ========================= -->


    <!-- 網站最上方標題 -->
    <header>

        <!-- 網站名稱 -->
        <div class="logo">
            Origin Mall
        </div>

        <!-- 點擊後移動到購物車 -->
        <button class="cart-button"
            onclick="goToCart()">

            🛒 購物車

            <!-- 顯示購物車商品總數 -->
            <span id="cart-count">0</span>

        </button>

    </header>


    <!-- 首頁介紹 -->
    <section class="banner">

        <h1>安心購物，來源透明</h1>

        <p>清楚了解商品出貨地與商品產地</p>

        <p>讓每一次購物都更加安心！</p>

    </section>


    <!-- 商品搜尋及篩選 -->
    <div class="filter">

        <!-- 輸入文字時自動執行 showProducts() -->
        <input
            type="text"
            id="search"
            placeholder="搜尋商品名稱..."
            oninput="showProducts()">

        <!-- 選擇不同出貨地時重新顯示商品 -->
        <select
            id="origin-filter"
            onchange="showProducts()">

            <option value="全部">全部出貨地</option>
            <option value="台灣">台灣出貨</option>
            <option value="日本">日本出貨</option>
            <option value="韓國">韓國出貨</option>
            <option value="中國">中國出貨</option>

        </select>

    </div>


    <!-- 商品展示區 -->
    <main class="container">

        <h2>全部商品</h2>

        <!-- JavaScript 會將商品放進這個區域 -->
        <div class="products" id="product-list"></div>

    </main>


    <!-- 購物車區域 -->
    <section class="cart-section" id="cart">

        <h2>🛒 我的購物車</h2>

        <!-- 顯示已加入的商品 -->
        <div id="cart-list">
            尚未加入商品
        </div>

        <!-- 顯示總金額 -->
        <div class="total">

            總金額：$

            <span id="total">0</span>

        </div>

        <!-- 點擊後執行 checkout() -->
        <button class="checkout" onclick="checkout()">
            前往結帳
        </button>

        <!-- 清除 float 造成的排版影響 -->
        <div style="clear:both"></div>

    </section>


    <!-- 網頁最下方 -->
    <footer>

        Origin Mall © 2026

        <p>
            商品來源資訊僅供參考，請購買前確認相關證明。
        </p>

    </footer>



    <!-- ========================= -->
    <!-- JavaScript：讓網站具有功能 -->
    <!-- ========================= -->

    <script>


    // =================================
    // 第一部分：建立商品資料
    // =================================

    // 使用陣列儲存所有商品
    // 每個商品都是一個物件

    const products = [

        {
            id: 1,                 // 商品編號
            name: "日系文具組",     // 商品名稱
            price: 350,            // 商品價格
            origin: "日本",        // 出貨地
            madeIn: "日本",        // 商品產地
            seller: "Tokyo Shop",  // 賣家名稱
            image: "https://placehold.co/400x300/e3f2ff/276da8?text=Stationery"
        },

        {
            id: 2,
            name: "韓國保養用品",
            price: 580,
            origin: "台灣",
            madeIn: "韓國",
            seller: "Beauty Shop",
            image: "https://placehold.co/400x300/fce4ec/9c526c?text=Beauty"
        },

        {
            id: 3,
            name: "日本零食禮盒",
            price: 420,
            origin: "日本",
            madeIn: "日本",
            seller: "Japan Store",
            image: "https://placehold.co/400x300/fff0d9/9a7136?text=Snacks"
        },

        {
            id: 4,
            name: "藍牙耳機",
            price: 890,
            origin: "中國",
            madeIn: "中國",
            seller: "Digital Shop",
            image: "https://placehold.co/400x300/e5e7eb/526174?text=Earphones"
        },

        {
            id: 5,
            name: "台灣設計帆布包",
            price: 450,
            origin: "台灣",
            madeIn: "台灣",
            seller: "Taiwan Design",
            image: "https://placehold.co/400x300/e4f1e8/477b59?text=Bag"
        },

        {
            id: 6,
            name: "韓系筆記本",
            price: 280,
            origin: "韓國",
            madeIn: "韓國",
            seller: "Korea Shop",
            image: "https://placehold.co/400x300/f1e9ff/7755a5?text=Notebook"
        }

    ];


    // =================================
    // 第二部分：建立購物車
    // =================================

    // localStorage 可以讓瀏覽器保存資料
    // getItem("cart")：讀取之前保存的購物車
    // JSON.parse()：將文字轉回 JavaScript 資料

    // 如果之前沒有購物車，就建立空陣列 []

    let cart = JSON.parse(
        localStorage.getItem("cart")
    ) || [];


    // =================================
    // 第三部分：顯示商品
    // =================================

    function showProducts() {

        // 找到 HTML 中 id 為 product-list 的區域
        const list = document.getElementById("product-list");

        // 取得使用者輸入的搜尋文字
        // toLowerCase()：將英文字轉成小寫
        const keyword = document.getElementById("search")
            .value.toLowerCase();

        // 取得使用者選擇的出貨地
        const selectedOrigin =
            document.getElementById("origin-filter").value;

        // 先清空原本顯示的商品
        list.innerHTML = "";


        // filter()：篩選符合條件的商品
        const filtered = products.filter(function(p) {

            // 判斷商品名稱是否包含搜尋文字
            const matchName =
                p.name.toLowerCase().includes(keyword);

            // 判斷商品出貨地是否符合選擇
            const matchOrigin =
                selectedOrigin === "全部" ||
                p.origin === selectedOrigin;

            // 必須同時符合名稱與出貨地
            return matchName && matchOrigin;

        });


        // 如果沒有找到商品
        if (filtered.length === 0) {

            list.innerHTML = "<p>找不到符合的商品</p>";

            // 結束這次函數，不繼續執行
            return;
        }


        // forEach()：將符合條件的商品逐一顯示
        filtered.forEach(function(p) {

            // 使用 innerHTML 將商品資訊放入網頁
            list.innerHTML += `

                <div class="product">

                    <img src="${p.image}" alt="${p.name}">

                    <h3>${p.name}</h3>

                    <div class="price">
                        $${p.price}
                    </div>

                    <div class="origin">
                        出貨地：${p.origin}
                    </div>

                    <p>商品產地：${p.madeIn}</p>

                    <p>賣家：${p.seller}</p>

                    <div class="warning">
                        ⚠ 出貨地不代表商品為正品
                    </div>

                    <!-- 點擊時將商品編號傳給 addToCart -->
                    <button class="add-button"
                        onclick="addToCart(${p.id})">

                        加入購物車

                    </button>

                </div>

            `;

        });

    }


    // =================================
    // 第四部分：加入購物車
    // =================================

    function addToCart(id) {

        // find()：尋找購物車中是否已經有這項商品
        // p.id === id：比較商品編號是否相同

        const item = cart.find(function(p) {

            return p.id === id;

        });


        // 如果商品已經存在
        if (item) {

            // 原本商品數量加一
            item.quantity++;

        } else {

            // 如果商品不存在
            // push()：將新商品加入購物車

            cart.push({

                id: id,

                quantity: 1

            });

        }


        // 儲存購物車資料
        saveCart();

        // 重新顯示購物車
        showCart();

        // 提醒使用者成功加入
        alert("成功加入購物車！");

    }


    // =================================
    // 第五部分：顯示購物車
    // =================================

    function showCart() {

        // 找到購物車的 HTML 區域
        const list = document.getElementById("cart-list");

        // total 用來計算總金額
        let total = 0;

        // count 用來計算商品總件數
        let count = 0;


        // 清空購物車原本的畫面
        list.innerHTML = "";


        // 如果購物車是空的
        if (cart.length === 0) {

            list.innerHTML = "尚未加入商品";

        }


        // 將購物車中的商品逐一處理
        cart.forEach(function(item) {

            // 根據購物車商品編號
            // 找出完整的商品資料

            const product = products.find(function(p) {

                return p.id === item.id;

            });


            // 如果商品資料不存在，就跳過
            if (!product) return;


            // 計算單項商品的小計
            // 單價乘以數量

            const subtotal = product.price * item.quantity;


            // 將小計加到總金額
            total += subtotal;


            // 計算商品總件數
            count += item.quantity;


            // 將商品顯示在購物車中
            list.innerHTML += `

                <div class="cart-item">

                    <div>

                        <strong>${product.name}</strong>

                        <br>

                        出貨地：${product.origin}

                        <br>

                        單價：$${product.price}

                    </div>


                    <div>

                        <!-- 數量減一 -->
                        <button onclick="changeQuantity(${item.id}, -1)">
                            -
                        </button>


                        ${item.quantity}


                        <!-- 數量加一 -->
                        <button onclick="changeQuantity(${item.id}, 1)">
                            +
                        </button>


                        <!-- 刪除商品 -->
                        <button onclick="removeItem(${item.id})">
                            刪除
                        </button>

                    </div>


                    <!-- 顯示商品小計 -->
                    <strong>$${subtotal}</strong>

                </div>

            `;

        });


        // 將計算好的總金額顯示在 HTML 中
        document.getElementById("total").textContent = total;


        // 將商品總件數顯示在右上角
        document.getElementById("cart-count").textContent = count;

    }


    // =================================
    // 第六部分：修改商品數量
    // =================================

    // id：商品編號
    // amount：要增加或減少的數量

    function changeQuantity(id, amount) {

        // 尋找購物車中符合編號的商品
        const item = cart.find(function(p) {

            return p.id === id;

        });


        // 如果找不到商品就結束
        if (!item) return;


        // 修改商品數量
        // amount = 1：數量加一
        // amount = -1：數量減一

        item.quantity += amount;


        // 如果數量小於或等於零
        // 就將商品刪除

        if (item.quantity <= 0) {

            removeItem(id);

            return;

        }


        // 儲存修改後的購物車
        saveCart();

        // 更新購物車畫面
        showCart();

    }


    // =================================
    // 第七部分：刪除商品
    // =================================

    function removeItem(id) {

        // filter()：保留編號不等於 id 的商品
        // 也就是將指定商品排除

        cart = cart.filter(function(p) {

            return p.id !== id;

        });


        // 儲存刪除後的購物車
        saveCart();

        // 更新畫面
        showCart();

    }


    // =================================
    // 第八部分：保存購物車
    // =================================

    function saveCart() {

        // localStorage.setItem()：保存資料
        // JSON.stringify()：將 JavaScript 資料轉成文字

        localStorage.setItem(

            "cart",

            JSON.stringify(cart)

        );

    }


    // =================================
    // 第九部分：前往購物車
    // =================================

    function goToCart() {

        // 找到 id 為 cart 的區域
        // scrollIntoView()：讓畫面移動到該區域

        document.getElementById("cart").scrollIntoView({

            behavior: "smooth"

        });

    }


    // =================================
    // 第十部分：結帳
    // =================================

    function checkout() {

        // 如果購物車沒有商品
        if (cart.length === 0) {

            alert("購物車目前沒有商品！");

            return;

        }


        // 取得畫面上顯示的總金額
        // 顯示訂單金額

        alert(

            "訂單金額：$" +

            document.getElementById("total").textContent +

            "\n這是展示用網站，尚未連接真實付款系統。"

        );

    }


    // =================================
    // 第十一部分：啟動網站
    // =================================

    // 網頁開啟時先顯示全部商品
    showProducts();

    // 網頁開啟時讀取並顯示購物車
    showCart();


    </script>

</body>
</html>
