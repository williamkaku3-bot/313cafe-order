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

  // 保留原咖啡品項編號（例如 01、03 或 1.），統一整理成 [01] 品名，避免與外層訂單序號 ${idx + 1}. 混淆
  const itemText = lines.map((l, idx) => {
    const rawName = String(l.name || "").trim();
    const match = rawName.match(/^(\d+)\s*[.、:：-]?\s*(.+)$/);
    let displayName = rawName;
    if (match) {
      const code = match[1].padStart(2, "0");
      const pureName = match[2].trim();
      displayName = `[${code}] ${pureName}`;
    }
    const subTag = l.breakdown ? `｜${l.breakdown}` : "";
    return `${idx + 1}. ${displayName} × ${l.qty} ($${l.subtotal}${subTag})`;
  }).join("\n");

  let deliveryText = "";
  let amountSummaryText = "";
  let footerNote = "";

  if (is711) {
    const shipStatus = isFreeShipping ? "享咖啡豆任選2包到付免運" : "未滿2包咖啡豆，到付運費 NT$40";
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
