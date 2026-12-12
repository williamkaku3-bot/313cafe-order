<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>313 CAFE｜鮮烘精品咖啡豆・SINCE 2003</title>
  <!-- LINE LIFF SDK -->
  <script charset="utf-8" src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>
  <style>
    :root {
      --bg-cream: #FAF7F2;
      --card-bg: #FFFFFF;
      --coffee-dark: #3E2723;
      --coffee-primary: #6D4C41;
      --coffee-accent: #A1662F;
      --badge-bg: #F3EAE1;
      --promo-bg: #FFF3E0;
      --promo-text: #C65102;
      --border-light: #E8DFD5;
      --text-main: #2C221E;
      --text-muted: #756760;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
      background-color: var(--bg-cream);
      color: var(--text-main);
      line-height: 1.5;
      padding-bottom: 115px;
    }

    header {
      background: linear-gradient(135deg, #3E2723 0%, #5D4037 100%);
      color: #FFFDF9;
      padding: 24px 20px 20px;
      text-align: center;
      border-bottom-left-radius: 20px;
      border-bottom-right-radius: 20px;
      box-shadow: 0 4px 12px rgba(62, 39, 35, 0.12);
    }

    header h1 {
      font-size: 1.45rem;
      letter-spacing: 2px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    header p {
      font-size: 0.85rem;
      color: #E6D7C8;
      letter-spacing: 0.8px;
    }

    .promo-banner {
      margin: 14px 0 6px;
      background-color: var(--promo-bg);
      border: 1px dashed #E69A50;
      border-radius: 12px;
      padding: 10px 14px;
      font-size: 0.82rem;
      color: var(--promo-text);
      display: flex;
      flex-direction: column;
      gap: 5px;
      font-weight: 500;
    }

    .promo-row {
      display: flex;
      align-items: flex-start;
      gap: 6px;
    }

    .container {
      max-width: 540px;
      margin: 0 auto;
      padding: 8px 16px;
    }

    .section-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--coffee-dark);
      margin: 16px 0 10px;
      padding-left: 10px;
      border-left: 4px solid var(--coffee-accent);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .section-sub {
      font-size: 0.78rem;
      font-weight: 400;
      color: var(--text-muted);
    }

    .product-card {
      background: var(--card-bg);
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 14px 16px;
      margin-bottom: 12px;
      box-shadow: 0 2px 6px rgba(62, 39, 35, 0.04);
      transition: border-color 0.2s, opacity 0.2s;
    }

    .product-card.selected {
      border: 1.5px solid var(--coffee-accent);
      background-color: #FFFDFB;
    }

    .product-card.sold-out {
      opacity: 0.68;
      background-color: #F7F4F0;
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
    }

    .product-title-row {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 6px;
    }

    .product-name {
      font-size: 1.02rem;
      font-weight: 700;
      color: var(--coffee-dark);
    }

    .stock-badge {
      font-size: 0.72rem;
      padding: 2px 7px;
      border-radius: 6px;
      font-weight: 700;
    }

    .stock-badge.out {
      background-color: #E0E0E0;
      color: #555555;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 8px;
    }

    .tag {
      font-size: 0.74rem;
      background-color: var(--badge-bg);
      color: var(--coffee-primary);
      padding: 2px 8px;
      border-radius: 6px;
      font-weight: 500;
    }

    .tag.temp {
      background-color: #EEF4F8;
      color: #365B73;
    }

    .flavor-desc {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .mood-box {
      font-size: 0.8rem;
      color: #6B4F3B;
      background-color: #FAF4EC;
      border-left: 3px solid #C89B6E;
      padding: 5px 9px;
      border-radius: 6px;
      margin-bottom: 10px;
      line-height: 1.45;
    }

    .card-bottom {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 10px;
      border-top: 1px solid #F3ECE4;
    }

    .price-box {
      display: flex;
      align-items: baseline;
      gap: 6px;
    }

    .price {
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--coffee-accent);
    }

    .price-unit {
      font-size: 0.76rem;
      color: var(--text-muted);
    }

    .price-strike {
      font-size: 0.82rem;
      color: #A0938C;
      text-decoration: line-through;
    }

    .stepper {
      display: flex;
      align-items: center;
      gap: 10px;
      background: var(--bg-cream);
      padding: 4px 8px;
      border-radius: 20px;
      border: 1px solid var(--border-light);
    }

    .stepper button {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      border: none;
      background: var(--coffee-dark);
      color: #FFF;
      font-size: 1.1rem;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .stepper button:disabled {
      background: #D6CBC2;
      cursor: not-allowed;
    }

    .stepper span {
      min-width: 20px;
      text-align: center;
      font-weight: 700;
      font-size: 0.95rem;
    }

    .loading {
      text-align: center;
      padding: 48px 20px;
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .bottom-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: #FFFFFF;
      border-top: 1px solid var(--border-light);
      padding: 12px 18px;
      box-shadow: 0 -4px 14px rgba(0, 0, 0, 0.06);
      z-index: 90;
    }

    .bottom-inner {
      max-width: 540px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .cart-summary {
      display: flex;
      flex-direction: column;
    }

    .cart-total {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--coffee-dark);
    }

    .cart-detail {
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    .discount-badge {
      color: var(--promo-text);
      font-weight: 600;
    }

    .free-ship-badge {
      color: #2E7D32;
      font-weight: 600;
    }

    .btn-checkout {
      background: var(--coffee-dark);
      color: #FFF;
      border: none;
      padding: 12px 22px;
      border-radius: 12px;
      font-size: 0.96rem;
      font-weight: 600;
      cursor: pointer;
      letter-spacing: 0.5px;
      white-space: nowrap;
    }

    .btn-checkout:disabled {
      background: #C9BEB5;
      cursor: not-allowed;
    }

    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(30, 20, 15, 0.55);
      z-index: 100;
      align-items: flex-end;
      justify-content: center;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-sheet {
      background: #FFFDF9;
      width: 100%;
      max-width: 540px;
      max-height: 92vh;
      overflow-y: auto;
      border-top-left-radius: 22px;
      border-top-right-radius: 22px;
      padding: 20px 20px 30px;
      animation: slideUp 0.25s ease-out;
    }

    @keyframes slideUp {
      from { transform: translateY(100%); }
      to { transform: translateY(0); }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border-light);
      margin-bottom: 14px;
    }

    .modal-header h2 {
      font-size: 1.12rem;
      color: var(--coffee-dark);
    }

    .btn-close {
      background: none;
      border: none;
      font-size: 1.4rem;
      color: var(--text-muted);
      cursor: pointer;
    }

    .order-preview {
      background: var(--bg-cream);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 16px;
      font-size: 0.86rem;
    }

    .order-line {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
      margin-bottom: 6px;
    }

    .order-line:last-child {
      margin-bottom: 0;
    }

    .order-line-sub {
      font-size: 0.76rem;
      color: var(--text-muted);
      display: block;
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-size: 0.86rem;
      font-weight: 600;
      color: var(--coffee-dark);
      margin-bottom: 6px;
    }

    .optional-tag {
      font-size: 0.76rem;
      font-weight: 400;
      color: var(--text-muted);
    }

    .field-hint {
      font-size: 0.76rem;
      color: var(--text-muted);
      margin-top: 4px;
      display: block;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #D5C8BC;
      border-radius: 10px;
      font-size: 0.95rem;
      background: #FFFFFF;
      color: var(--text-main);
      font-family: inherit;
    }

    .form-group textarea {
      resize: vertical;
      min-height: 76px;
    }

    .delivery-notice {
      background-color: var(--promo-bg);
      border: 1px solid #F0C38E;
      color: var(--promo-text);
      font-size: 0.83rem;
      padding: 10px 12px;
      border-radius: 10px;
      margin-bottom: 14px;
      line-height: 1.55;
    }

    .delivery-notice.pickup {
      background-color: #F4EFEA;
      border: 1px solid #D5C8BC;
      color: var(--coffee-dark);
    }

    .delivery-notice.free-ship {
      background-color: #E8F5E9;
      border: 1px solid #A5D6A7;
      color: #1B5E20;
    }

    .submit-disclaimer {
      font-size: 0.8rem;
      color: #8D3B18;
      background-color: #FFF8F3;
      border: 1px solid #F3D1BD;
      border-radius: 8px;
      padding: 8px 10px;
      margin-bottom: 10px;
      text-align: center;
      font-weight: 600;
    }

    .btn-submit {
      width: 100%;
      background: #06C755;
      color: #FFFFFF;
      border: none;
      padding: 12px 14px;
      border-radius: 12px;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(6, 199, 85, 0.25);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
    }

    .btn-submit .btn-main-text {
      font-size: 1rem;
      font-weight: 700;
    }

    .btn-submit .btn-sub-text {
      font-size: 0.76rem;
      font-weight: 500;
      opacity: 0.95;
    }

    .btn-submit:disabled {
      background: #A5D6B7;
      cursor: not-allowed;
    }
  </style>
</head>
<body>

  <header>
    <h1>313 CAFE</h1>
    <p>鮮烘精品咖啡豆・SINCE 2003</p>
  </header>

  <div class="container">
    <div class="promo-banner">
      <div class="promo-row">
        <span>🚚</span>
        <span>免運優惠：<strong>咖啡豆任選 2 包</strong>，即享 <strong>7-11 店到店到付免運</strong>！</span>
      </div>
      <div class="promo-row">
        <span>🎁</span>
        <span>加購禮遇：每購 <strong>1 包咖啡豆</strong>，可享 <strong>1 包</strong> HARIO V60 濾紙 <strong>NT$100</strong> 加購價！</span>
      </div>
    </div>

    <div id="loading" class="loading">☕ 正在從雲端同步今日新鮮豆單...</div>

    <div id="menu-container" style="display: none;">
      <div class="section-title">
        <span>精選單品咖啡豆</span>
        <span class="section-sub">(225g/包)</span>
      </div>
      <div id="bean-list"></div>

      <div class="section-title" id="acc-section-title" style="display: none;">
        <span>手沖濾紙配件</span>
        <span class="section-sub">1包豆限搭1包$100優惠</span>
      </div>
      <div id="accessory-list"></div>
    </div>
  </div>

  <div class="bottom-bar">
    <div class="bottom-inner">
      <div class="cart-summary">
        <span class="cart-total" id="bar-total">預估小計：NT$0</span>
        <span class="cart-detail" id="bar-detail">尚未選購商品</span>
      </div>
      <button class="btn-checkout" id="btn-open-modal" disabled onclick="openCheckoutModal()">
        前往結帳
      </button>
    </div>
  </div>

  <div class="modal-overlay" id="checkout-modal">
    <div class="modal-sheet">
      <div class="modal-header">
        <h2>確認訂購明細</h2>
        <button class="btn-close" onclick="closeCheckoutModal()">✕</button>
      </div>

      <div class="order-preview" id="modal-order-preview"></div>

      <div class="form-group">
        <label for="customer-info">訂購人稱呼／手機 <span class="optional-tag">（選填）</span></label>
        <input type="text" id="customer-info" placeholder="例如：王小明 / 0912-345-678（不填亦可直接送出）" />
        <span class="field-hint">※ 透過 LINE@ 訂購可直接聯繫；若方便自取核對或物流通知，歡迎留下稱呼與手機。</span>
      </div>

      <div class="form-group">
        <label for="delivery-method">取貨／寄送方式 *</label>
        <select id="delivery-method" onchange="updateCheckoutModal()">
          <option value="店面自取">店面自取</option>
          <option value="7-11 店到店">7-11 店到店</option>
        </select>
      </div>

      <div class="form-group" id="pickup-date-group">
        <label for="pickup-date">預計自取日期（首選單日）*</label>
        <input type="date" id="pickup-date" />
        <span class="field-hint">※ 限週一～週五 08:00～16:00 自取；若有其他備選日期，請填寫於下方備註欄。</span>
      </div>

      <div class="delivery-notice" id="delivery-notice"></div>

      <div class="form-group">
        <label for="order-note">備註欄</label>
        <textarea id="order-note" placeholder="如：需要磨粉請告知沖煮器材；自取若有備選日期亦可填寫於此"></textarea>
      </div>

      <div class="submit-disclaimer">
        ※ 送出後，所有訂單皆需經確認方始進行（不代表即時成立）。
      </div>

      <button class="btn-submit" id="btn-submit-order" onclick="submitOrderToLine()">
        <span class="btn-main-text">送出訂單至 313 CAFE LINE@</span>
        <span class="btn-sub-text">（訂單需經確認後始進行）</span>
      </button>
    </div>
  </div>

  <script>
    const LIFF_ID = "2013148417-mLhl2Afg";
    const GAS_API_URL = "https://script.google.com/macros/s/AKfycbxBqV4qsHIQr2f34CXVXXAn4Z2eU3w2XlIZ-SbF1JR8qkrnLsx8X6_lKtDNU4CG6jej/exec";

    let catalog = [];
    let cart = {};
    let lineDisplayName = "";

    window.onload = async function () {
      const todayStr = new Date().toISOString().split("T")[0];
      const dateInput = document.getElementById("pickup-date");
      if (dateInput) {
        dateInput.min = todayStr;
      }

      try {
        if (LIFF_ID) {
          await liff.init({ liffId: LIFF_ID });
          if (liff.isLoggedIn()) {
            const profile = await liff.getProfile();
            if (profile && profile.displayName) {
              lineDisplayName = profile.displayName;
              const infoInput = document.getElementById("customer-info");
              if (infoInput && !infoInput.value) {
                infoInput.value = lineDisplayName;
              }
            }
          }
        }
      } catch (err) {
        console.warn("LIFF 初始化提醒:", err);
      }
      await fetchMenuFromSheets();
    };

    async function fetchMenuFromSheets() {
      const loadingEl = document.getElementById("loading");
      try {
        const res = await fetch(GAS_API_URL);
        const data = await res.json();
        if (data.status === "success") {
          catalog = data.items;
          renderCatalog();
          loadingEl.style.display = "none";
          document.getElementById("menu-container").style.display = "block";
        } else {
          loadingEl.innerText = "⚠️ 無法載入豆單：" + (data.message || "請稍後再試");
        }
      } catch (error) {
        loadingEl.innerText = "⚠️ 連線異常，請確認網路或 GAS 部署網址是否正確。";
        console.error(error);
      }
    }

    function getMaxStock(item) {
      if (item.stock === undefined || item.stock === null || item.stock === "") {
        return Infinity;
      }
      const parsed = Number(item.stock);
      return Number.isNaN(parsed) ? Infinity : Math.max(0, parsed);
    }

    function getBeanCountInCart() {
      return catalog.reduce((sum, item) => {
        if (item.category === "bean") {
          return sum + (cart[item.id] || 0);
        }
        return sum;
      }, 0);
    }

    function hasBeanInCart() {
      return getBeanCountInCart() > 0;
    }

    function renderCatalog() {
      const beanList = document.getElementById("bean-list");
      const accList = document.getElementById("accessory-list");
      const accTitle = document.getElementById("acc-section-title");
      beanList.innerHTML = "";
      accList.innerHTML = "";

      const beanSelected = hasBeanInCart();
      let accCount = 0;

      catalog.forEach(item => {
        const maxStock = getMaxStock(item);
        const isSoldOut = (maxStock === 0);
        let qty = cart[item.id] || 0;

        if (qty > maxStock) {
          qty = maxStock;
          if (qty === 0) delete cart[item.id];
          else cart[item.id] = qty;
        }

        const isAccessory = (item.category === "accessory");
        const isDiscounted = (isAccessory && beanSelected && 100 < item.price);

        const card = document.createElement("div");
        card.className = "product-card" + (qty > 0 ? " selected" : "") + (isSoldOut ? " sold-out" : "");

        const stockBadgeHtml = isSoldOut
          ? `<span class="stock-badge out">本批已售完</span>`
          : "";

        const priceHtml = isDiscounted
          ? `<span class="price">NT$100</span><span class="price-strike">NT$${item.price}</span><span class="price-unit">/ 包 (加購價・每包豆限1包)</span>`
          : `<span class="price">NT$${item.price}</span><span class="price-unit">/ 包</span>`;

        const disablePlus = isSoldOut || (qty >= maxStock);

        const moodHtml = item.mood
          ? `<div class="mood-box">✨ <strong>推薦理由：</strong>${item.mood}</div>`
          : "";

        card.innerHTML = `
          <div class="card-top">
            <div>
              <div class="product-title-row">
                <span class="product-name">${item.name}</span>
                ${stockBadgeHtml}
              </div>
              <div class="tags">
                ${item.origin ? `<span class="tag">${item.origin}</span>` : ""}
                ${item.process ? `<span class="tag">${item.process}</span>` : ""}
                ${item.roast ? `<span class="tag">${item.roast}</span>` : ""}
                ${item.temp ? `<span class="tag temp">🌡️ ${item.temp}</span>` : ""}
              </div>
            </div>
          </div>
          <div class="flavor-desc">${item.flavor}</div>
          ${moodHtml}
          <div class="card-bottom">
            <div class="price-box">${priceHtml}</div>
            <div class="stepper">
              <button onclick="updateQty('${item.id}', -1)" ${qty === 0 ? "disabled" : ""}>−</button>
              <span>${qty}</span>
              <button onclick="updateQty('${item.id}', 1)" ${disablePlus ? "disabled" : ""}>+</button>
            </div>
          </div>
        `;

        if (isAccessory) {
          accList.appendChild(card);
          accCount++;
        } else {
          beanList.appendChild(card);
        }
      });

      accTitle.style.display = accCount > 0 ? "flex" : "none";
      updateCartSummary();
    }

    function updateQty(id, delta) {
      const item = catalog.find(i => i.id === id);
      if (!item) return;

      const maxStock = getMaxStock(item);
      const current = cart[id] || 0;
      const next = current + delta;

      if (next <= 0) {
        delete cart[id];
      } else if (next > maxStock) {
        alert(`「${item.name}」目前可售上限為 ${maxStock} 包喔！`);
        cart[id] = maxStock;
      } else {
        cart[id] = next;
      }
      renderCatalog();
    }

    function calculateCart() {
      const beanCount = getBeanCountInCart();
      const isFreeShipping = beanCount >= 2;
      let remainingPromoQuota = beanCount;

      let totalQty = 0;
      let totalAmount = 0;
      let savedAmount = 0;
      let lines = [];

      catalog.forEach(item => {
        const qty = cart[item.id] || 0;
        if (qty > 0) {
          totalQty += qty;

          if (item.category === "accessory" && item.price > 100) {
            const promoQty = Math.min(qty, remainingPromoQuota);
            const regularQty = qty - promoQty;
            remainingPromoQuota -= promoQty;

            const sub = (promoQty * 100) + (regularQty * item.price);
            totalAmount += sub;
            savedAmount += promoQty * (item.price - 100);

            let breakdown = "";
            if (promoQty > 0 && regularQty > 0) {
              breakdown = `加購優惠 ${promoQty} 包 ($100) + 原價 ${regularQty} 包 ($${item.price})`;
            } else if (promoQty > 0) {
              breakdown = `加購優惠價 $100/包`;
            } else {
              breakdown = `原價 $${item.price}/包（無搭購咖啡豆）`;
            }

            lines.push({
              name: item.name,
              qty: qty,
              subtotal: sub,
              breakdown: breakdown,
              hasPromo: promoQty > 0
            });
          } else {
            const sub = item.price * qty;
            totalAmount += sub;
            lines.push({
              name: item.name,
              qty: qty,
              subtotal: sub,
              breakdown: "",
              hasPromo: false
            });
          }
        }
      });

      return { totalQty, beanCount, isFreeShipping, totalAmount, savedAmount, lines };
    }

    function updateCartSummary() {
      const { totalQty, beanCount, isFreeShipping, totalAmount, savedAmount } = calculateCart();
      document.getElementById("bar-total").innerText = `預估小計：NT$${totalAmount.toLocaleString()}`;

      const detailEl = document.getElementById("bar-detail");
      if (totalQty === 0) {
        detailEl.innerHTML = "尚未選購商品";
        document.getElementById("btn-open-modal").disabled = true;
      } else {
        let tags = [];
        if (isFreeShipping) {
          tags.push(`<span class="free-ship-badge">✓ 達 7-11 免運</span>`);
        } else if (beanCount === 1) {
          tags.push(`<span>再加 1 包豆享 7-11 免運</span>`);
        }
        if (savedAmount > 0) {
          tags.push(`<span class="discount-badge">加購省 $${savedAmount}</span>`);
        }
        const tagText = tags.length > 0 ? ` (${tags.join("｜")})` : "";
        detailEl.innerHTML = `共 ${totalQty} 項${tagText}`;
        document.getElementById("btn-open-modal").disabled = false;
      }
    }

    function openCheckoutModal() {
      updateCheckoutModal();
      document.getElementById("checkout-modal").classList.add("open");
    }

    function closeCheckoutModal() {
      document.getElementById("checkout-modal").classList.remove("open");
    }

    function updateCheckoutModal() {
      const method = document.getElementById("delivery-method").value;
      const dateGroup = document.getElementById("pickup-date-group");
      const noticeEl = document.getElementById("delivery-notice");
      const previewEl = document.getElementById("modal-order-preview");
      const { totalAmount, savedAmount, isFreeShipping, lines } = calculateCart();

      const is711 = (method === "7-11 店到店");
      const shippingFee = is711 ? (isFreeShipping ? 0 : 40) : 0;
      const grandTotal = totalAmount + shippingFee;

      let html = lines.map(l => `
        <div class="order-line">
          <div>
            <span>${l.name} × ${l.qty}</span>
            ${l.breakdown ? `<span class="order-line-sub">${l.breakdown}</span>` : ""}
          </div>
          <strong>NT$${l.subtotal.toLocaleString()}</strong>
        </div>
      `).join("");

      html += `
        <hr style="border:none;border-top:1px dashed #D5C8BC;margin:8px 0;">
        <div class="order-line" style="font-size:0.88rem;color:#5D4037;">
          <span>商品小計${savedAmount > 0 ? ` (含濾紙加購省 $${savedAmount})` : ""}</span>
          <strong>NT$${totalAmount.toLocaleString()}</strong>
        </div>
      `;

      if (is711) {
        html += `
          <div class="order-line" style="font-size:0.86rem;color:${isFreeShipping ? "#2E7D32" : "#C65102"};margin-top:4px;">
            <span>7-11 到付運費${isFreeShipping ? "（滿 2 包咖啡豆免運）" : "（未滿 2 包咖啡豆）"}</span>
            <strong>${isFreeShipping ? "NT$0" : "+ NT$40"}</strong>
          </div>
          <hr style="border:none;border-top:1px solid #E8DFD5;margin:8px 0;">
          <div class="order-line" style="font-size:1rem;color:#3E2723;">
            <strong>訂單預估總金額（含運）</strong>
            <strong>NT$${grandTotal.toLocaleString()}</strong>
          </div>
        `;
      } else {
        html += `
          <hr style="border:none;border-top:1px solid #E8DFD5;margin:8px 0;">
          <div class="order-line" style="font-size:1rem;color:#3E2723;">
            <strong>訂單預估總金額</strong>
            <strong>NT$${totalAmount.toLocaleString()}</strong>
          </div>
        `;
      }

      previewEl.innerHTML = html;

      if (method === "店面自取") {
        dateGroup.style.display = "block";
        noticeEl.className = "delivery-notice pickup";
        noticeEl.innerHTML = [
          "📍 <strong>自取地點：</strong>台北市基隆路二段19-1號（捷運信義線 101大樓站）",
          "🕒 <strong>營業時間：</strong>週一~週五 08:00~16:00",
          "💳 <strong>付款與保留說明：</strong>待確認，稍後傳 LINE 付款網址；為保留您的訂購品項，請於收到網址後 12 小時內完成付款（逾期將自動釋出庫存），付款後請告知，謝謝。"
        ].join("<br>");
      } else {
        dateGroup.style.display = "none";
        if (isFreeShipping) {
          noticeEl.className = "delivery-notice free-ship";
          noticeEl.innerHTML = "🎉 <strong>已享 7-11 店到店到付免運</strong>（咖啡豆任選滿 2 包）！<br>📦 送出訂單後，將依據訂購品項確認，稍後提供專屬 7-11 下單網址供您填寫取貨門市與收件資料。";
        } else {
          noticeEl.className = "delivery-notice";
          noticeEl.innerHTML = "💡 <strong>運費說明：</strong>未滿 2 包咖啡豆，7-11 店到店到付運費為 <strong>NT$40</strong>（咖啡豆任選 2 包即享免運）。<br>📦 送出訂單後，將依據訂購品項確認，稍後提供專屬 7-11 下單網址。";
        }
      }
    }

    async function submitOrderToLine() {
      const customerInput = document.getElementById("customer-info").value.trim();
      const customerDisplay = customerInput || lineDisplayName || "LINE 訂購貴賓";
      const deliveryMethod = document.getElementById("delivery-method").value;
      const pickupDate = document.getElementById("pickup-date").value;
      const note = document.getElementById("order-note").value.trim();

      if (deliveryMethod === "店面自取" && !pickupDate) {
        alert("請選擇「預計自取日期」喔！（限週一～週五 08:00～16:00）");
        return;
      }

      const { totalAmount, savedAmount, isFreeShipping, lines } = calculateCart();
      const is711 = (deliveryMethod === "7-11 店到店");
      const shippingFee = is711 ? (isFreeShipping ? 0 : 40) : 0;
      const grandTotal = totalAmount + shippingFee;

      const itemText = lines.map((l, idx) => {
        const subTag = l.breakdown ? `｜${l.breakdown}` : "";
        return `${idx + 1}. ${l.name} × ${l.qty} ($${l.subtotal}${subTag})`;
      }).join("\n");

      let deliveryText = "";
      let amountSummaryText = "";
      let footerNote = "";

      if (is711) {
        const shipStatus = isFreeShipping
          ? "享咖啡豆任選2包到付免運"
          : "未滿2包咖啡豆，到付運費 NT$40";
        deliveryText = `7-11 店到店（${shipStatus}｜稍後依據訂購品項提供 7-11 下單網址）`;
        amountSummaryText = [
          `📦 商品小計：NT$${totalAmount.toLocaleString()}${savedAmount > 0 ? `（已享濾紙加購省 $${savedAmount}）` : ""}`,
          `🚚 7-11 到付運費：${isFreeShipping ? "NT$0（免運）" : "NT$40"}`,
          `💰 訂單預估總金額：NT$${grandTotal.toLocaleString()}`
        ].join("\n");
        footerNote = "※ 訂單需經確認方始進行（確認訂購品項後，將提供專屬 7-11 下單網址填寫取貨門市與收件資料）。";
      } else {
        deliveryText = `店面自取（預計自取日：${pickupDate}）\n📍 地點：台北市基隆路二段19-1號（捷運信義線 101大樓站／週一~週五 08:00~16:00）`;
        amountSummaryText = `💰 商品預估總金額：NT$${totalAmount.toLocaleString()}${savedAmount > 0 ? `（已享濾紙加購省 $${savedAmount}）` : ""}`;
        footerNote = "待確認，稍後傳 LINE 付款網址；為保留您的訂購品項，請於收到網址後 12 小時內完成付款（逾期將自動釋出庫存），付款後請告知，謝謝。";
      }

      const messageText = [
        "☕ 【313 CAFE 線上訂購單】",
        "------------------------",
        `👤 訂購人：${customerDisplay}`,
        `🚚 取貨方式：${deliveryText}`,
        "",
        "🛒 訂購明細：",
        itemText,
        "",
        amountSummaryText,
        `📝 備註：${note || "無"}`,
        "------------------------",
        footerNote
      ].join("\n");

      const submitBtn = document.getElementById("btn-submit-order");
      submitBtn.disabled = true;
      submitBtn.querySelector(".btn-main-text").innerText = "訂單傳送中...";

      try {
        if (typeof liff !== "undefined" && liff.isInClient()) {
          await liff.sendMessages([{ type: "text", text: messageText }]);
          alert("✅ 訂單已成功送出至 313 CAFE LINE@！（訂單需經確認後始進行）");
          liff.closeWindow();
        } else {
          await navigator.clipboard.writeText(messageText);
          alert("目前非在 LINE App 內開啟，已為您複製完整訂單內容，請直接貼上傳送給 313 CAFE：\n\n" + messageText);
          submitBtn.disabled = false;
          submitBtn.querySelector(".btn-main-text").innerText = "送出訂單至 313 CAFE LINE@";
        }
      } catch (err) {
        console.error("傳送失敗:", err);
        alert("傳送時發生錯誤，請確認已在 LINE Developers 開啟 LIFF 的 chat_message.write 權限。\n\n" + err.message);
        submitBtn.disabled = false;
        submitBtn.querySelector(".btn-main-text").innerText = "送出訂單至 313 CAFE LINE@";
      }
    }
  </script>
</body>
</html>
