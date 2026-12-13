<!DOCTYPE html>

<html lang="th">

<head>

  <meta charset="UTF-8">

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>ระบบยืมอุปกรณ์กีฬา</title>

  <style>

    * {

      box-sizing: border-box;

    }

    body {

      margin: 0;

      padding: 20px;

      font-family: Arial, Tahoma, sans-serif;

      background: #f3f5f9;

      color: #263445;

    }

    .container {

      width: 100%;

      max-width: 1100px;

      margin: auto;

    }

    .header {

      background: #ffffff;

      padding: 22px;

      border-radius: 14px;

      margin-bottom: 18px;

      box-shadow: 0 2px 10px rgba(0,0,0,0.05);

    }

    h1 {

      margin: 0 0 8px;

      font-size: 25px;

    }

    .subtitle {

      color: #718096;

      font-size: 14px;

    }

    .toolbar {

      display: flex;

      justify-content: space-between;

      align-items: center;

      gap: 12px;

      flex-wrap: wrap;

      margin-bottom: 15px;

    }

    .count {

      font-size: 15px;

      font-weight: bold;

    }

    button {

      border: none;

      background: #2563eb;

      color: white;

      padding: 11px 18px;

      border-radius: 8px;

      font-size: 14px;

      cursor: pointer;

    }

    button:disabled {

      opacity: 0.6;

      cursor: wait;

    }

    .table-card {

      background: white;

      border-radius: 12px;

      overflow: hidden;

      box-shadow: 0 2px 10px rgba(0,0,0,0.05);

    }

    .table-scroll {

      width: 100%;

      overflow-x: auto;

      -webkit-overflow-scrolling: touch;

    }

    table {

      width: 100%;

      min-width: 650px;

      border-collapse: collapse;

      text-align: left;

    }

    th, td {

      padding: 14px 16px;

      border-bottom: 1px solid #edf0f4;

      font-size: 14px;

      white-space: nowrap;

    }

    th {

      background: #f8fafc;

      color: #475569;

    }

    tr:last-child td {

      border-bottom: none;

    }

    tbody tr:hover {

      background: #f8fafc;

    }

    .status {

      display: inline-block;

      padding: 5px 10px;

      border-radius: 20px;

      font-size: 12px;

      background: #e0f2fe;

      color: #0369a1;

    }

    .status.returned {

      background: #dcfce7;

      color: #15803d;

    }

    .message {

      padding: 30px;

      text-align: center;

      color: #64748b;

    }

    .error-panel {

      display: none;

      background: #fff1f2;

      border: 1px solid #fecdd3;

      color: #be123c;

      border-radius: 10px;

      padding: 15px;

      margin-bottom: 15px;

      overflow-wrap: anywhere;

    }

    .error-panel strong {

      display: block;

      margin-bottom: 6px;

    }

    .footer {

      text-align: center;

      color: #94a3b8;

      font-size: 12px;

      margin-top: 18px;

    }

    @media (max-width: 600px) {

      body {

        padding: 12px;

      }

      .header {

        padding: 17px;

      }

      h1 {

        font-size: 21px;

      }

      button {

        width: 100%;

      }

    }

  </style>

</head>

<body>

<div class="container">

  <div class="header">

    <h1>ระบบยืมอุปกรณ์กีฬา</h1>

    <div class="subtitle">

      รายการยืมและคืนอุปกรณ์กีฬาทั้งหมด

    </div>

  </div>

  <div id="errorPanel" class="error-panel">

    <strong>เกิดข้อผิดพลาด!</strong>

    <span id="errorText"></span>

  </div>

  <div class="toolbar">

    <div class="count">

      รายการทั้งหมด: <span id="totalCount">0</span> รายการ

    </div>

    <button id="refreshBtn" onclick="loadData()">

      ↻ รีเฟรชข้อมูล

    </button>

  </div>

  <div class="table-card">

    <div class="table-scroll">

      <table>

        <thead>

          <tr>

            <th>ID</th>

            <th>อุปกรณ์</th>

            <th>ชื่อผู้ยืม</th>

            <th>สถานะ</th>

            <th>วันที่ยืม</th>

          </tr>

        </thead>

        <tbody id="borrowList">

          <tr>

            <td colspan="5" class="message">

              กำลังโหลดข้อมูล...

            </td>

          </tr>

        </tbody>

      </table>

    </div>

  </div>

  <div class="footer">

    Sports Equipment Borrowing System

  </div>

