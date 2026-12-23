## Hi there 👋

<!--
**hanthutun7/hanthutun7** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
--> <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fixed Assets Register</title>
  <script src="https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --accent: #d97706;
      --accent-dark: #b45309;
      --header-bg: #d97706;
      --header-text: #ffffff;
      --danger: #dc2626;
      --border: #e5e7eb;
      --ok-bg: #dcfce7;
      --ok-text: #166534;
      --warn-bg: #fef3c7;
      --warn-text: #92400e;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: "Pyidaungsu", "Myanmar Text", "Noto Sans Myanmar", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
      background-attachment: fixed;
      color: var(--text);
      min-height: 100vh;
    }
    .bg-preview-box {
      border: 1px dashed var(--border);
      border-radius: 10px;
      padding: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 84px;
      background: #fafafa;
      margin: 8px 0 10px;
    }
    .bg-preview-box img {
      max-height: 76px;
      max-width: 100%;
      object-fit: cover;
      border-radius: 6px;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .brand-logo {
      height: 38px;
      max-width: 130px;
      object-fit: contain;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: #fff;
      padding: 2px;
    }
    header h1 { margin: 0; font-size: 1.2rem; }
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    button, input, select {
      font: inherit;
      font-size: 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      padding: 8px 12px;
      background: var(--card);
      color: var(--text);
    }
    button {
      cursor: pointer;
      font-weight: 600;
      white-space: nowrap;
      min-height: 38px;
    }
    button.primary { background: var(--accent); color: #fff; border-color: var(--accent); }
    button.primary:hover { background: var(--accent-dark); }
    button.danger { color: var(--danger); border-color: #fecaca; background: #fff5f5; }
    button.danger:hover { background: #fee2e2; }

    /* Category Tabs */
    .tabs-bar {
      background: #fff;
      border-bottom: 1px solid var(--border);
      padding: 8px 16px 0;
      display: flex;
      gap: 6px;
      overflow-x: auto;
      position: sticky;
      top: 63px;
      z-index: 19;
    }
    .tab-btn {
      background: transparent;
      border: 1px solid transparent;
      border-bottom: 3px solid transparent;
      border-radius: 8px 8px 0 0;
      padding: 9px 14px;
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      min-height: auto;
      white-space: nowrap;
    }
    .tab-btn:hover { color: var(--text); background: #fffbeb; }
    .tab-btn.active {
      color: var(--accent-dark);
      border-bottom-color: var(--accent);
      background: #fffbeb;
    }
    .tab-count {
      font-size: 0.75rem;
      background: #e5e7eb;
      color: #374151;
      padding: 1px 7px;
      border-radius: 999px;
      font-weight: 700;
    }
    .tab-btn.active .tab-count {
      background: var(--accent);
      color: #fff;
    }
    .tab-wrap {
      display: inline-flex;
      align-items: center;
      position: relative;
    }
    .tab-del {
      background: transparent;
      border: none;
      color: #9ca3af;
      min-height: 20px;
      padding: 0 4px;
      margin-left: -4px;
      margin-right: 4px;
      font-size: 0.85rem;
      line-height: 1;
      border-radius: 999px;
      cursor: pointer;
    }
    .tab-del:hover {
      background: #fee2e2;
      color: #dc2626;
    }

    main { max-width: 1440px; margin: 16px auto; padding: 0 16px 60px; }
    .kpis {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
      margin-bottom: 14px;
    }
    .kpi {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px 16px;
    }
    .kpi .label { font-size: 0.8rem; color: var(--muted); }
    .kpi .val { font-size: 1.35rem; font-weight: 700; margin-top: 4px; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
    }
    .page-title-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }
    .page-title-row h2 { margin: 0; font-size: 1.05rem; color: var(--accent-dark); }

    .filters {
      display: grid;
      grid-template-columns: 2fr 1fr auto;
      gap: 8px;
      margin-bottom: 14px;
    }
    @media (max-width: 768px) {
      .filters { grid-template-columns: 1fr 1fr; }
      #q { grid-column: 1 / -1; }
    }

    .table-wrap { overflow-x: auto; border: 1px solid var(--accent-dark); border-radius: 8px; }
    table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }
    thead th {
      background: var(--header-bg);
      color: var(--header-text);
      font-weight: 700;
      padding: 10px 10px;
      border-right: 1px solid rgba(255,255,255,0.35);
      border-bottom: 2px solid var(--accent-dark);
      text-align: left;
      white-space: nowrap;
      position: relative;
    }
    thead th:last-child { border-right: none; }
    .th-inner { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .col-filter-btn {
      background: #f3f4f6;
      color: #374151;
      border: 1px solid #9ca3af;
      border-radius: 3px;
      min-height: 20px;
      width: 22px;
      padding: 0;
      font-size: 0.72rem;
      line-height: 1;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }
    .col-filter-btn.active { background: #1f2937; color: #fff; border-color: #111827; }
    td {
      padding: 9px 10px;
      border-bottom: 1px solid var(--border);
      border-right: 1px solid #f1f5f9;
      text-align: left;
      white-space: nowrap;
    }
    td:last-child { border-right: none; }
    tbody tr:nth-child(even) { background: #fffbeb; }

    .col-dropdown {
      position: fixed;
      z-index: 80;
      background: #fff;
      border: 1px solid #d1d5db;
      border-radius: 10px;
      box-shadow: 0 12px 28px rgba(0,0,0,0.18);
      padding: 10px;
      width: 230px;
    }
    .col-dropdown select, .col-dropdown input {
      width: 100%;
      font-size: 0.88rem;
      padding: 7px 9px;
      margin-bottom: 8px;
    }
    .col-dropdown-actions { display: flex; gap: 6px; justify-content: flex-end; }
    .col-dropdown-actions button { min-height: 32px; padding: 4px 10px; font-size: 0.82rem; }

    .badge {
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 700;
      white-space: nowrap;
    }
    .badge.Good, .badge.Active { background: var(--ok-bg); color: var(--ok-text); }
    .badge.Fair, .badge.Maintenance, .badge.Damaged, .badge.Disposed { background: var(--warn-bg); color: var(--warn-text); }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 50;
      background: rgba(0, 0, 0, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }
    .modal-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      width: min(720px, 100%);
      max-height: 90vh;
      overflow-y: auto;
    }
    .modal-box.narrow { width: min(440px, 100%); }
    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }
    .form-grid .full { grid-column: 1 / -1; }
    @media (max-width: 600px) { .form-grid { grid-template-columns: 1fr; } }
    label { display: flex; flex-direction: column; gap: 4px; font-size: 0.85rem; color: var(--muted); }
    .modal-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 16px; flex-wrap: wrap; }
    .logo-preview-box {
      border: 1px dashed var(--border);
      border-radius: 10px;
      padding: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 110px;
      background: #fafafa;
      margin: 10px 0 14px;
    }
    .logo-preview-box img { max-height: 84px; max-width: 100%; object-fit: contain; }

    .asset-thumb {
      width: 48px;
      height: 36px;
      object-fit: cover;
      border-radius: 6px;
      border: 1px solid var(--border);
      cursor: pointer;
      background: #fff;
      display: block;
    }
    .photo-upload-box {
      border: 1px dashed var(--border);
      border-radius: 10px;
      padding: 12px;
      background: #fafafa;
      display: flex;
      align-items: center;
      gap: 14px;
      flex-wrap: wrap;
    }
    .photo-preview {
      width: 110px;
      height: 82px;
      object-fit: cover;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #fff;
    }
    .photo-viewer-box img {
      max-width: 100%;
      max-height: 72vh;
      object-fit: contain;
      border-radius: 8px;
      display: block;
      margin: 0 auto;
    }


    .color-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 12px;
    }
    .color-row input[type="color"] {
      width: 100%;
      height: 38px;
      padding: 2px 4px;
      cursor: pointer;
    }
    .preset-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-top: 8px;
    }
    .preset-btn {
      width: 28px;
      height: 28px;
      min-height: 28px;
      padding: 0;
      border-radius: 50%;
      border: 2px solid #fff;
      box-shadow: 0 0 0 1px #cbd5e1;
      cursor: pointer;
    }
    .preset-btn:hover { transform: scale(1.1); }

    .hidden { display: none !important; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <img id="headerLogo" class="brand-logo hidden" alt="Company Logo" />
      <h1 id="companyTitle">Fixed Assets Register</h1>
    </div>
    <div class="toolbar">
      <button type="button" id="btnLang">EN / မြန်မာ</button>
      <button type="button" id="btnLogo">Logo &amp; Theme</button>
      <button type="button" id="btnExportCsv">Export Excel</button>
      <button type="button" id="btnImportCsv">Import Excel / CSV</button>
      <button type="button" id="btnBackup">Backup JSON</button>
      <button type="button" id="btnRestore">Restore JSON</button>
      <input type="file" id="logoFile" accept="image/*" hidden />
      <input type="file" id="bgImageFile" accept="image/*" hidden />
      <input type="file" id="assetPhotoFile" accept="image/*" hidden />
      <input type="file" id="csvFile" accept=".xlsx,.xls,.csv,text/csv,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet,application/vnd.ms-excel" hidden />
      <input type="file" id="jsonFile" accept=".json,application/json" hidden />
    </div>
  </header>

  <nav id="categoryTabs" class="tabs-bar" aria-label="Asset Categories"></nav>

  <main>
    <section class="kpis">
      <div class="kpi"><div class="label" id="kpiCountLabel">Total Rows</div><div class="val" id="kpiCount">0</div></div>
      <div class="kpi"><div class="label" id="kpiQtyLabel">Total Qty</div><div class="val" id="kpiQty">0</div></div>
      <div class="kpi"><div class="label" id="kpiCostLabel">Purchase Amount</div><div class="val" id="kpiCost">0</div></div>
    </section>

    <section class="card">
      <div class="page-title-row">
        <h2 id="activeCategoryTitle">All Assets</h2>
        <button type="button" class="primary" id="btnAddCategoryAsset">+ Add Asset</button>
      </div>

      <div class="filters">
        <input id="q" placeholder="Search Asset ID, Model/Serial, User, Location, Remarks..." />
        <select id="filterCond"><option value="">All Conditions</option></select>
        <button type="button" id="btnClear">Clear Filters</button>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th id="thPhoto">Photo</th>
              <th><div class="th-inner"><span id="thSr">Sr No</span><button type="button" class="col-filter-btn" data-col="sr">▾</button></div></th>
              <th><div class="th-inner"><span id="thCode">Asset ID / Code</span><button type="button" class="col-filter-btn" data-col="code">▾</button></div></th>
              <th><div class="th-inner"><span id="thCat">Category / Asset Type</span><button type="button" class="col-filter-btn" data-col="category">▾</button></div></th>
              <th><div class="th-inner"><span id="thSerial">Serial Number / Model</span><button type="button" class="col-filter-btn" data-col="serialModel">▾</button></div></th>
              <th><div class="th-inner"><span id="thQty">Qty</span><button type="button" class="col-filter-btn" data-col="qty">▾</button></div></th>
              <th><div class="th-inner"><span id="thUser">User</span><button type="button" class="col-filter-btn" data-col="user">▾</button></div></th>
              <th><div class="th-inner"><span id="thLoc">Department / Location</span><button type="button" class="col-filter-btn" data-col="location">▾</button></div></th>
              <th><div class="th-inner"><span id="thDate">Purchase Date</span><button type="button" class="col-filter-btn" data-col="purchaseDate">▾</button></div></th>
              <th><div class="th-inner"><span id="thAmount">Purchase Amount (MMK / USD)</span><button type="button" class="col-filter-btn" data-col="amount">▾</button></div></th>
              <th><div class="th-inner"><span id="thUsingTime">Using Time</span><button type="button" class="col-filter-btn" data-col="usingTime">▾</button></div></th>
              <th><div class="th-inner"><span id="thDuration">Duration Years</span><button type="button" class="col-filter-btn" data-col="durationYears">▾</button></div></th>
              <th><div class="th-inner"><span id="thCond">Current Condition</span><button type="button" class="col-filter-btn" data-col="condition">▾</button></div></th>
              <th><div class="th-inner"><span id="thRemarks">Remarks / Vouchers</span><button type="button" class="col-filter-btn" data-col="remarks">▾</button></div></th>
              <th id="thActions">Actions</th>
            </tr>
          </thead>
          <tbody id="tbody"></tbody>
        </table>
      </div>
    </section>
  </main>

  <div id="colDropdown" class="col-dropdown hidden">
    <div id="colDropdownTitle" style="font-weight:700;font-size:0.85rem;margin-bottom:6px;">Filter Column</div>
    <select id="colFilterSelect"></select>
    <input id="colFilterText" placeholder="Contains..." />
    <div class="col-dropdown-actions">
      <button type="button" id="colFilterClear">Reset</button>
      <button type="button" class="primary" id="colFilterApply">Apply</button>
    </div>
  </div>

  <!-- Company Logo Modal -->
  <div id="logoModal" class="modal-backdrop hidden">
    <div class="modal-box narrow">
      <h2 style="margin-top:0">Company Logo &amp; Background</h2>
      <label>Register Title
        <input id="fTitle" placeholder="Fixed Assets Register" />
      </label>
      <div class="logo-preview-box">
        <img id="logoPreview" class="hidden" alt="Preview" />
        <span id="logoEmpty" style="color:#6b7280;font-size:0.88rem;">No logo uploaded</span>
      </div>
      <div style="display:flex;gap:8px;margin-bottom:12px;">
        <button type="button" id="btnChooseLogo">Choose Logo</button>
        <button type="button" class="danger" id="btnRemoveLogo">Remove Logo</button>
      </div>
      <label style="margin-bottom:12px;">Logo URL (လင့်ခ်ဖြင့် ထည့်ရန်)
        <input id="fLogoUrl" type="url" placeholder="https://example.com/logo.png" />
      </label>
      <div class="color-row">
        <label>Background Color
          <input type="color" id="fBgColor" value="#f4f6f9" />
        </label>
        <label>Header / Accent Color
          <input type="color" id="fAccentColor" value="#d97706" />
        </label>
      </div>
      <div style="font-size:0.82rem;color:#6b7280;margin-top:10px;">Quick Color Themes:</div>
      <div class="preset-row">
        <button type="button" class="preset-btn" title="Amber" style="background:#d97706" data-bg="#f4f6f9" data-accent="#d97706"></button>
        <button type="button" class="preset-btn" title="Blue" style="background:#2563eb" data-bg="#eff6ff" data-accent="#2563eb"></button>
        <button type="button" class="preset-btn" title="Emerald" style="background:#059669" data-bg="#ecfdf5" data-accent="#059669"></button>
        <button type="button" class="preset-btn" title="Indigo" style="background:#4f46e5" data-bg="#eef2ff" data-accent="#4f46e5"></button>
        <button type="button" class="preset-btn" title="Slate" style="background:#334155" data-bg="#f1f5f9" data-accent="#334155"></button>
        <button type="button" class="preset-btn" title="Rose" style="background:#e11d48" data-bg="#fff1f2" data-accent="#e11d48"></button>
      </div>
      <div style="margin-top:14px;">
        <label>Background Image (နောက်ခံပုံ)</label>
        <div class="bg-preview-box">
          <img id="bgPreview" class="hidden" alt="Background Preview" />
          <span id="bgEmpty" style="color:#6b7280;font-size:0.85rem;">No background image</span>
        </div>
        <div style="display:flex;gap:8px;">
          <button type="button" id="btnChooseBg">Choose BG Image</button>
          <button type="button" class="danger" id="btnRemoveBg">Remove BG</button>
        </div>
      <label style="margin-top:10px;">Background Image URL (နောက်ခံပုံ လင့်ခ်)
        <input id="fBgUrl" type="url" placeholder="https://example.com/background.jpg" />
      </label>
      </div>
      <div class="modal-actions" style="justify-content:flex-end;margin-top:16px;">
        <button type="button" id="btnLogoCancel">Cancel</button>
        <button type="button" class="primary" id="btnLogoSave">Save</button>
      </div>
    </div>
  </div>

  <!-- Photo Viewer Modal -->
  <div id="photoViewerModal" class="modal-backdrop hidden">
    <div class="modal-box photo-viewer-box" style="width:min(780px,100%);">
      <h2 id="photoViewerTitle" style="margin-top:0">Asset Photo</h2>
      <img id="photoViewerImg" alt="Full Asset Photo" />
      <div class="modal-actions">
        <button type="button" class="primary" id="btnClosePhotoViewer">Close</button>
      </div>
    </div>
  </div>

  <!-- Asset Modal -->
  <div id="assetModal" class="modal-backdrop hidden">
    <div class="modal-box">
      <form id="assetForm">
        <h2 id="modalTitle" style="margin-top:0">Add Fixed Asset</h2>
        <input type="hidden" id="editId" />
        <div class="form-grid">
          <label>Asset ID / Code *<input id="fCode" required placeholder="AST-001" /></label>
          <label>Category / Asset Type *<input id="fCat" required list="catList" placeholder="IT Equipment / Vehicle" /></label>
          <datalist id="catList">
            <option value="IT Equipment"></option>
            <option value="Office Furniture"></option>
            <option value="Vehicle"></option>
            <option value="Machinery"></option>
          </datalist>
          <label class="full">Serial Number / Model<input id="fSerial" placeholder="Dell Latitude 5430 / SN-12345" /></label>
          <label>Qty *<input id="fQty" type="number" min="1" step="1" value="1" required /></label>
          <label>User<input id="fUser" placeholder="Employee Name" /></label>
          <label>Department / Location<input id="fLoc" placeholder="Admin / Yangon HO" /></label>
          <label>Purchase Date *<input id="fDate" type="date" required /></label>
          <label>Purchase Amount (MMK / USD) *<input id="fAmount" type="text" required placeholder="1,500,000 MMK or 850 USD" /></label>
          <label>Current Condition *
            <input id="fCond" required list="condList" placeholder="Good / Fair / Damaged / Disposed" />
          </label>
          <datalist id="condList">
            <option value="Good"></option>
            <option value="Fair"></option>
            <option value="Damaged"></option>
            <option value="Disposed"></option>
          </datalist>
          <div class="full">
            <label>Asset Photo (ပစ္စည်းဓာတ်ပုံ)</label>
            <div class="photo-upload-box">
              <img id="fPhotoPreview" class="photo-preview hidden" alt="Asset Photo Preview" />
              <span id="fPhotoEmpty" style="color:#6b7280;font-size:0.85rem;">No photo selected</span>
              <div style="display:flex;gap:8px;flex-wrap:wrap;margin-left:auto;">
                <button type="button" id="btnChoosePhoto">Choose Photo</button>
                <button type="button" class="danger" id="btnRemovePhoto">Remove</button>
              </div>
            </div>
            <label style="margin-top:8px;">Photo URL (ဓာတ်ပုံ လင့်ခ်)
              <input id="fPhotoUrl" type="url" placeholder="https://example.com/asset-photo.jpg" />
            </label>
          </div>
          <label class="full">Remarks / Vouchers<input id="fRemarks" placeholder="Voucher #1234, warranty note..." /></label>
        </div>
        <div class="modal-actions">
          <button type="button" id="btnCancel">Cancel</button>
          <button type="submit" class="primary">Save</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    (function () {
      const STORAGE_KEY = "fixed_assets_excel_v2";
      const BRAND_KEY = "fixed_assets_brand_v1";
      const DEFAULT_CATEGORIES = ["IT Equipment", "Office Furniture", "Vehicle", "Machinery"];
      const $ = (id) => document.getElementById(id);

      const HIDDEN_CATS_KEY = "fixed_assets_hidden_cats_v1";
      let hiddenCategories = [];
      try {
        const hRaw = localStorage.getItem(HIDDEN_CATS_KEY);
        if (hRaw) hiddenCategories = JSON.parse(hRaw);
      } catch (e) { hiddenCategories = []; }
      if (!Array.isArray(hiddenCategories)) hiddenCategories = [];

      function saveHiddenCats() {
        try { localStorage.setItem(HIDDEN_CATS_KEY, JSON.stringify(hiddenCategories)); } catch (e) {}
      }

      let assets = [];
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) assets = JSON.parse(raw);
      } catch (e) { assets = []; }
      if (!Array.isArray(assets)) assets = [];

      let brand = { title: "Fixed Assets Register", logoDataUrl: "", bgColor: "#f4f6f9", accentColor: "#d97706", bgImageDataUrl: "" };
      try {
        const bRaw = localStorage.getItem(BRAND_KEY);
        if (bRaw) brand = Object.assign(brand, JSON.parse(bRaw));
      } catch (e) {}


      const LANG_KEY = "fixed_assets_lang_v1";
      let lang = "en";
      try {
        const savedLang = localStorage.getItem(LANG_KEY);
        if (savedLang === "my" || savedLang === "en") lang = savedLang;
      } catch (e) {}

      const I18N = {
        en: {
          btnLang: "မြန်မာ",
          btnLogo: "Logo & Theme",
          btnExportCsv: "Export Excel",
          btnImportCsv: "Import Excel / CSV",
          btnBackup: "Backup JSON",
          btnRestore: "Restore JSON",
          allAssets: "All Assets",
          totalRows: "Total Rows",
          rowsSuffix: " Rows",
          totalQty: "Total Qty",
          purchaseAmt: "Purchase Amount",
          addAsset: "+ Add Asset",
          addPrefix: "+ Add ",
          searchPlaceholder: "Search Asset ID, Model/Serial, User, Location, Remarks...",
          allCond: "All Conditions",
          clearFilters: "Clear Filters",
          thPhoto: "Photo",
          thSr: "Sr No",
          thCode: "Asset ID / Code",
          thCat: "Category / Asset Type",
          thSerial: "Serial Number / Model",
          thQty: "Qty",
          thUser: "User",
          thLoc: "Department / Location",
          thDate: "Purchase Date",
          thAmount: "Purchase Amount (MMK / USD)",
          thUsingTime: "Using Time",
          thDuration: "Duration Years",
          thCond: "Current Condition",
          thRemarks: "Remarks / Vouchers",
          thActions: "Actions",
          edit: "Edit",
          del: "Del",
          emptyRow: "No records in this category. Click ",
          emptyRowEnd: " to add one.",
          confirmDel: "Delete this asset?",
          confirmDelCat: "Remove category tab \"{cat}\"? Assets inside will move to All Assets / Uncategorized.",
          delCatTitle: "Delete category"
        },
        my: {
          btnLang: "English",
          btnLogo: "လိုဂိုနှင့် အပြင်အဆင်",
          btnExportCsv: "Excel ထုတ်မည်",
          btnImportCsv: "Excel / CSV သွင်းမည်",
          btnBackup: "Backup သိမ်းမည်",
          btnRestore: "ပြန်ထည့်မည်",
          allAssets: "ပစ္စည်းအားလုံး",
          totalRows: "စုစုပေါင်းအရေအတွက်",
          rowsSuffix: " ခု",
          totalQty: "စုစုပေါင်း အရေအတွက် (Qty)",
          purchaseAmt: "ဝယ်ယူမှုတန်ဖိုး စုစုပေါင်း",
          addAsset: "+ ပစ္စည်းအသစ်ထည့်မည်",
          addPrefix: "+ အသစ်ထည့်မည် - ",
          searchPlaceholder: "Asset ID၊ မော်ဒယ်၊ အသုံးပြုသူ၊ နေရာ၊ မှတ်ချက် ရှာရန်...",
          allCond: "အခြေအနေအားလုံး",
          clearFilters: "Filter ရှင်းမည်",
          thPhoto: "ဓာတ်ပုံ",
          thSr: "စဉ်",
          thCode: "Asset ID / ကုဒ်",
          thCat: "အမျိုးအစား",
          thSerial: "Serial / မော်ဒယ်",
          thQty: "အရေအတွက်",
          thUser: "အသုံးပြုသူ",
          thLoc: "ဌာန / တည်နေရာ",
          thDate: "ဝယ်ယူသည့်ရက်စွဲ",
          thAmount: "ဝယ်ယူမှုတန်ဖိုး (MMK / USD)",
          thUsingTime: "သုံးစွဲချိန်",
          thDuration: "သက်တမ်း (နှစ်)",
          thCond: "လက်ရှိအခြေအနေ",
          thRemarks: "မှတ်ချက် / ဘောက်ချာ",
          thActions: "လုပ်ဆောင်ချက်",
          edit: "ပြင်မည်",
          del: "ဖျက်မည်",
          emptyRow: "ဤအမျိုးအစားတွင် စာရင်းမရှိသေးပါ။ ",
          emptyRowEnd: " ကိုနှိပ်၍ ထည့်နိုင်ပါသည်။",
          confirmDel: "ဤပစ္စည်းစာရင်းကို ဖျက်ရန် သေချာပါသလား?",
          confirmDelCat: "\"{cat}\" Category ကို ဖျက်မှာ သေချာပါသလား? ထဲက စာရင်းတွေက All Assets ထဲမှာ ကျန်နေပါမယ်။",
          delCatTitle: "Category ဖျက်မည်"
        }
      };

      function t(key) {
        return (I18N[lang] && I18N[lang][key]) ? I18N[lang][key] : I18N.en[key];
      }

      function applyLang() {
        document.documentElement.lang = lang;
        $("btnLang").textContent = t("btnLang");
        $("btnLogo").textContent = t("btnLogo");
        $("btnExportCsv").textContent = t("btnExportCsv");
        $("btnImportCsv").textContent = t("btnImportCsv");
        $("btnBackup").textContent = t("btnBackup");
        $("btnRestore").textContent = t("btnRestore");
        $("kpiQtyLabel").textContent = t("totalQty");
        $("kpiCostLabel").textContent = t("purchaseAmt");
        $("q").placeholder = t("searchPlaceholder");
        $("btnClear").textContent = t("clearFilters");
        ["thPhoto","thSr","thCode","thCat","thSerial","thQty","thUser","thLoc","thDate","thAmount","thUsingTime","thDuration","thCond","thRemarks","thActions"].forEach(function (id) {
          if ($(id)) $(id).textContent = t(id);
        });
      }

      $("btnLang").onclick = function () {
        lang = lang === "en" ? "my" : "en";
        try { localStorage.setItem(LANG_KEY, lang); } catch (e) {}
        applyLang();
        render();
      };

      let draftLogo = brand.logoDataUrl || "";
      let draftBgImage = brand.bgImageDataUrl || "";
      let draftPhoto = "";
      let activeCategory = "__ALL__";
      const colFilters = {};
      let activeFilterCol = null;

      function save() {
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(assets)); }
        catch (e) { alert("Browser storage error: " + e.message); }
      }

      function saveBrand() {
        try { localStorage.setItem(BRAND_KEY, JSON.stringify(brand)); }
        catch (e) { alert("Logo size is too large for browser storage."); }
      }

      function applyBrand() {
        const title = (brand.title || "Fixed Assets Register").trim();
        $("companyTitle").textContent = title;
        document.title = title;
        if (brand.bgColor) {
          document.documentElement.style.setProperty("--bg", brand.bgColor);
        }
        if (brand.bgImageDataUrl) {
          document.body.style.backgroundImage = 'url("' + brand.bgImageDataUrl + '")';
        } else {
          document.body.style.backgroundImage = "";
        }
        if (brand.accentColor) {
          document.documentElement.style.setProperty("--accent", brand.accentColor);
          document.documentElement.style.setProperty("--accent-dark", brand.accentColor);
          document.documentElement.style.setProperty("--header-bg", brand.accentColor);
        }
        if (brand.logoDataUrl) {
          $("headerLogo").src = brand.logoDataUrl;
          $("headerLogo").classList.remove("hidden");
        } else {
          $("headerLogo").removeAttribute("src");
          $("headerLogo").classList.add("hidden");
        }
      }

      function syncLogoPreview(url) {
        if (url) {
          $("logoPreview").src = url;
          $("logoPreview").classList.remove("hidden");
          $("logoEmpty").classList.add("hidden");
        } else {
          $("logoPreview").removeAttribute("src");
          $("logoPreview").classList.add("hidden");
          $("logoEmpty").classList.remove("hidden");
        }
      }

      function syncBgPreview(url) {
        if (url) {
          $("bgPreview").src = url;
          $("bgPreview").classList.remove("hidden");
          $("bgEmpty").classList.add("hidden");
        } else {
          $("bgPreview").removeAttribute("src");
          $("bgPreview").classList.add("hidden");
          $("bgEmpty").classList.remove("hidden");
        }
      }

      $("btnLogo").onclick = function () {
        draftLogo = brand.logoDataUrl || "";
        draftBgImage = brand.bgImageDataUrl || "";
        $("fTitle").value = brand.title || "Fixed Assets Register";
        $("fBgColor").value = brand.bgColor || "#f4f6f9";
        $("fAccentColor").value = brand.accentColor || "#d97706";
        syncLogoPreview(draftLogo);
        syncBgPreview(draftBgImage);
        $("fLogoUrl").value = (brand.logoDataUrl && /^https?:\/\//i.test(brand.logoDataUrl)) ? brand.logoDataUrl : "";
        $("fBgUrl").value = (brand.bgImageDataUrl && /^https?:\/\//i.test(brand.bgImageDataUrl)) ? brand.bgImageDataUrl : "";
        $("logoModal").classList.remove("hidden");
      };
      document.querySelectorAll(".preset-btn").forEach(function (btn) {
        btn.onclick = function () {
          $("fBgColor").value = btn.dataset.bg;
          $("fAccentColor").value = btn.dataset.accent;
        };
      });
      $("btnChooseLogo").onclick = function () { $("logoFile").click(); };
      $("logoFile").onchange = function (e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function () {
          draftLogo = String(reader.result || "");
          syncLogoPreview(draftLogo);
        };
        reader.readAsDataURL(file);
        e.target.value = "";
      };
      $("btnRemoveLogo").onclick = function () {
        draftLogo = "";
        syncLogoPreview("");
      };
      $("btnChooseBg").onclick = function () { $("bgImageFile").click(); };
      $("bgImageFile").onchange = function (e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function () {
          draftBgImage = String(reader.result || "");
          syncBgPreview(draftBgImage);
        };
        reader.readAsDataURL(file);
        e.target.value = "";
      };
      $("btnRemoveBg").onclick = function () {
        draftBgImage = "";
        syncBgPreview("");
      };
      $("fLogoUrl").addEventListener("input", function () {
        const u = $("fLogoUrl").value.trim();
        draftLogo = u;
        syncLogoPreview(draftLogo);
      });
      $("fBgUrl").addEventListener("input", function () {
        const u = $("fBgUrl").value.trim();
        draftBgImage = u;
        syncBgPreview(draftBgImage);
      });
      $("fPhotoUrl").addEventListener("input", function () {
        const u = $("fPhotoUrl").value.trim();
        draftPhoto = u;
        syncPhotoPreview(draftPhoto);
      });
      $("btnLogoCancel").onclick = function () { $("logoModal").classList.add("hidden"); };
      $("btnLogoSave").onclick = function () {
        const logoUrlVal = $("fLogoUrl").value.trim();
        const bgUrlVal = $("fBgUrl").value.trim();
        brand.title = ($("fTitle").value || "Fixed Assets Register").trim();
        brand.logoDataUrl = logoUrlVal || draftLogo;
        brand.bgImageDataUrl = bgUrlVal || draftBgImage;
        brand.bgColor = $("fBgColor").value || "#f4f6f9";
        brand.accentColor = $("fAccentColor").value || "#d97706";
        saveBrand();
        applyBrand();
        $("logoModal").classList.add("hidden");
      };

      function esc(s) {
        return String(s == null ? "" : s).replace(/[&<>"']/g, function (m) {
          return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m];
        });
      }

      function uid() {
        return (window.crypto && crypto.randomUUID)
          ? crypto.randomUUID()
          : (Date.now() + "_" + Math.random().toString(36).slice(2));
      }

      function calcTimeMetrics(purchaseDate) {
        if (!purchaseDate) return { usingTime: "-", durationYears: "0.0" };
        const start = new Date(purchaseDate + "T00:00:00");
        if (isNaN(start.getTime())) return { usingTime: "-", durationYears: "0.0" };
        const now = new Date();
        let years = now.getFullYear() - start.getFullYear();
        let months = now.getMonth() - start.getMonth();
        if (now.getDate() < start.getDate()) months--;
        if (months < 0) { years--; months += 12; }
        years = Math.max(0, years);
        months = Math.max(0, months);
        const totalDays = Math.max(0, (now.getTime() - start.getTime()) / (1000 * 60 * 60 * 24));
        return {
          usingTime: years + "y " + months + "m",
          durationYears: (totalDays / 365.25).toFixed(1)
        };
      }

      function parseAmountNum(val) {
        const m = String(val || "").replace(/,/g, "").match(/-?\d+(\.\d+)?/);
        return m ? Number(m[0]) : 0;
      }

      function getRowFields(a, idx) {
        const t = calcTimeMetrics(a.purchaseDate);
        return {
          sr: String(idx + 1),
          code: a.code || "",
          category: a.category || "",
          serialModel: a.serialModel || "",
          qty: String(Number(a.qty) || 1),
          user: a.user || "",
          location: a.location || "",
          purchaseDate: a.purchaseDate || "",
          amount: a.amount || "",
          usingTime: t.usingTime,
          durationYears: t.durationYears,
          condition: a.condition || "Good",
          remarks: a.remarks || ""
        };
      }

      function getAllCategories() {
        const set = new Set(DEFAULT_CATEGORIES);
        assets.forEach((a) => {
          const c = (a.category || "").trim();
          if (c) set.add(c);
        });
        return Array.from(set).filter((c) => !hiddenCategories.includes(c));
      }

      window.__deleteCategory = function (catName) {
        const msg = t("confirmDelCat").replace("{cat}", catName);
        if (!confirm(msg)) return;
        if (!hiddenCategories.includes(catName)) {
          hiddenCategories.push(catName);
          saveHiddenCats();
        }
        assets.forEach((a) => {
          if ((a.category || "").trim() === catName) {
            a.category = "";
          }
        });
        save();
        if (activeCategory === catName) activeCategory = "__ALL__";
        render();
      };

      function renderTabs() {
        const cats = getAllCategories();
        if (activeCategory !== "__ALL__" && !cats.includes(activeCategory)) {
          activeCategory = "__ALL__";
        }
        const counts = {};
        assets.forEach((a) => {
          const c = (a.category || "").trim();
          counts[c] = (counts[c] || 0) + 1;
        });

        let html = '<div class="tab-wrap"><button type="button" class="tab-btn ' + (activeCategory === "__ALL__" ? "active" : "") + '" data-cat="__ALL__">' +
          '<span>' + esc(t('allAssets')) + '</span><span class="tab-count">' + assets.length + '</span></button></div>';

        cats.forEach((c) => {
          html += '<div class="tab-wrap">' +
            '<button type="button" class="tab-btn ' + (activeCategory === c ? "active" : "") + '" data-cat="' + esc(c) + '">' +
              '<span>' + esc(c) + '</span><span class="tab-count">' + (counts[c] || 0) + '</span>' +
            '</button>' +
            '<button type="button" class="tab-del" title="' + esc(t("delCatTitle")) + '" data-del-cat="' + esc(c) + '">×</button>' +
          '</div>';
        });

        $("categoryTabs").innerHTML = html;

        // Sync datalist
        $("catList").innerHTML = cats.map((c) => '<option value="' + esc(c) + '"></option>').join("");

        document.querySelectorAll(".tab-btn").forEach((btn) => {
          btn.addEventListener("click", function () {
            activeCategory = btn.dataset.cat;
            render();
          });
        });
        document.querySelectorAll(".tab-del").forEach((btn) => {
          btn.addEventListener("click", function (e) {
            e.stopPropagation();
            const catName = btn.dataset.delCat || "";
            if (catName) window.__deleteCategory(catName);
          });
        });
      }

      function refreshConditionOptions(scopeAssets) {
        const conds = Array.from(new Set(scopeAssets.map((a) => a.condition).filter(Boolean))).sort();
        const curCond = $("filterCond").value;
        $("filterCond").innerHTML = '<option value="">' + esc(t("allCond")) + '</option>' +
          conds.map((c) => '<option ' + (c === curCond ? "selected" : "") + '>' + esc(c) + '</option>').join("");
      }

      function syncPhotoPreview(url) {
        if (url) {
          $("fPhotoPreview").src = url;
          $("fPhotoPreview").classList.remove("hidden");
          $("fPhotoEmpty").classList.add("hidden");
        } else {
          $("fPhotoPreview").removeAttribute("src");
          $("fPhotoPreview").classList.add("hidden");
          $("fPhotoEmpty").classList.remove("hidden");
        }
      }

      $("btnChoosePhoto").onclick = function () { $("assetPhotoFile").click(); };
      $("assetPhotoFile").onchange = function (e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function () {
          draftPhoto = String(reader.result || "");
          syncPhotoPreview(draftPhoto);
        };
        reader.readAsDataURL(file);
        e.target.value = "";
      };
      $("btnRemovePhoto").onclick = function () {
        draftPhoto = "";
        syncPhotoPreview("");
      };

      window.__viewPhoto = function (id) {
        const item = assets.find((x) => x.id === id);
        if (!item || !item.photoDataUrl) return;
        $("photoViewerTitle").textContent = (item.code || "Asset") + (item.category ? " - " + item.category : "");
        $("photoViewerImg").src = item.photoDataUrl;
        $("photoViewerModal").classList.remove("hidden");
      };
      $("btnClosePhotoViewer").onclick = function () { $("photoViewerModal").classList.add("hidden"); };

      function render() {
        renderTabs();
        const scopeAssets = activeCategory === "__ALL__"
          ? assets
          : assets.filter((a) => (a.category || "").trim() === activeCategory);

        refreshConditionOptions(scopeAssets);

        $("activeCategoryTitle").textContent = activeCategory === "__ALL__" ? t("allAssets") : activeCategory;
        $("kpiCountLabel").textContent = activeCategory === "__ALL__" ? t("totalRows") : (activeCategory + t("rowsSuffix"));
        $("btnAddCategoryAsset").textContent = activeCategory === "__ALL__" ? t("addAsset") : (t("addPrefix") + activeCategory);

        const q = $("q").value.trim().toLowerCase();
        const cond = $("filterCond").value;

        const enriched = scopeAssets.map((a, idx) => ({ raw: a, f: getRowFields(a, idx) }));
        const filtered = enriched.filter(({ f }) => {
          if (cond && f.condition !== cond) return false;
          if (q) {
            const hay = Object.values(f).join(" ").toLowerCase();
            if (!hay.includes(q)) return false;
          }
          for (const [col, rule] of Object.entries(colFilters)) {
            const val = String(f[col] || "");
            if (rule.exact && val !== rule.exact) return false;
            if (rule.text && !val.toLowerCase().includes(rule.text.toLowerCase())) return false;
          }
          return true;
        });

        const totalQty = scopeAssets.reduce((s, a) => s + (Number(a.qty) || 1), 0);
        const totalAmt = scopeAssets.reduce((s, a) => s + parseAmountNum(a.amount), 0);
        $("kpiCount").textContent = scopeAssets.length;
        $("kpiQty").textContent = totalQty.toLocaleString();
        $("kpiCost").textContent = totalAmt.toLocaleString();

        document.querySelectorAll(".col-filter-btn").forEach((btn) => {
          const r = colFilters[btn.dataset.col];
          btn.classList.toggle("active", !!(r && (r.exact || r.text)));
        });

        if (!filtered.length) {
          $("tbody").innerHTML = '<tr><td colspan="15" style="text-align:center;color:#6b7280;padding:24px;">' + esc(t("emptyRow")) + '"' + esc(activeCategory === "__ALL__" ? t("addAsset") : (t("addPrefix") + activeCategory)) + '"' + esc(t("emptyRowEnd")) + '</td></tr>';
          return;
        }

        $("tbody").innerHTML = filtered.map(({ raw: a, f }) => {
          const photoCell = a.photoDataUrl
            ? '<img src="' + a.photoDataUrl + '" class="asset-thumb" alt="Photo" onclick="window.__viewPhoto(\'' + a.id + '\')" />'
            : '<span style="color:#9ca3af;font-size:0.78rem;">-</span>';
          return '<tr>' +
            '<td>' + photoCell + '</td>' +
            '<td>' + esc(f.sr) + '</td>' +
            '<td><strong>' + esc(f.code) + '</strong></td>' +
            '<td>' + esc(f.category) + '</td>' +
            '<td>' + esc(f.serialModel || "-") + '</td>' +
            '<td>' + esc(f.qty) + '</td>' +
            '<td>' + esc(f.user || "-") + '</td>' +
            '<td>' + esc(f.location || "-") + '</td>' +
            '<td>' + esc(f.purchaseDate || "-") + '</td>' +
            '<td>' + esc(f.amount || "-") + '</td>' +
            '<td>' + esc(f.usingTime) + '</td>' +
            '<td>' + esc(f.durationYears) + '</td>' +
            '<td><span class="badge ' + esc(f.condition) + '">' + esc(f.condition) + '</span></td>' +
            '<td>' + esc(f.remarks || "-") + '</td>' +
            '<td>' +
              '<button type="button" onclick="window.__editAsset(\'' + a.id + '\')">' + esc(t("edit")) + '</button> ' +
              '<button type="button" class="danger" onclick="window.__deleteAsset(\'' + a.id + '\')">' + esc(t("del")) + '</button>' +
            '</td>' +
          '</tr>';
        }).join("");
      }

      document.querySelectorAll(".col-filter-btn").forEach((btn) => {
        btn.addEventListener("click", function (e) {
          e.stopPropagation();
          const col = btn.dataset.col;
          activeFilterCol = col;
          const scopeAssets = activeCategory === "__ALL__"
            ? assets
            : assets.filter((a) => (a.category || "").trim() === activeCategory);
          const vals = Array.from(new Set(scopeAssets.map((a, i) => getRowFields(a, i)[col]).filter(Boolean))).sort();
          const cur = colFilters[col] || {};
          $("colDropdownTitle").textContent = "Filter: " + btn.parentElement.querySelector("span").textContent;
          $("colFilterSelect").innerHTML = '<option value="">(All Values)</option>' +
            vals.map((v) => '<option value="' + esc(v) + '" ' + (cur.exact === v ? "selected" : "") + '>' + esc(v) + '</option>').join("");
          $("colFilterText").value = cur.text || "";
          const rect = btn.getBoundingClientRect();
          const dd = $("colDropdown");
          dd.classList.remove("hidden");
          const left = Math.min(window.innerWidth - 246, Math.max(8, rect.left - 180));
          dd.style.left = left + "px";
          dd.style.top = (rect.bottom + 6) + "px";
        });
      });

      $("colFilterApply").onclick = function () {
        if (!activeFilterCol) return;
        const exact = $("colFilterSelect").value;
        const text = $("colFilterText").value.trim();
        if (!exact && !text) delete colFilters[activeFilterCol];
        else colFilters[activeFilterCol] = { exact, text };
        $("colDropdown").classList.add("hidden");
        render();
      };
      $("colFilterClear").onclick = function () {
        if (activeFilterCol) delete colFilters[activeFilterCol];
        $("colDropdown").classList.add("hidden");
        render();
      };
      document.addEventListener("click", function (e) {
        if (!$("colDropdown").contains(e.target) && !e.target.classList.contains("col-filter-btn")) {
          $("colDropdown").classList.add("hidden");
        }
      });

      function openModal(item) {
        $("modalTitle").textContent = item ? ("Edit " + (item.category || "Fixed Asset")) : (activeCategory !== "__ALL__" ? ("Add " + activeCategory) : "Add Fixed Asset");
        $("editId").value = item ? item.id : "";
        $("fCode").value = item ? (item.code || "") : "";
        $("fCat").value = item ? (item.category || "") : (activeCategory !== "__ALL__" ? activeCategory : "");
        $("fSerial").value = item ? (item.serialModel || "") : "";
        $("fQty").value = item && item.qty != null ? item.qty : 1;
        $("fUser").value = item ? (item.user || "") : "";
        $("fLoc").value = item ? (item.location || "") : "";
        $("fDate").value = item && item.purchaseDate ? item.purchaseDate : new Date().toISOString().slice(0, 10);
        $("fAmount").value = item ? (item.amount || "") : "";
        $("fCond").value = item ? (item.condition || "Good") : "Good";
        $("fRemarks").value = item ? (item.remarks || "") : "";
        draftPhoto = item ? (item.photoDataUrl || "") : "";
        syncPhotoPreview(draftPhoto);
        $("fPhotoUrl").value = (item && item.photoDataUrl && /^https?:\/\//i.test(item.photoDataUrl)) ? item.photoDataUrl : "";
        $("assetModal").classList.remove("hidden");
      }

      window.__editAsset = function (id) { openModal(assets.find((x) => x.id === id) || null); };
      window.__deleteAsset = function (id) {
        if (!confirm(t("confirmDel"))) return;
        assets = assets.filter((x) => x.id !== id);
        save();
        render();
      };

      $("btnAddCategoryAsset").onclick = function () { openModal(null); };
      $("btnCancel").onclick = function () { $("assetModal").classList.add("hidden"); };

      $("assetForm").onsubmit = function (e) {
        e.preventDefault();
        const id = $("editId").value || uid();
        const record = {
          id: id,
          code: $("fCode").value.trim(),
          category: $("fCat").value.trim(),
          serialModel: $("fSerial").value.trim(),
          qty: Math.max(1, Number($("fQty").value) || 1),
          user: $("fUser").value.trim(),
          location: $("fLoc").value.trim(),
          purchaseDate: $("fDate").value,
          amount: $("fAmount").value.trim(),
          condition: $("fCond").value.trim() || "Good",
          remarks: $("fRemarks").value.trim(),
                    photoDataUrl: ($("fPhotoUrl").value.trim() || draftPhoto || "")
        };
        const idx = assets.findIndex((x) => x.id === id);
        if (idx >= 0) assets[idx] = record;
        else assets.push(record);
        save();
        if (record.category) {
          hiddenCategories = hiddenCategories.filter((c) => c !== record.category);
          saveHiddenCats();
          activeCategory = record.category;
        }
        render();
        $("assetModal").classList.add("hidden");
      };

      ["q", "filterCond"].forEach(function (id) { $(id).addEventListener("input", render); });
      $("btnClear").onclick = function () {
        $("q").value = ""; $("filterCond").value = "";
        Object.keys(colFilters).forEach((k) => delete colFilters[k]);
        render();
      };

      function downloadFile(name, content, type) {
        const blob = new Blob([content], { type: type });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url; a.download = name; a.click();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
      }

      $("btnExportCsv").onclick = function () {
        const scopeAssets = activeCategory === "__ALL__"
          ? assets
          : assets.filter((a) => (a.category || "").trim() === activeCategory);
        const headers = [
          "Sr No","Asset ID / Code","Category / Asset Type","Serial Number / Model",
          "Qty","User","Department / Location","Purchase Date",
          "Purchase Amount (MMK / USD)","Using Time","Duration Years",
          "Current Condition","Remarks / Vouchers","Has Photo"
        ];
        const suffix = activeCategory === "__ALL__" ? "all" : activeCategory.toLowerCase().replace(/[^a-z0-9]+/g, "-");

        if (window.XLSX) {
          const dataRows = scopeAssets.map(function (a, idx) {
            const f = getRowFields(a, idx);
            return [f.sr,f.code,f.category,f.serialModel,Number(f.qty) || 1,f.user,f.location,f.purchaseDate,f.amount,f.usingTime,f.durationYears,f.condition,f.remarks,a.photoDataUrl ? "Yes" : "No"];
          });
          const ws = XLSX.utils.aoa_to_sheet([headers].concat(dataRows));
          const wb = XLSX.utils.book_new();
          XLSX.utils.book_append_sheet(wb, ws, "Fixed Assets");
          XLSX.writeFile(wb, "fixed-assets-" + suffix + ".xlsx");
          return;
        }

        const lines = [headers.join(",")];
        scopeAssets.forEach(function (a, idx) {
          const f = getRowFields(a, idx);
          const row = [f.sr,f.code,f.category,f.serialModel,f.qty,f.user,f.location,f.purchaseDate,f.amount,f.usingTime,f.durationYears,f.condition,f.remarks,a.photoDataUrl ? "Yes" : "No"];
          lines.push(row.map((v) => '"' + String(v == null ? "" : v).replace(/"/g, '""') + '"').join(","));
        });
        downloadFile("fixed-assets-" + suffix + ".csv", "\uFEFF" + lines.join("\n"), "text/csv;charset=utf-8;");
      };

      function findVal(map, keywords) {
        const keys = Object.keys(map);
        for (let i = 0; i < keywords.length; i++) {
          const kw = keywords[i].toLowerCase();
          if (map[kw] !== undefined && map[kw] !== "") return map[kw];
        }
        for (let i = 0; i < keywords.length; i++) {
          const kw = keywords[i].toLowerCase();
          for (let j = 0; j < keys.length; j++) {
            if (keys[j].includes(kw) && map[keys[j]] !== "") return map[keys[j]];
          }
        }
        return "";
      }

      function normalizeDateStr(val) {
        const s = String(val || "").trim();
        if (!s) return "";
        if (/^\d{4}-\d{2}-\d{2}$/.test(s)) return s;
        const d = new Date(s);
        if (!isNaN(d.getTime())) return d.toISOString().slice(0, 10);
        return s;
      }

      function normalizeRow(rawMap, fallbackCategory) {
        const map = {};
        Object.keys(rawMap || {}).forEach(function (k) {
          map[String(k || "").trim().toLowerCase().replace(/\s+/g, " ")] = String(rawMap[k] == null ? "" : rawMap[k]).trim();
        });
        const code = findVal(map, ["asset id / code", "asset id", "asset code", "code", "id", "ကုဒ်"]);
        const category = findVal(map, ["category / asset type", "category", "asset type", "type", "အမျိုးအစား"]) || fallbackCategory || (activeCategory !== "__ALL__" ? activeCategory : "IT Equipment");
        const serialModel = findVal(map, ["serial number / model", "serial / model", "serial", "model", "description", "item name", "item", "name", "ပစ္စည်းအမည်", "မော်ဒယ်"]);
        const qtyRaw = findVal(map, ["qty", "quantity", "count", "အရေအတွက်"]);
        const user = findVal(map, ["user", "assigned to", "employee", "holder", "staff", "အသုံးပြုသူ", "ဝန်ထမ်း"]);
        const location = findVal(map, ["department / location", "department", "location", "dept", "branch", "office", "ဌာန", "တည်နေရာ"]);
        const purchaseDate = normalizeDateStr(findVal(map, ["purchase date", "buy date", "date", "acquired", "ရက်စွဲ", "ဝယ်ယူသည့်ရက်စွဲ"]));
        const amount = findVal(map, ["purchase amount (mmk / usd)", "purchase amount", "amount", "cost", "price", "value", "total", "တန်ဖိုး", "ဈေးနှုန်း"]);
        const condition = findVal(map, ["current condition", "condition", "status", "အခြေအနေ"]) || "Good";
        const remarks = findVal(map, ["remarks / vouchers", "remarks", "remark", "voucher", "note", "notes", "မှတ်ချက်", "ဘောက်ချာ"]);

        return {
          id: uid(),
          code: code,
          category: category,
          serialModel: serialModel,
          qty: Math.max(1, Number(String(qtyRaw).replace(/,/g, "")) || 1),
          user: user,
          location: location,
          purchaseDate: purchaseDate,
          amount: amount,
          condition: condition,
          remarks: remarks,
          photoDataUrl: ""
        };
      }

      function parseSheetRows(ws, sheetName) {
        const aoa = XLSX.utils.sheet_to_json(ws, { header: 1, defval: "", raw: false });
        if (!aoa || !aoa.length) return [];

        // Auto-detect header row among the first 10 rows
        let headerRowIdx = 0;
        let bestScore = -1;
        const headerHints = ["asset", "code", "id", "category", "type", "serial", "model", "item", "name", "qty", "user", "department", "location", "date", "amount", "cost", "price", "condition", "remark", "အမျိုးအစား", "ကုဒ်", "အရေအတွက်", "တန်ဖိုး", "ရက်စွဲ", "မှတ်ချက်"];
        for (let r = 0; r < Math.min(10, aoa.length); r++) {
          const row = aoa[r] || [];
          const nonEmpty = row.filter((c) => String(c || "").trim() !== "").length;
          if (nonEmpty < 2) continue;
          let score = 0;
          row.forEach((cell) => {
            const s = String(cell || "").toLowerCase();
            if (headerHints.some((h) => s.includes(h))) score += 2;
          });
          score += nonEmpty * 0.1;
          if (score > bestScore) {
            bestScore = score;
            headerRowIdx = r;
          }
        }

        const headers = (aoa[headerRowIdx] || []).map((h, i) => String(h || "").trim() || ("col_" + i));
        const out = [];
        for (let r = headerRowIdx + 1; r < aoa.length; r++) {
          const row = aoa[r] || [];
          const hasData = row.some((c) => String(c || "").trim() !== "");
          if (!hasData) continue;
          const rawMap = {};
          headers.forEach((h, i) => { rawMap[h] = row[i] != null ? row[i] : ""; });
          const rec = normalizeRow(rawMap, sheetName);
          if (rec.code || rec.serialModel || rec.user || rec.amount || rec.remarks) {
            out.push(rec);
          }
        }
        return out;
      }

      $("btnImportCsv").onclick = function () { $("csvFile").click(); };
      $("csvFile").onchange = function (e) {
        const file = e.target.files[0];
        if (!file) return;
        const name = (file.name || "").toLowerCase();
        const isExcel = name.endsWith(".xlsx") || name.endsWith(".xls");

        if (isExcel) {
          if (!window.XLSX) {
            alert("Excel library မဖတ်နိုင်သေးပါ။ အင်တာနက်ဖွင့်ပြီး ပြန်စမ်းပါ (သို့မဟုတ်) Excel မှ CSV (UTF-8) ပြောင်းပြီး တင်ပါ။");
            e.target.value = "";
            return;
          }
          const reader = new FileReader();
          reader.onload = function (ev) {
            try {
              const data = new Uint8Array(ev.target.result);
              const wb = XLSX.read(data, { type: "array", cellDates: true });
              let allImported = [];
              wb.SheetNames.forEach(function (sheetName) {
                const ws = wb.Sheets[sheetName];
                const rows = parseSheetRows(ws, sheetName);
                allImported = allImported.concat(rows);
              });
              if (!allImported.length) {
                alert("Excel ဖိုင်ထဲတွင် ထည့်သွင်းနိုင်သည့် စာရင်းမတွေ့ပါ။ Column ခေါင်းစဉ်များ (Asset ID, Category, Model, Qty, User, Location, Amount) စစ်ဆေးပေးပါ။");
              } else {
                assets = assets.concat(allImported);
                save();
                activeCategory = "__ALL__";
                render();
                alert(allImported.length + " row(s) imported successfully from " + wb.SheetNames.length + " sheet(s).");
              }
            } catch (err) {
              alert("Excel ဖိုင်ဖတ်မရပါ: " + err.message);
            }
            e.target.value = "";
          };
          reader.readAsArrayBuffer(file);
          return;
        }

        const reader = new FileReader();
        reader.onload = function () {
          const rows = String(reader.result || "").split(/\r?\n/).filter(Boolean);
          if (!rows.length) return;
          const headers = rows.shift().split(",").map((h) => h.replace(/^"|"$/g, "").trim());
          const imported = rows.map(function (line) {
            const vals = line.match(/("([^"]|"")*"|[^,]*)/g) || [];
            const v = (i) => (vals[i] || "").replace(/^"|"$/g, "").replace(/""/g, '"').trim();
            const rawMap = {};
            headers.forEach((h, i) => { rawMap[h] = v(i); });
            return normalizeRow(rawMap, "");
          }).filter((r) => r.code || r.serialModel || r.user || r.amount);
          assets = assets.concat(imported);
          save();
          activeCategory = "__ALL__";
          render();
          alert(imported.length + " row(s) imported successfully.");
          e.target.value = "";
        };
        reader.readAsText(file, "UTF-8");
      };

      $("btnBackup").onclick = function () {
        downloadFile("fixed-assets-backup.json", JSON.stringify({ brand: brand, assets: assets }, null, 2), "application/json");
      };

      $("btnRestore").onclick = function () { $("jsonFile").click(); };
      $("jsonFile").onchange = function (e) {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function () {
          try {
            const data = JSON.parse(String(reader.result || "{}"));
            if (Array.isArray(data.assets)) {
              assets = data.assets;
              save();
              if (data.brand && typeof data.brand === "object") {
                brand = Object.assign({ title: "Fixed Assets Register", logoDataUrl: "", bgColor: "#f4f6f9", accentColor: "#d97706", bgImageDataUrl: "" }, data.brand);
                saveBrand();
                applyBrand();
              }
              render();
              alert("Backup restored.");
            }
          } catch (err) { alert("Invalid backup file."); }
          e.target.value = "";
        };
        reader.readAsText(file, "UTF-8");
      };

      (function loadFromQueryUrl() {
        const params = new URLSearchParams(window.location.search || "");
        const dataUrl = params.get("data");
        if (!dataUrl) return;
        fetch(dataUrl)
          .then(function (res) {
            if (!res.ok) throw new Error("HTTP " + res.status);
            return res.text();
          })
          .then(function (txt) {
            const trimmed = txt.trim();
            if (trimmed.startsWith("{")) {
              const data = JSON.parse(trimmed);
              if (Array.isArray(data.assets)) assets = data.assets;
              if (data.brand && typeof data.brand === "object") {
                brand = Object.assign({ title: "Fixed Assets Register", logoDataUrl: "", bgColor: "#f4f6f9", accentColor: "#d97706", bgImageDataUrl: "" }, data.brand);
                saveBrand();
                applyBrand();
              }
              save();
              render();
            } else if (window.XLSX) {
              const wb = XLSX.read(trimmed, { type: "string" });
              let allImported = [];
              wb.SheetNames.forEach(function (sheetName) {
                allImported = allImported.concat(parseSheetRows(wb.Sheets[sheetName], sheetName));
              });
              if (allImported.length) {
                assets = allImported;
                save();
                render();
              }
            }
          })
          .catch(function (err) {
            console.warn("URL data load failed:", err);