</div>

<script>

  // Supabase configuration

  const SUPABASE_URL =

    "https://mutdyaqymshdlhhucwhz.supabase.co";

  const SUPABASE_KEY =

    "sb_publishable_L1-6GdTit80Xt7BB2DDOGg_O_jNFn1-";

  const TABLE = "borrow";

  const borrowList = document.getElementById("borrowList");

  const totalCount = document.getElementById("totalCount");

  const errorPanel = document.getElementById("errorPanel");

  const errorText = document.getElementById("errorText");

  const refreshBtn = document.getElementById("refreshBtn");

  // ป้องกันข้อความจากฐานข้อมูลแทรก HTML

  function escapeHTML(value) {

    return String(value ?? "").replace(/[&<>"']/g, char => ({

      "&": "&amp;",

      "<": "&lt;",

      ">": "&gt;",

      '"': "&quot;",

      "'": "&#039;"

    })[char]);

  }

  // แปลงวันที่ให้อ่านง่าย

  function formatDate(date) {

    if (!date) return "-";

    const parsed = new Date(date);

    if (isNaN(parsed.getTime())) {

      return escapeHTML(date);

    }

    return parsed.toLocaleString("th-TH", {

      dateStyle: "short",

      timeStyle: "short"

    });

  }

  // แสดง Error

  function showError(message) {

    errorPanel.style.display = "block";

    errorText.textContent = message;

  }

  // ซ่อน Error

  function hideError() {

    errorPanel.style.display = "none";

    errorText.textContent = "";

  }

  // โหลดข้อมูลจาก Supabase

  async function loadData() {

    refreshBtn.disabled = true;

    refreshBtn.textContent = "กำลังโหลด...";

    hideError();

    borrowList.innerHTML = `

      <tr>

        <td colspan="5" class="message">

          กำลังโหลดข้อมูล...

        </td>

      </tr>

    `;

    try {

      const response = await fetch(

        `${SUPABASE_URL}/rest/v1/${TABLE}?select=id,item,borrower,status,created_at&order=created_at.desc`,

        {

          method: "GET",

          headers: {

            "apikey": SUPABASE_KEY,

            "Authorization": `Bearer ${SUPABASE_KEY}`,

            "Content-Type": "application/json"

          }

        }

      );

      const data = await response.json();

      if (!response.ok) {

        throw new Error(

          data.message || data.error || JSON.stringify(data)

        );

      }

      if (!Array.isArray(data)) {

        throw new Error("รูปแบบข้อมูลที่ได้รับไม่ถูกต้อง");

      }

      totalCount.textContent = data.length;

      if (data.length === 0) {

        borrowList.innerHTML = `

          <tr>

            <td colspan="5" class="message">

              ยังไม่มีรายการยืมอุปกรณ์

            </td>

          </tr>

        `;

        return;

      }

      borrowList.innerHTML = data.map(row => {

        const status = String(row.status ?? "");

        const isReturned = status.includes("คืนแล้ว");

        return `

          <tr>

            <td>${escapeHTML(row.id)}</td>

            <td>${escapeHTML(row.item)}</td>

            <td>${escapeHTML(row.borrower)}</td>

            <td>

              <span class="status ${isReturned ? "returned" : ""}">

                ${escapeHTML(status)}

              </span>

            </td>

            <td>${formatDate(row.created_at)}</td>

          </tr>

        `;

      }).join("");

    } catch (error) {

      borrowList.innerHTML = `

        <tr>

          <td colspan="5" class="message">

            ไม่สามารถโหลดข้อมูลได้

          </td>

        </tr>

      `;

      showError(error.message || "ไม่ทราบสาเหตุ");

      console.error("Supabase Error:", error);

    } finally {

      refreshBtn.disabled = false;

      refreshBtn.textContent = "↻ รีเฟรชข้อมูล";

    }

  }

  // โหลดข้อมูลเมื่อเปิดหน้าเว็บ

  loadData();

</script>

</body>

</html>
