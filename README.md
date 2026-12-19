<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jumia — Inbound Rejections Dashboard</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ["Inter", "system-ui", "-apple-system", "BlinkMacSystemFont", "Segoe UI", "Roboto", "sans-serif"]
          },
          colors: {
            jumia: {
              orange: "#F68B1E",
              orangeDark: "#D9730D",
              orangeLight: "#FFF4E8",
              charcoal: "#1F242D",
              slate: "#4B5563",
              muted: "#6B7280",
              surface: "#F8F9FB",
              card: "#FFFFFF",
              border: "#E5E7EB"
            }
          },
          boxShadow: {
            soft: "0 1px 3px rgba(15, 23, 42, 0.05), 0 1px 2px rgba(15, 23, 42, 0.03)",
            card: "0 4px 14px rgba(15, 23, 42, 0.05)",
            modal: "0 20px 45px rgba(15, 23, 42, 0.16)"
          }
        }
      }
    };
  </script>
  <style>
    :root {
      --jumia-orange: #F68B1E;
      --jumia-orange-dark: #D9730D;
      --jumia-orange-light: #FFF4E8;
      --jumia-charcoal: #1F242D;
      --jumia-surface: #F8F9FB;
      --jumia-card: #FFFFFF;
      --jumia-border: #E5E7EB;
    }

    body {
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--jumia-surface);
      color: var(--jumia-charcoal);
      margin: 0;
      padding: 0;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }

    .custom-scroll::-webkit-scrollbar-track {
      background: #F1F5F9;
      border-radius: 9999px;
    }

    .custom-scroll::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }

    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }

    .bg-jumia-surface { background-color: var(--jumia-surface); }
    .bg-jumia-card { background-color: var(--jumia-card); }
    .bg-jumia-orange { background-color: var(--jumia-orange); }
    .bg-jumia-orangeDark { background-color: var(--jumia-orange-dark); }
    .bg-jumia-orangeLight { background-color: var(--jumia-orange-light); }
    .bg-jumia-charcoal { background-color: var(--jumia-charcoal); }
    .text-jumia-orange { color: var(--jumia-orange); }
    .text-jumia-orangeDark { color: var(--jumia-orange-dark); }
    .text-jumia-charcoal { color: var(--jumia-charcoal); }
    .border-jumia-border { border-color: var(--jumia-border); }
    .shadow-soft { box-shadow: 0 1px 3px rgba(15, 23, 42, 0.05), 0 1px 2px rgba(15, 23, 42, 0.03); }
    .shadow-card { box-shadow: 0 4px 14px rgba(15, 23, 42, 0.05); }
    .shadow-modal { box-shadow: 0 20px 45px rgba(15, 23, 42, 0.16); }

    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #FFFFFF !important;
      }
    }
  </style>
</head>
<body class="bg-jumia-surface text-jumia-charcoal antialiased min-h-screen flex flex-col">

  <!-- Top Navigation Header -->
  <header class="bg-jumia-card border-b border-jumia-border sticky top-0 z-30 shadow-soft no-print">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-wrap items-center justify-between gap-3 py-3">
        <!-- Brand & Title -->
        <div class="flex items-center gap-3">
          <div class="flex items-center gap-2 bg-jumia-orange text-white font-extrabold tracking-tight px-3 py-1.5 rounded-xl shadow-soft select-none">
            <span class="text-base leading-none">JUMIA</span>
            <span class="text-[10px] uppercase bg-white/20 px-1.5 py-0.5 rounded font-bold">OPS</span>
          </div>
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h1 class="text-base sm:text-lg font-bold text-jumia-charcoal tracking-tight">
                Inbound Rejections Dashboard
              </h1>
              <span id="dataSourceBadge" class="inline-flex items-center gap-1.5 text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-50 text-amber-800 border border-amber-200">
                <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
                Sample / Local
              </span>
            </div>
            <p class="text-xs text-gray-500">
              Outer Box Ledger · SKU Breakdown · Pending &amp; Picked Workflow · Retail &amp; Marketplace
            </p>
          </div>
        </div>

        <!-- Right Header Controls -->
        <div class="flex items-center gap-2 flex-wrap">
          <div id="signedInUserChip" class="hidden items-center gap-2 bg-gray-50 border border-jumia-border px-3 py-1.5 rounded-xl text-xs">
            <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
            <span id="signedInEmailText" class="font-semibold text-gray-800"></span>
            <span id="signedInRoleBadge" class="px-2 py-0.5 rounded-md bg-jumia-orangeLight text-jumia-orangeDark font-bold"></span>
            <button type="button" onclick="handleSignOut()" class="text-gray-500 hover:text-red-600 font-semibold ml-1 cursor-pointer">
              Sign Out
            </button>
          </div>

          <button
            id="headerSignInBtn"
            type="button"
            onclick="openSignInModal()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-jumia-charcoal text-white hover:bg-gray-800 transition cursor-pointer"
          >
            <span>Sign In (@jumia.com)</span>
          </button>

          <button
            id="addBoxHeaderBtn"
            type="button"
            onclick="openAddBoxModal()"
            class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-semibold bg-jumia-orange text-white hover:bg-jumia-orangeDark transition shadow-soft cursor-pointer"
          >
            <span>+ Add Rejected Box</span>
          </button>

          <button
            id="headerSupabaseConfigBtn"
            type="button"
            onclick="openSupabaseModal()"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-bold bg-amber-100 text-amber-950 border border-amber-400 hover:bg-amber-200 transition cursor-pointer"
          >
            <span>⚙ Supabase Config</span>
          </button>

          <button
            type="button"
            onclick="openAccessModal()"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-white text-gray-700 border border-jumia-border hover:bg-gray-50 transition cursor-pointer"
          >
            <span>Access Control</span>
          </button>

          <button
            type="button"
            onclick="openSchemaModal()"
            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-white text-gray-700 border border-jumia-border hover:bg-gray-50 transition cursor-pointer"
          >
            <span>DB Schema</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Notification Banner -->
  <div id="bannerContainer" class="max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 pt-3 hidden no-print">
    <div id="statusBanner" class="flex items-center justify-between gap-3 px-4 py-2.5 rounded-xl border text-xs sm:text-sm font-medium bg-blue-50 text-blue-900 border-blue-200">
      <span id="statusBannerText"></span>
      <button type="button" onclick="hideBanner()" class="text-xs font-bold opacity-70 hover:opacity-100 cursor-pointer">Dismiss</button>
    </div>
  </div>

  <!-- Locked Sign-In Gate -->
  <section id="authGateView" class="flex-1 flex items-center justify-center px-4 py-12">
    <div class="max-w-lg w-full bg-jumia-card border border-jumia-border rounded-2xl shadow-card p-6 sm:p-8 text-center">
      <div class="inline-flex items-center gap-2 bg-jumia-orangeLight text-jumia-orangeDark font-extrabold px-3.5 py-1.5 rounded-full text-xs mb-4">
        <span>JUMIA</span>
        <span>·</span>
        <span>@jumia.com Account Required</span>
      </div>

      <h2 class="text-xl sm:text-2xl font-extrabold text-jumia-charcoal mb-2">
        Sign In Required to Open Dashboard
      </h2>
      <p class="text-sm text-gray-600 mb-6 leading-relaxed">
        Access to Inbound Rejections data, boxes, SKUs, and workflow actions is locked until you sign in with an authorized <span class="font-semibold text-gray-800">@jumia.com</span> account.
      </p>

      <div class="bg-gray-50 border border-jumia-border rounded-xl p-4 mb-6 text-left text-xs text-gray-600 space-y-1.5">
        <div class="font-semibold text-gray-800">Sole Admin Account:</div>
        <div>Email: <span class="font-mono font-semibold text-jumia-orangeDark">moustafa.hesham@jumia.com</span></div>
        <div>Supabase Status: <span id="gateSupabaseStatus" class="font-mono font-semibold text-amber-700">Not configured</span></div>
        <div>New boxes always start as <span class="font-semibold text-amber-700">Pending</span> and can be updated to <span class="font-semibold text-emerald-700">Picked</span> or deleted by authorized users.</div>
      </div>

      <div class="space-y-2.5">
        <button
          type="button"
          onclick="openSignInModal()"
          class="w-full py-3 px-4 rounded-xl bg-jumia-orange hover:bg-jumia-orangeDark text-white font-bold text-sm shadow-soft transition cursor-pointer"
        >
          Sign In with @jumia.com Account
        </button>

        <button
          type="button"
          onclick="openSupabaseModal()"
          class="w-full py-2.5 px-4 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-950 border border-amber-400 font-bold text-xs transition cursor-pointer"
        >
          ⚙ Supabase Config (Connect Project URL &amp; anon key)
        </button>
      </div>
    </div>
  </section>

  <!-- Main Dashboard Workspace -->
  <main id="dashboardMainView" class="hidden flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

    <!-- Quick Action & Sync Strip -->
    <section class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft flex flex-wrap items-center justify-between gap-3 no-print">
      <div class="flex flex-wrap items-center gap-2 text-xs text-gray-600">
        <span class="font-semibold text-gray-800">Scope:</span>
        <span id="activeScopeBadge" class="px-2.5 py-1 rounded-lg bg-jumia-orangeLight text-jumia-orangeDark font-semibold">All Channels</span>
        <span class="text-gray-300">|</span>
        <span id="lastSyncedText" class="text-gray-500">Clean workspace — connect Supabase for live team sync</span>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button
          type="button"
          onclick="openSupabaseModal()"
          class="px-3 py-1.5 rounded-xl text-xs font-bold bg-amber-100 text-amber-950 border border-amber-400 hover:bg-amber-200 transition cursor-pointer"
        >
          ⚙ Supabase Config
        </button>
        <button
          type="button"
          onclick="syncFromSupabase()"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-gray-900 text-white hover:bg-gray-800 transition cursor-pointer"
        >
          Sync Live Supabase
        </button>
        <button
          type="button"
          onclick="loadSampleData()"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-white text-gray-700 border border-jumia-border hover:bg-gray-50 transition cursor-pointer"
        >
          Load Sample Data
        </button>
        <button
          type="button"
          onclick="exportBoxesCsv()"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-white text-gray-700 border border-jumia-border hover:bg-gray-50 transition cursor-pointer"
        >
          Export Boxes CSV
        </button>
        <button
          type="button"
          onclick="window.print()"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-white text-gray-700 border border-jumia-border hover:bg-gray-50 transition cursor-pointer"
        >
          Print
        </button>
        <button
          type="button"
          onclick="resetAllLocalData()"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-red-50 text-red-700 border border-red-200 hover:bg-red-100 transition cursor-pointer"
        >
          Reset Local
        </button>
      </div>
    </section>

    <!-- KPI Summary Cards -->
    <section class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-5 gap-4">
      <div class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft">
        <div class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Total Boxes</div>
        <div id="kpiTotalBoxes" class="mt-2 text-2xl sm:text-3xl font-extrabold text-jumia-charcoal tabular-nums">0</div>
        <div id="kpiTotalBoxesSub" class="mt-1 text-xs text-gray-500">0 POs · 0 Batches</div>
      </div>

      <div class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft">
        <div class="text-xs font-semibold text-amber-700 uppercase tracking-wider">Pending Boxes</div>
        <div id="kpiPendingBoxes" class="mt-2 text-2xl sm:text-3xl font-extrabold text-amber-600 tabular-nums">0</div>
        <div id="kpiPendingQtySub" class="mt-1 text-xs text-gray-500">0 units awaiting pick</div>
      </div>

      <div class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft">
        <div class="text-xs font-semibold text-emerald-700 uppercase tracking-wider">Picked Boxes</div>
        <div id="kpiPickedBoxes" class="mt-2 text-2xl sm:text-3xl font-extrabold text-emerald-600 tabular-nums">0</div>
        <div id="kpiPickedQtySub" class="mt-1 text-xs text-gray-500">0 units picked</div>
      </div>

      <div class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft">
        <div class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Total Rejected Qty</div>
        <div id="kpiTotalQty" class="mt-2 text-2xl sm:text-3xl font-extrabold text-jumia-orangeDark tabular-nums">0</div>
        <div class="mt-1 text-xs text-gray-500">Max 50 units per box</div>
      </div>

      <div class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft">
        <div class="text-xs font-semibold text-gray-500 uppercase tracking-wider">Unique SKUs</div>
        <div id="kpiUniqueSkus" class="mt-2 text-2xl sm:text-3xl font-extrabold text-jumia-charcoal tabular-nums">0</div>
        <div id="kpiChannelSplitSub" class="mt-1 text-xs text-gray-500">Retail: 0 · MP: 0</div>
      </div>
    </section>

    <!-- Filters & Search Bar -->
    <section class="bg-jumia-card border border-jumia-border rounded-2xl p-4 shadow-soft space-y-3 no-print">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-3">
        <div class="lg:col-span-2">
          <label for="searchInput" class="block text-xs font-semibold text-gray-600 mb-1">Search Box / PO / Batch / Vendor / SKU</label>
          <input
            id="searchInput"
            type="text"
            oninput="renderAll()"
            placeholder="e.g. JIRB-0000000001, PO-904812, BATCH-2026, SKU-HOME..."
            class="w-full px-3.5 py-2 rounded-xl border border-jumia-border text-sm focus:outline-none focus:ring-2 focus:ring-jumia-orange/40 focus:border-jumia-orange"
          />
        </div>

        <div>
          <label for="supplierFilter" class="block text-xs font-semibold text-gray-600 mb-1">Supplier Name</label>
          <select id="supplierFilter" onchange="renderAll()" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm bg-white">
            <option value="ALL">All Suppliers</option>
          </select>
        </div>

        <div>
          <label for="statusFilter" class="block text-xs font-semibold text-gray-600 mb-1">Box Status</label>
          <select id="statusFilter" onchange="renderAll()" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm bg-white">
            <option value="ALL">All Statuses</option>
            <option value="Pending">Pending Only</option>
            <option value="Picked">Picked Only</option>
          </select>
        </div>

        <div>
          <label for="channelFilter" class="block text-xs font-semibold text-gray-600 mb-1">Channel</label>
          <select id="channelFilter" onchange="renderAll()" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm bg-white">
            <option value="ALL">All Channels</option>
            <option value="Retail">Retail</option>
            <option value="Marketplace">Marketplace</option>
          </select>
        </div>

        <div>
          <label for="reasonFilter" class="block text-xs font-semibold text-gray-600 mb-1">Rejection Reason</label>
          <select id="reasonFilter" onchange="renderAll()" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm bg-white">
            <option value="ALL">All Reasons</option>
          </select>
        </div>
      </div>

      <div class="flex items-center justify-between pt-1 text-xs text-gray-500">
        <span id="filterSummaryText">Showing 0 of 0 boxes</span>
        <button type="button" onclick="clearFilters()" class="font-semibold text-jumia-orangeDark hover:underline cursor-pointer">
          Clear Filters
        </button>
      </div>
    </section>

    <!-- Breakdown Cards -->
    <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div class="lg:col-span-2 bg-jumia-card border border-jumia-border rounded-2xl p-5 shadow-soft">
        <div class="flex items-center justify-between mb-4">
          <div>
            <h2 class="text-sm font-bold text-jumia-charcoal">Rejection Reasons Breakdown</h2>
            <p class="text-xs text-gray-500">Distribution of rejected units across filtered boxes</p>
          </div>
          <span class="text-xs font-semibold text-gray-400">15 Standard Reasons</span>
        </div>
        <div id="reasonBreakdownList" class="space-y-2.5 max-h-64 overflow-y-auto custom-scroll pr-1"></div>
      </div>

      <div class="bg-jumia-card border border-jumia-border rounded-2xl p-5 shadow-soft flex flex-col justify-between">
        <div>
          <h2 class="text-sm font-bold text-jumia-charcoal mb-1">Channel &amp; Status Mix</h2>
          <p class="text-xs text-gray-500 mb-4">Retail vs. Marketplace and Pending vs. Picked split</p>
          <div id="channelMixContainer" class="space-y-3"></div>
        </div>

        <div class="mt-5 pt-4 border-t border-jumia-border flex items-center justify-between text-xs">
          <span class="text-gray-500">Supabase Tables: 3</span>
          <button type="button" onclick="openSchemaModal()" class="font-semibold text-jumia-orangeDark hover:underline cursor-pointer">
            View Schema →
          </button>
        </div>
      </div>
    </section>

    <!-- Outer Boxes Ledger Table -->
    <section class="bg-jumia-card border border-jumia-border rounded-2xl shadow-soft overflow-hidden">
      <div class="px-5 py-4 border-b border-jumia-border flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-base font-bold text-jumia-charcoal">Outer Boxes Ledger (`boxes_rejections`)</h2>
          <p class="text-xs text-gray-500">Click Inspect to view SKUs or manage box workflow</p>
        </div>
        <div class="flex flex-wrap items-center gap-2 no-print">
          <button
            id="deleteSelectedBoxesBtn"
            type="button"
            onclick="openDeleteBoxesTwoStepModal()"
            class="hidden items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold bg-red-600 text-white hover:bg-red-700 transition cursor-pointer"
          >
            <span>Delete Selected (<span id="selectedBoxesCountLabel">0</span>)</span>
          </button>
          <button
            type="button"
            onclick="openAddBoxModal()"
            class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-jumia-orangeLight text-jumia-orangeDark hover:bg-jumia-orange hover:text-white transition cursor-pointer"
          >
            + New Box
          </button>
        </div>
      </div>

      <div class="overflow-x-auto custom-scroll">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-gray-50 border-b border-jumia-border text-[11px] font-bold uppercase tracking-wider text-gray-500">
              <th id="selectAllBoxesHeader" class="py-3 px-3 w-10 text-center no-print">
                <input
                  id="selectAllBoxesCheckbox"
                  type="checkbox"
                  onchange="toggleSelectAllBoxes(this.checked)"
                  class="w-4 h-4 rounded border-gray-300 text-red-600 focus:ring-red-500 cursor-pointer"
                />
              </th>
              <th class="py-3 px-4">Box Number</th>
              <th class="py-3 px-4">PO / Batch</th>
              <th class="py-3 px-4">Vendor Name</th>
              <th class="py-3 px-4">Channel</th>
              <th class="py-3 px-4">Rejection Reason</th>
              <th class="py-3 px-4 text-right">Qty</th>
              <th class="py-3 px-4">Status</th>
              <th class="py-3 px-4">Created</th>
              <th class="py-3 px-4 text-right no-print">Actions</th>
            </tr>
          </thead>
          <tbody id="boxesTableBody" class="divide-y divide-jumia-border text-sm"></tbody>
        </table>
      </div>
    </section>

    <!-- Rejected SKUs Rollup Table -->
    <section class="bg-jumia-card border border-jumia-border rounded-2xl shadow-soft overflow-hidden">
      <div class="px-5 py-4 border-b border-jumia-border flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-base font-bold text-jumia-charcoal">Rejected SKUs Rollup (`rejected_skus`)</h2>
          <p class="text-xs text-gray-500">Aggregated Supplier SKU quantities across filtered boxes</p>
        </div>
        <button
          type="button"
          onclick="exportSkusCsv()"
          class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-white text-gray-700 border border-jumia-border hover:bg-gray-50 transition cursor-pointer no-print"
        >
          Export SKUs CSV
        </button>
      </div>

      <div class="overflow-x-auto custom-scroll">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-gray-50 border-b border-jumia-border text-[11px] font-bold uppercase tracking-wider text-gray-500">
              <th class="py-3 px-4">Supplier SKU</th>
              <th class="py-3 px-4">Boxes Count</th>
              <th class="py-3 px-4">Channels</th>
              <th class="py-3 px-4">Top Reason</th>
              <th class="py-3 px-4 text-right">Total Rejected Qty</th>
            </tr>
          </thead>
          <tbody id="skusTableBody" class="divide-y divide-jumia-border text-sm"></tbody>
        </table>
      </div>
    </section>
  </main>

  <!-- Sign-In Modal -->
  <div id="signInModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-jumia-card border border-jumia-border rounded-2xl max-w-md w-full p-6 shadow-modal space-y-4">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="bg-jumia-orange text-white text-xs font-extrabold px-2.5 py-1 rounded-lg">JUMIA</span>
          <h3 class="text-base font-bold text-jumia-charcoal">Sign In with @jumia.com</h3>
        </div>
        <button type="button" onclick="closeSignInModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>

      <form onsubmit="handleEmailSignIn(event)" class="space-y-4">
        <div>
          <label for="signInEmailInput" class="block text-xs font-semibold text-gray-700 mb-1">Jumia Email Address</label>
          <input
            id="signInEmailInput"
            type="email"
            required
            placeholder="name@jumia.com"
            class="w-full px-3.5 py-2.5 rounded-xl border border-jumia-border text-sm"
          />
          <p class="mt-1.5 text-xs text-gray-500">
            Must end with <span class="font-semibold">@jumia.com</span> and be listed in Supabase <span class="font-mono">access_rules</span> (sole Admin: <span class="font-mono">moustafa.hesham@jumia.com</span>).
          </p>
        </div>

        <div id="signInErrorText" class="hidden text-xs font-semibold text-red-600 bg-red-50 border border-red-200 rounded-xl px-3 py-2"></div>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeSignInModal()" class="px-4 py-2 rounded-xl text-xs font-semibold border border-jumia-border text-gray-700 hover:bg-gray-50 cursor-pointer">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-xs font-bold bg-jumia-orange text-white hover:bg-jumia-orangeDark cursor-pointer">Continue to Dashboard</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Add Rejected Box Modal -->
  <div id="addBoxModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-jumia-card border border-jumia-border rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto custom-scroll p-6 shadow-modal space-y-4">
      <div class="flex items-center justify-between border-b border-jumia-border pb-3">
        <div>
          <h3 class="text-base font-bold text-jumia-charcoal">Add Rejected Box</h3>
          <p class="text-xs text-gray-500">Starts automatically with status <span class="font-semibold text-amber-700">Pending</span> · Max 50 units per box</p>
        </div>
        <button type="button" onclick="closeAddBoxModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>

      <form onsubmit="handleCreateBoxSubmit(event)" class="space-y-4">
        <div class="p-3 rounded-xl bg-jumia-orangeLight/70 border border-jumia-orange/30 flex flex-wrap items-center justify-between gap-2 text-xs">
          <span class="font-semibold text-gray-700">Creating as signed-in user:</span>
          <span id="modalCreatingAsEmail" class="font-mono font-bold text-jumia-orangeDark"></span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="boxPoInput" class="block text-xs font-semibold text-gray-700 mb-1">PO Number</label>
            <input id="boxPoInput" type="text" placeholder="e.g. PO-905001" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm" />
          </div>
          <div>
            <label for="boxBatchInput" class="block text-xs font-semibold text-gray-700 mb-1">Batch ID *</label>
            <input id="boxBatchInput" type="text" required placeholder="e.g. BATCH-2026-12C" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm" />
          </div>
          <div>
            <label for="boxVendorInput" class="block text-xs font-semibold text-gray-700 mb-1">Vendor Name *</label>
            <input id="boxVendorInput" type="text" required placeholder="e.g. Cairo Supply Co." class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm" />
          </div>
          <div>
            <label for="boxChannelInput" class="block text-xs font-semibold text-gray-700 mb-1">Channel *</label>
            <select id="boxChannelInput" class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm bg-white">
              <option value="Retail">Retail</option>
              <option value="Marketplace">Marketplace</option>
            </select>
          </div>
          <div class="sm:col-span-2">
            <label for="boxReasonInput" class="block text-xs font-semibold text-gray-700 mb-1">Rejection Reason *</label>
            <select id="boxReasonInput" required class="w-full px-3 py-2 rounded-xl border border-jumia-border text-sm bg-white"></select>
          </div>
        </div>

        <div class="border border-jumia-border rounded-xl p-3.5 bg-gray-50 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold text-gray-800">Supplier SKUs in Box</span>
            <button type="button" onclick="addSkuRow()" class="text-xs font-semibold text-jumia-orangeDark hover:underline cursor-pointer">+ Add SKU Row</button>
          </div>
          <div id="skuRowsContainer" class="space-y-2"></div>
          <div class="flex items-center justify-between text-xs pt-1">
            <span class="text-gray-500">Total Rejected Qty (Max 50):</span>
            <span id="modalTotalQtyDisplay" class="font-extrabold text-jumia-charcoal tabular-nums">1</span>
          </div>
        </div>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeAddBoxModal()" class="px-4 py-2 rounded-xl text-xs font-semibold border border-jumia-border text-gray-700 hover:bg-gray-50 cursor-pointer">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-xl text-xs font-bold bg-jumia-orange text-white hover:bg-jumia-orangeDark cursor-pointer">Save Box (Pending)</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Inspect Box Modal -->
  <div id="inspectBoxModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-jumia-card border border-jumia-border rounded-2xl max-w-xl w-full p-6 shadow-modal space-y-4">
      <div class="flex items-center justify-between border-b border-jumia-border pb-3">
        <div>
          <h3 id="inspectBoxTitle" class="text-base font-bold text-jumia-charcoal">Box Details</h3>
          <p id="inspectBoxSubtitle" class="text-xs text-gray-500"></p>
        </div>
        <button type="button" onclick="closeInspectBoxModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>
      <div id="inspectBoxBody" class="space-y-3 text-sm"></div>
      <div id="inspectBoxFooter" class="flex flex-wrap items-center justify-end gap-2 pt-3 border-t border-jumia-border"></div>
    </div>
  </div>

  <!-- Yellow Confirmation Modal for Pending -> Picked -->
  <div id="pendingToPickedYellowModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/55 p-4">
    <div class="bg-yellow-50 border-2 border-yellow-400 rounded-2xl max-w-md w-full p-6 shadow-modal space-y-4">
      <div class="flex items-start justify-between gap-3 border-b border-yellow-300 pb-3">
        <div class="flex items-start gap-2.5">
          <span class="inline-flex items-center justify-center w-7 h-7 rounded-full bg-yellow-400 text-yellow-950 font-extrabold text-sm shrink-0 mt-0.5">!</span>
          <div>
            <span class="inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-extrabold bg-yellow-300 text-yellow-950 border border-yellow-500 mb-1">
              Yellow Confirmation Notice
            </span>
            <h3 class="text-base font-extrabold text-yellow-950">Confirm Status Change: Pending → Picked</h3>
          </div>
        </div>
        <button type="button" onclick="closePendingToPickedModal()" class="text-yellow-800 hover:text-yellow-950 text-lg font-bold cursor-pointer">✕</button>
      </div>

      <div class="p-3.5 rounded-xl bg-yellow-100/90 border border-yellow-400 text-xs text-yellow-950 space-y-1.5">
        <div class="font-extrabold">Please confirm this workflow step:</div>
        <div id="yellowPickConfirmDetails" class="font-semibold">You are marking this box as Picked.</div>
        <div class="text-[11px] text-yellow-900">
          Only the sole <span class="font-extrabold">Admin</span> (<span class="font-mono">moustafa.hesham@jumia.com</span>) can revert <span class="font-bold">Picked → Pending</span>.
        </div>
      </div>

      <div class="flex items-center justify-end gap-2 pt-2">
        <button type="button" onclick="closePendingToPickedModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-white border border-yellow-400 text-yellow-950 hover:bg-yellow-100 cursor-pointer">Cancel</button>
        <button type="button" onclick="confirmPendingToPickedStatus()" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-yellow-400 hover:bg-yellow-500 text-yellow-950 border border-yellow-500 shadow-soft cursor-pointer">Confirm &amp; Mark Picked</button>
      </div>
    </div>
  </div>

  <!-- Two-Step Delete Box Confirmation Modal -->
  <div id="deleteBoxTwoStepModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-4">
    <div class="bg-jumia-card border border-red-200 rounded-2xl max-w-lg w-full p-6 shadow-modal space-y-4">
      <div class="flex items-start justify-between gap-3 border-b border-jumia-border pb-3">
        <div>
          <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-red-100 text-red-800 mb-1.5">Permanent Box Deletion</span>
          <h3 id="deleteStepTitle" class="text-base font-extrabold text-jumia-charcoal">Step 1 of 2: Warning Before Deleting Box(es)</h3>
          <p id="deleteStepSubtitle" class="text-xs text-gray-600 mt-0.5">Review the selected box(es) and complete both confirmation steps.</p>
        </div>
        <button type="button" onclick="closeDeleteBoxTwoStepModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>

      <div class="grid grid-cols-2 gap-2 text-xs font-bold">
        <div id="deleteStepPill1" class="px-3 py-2 rounded-xl border border-red-300 bg-red-50 text-red-800">1. Warning &amp; Impact Review</div>
        <div id="deleteStepPill2" class="px-3 py-2 rounded-xl border border-jumia-border bg-gray-50 text-gray-400">2. Final Confirmation</div>
      </div>

      <div id="deleteStep1Panel" class="space-y-3">
        <div class="p-3.5 rounded-xl bg-amber-50 border border-amber-300 text-xs text-amber-950 space-y-1">
          <div class="font-extrabold">Warning: This action removes the selected box(es) and their SKU lines from Supabase.</div>
          <div>Sole Admin: <span class="font-mono font-bold">moustafa.hesham@jumia.com</span>.</div>
        </div>
        <div>
          <div class="text-xs font-bold text-gray-700 mb-1.5">Selected Box(es) to Delete:</div>
          <div id="deleteSelectedBoxesPreview" class="max-h-40 overflow-y-auto custom-scroll space-y-1.5 text-xs"></div>
        </div>
      </div>

      <div id="deleteStep2Panel" class="hidden space-y-3">
        <div class="p-3.5 rounded-xl bg-red-50 border border-red-300 text-xs text-red-900 space-y-1">
          <div class="font-extrabold">Final Confirmation Required (Step 2 of 2)</div>
          <div id="deleteFinalSummaryText">You are about to permanently delete the selected box(es).</div>
        </div>
        <label for="deleteConfirmCheckbox" class="flex items-start gap-2.5 text-xs font-semibold text-gray-800 cursor-pointer select-none">
          <input id="deleteConfirmCheckbox" type="checkbox" onchange="updateDeleteFinalButtonState()" class="mt-0.5 w-4 h-4 rounded border-gray-300 text-red-600 focus:ring-red-500 cursor-pointer" />
          <span>I understand this deletion is permanent and I want to delete the selected box(es) now.</span>
        </label>
      </div>

      <div class="flex items-center justify-between gap-2 pt-3 border-t border-jumia-border">
        <button type="button" onclick="closeDeleteBoxTwoStepModal()" class="px-4 py-2 rounded-xl text-xs font-semibold border border-jumia-border text-gray-700 hover:bg-gray-50 cursor-pointer">Cancel</button>
        <div id="deleteStep1Actions" class="flex items-center gap-2">
          <button type="button" onclick="advanceDeleteToStepTwo()" class="px-4 py-2 rounded-xl text-xs font-bold bg-red-600 text-white hover:bg-red-700 cursor-pointer">Continue to Step 2 →</button>
        </div>
        <div id="deleteStep2Actions" class="hidden items-center gap-2">
          <button type="button" onclick="backDeleteToStepOne()" class="px-3.5 py-2 rounded-xl text-xs font-semibold border border-jumia-border text-gray-700 hover:bg-gray-50 cursor-pointer">← Back</button>
          <button id="confirmPermanentDeleteBtn" type="button" disabled onclick="executeConfirmedBoxDeletion()" class="px-4 py-2 rounded-xl text-xs font-bold bg-red-600 text-white hover:bg-red-700 disabled:opacity-40 disabled:cursor-not-allowed cursor-pointer">Confirm &amp; Delete Box</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Supabase Config Modal -->
  <div id="supabaseModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-jumia-card border border-jumia-border rounded-2xl max-w-lg w-full p-6 shadow-modal space-y-4">
      <div class="flex items-center justify-between">
        <div>
          <h3 class="text-base font-bold text-jumia-charcoal">Supabase Connection Config</h3>
          <p class="text-xs text-gray-500">Replaces Google Sheets &amp; Google Apps Script</p>
        </div>
        <button type="button" onclick="closeSupabaseModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>
      <div class="space-y-3">
        <div>
          <label for="supabaseUrlInput" class="block text-xs font-semibold text-gray-700 mb-1">Project URL</label>
          <input id="supabaseUrlInput" type="url" placeholder="https://xxxx.supabase.co" class="w-full px-3.5 py-2 rounded-xl border border-jumia-border text-sm" />
        </div>
        <div>
          <label for="supabaseAnonKeyInput" class="block text-xs font-semibold text-gray-700 mb-1">Publishable / anon public key</label>
          <input id="supabaseAnonKeyInput" type="text" placeholder="eyJhbGciOi... or sb_publishable_..." class="w-full px-3.5 py-2 rounded-xl border border-jumia-border text-sm font-mono" />
        </div>
      </div>
      <div class="flex items-center justify-end gap-2">
        <button type="button" onclick="closeSupabaseModal()" class="px-4 py-2 rounded-xl text-xs font-semibold border border-jumia-border cursor-pointer">Close</button>
        <button type="button" onclick="saveSupabaseConfigAndSync()" class="px-4 py-2 rounded-xl text-xs font-bold bg-jumia-orange text-white hover:bg-jumia-orangeDark cursor-pointer">Save &amp; Sync</button>
      </div>
    </div>
  </div>

  <!-- Access Control Modal -->
  <div id="accessModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-jumia-card border border-jumia-border rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto custom-scroll p-6 shadow-modal space-y-4">
      <div class="flex items-center justify-between border-b border-jumia-border pb-3">
        <div>
          <h3 class="text-base font-bold text-jumia-charcoal">Access Control &amp; Role Assignment (@jumia.com)</h3>
          <p class="text-xs text-gray-500">Sole Admin: <span class="font-mono font-semibold text-jumia-orangeDark">moustafa.hesham@jumia.com</span></p>
        </div>
        <button type="button" onclick="closeAccessModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>

      <div id="soleAdminRoleAssignmentPanel" class="p-4 rounded-xl bg-jumia-orangeLight/50 border border-jumia-orange/30 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <div class="text-xs font-extrabold text-jumia-charcoal">Assign Team Roles &amp; Channel Access</div>
            <div class="text-[11px] text-gray-600">Synced centrally to Supabase <span class="font-mono">access_rules</span>.</div>
          </div>
          <span class="px-2.5 py-1 rounded-lg bg-jumia-orange text-white text-[11px] font-bold">Sole Admin Only</span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
          <input id="grantEmailInput" type="email" placeholder="teammate@jumia.com" class="px-3 py-2 rounded-xl border border-jumia-border text-xs bg-white" />
          <select id="grantRoleSelect" class="px-3 py-2 rounded-xl border border-jumia-border text-xs bg-white">
            <option value="Inbound Operator">Inbound Operator</option>
            <option value="Picker">Picker</option>
            <option value="Viewer">Viewer</option>
          </select>
          <select id="grantChannelSelect" class="px-3 py-2 rounded-xl border border-jumia-border text-xs bg-white">
            <option value="ALL">All Channels</option>
            <option value="Retail">Retail Only</option>
            <option value="Marketplace">Marketplace Only</option>
          </select>
        </div>

        <div class="flex flex-wrap items-center gap-4 pt-1 text-xs font-semibold text-gray-800">
          <label class="inline-flex items-center gap-1.5 cursor-pointer select-none">
            <input id="grantCanPickInput" type="checkbox" checked class="w-3.5 h-3.5 rounded border-gray-300 text-jumia-orange cursor-pointer" />
            <span>Can change Pending → Picked</span>
          </label>
          <label class="inline-flex items-center gap-1.5 cursor-pointer select-none">
            <input id="grantCanDeleteInput" type="checkbox" class="w-3.5 h-3.5 rounded border-gray-300 text-red-600 cursor-pointer" />
            <span>Can delete boxes</span>
          </label>
          <span class="text-[11px] font-normal text-gray-500">(Picked → Pending is Admin only)</span>
        </div>

        <button type="button" onclick="addGrantUser()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-jumia-charcoal text-white hover:bg-gray-800 cursor-pointer">
          + Assign Role &amp; Grant Access
        </button>
      </div>

      <div id="accessReadOnlyNotice" class="hidden p-3 rounded-xl bg-amber-50 border border-amber-300 text-xs font-semibold text-amber-900">
        Role assignment is restricted to <span class="font-mono font-bold">moustafa.hesham@jumia.com</span>. Your current view is read-only.
      </div>

      <div>
        <div class="text-xs font-bold text-gray-700 mb-2">Assigned Team Members &amp; Roles</div>
        <div id="accessRulesList" class="space-y-2 max-h-60 overflow-y-auto custom-scroll"></div>
      </div>

      <div class="flex items-center justify-end gap-2 pt-3 border-t border-jumia-border">
        <button type="button" onclick="closeAccessModal()" class="px-4 py-2 rounded-xl text-xs font-semibold border border-jumia-border cursor-pointer">Close</button>
        <button id="saveAccessRulesBtn" type="button" onclick="saveAccessRules()" class="px-4 py-2 rounded-xl text-xs font-bold bg-jumia-orange text-white hover:bg-jumia-orangeDark cursor-pointer">Save Access Rules</button>
      </div>
    </div>
  </div>

  <!-- Schema Modal -->
  <div id="schemaModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/50 p-4">
    <div class="bg-jumia-card border border-jumia-border rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto custom-scroll p-6 shadow-modal space-y-4">
      <div class="flex items-center justify-between border-b border-jumia-border pb-3">
        <div>
          <h3 class="text-base font-bold text-jumia-charcoal">Supabase PostgreSQL Schema</h3>
          <p class="text-xs text-gray-500">3 tables mapped directly by REST API</p>
        </div>
        <button type="button" onclick="closeSchemaModal()" class="text-gray-400 hover:text-gray-700 text-lg font-bold cursor-pointer">✕</button>
      </div>
      <div class="space-y-3 text-xs">
        <div class="p-3.5 rounded-xl border border-jumia-border bg-gray-50">
          <div class="font-bold text-jumia-charcoal">1. boxes_rejections</div>
          <div class="text-gray-600 mt-1">box_number (PK) · po_number · batch_id · vendor_name · box_channel · rejection_reason · total_rejected_qty · box_status · created_by · created_at</div>
        </div>
        <div class="p-3.5 rounded-xl border border-jumia-border bg-gray-50">
          <div class="font-bold text-jumia-charcoal">2. rejected_skus</div>
          <div class="text-gray-600 mt-1">id (PK) · box_number (FK → boxes_rejections) · supplier_sku · rejected_qty · created_at</div>
        </div>
        <div class="p-3.5 rounded-xl border border-jumia-border bg-gray-50">
          <div class="font-bold text-jumia-charcoal">3. access_rules</div>
          <div class="text-gray-600 mt-1">email (PK) · role · channel · can_pick · can_delete · updated_at</div>
        </div>
      </div>
      <div class="flex justify-end pt-2">
        <button type="button" onclick="closeSchemaModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-jumia-orange text-white hover:bg-jumia-orangeDark cursor-pointer">Done</button>
      </div>
    </div>
  </div>

  <script>
    // GitHub Pages team config: set url & anonKey here so all browsers connect automatically
    const SUPABASE_CONFIG = {
      url: "",
      anonKey: ""
    };

    const REJECTION_REASONS = [
      "Wrong Photo", "Wrong Size", "Missing", "Dirty", "alarm",
      "Torn", "Without Photo", "Wrong Item", "Not Found", "Damage",
      "Without Packging", "EXP", "Wrong Description", "glass", "Wrong color"
    ];

    const DEFAULT_REJECTED_QTY = 1;
    const MAX_BOX_QTY = 50;
    const BOX_ID_PREFIX = "JIRB-";
    const BOX_ID_PAD = 10;
    const DEFAULT_BOX_STATUS = "Pending";
    const DEFAULT_BOX_CHANNEL = "Retail";
    const SOLE_ADMIN_EMAIL = "moustafa.hesham@jumia.com";

    const STORAGE_KEYS = {
      BOXES: "inbound_rejections_outer_boxes_v1",
      SUPABASE_URL: "inbound_rejections_supabase_url_v1",
      SUPABASE_KEY: "inbound_rejections_supabase_key_v1",
      CREATOR_EMAIL: "inbound_rejections_creator_email_v1",
      ACCESS_CONFIG: "inbound_rejections_access_config_v1",
      SIGNED_IN_EMAIL: "inbound_rejections_signed_in_jumia_email_v1"
    };

    function normalizeEmail(email) {
      return String(email || "").trim().toLowerCase();
    }

    function isJumiaEmail(email) {
      return /^[a-z0-9._%+-]+@jumia\.com$/i.test(String(email || "").trim());
    }

    const state = {
      boxes: [],
      supabaseUrl: "",
      supabaseAnonKey: "",
      dataSource: "Sample / Local",
      signedInEmail: "",
      accessRules: [],
      selectedBoxIds: []
    };

    window.state = state;

    function getSupabaseCredentials() {
      const params = new URLSearchParams(window.location.search || "");
      const queryUrl = String(params.get("sb_url") || "").trim();
      const queryKey = String(params.get("sb_key") || "").trim();

      const url = String(
        (queryUrl || state.supabaseUrl || localStorage.getItem(STORAGE_KEYS.SUPABASE_URL) || SUPABASE_CONFIG.url || "")
      ).trim().replace(/\/+$/, "");
      const anonKey = String(
        (queryKey || state.supabaseAnonKey || localStorage.getItem(STORAGE_KEYS.SUPABASE_KEY) || SUPABASE_CONFIG.anonKey || "")
      ).trim();
      return { url, anonKey };
    }

    function isSupabaseConfigured() {
      const { url, anonKey } = getSupabaseCredentials();
      return Boolean(url && anonKey && /^https:\/\/.+\.supabase\.co$/i.test(url));
    }

    function updateSupabaseStatusIndicators() {
      const configured = isSupabaseConfigured();
      const gateStatus = document.getElementById("gateSupabaseStatus");
      if (gateStatus) {
        gateStatus.textContent = configured ? "Configured" : "Not configured";
        gateStatus.className = configured
          ? "font-mono font-semibold text-emerald-700"
          : "font-mono font-semibold text-amber-700";
      }
    }

    async function sbRequest(path, options = {}) {
      const { url, anonKey } = getSupabaseCredentials();
      if (!url || !anonKey) throw new Error("Supabase is not configured.");
      const headers = Object.assign({
        "apikey": anonKey,
        "Authorization": `Bearer ${anonKey}`,
        "Content-Type": "application/json"
      }, options.headers || {});

      const resp = await fetch(`${url}/rest/v1/${path}`, Object.assign({}, options, { headers }));
      if (!resp.ok) {
        const errText = await resp.text().catch(() => "");
        throw new Error(`Supabase error ${resp.status}: ${errText}`);
      }
      if (resp.status === 204) return null;
      const text = await resp.text();
      return text ? JSON.parse(text) : null;
    }

    function sanitizeAccessRuleEntry(r) {
      const email = normalizeEmail(r && r.email);
      if (!email || !isJumiaEmail(email)) return null;
      const isSoleAdmin = email === SOLE_ADMIN_EMAIL;
      let role = String((r && r.role) || "Inbound Operator").trim();
      if (isSoleAdmin) role = "Admin";
      else if (!["Inbound Operator", "Picker", "Viewer"].includes(role)) role = "Inbound Operator";

      let channel = String((r && r.channel) || "ALL").trim();
      if (!["ALL", "Retail", "Marketplace"].includes(channel)) channel = "ALL";

      return {
        email,
        role,
        channel,
        canPick: isSoleAdmin ? true : Boolean(r && (r.canPick ?? r.can_pick)),
        canDelete: isSoleAdmin ? true : Boolean(r && (r.canDelete ?? r.can_delete))
      };
    }

    function getDefaultAccessRules() {
      return [{ email: SOLE_ADMIN_EMAIL, role: "Admin", channel: "ALL", canPick: true, canDelete: true }];
    }

    function loadAccessRules() {
      let parsed = [];
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.ACCESS_CONFIG);
        if (raw) {
          const obj = JSON.parse(raw);
          parsed = Array.isArray(obj) ? obj : (obj && Array.isArray(obj.rules) ? obj.rules : []);
        }
      } catch (e) {
        console.error(e);
      }
      const map = new Map();
      getDefaultAccessRules().forEach(r => map.set(r.email, r));
      parsed.forEach(r => {
        const clean = sanitizeAccessRuleEntry(r);
        if (clean) map.set(clean.email, clean);
      });
      state.accessRules = Array.from(map.values());
      return state.accessRules;
    }

    function getCurrentUserRule() {
      const email = normalizeEmail(state.signedInEmail);
      if (!email || !isJumiaEmail(email)) return null;
      if (email === SOLE_ADMIN_EMAIL) {
        return { email: SOLE_ADMIN_EMAIL, role: "Admin", channel: "ALL", canPick: true, canDelete: true };
      }
      const rules = state.accessRules.length > 0 ? state.accessRules : loadAccessRules();
      return rules.find(r => normalizeEmail(r.email) === email) || null;
    }

    function isSoleAdminSignedIn() {
      return normalizeEmail(state.signedInEmail) === SOLE_ADMIN_EMAIL;
    }

    function canUserPickPendingBox() {
      if (isSoleAdminSignedIn()) return true;
      const rule = getCurrentUserRule();
      return Boolean(rule && rule.canPick);
    }

    function canUserDeleteBoxes() {
      if (isSoleAdminSignedIn()) return true;
      const rule = getCurrentUserRule();
      return Boolean(rule && rule.canDelete);
    }

    function canUserRevertPickedToPending() {
      return isSoleAdminSignedIn();
    }

    function normalizeBoxRecord(raw) {
      const boxNumber = String((raw && (raw.boxNumber || raw.box_number || raw.id)) || "").trim();
      const poNumber = String((raw && (raw.poNumber || raw.po_number)) || "").trim();
      const batchId = String((raw && (raw.batchId || raw.batch_id)) || "").trim();
      const vendorName = String((raw && (raw.vendorName || raw.vendor_name)) || "Unassigned Vendor").trim();
      const rejectionReason = String((raw && (raw.rejectionReason || raw.rejection_reason)) || REJECTION_REASONS[0]).trim();
      const rawStatus = String((raw && (raw.boxStatus || raw.box_status || raw.status)) || DEFAULT_BOX_STATUS).trim();
      const boxStatus = rawStatus === "Picked" ? "Picked" : DEFAULT_BOX_STATUS;
      const rawChannel = String((raw && (raw.boxChannel || raw.box_channel || raw.channel)) || DEFAULT_BOX_CHANNEL).trim();
      const boxChannel = rawChannel === "Marketplace" ? "Marketplace" : DEFAULT_BOX_CHANNEL;

      const skusInput = Array.isArray(raw && raw.skus) ? raw.skus : [];
      const skus = skusInput
        .map(item => ({
          sku: String((item && (item.sku || item.supplier_sku)) || "").trim(),
          qty: Math.max(1, Math.min(MAX_BOX_QTY, parseInt((item && (item.qty || item.rejected_qty)) || DEFAULT_REJECTED_QTY, 10) || DEFAULT_REJECTED_QTY))
        }))
        .filter(item => item.sku.length > 0);

      const computedSkuQty = skus.reduce((sum, item) => sum + item.qty, 0);
      const rawQty = parseInt((raw && (raw.totalRejectedQty || raw.total_rejected_qty)) || 0, 10) || 0;
      const totalRejectedQty = Math.min(MAX_BOX_QTY, Math.max(1, computedSkuQty > 0 ? computedSkuQty : (rawQty > 0 ? rawQty : DEFAULT_REJECTED_QTY)));

      const creatorFallback = normalizeEmail(state.signedInEmail) || SOLE_ADMIN_EMAIL;
      const createdBy = String((raw && (raw.createdBy || raw.created_by)) || creatorFallback).trim();
      const createdAt = String((raw && (raw.createdAt || raw.created_at)) || new Date().toISOString()).trim();

      return {
        id: boxNumber || generateNextBoxNumber(),
        boxNumber: boxNumber || generateNextBoxNumber(),
        poNumber, batchId, vendorName, rejectionReason,
        totalRejectedQty, boxStatus, boxChannel, createdBy, createdAt,
        skus: skus.length > 0 ? skus : [{ sku: "SKU-UNSPECIFIED", qty: totalRejectedQty }]
      };
    }

    function generateNextBoxNumber() {
      let maxNum = 0;
      (state.boxes || []).forEach(b => {
        const match = String((b && b.boxNumber) || "").match(/(\d+)$/);
        if (match) {
          const val = parseInt(match[1], 10);
          if (!Number.isNaN(val) && val > maxNum) maxNum = val;
        }
      });
      return `${BOX_ID_PREFIX}${String(maxNum + 1).padStart(BOX_ID_PAD, "0")}`;
    }

    function saveBoxesToStorage() {
      try {
        localStorage.setItem(STORAGE_KEYS.BOXES, JSON.stringify(state.boxes || []));
      } catch (e) {
        console.error(e);
      }
    }

    function loadBoxesFromStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.BOXES);
        const parsed = raw ? JSON.parse(raw) : [];
        state.boxes = Array.isArray(parsed) ? parsed.map(normalizeBoxRecord) : [];
      } catch (e) {
        state.boxes = [];
      }
    }

    function updateDataSourceBadge(label, live) {
      state.dataSource = label;
      const badge = document.getElementById("dataSourceBadge");
      if (!badge) return;
      if (live) {
        badge.className = "inline-flex items-center gap-1.5 text-xs font-semibold px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-800 border border-emerald-200";
        badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>${escapeHtml(label)}`;
      } else {
        badge.className = "inline-flex items-center gap-1.5 text-xs font-semibold px-2.5 py-0.5 rounded-full bg-amber-50 text-amber-800 border border-amber-200";
        badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>${escapeHtml(label)}`;
      }
    }

    function showBanner(message, type) {
      const container = document.getElementById("bannerContainer");
      const banner = document.getElementById("statusBanner");
      const textEl = document.getElementById("statusBannerText");
      if (!container || !banner || !textEl) return;
      banner.className = "flex items-center justify-between gap-3 px-4 py-2.5 rounded-xl border text-xs sm:text-sm font-medium";
      if (type === "error") banner.classList.add("bg-red-50", "text-red-900", "border-red-200");
      else if (type === "warning") banner.classList.add("bg-amber-50", "text-amber-950", "border-amber-300");
      else banner.classList.add("bg-blue-50", "text-blue-900", "border-blue-200");
      textEl.textContent = message;
      container.classList.remove("hidden");
    }

    function hideBanner() {
      const container = document.getElementById("bannerContainer");
      if (container) container.classList.add("hidden");
    }

    function updateAuthUI() {
      updateSupabaseStatusIndicators();
      const gateView = document.getElementById("authGateView");
      const mainView = document.getElementById("dashboardMainView");
      const chip = document.getElementById("signedInUserChip");
      const emailText = document.getElementById("signedInEmailText");
      const roleBadge = document.getElementById("signedInRoleBadge");
      const signInBtn = document.getElementById("headerSignInBtn");

      const activeRule = getCurrentUserRule();
      const isSignedIn = Boolean(state.signedInEmail && isJumiaEmail(state.signedInEmail) && activeRule);

      if (isSignedIn) {
        gateView.classList.add("hidden");
        mainView.classList.remove("hidden");
        chip.classList.remove("hidden");
        chip.classList.add("flex");
        emailText.textContent = normalizeEmail(state.signedInEmail);
        roleBadge.textContent = activeRule.role;
        signInBtn.classList.add("hidden");
      } else {
        gateView.classList.remove("hidden");
        mainView.classList.add("hidden");
        chip.classList.add("hidden");
        chip.classList.remove("flex");
        signInBtn.classList.remove("hidden");
      }

      const scopeBadge = document.getElementById("activeScopeBadge");
      if (scopeBadge) {
        const ch = activeRule && activeRule.channel ? activeRule.channel : "ALL";
        scopeBadge.textContent = ch === "ALL" ? "All Channels" : `${ch} Only`;
      }
    }

    async function handleEmailSignIn(event) {
      event.preventDefault();
      const input = document.getElementById("signInEmailInput");
      const errEl = document.getElementById("signInErrorText");
      const rawEmail = normalizeEmail(input.value);

      if (!isJumiaEmail(rawEmail)) {
        errEl.textContent = "Please enter a valid @jumia.com email address.";
        errEl.classList.remove("hidden");
        return;
      }

      if (isSupabaseConfigured()) {
        try {
          await syncFromSupabase(true);
        } catch (e) {
          console.warn("Supabase rule refresh skipped:", e);
        }
      }

      const rules = loadAccessRules();
      const matched = rawEmail === SOLE_ADMIN_EMAIL
        ? { email: SOLE_ADMIN_EMAIL, role: "Admin", channel: "ALL", canPick: true, canDelete: true }
        : rules.find(r => normalizeEmail(r.email) === rawEmail);

      if (!matched) {
        errEl.textContent = `Access not granted for ${rawEmail}. Ask moustafa.hesham@jumia.com in Access Control.`;
        errEl.classList.remove("hidden");
        return;
      }

      state.signedInEmail = rawEmail;
      localStorage.setItem(STORAGE_KEYS.SIGNED_IN_EMAIL, rawEmail);
      localStorage.setItem(STORAGE_KEYS.CREATOR_EMAIL, rawEmail);
      errEl.classList.add("hidden");
      closeSignInModal();
      updateAuthUI();
      renderAll();
      showBanner(`Signed in as ${rawEmail} (${matched.role}).`, "info");
    }

    function handleSignOut() {
      state.signedInEmail = "";
      state.selectedBoxIds = [];
      localStorage.removeItem(STORAGE_KEYS.SIGNED_IN_EMAIL);
      updateAuthUI();
      renderAll();
    }

    function openSupabaseModal() {
      const { url, anonKey } = getSupabaseCredentials();
      document.getElementById("supabaseUrlInput").value = url;
      document.getElementById("supabaseAnonKeyInput").value = anonKey;
      const modal = document.getElementById("supabaseModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeSupabaseModal() {
      const modal = document.getElementById("supabaseModal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    async function saveSupabaseConfigAndSync() {
      const url = String(document.getElementById("supabaseUrlInput").value || "").trim().replace(/\/+$/, "");
      const anonKey = String(document.getElementById("supabaseAnonKeyInput").value || "").trim();
      if (!/^https:\/\/.+\.supabase\.co$/i.test(url) || !anonKey) {
        showBanner("Enter a valid Supabase Project URL (https://xxxx.supabase.co) and anon key.", "error");
        return;
      }
      state.supabaseUrl = url;
      state.supabaseAnonKey = anonKey;
      localStorage.setItem(STORAGE_KEYS.SUPABASE_URL, url);
      localStorage.setItem(STORAGE_KEYS.SUPABASE_KEY, anonKey);
      updateSupabaseStatusIndicators();
      closeSupabaseModal();
      await syncFromSupabase();
    }

    async function syncFromSupabase(silent = false) {
      if (!isSupabaseConfigured()) {
        if (!silent) showBanner("Configure Supabase Project URL and anon key first via Supabase Config.", "warning");
        return;
      }
      try {
        const [boxesRows, skuRows, rulesRows] = await Promise.all([
          sbRequest("boxes_rejections?order=created_at.desc"),
          sbRequest("rejected_skus?order=id.asc"),
          sbRequest("access_rules?order=email.asc")
        ]);

        const skuMap = new Map();
        (skuRows || []).forEach(s => {
          const key = String(s.box_number || "").trim();
          if (!skuMap.has(key)) skuMap.set(key, []);
          skuMap.get(key).push({ sku: s.supplier_sku, qty: s.rejected_qty });
        });

        state.boxes = (boxesRows || []).map(row => normalizeBoxRecord({
          ...row,
          skus: skuMap.get(String(row.box_number || "").trim()) || []
        }));
        saveBoxesToStorage();

        if (Array.isArray(rulesRows) && rulesRows.length > 0) {
          const map = new Map();
          getDefaultAccessRules().forEach(r => map.set(r.email, r));
          rulesRows.forEach(r => {
            const clean = sanitizeAccessRuleEntry(r);
            if (clean) map.set(clean.email, clean);
          });
          state.accessRules = Array.from(map.values());
          localStorage.setItem(STORAGE_KEYS.ACCESS_CONFIG, JSON.stringify(state.accessRules));
        }

        updateDataSourceBadge("Live Supabase", true);
        const syncText = document.getElementById("lastSyncedText");
        if (syncText) syncText.textContent = `Last synced with Supabase: ${new Date().toLocaleTimeString()}`;
        updateAuthUI();
        renderAll();
        if (!silent) showBanner("Synced boxes, SKUs, and access rules from Supabase.", "info");
      } catch (err) {
        console.error(err);
        updateDataSourceBadge("Local Cache", false);
        if (!silent) showBanner(`Supabase sync failed: ${err.message}. Keeping local cache.`, "error");
      }
    }

    function populateReasonDropdowns() {
      const filterSelect = document.getElementById("reasonFilter");
      const modalSelect = document.getElementById("boxReasonInput");
      if (filterSelect) {
        const current = filterSelect.value || "ALL";
        filterSelect.innerHTML = `<option value="ALL">All Reasons</option>` + REJECTION_REASONS.map(r => `<option value="${escapeHtml(r)}">${escapeHtml(r)}</option>`).join("");
        filterSelect.value = REJECTION_REASONS.includes(current) ? current : "ALL";
      }
      if (modalSelect) {
        const currentModal = modalSelect.value || REJECTION_REASONS[0];
        modalSelect.innerHTML = REJECTION_REASONS.map(r => `<option value="${escapeHtml(r)}">${escapeHtml(r)}</option>`).join("");
        modalSelect.value = REJECTION_REASONS.includes(currentModal) ? currentModal : REJECTION_REASONS[0];
      }
    }

    function populateSupplierDropdown() {
      const select = document.getElementById("supplierFilter");
      if (!select) return;
      const current = select.value || "ALL";
      const vendors = Array.from(new Set((state.boxes || []).map(b => b.vendorName).filter(Boolean))).sort((a, b) => a.localeCompare(b));
      select.innerHTML = `<option value="ALL">All Suppliers</option>` + vendors.map(v => `<option value="${escapeHtml(v)}">${escapeHtml(v)}</option>`).join("");
      select.value = vendors.includes(current) ? current : "ALL";
    }

    function getFilteredBoxes() {
      const activeRule = getCurrentUserRule();
      const searchVal = String((document.getElementById("searchInput") && document.getElementById("searchInput").value) || "").trim().toLowerCase();
      const supplierVal = String((document.getElementById("supplierFilter") && document.getElementById("supplierFilter").value) || "ALL");
      const statusVal = String((document.getElementById("statusFilter") && document.getElementById("statusFilter").value) || "ALL");
      const channelVal = String((document.getElementById("channelFilter") && document.getElementById("channelFilter").value) || "ALL");
      const reasonVal = String((document.getElementById("reasonFilter") && document.getElementById("reasonFilter").value) || "ALL");

      return (state.boxes || []).filter(box => {
        if (activeRule && activeRule.channel && activeRule.channel !== "ALL" && box.boxChannel !== activeRule.channel) return false;
        if (supplierVal !== "ALL" && box.vendorName !== supplierVal) return false;
        if (statusVal !== "ALL" && box.boxStatus !== statusVal) return false;
        if (channelVal !== "ALL" && box.boxChannel !== channelVal) return false;
        if (reasonVal !== "ALL" && box.rejectionReason !== reasonVal) return false;
        if (searchVal) {
          const skuMatch = (box.skus || []).some(item => String(item.sku || "").toLowerCase().includes(searchVal));
          const hay = [box.boxNumber, box.poNumber, box.batchId, box.vendorName, box.rejectionReason, box.createdBy].join(" ").toLowerCase();
          if (!hay.includes(searchVal) && !skuMatch) return false;
        }
        return true;
      });
    }

    function clearFilters() {
      ["searchInput", "supplierFilter", "statusFilter", "channelFilter", "reasonFilter"].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.value = id === "searchInput" ? "" : "ALL";
      });
      renderAll();
    }

    function renderKpis(filteredBoxes) {
      const pendingList = filteredBoxes.filter(b => b.boxStatus === "Pending");
      const pickedList = filteredBoxes.filter(b => b.boxStatus === "Picked");
      const pendingQty = pendingList.reduce((s, b) => s + b.totalRejectedQty, 0);
      const pickedQty = pickedList.reduce((s, b) => s + b.totalRejectedQty, 0);
      const totalQty = filteredBoxes.reduce((s, b) => s + b.totalRejectedQty, 0);
      const uniquePos = new Set(filteredBoxes.map(b => b.poNumber).filter(Boolean)).size;
      const uniqueBatches = new Set(filteredBoxes.map(b => b.batchId).filter(Boolean)).size;
      const uniqueSkus = new Set();
      let retailCount = 0;
      let mpCount = 0;
      filteredBoxes.forEach(b => {
        if (b.boxChannel === "Marketplace") mpCount += 1; else retailCount += 1;
        (b.skus || []).forEach(s => { if (s.sku) uniqueSkus.add(s.sku); });
      });

      document.getElementById("kpiTotalBoxes").textContent = String(filteredBoxes.length);
      document.getElementById("kpiTotalBoxesSub").textContent = `${uniquePos} POs · ${uniqueBatches} Batches`;
      document.getElementById("kpiPendingBoxes").textContent = String(pendingList.length);
      document.getElementById("kpiPendingQtySub").textContent = `${pendingQty} units awaiting pick`;
      document.getElementById("kpiPickedBoxes").textContent = String(pickedList.length);
      document.getElementById("kpiPickedQtySub").textContent = `${pickedQty} units picked`;
      document.getElementById("kpiTotalQty").textContent = String(totalQty);
      document.getElementById("kpiUniqueSkus").textContent = String(uniqueSkus.size);
      document.getElementById("kpiChannelSplitSub").textContent = `Retail: ${retailCount} · MP: ${mpCount}`;
    }

    function renderReasonBreakdown(filteredBoxes) {
      const container = document.getElementById("reasonBreakdownList");
      const map = new Map();
      REJECTION_REASONS.forEach(r => map.set(r, 0));
      let total = 0;
      filteredBoxes.forEach(b => {
        map.set(b.rejectionReason, (map.get(b.rejectionReason) || 0) + b.totalRejectedQty);
        total += b.totalRejectedQty;
      });
      const sorted = Array.from(map.entries()).sort((a, b) => b[1] - a[1]);
      container.innerHTML = sorted.map(([reason, qty]) => {
        const pct = total > 0 ? Math.round((qty / total) * 100) : 0;
        return `
          <div>
            <div class="flex items-center justify-between text-xs mb-1">
              <span class="font-semibold text-gray-800">${escapeHtml(reason)}</span>
              <span class="font-bold text-gray-600 tabular-nums">${qty} units (${pct}%)</span>
            </div>
            <div class="w-full h-2 rounded-full bg-gray-100 overflow-hidden">
              <div class="h-full rounded-full bg-jumia-orange" style="width:${pct}%"></div>
            </div>
          </div>`;
      }).join("");
    }

    function renderChannelMix(filteredBoxes) {
      const container = document.getElementById("channelMixContainer");
      const total = filteredBoxes.length;
      const retail = filteredBoxes.filter(b => b.boxChannel === "Retail").length;
      const mp = filteredBoxes.filter(b => b.boxChannel === "Marketplace").length;
      const pending = filteredBoxes.filter(b => b.boxStatus === "Pending").length;
      const picked = filteredBoxes.filter(b => b.boxStatus === "Picked").length;
      const rPct = total > 0 ? Math.round((retail / total) * 100) : 0;
      const mPct = total > 0 ? Math.round((mp / total) * 100) : 0;
      container.innerHTML = `
        <div class="p-3 rounded-xl bg-gray-50 border border-jumia-border space-y-2">
          <div class="flex justify-between text-xs font-bold"><span>Retail Boxes</span><span class="tabular-nums">${retail} (${rPct}%)</span></div>
          <div class="w-full h-2 rounded-full bg-gray-200 overflow-hidden"><div class="h-full bg-jumia-orange" style="width:${rPct}%"></div></div>
        </div>
        <div class="p-3 rounded-xl bg-gray-50 border border-jumia-border space-y-2">
          <div class="flex justify-between text-xs font-bold"><span>Marketplace Boxes</span><span class="tabular-nums">${mp} (${mPct}%)</span></div>
          <div class="w-full h-2 rounded-full bg-gray-200 overflow-hidden"><div class="h-full bg-jumia-charcoal" style="width:${mPct}%"></div></div>
        </div>
        <div class="grid grid-cols-2 gap-2 text-xs pt-1">
          <div class="p-2.5 rounded-xl bg-amber-50 border border-amber-200"><div class="text-amber-800 font-semibold">Pending</div><div class="text-base font-extrabold text-amber-900 tabular-nums">${pending}</div></div>
          <div class="p-2.5 rounded-xl bg-emerald-50 border border-emerald-200"><div class="text-emerald-800 font-semibold">Picked</div><div class="text-base font-extrabold text-emerald-900 tabular-nums">${picked}</div></div>
        </div>`;
    }

    function updateDeleteSelectionBar(filteredBoxes) {
      const allowDelete = canUserDeleteBoxes();
      const headerCell = document.getElementById("selectAllBoxesHeader");
      const selectAllCb = document.getElementById("selectAllBoxesCheckbox");
      const bulkBtn = document.getElementById("deleteSelectedBoxesBtn");
      const countLabel = document.getElementById("selectedBoxesCountLabel");

      const visibleIds = new Set(filteredBoxes.map(b => b.boxNumber));
      state.selectedBoxIds = state.selectedBoxIds.filter(id => visibleIds.has(id));

      if (!allowDelete) {
        state.selectedBoxIds = [];
        headerCell.classList.add("hidden");
        bulkBtn.classList.add("hidden");
        bulkBtn.classList.remove("inline-flex");
        return;
      }
      headerCell.classList.remove("hidden");
      selectAllCb.checked = filteredBoxes.length > 0 && filteredBoxes.every(b => state.selectedBoxIds.includes(b.boxNumber));
      countLabel.textContent = String(state.selectedBoxIds.length);
      if (state.selectedBoxIds.length > 0) {
        bulkBtn.classList.remove("hidden");
        bulkBtn.classList.add("inline-flex");
      } else {
        bulkBtn.classList.add("hidden");
        bulkBtn.classList.remove("inline-flex");
      }
    }

    function renderBoxesTable(filteredBoxes) {
      const tbody = document.getElementById("boxesTableBody");
      const allowDelete = canUserDeleteBoxes();
      const allowPick = canUserPickPendingBox();
      const allowRevert = canUserRevertPickedToPending();
      updateDeleteSelectionBar(filteredBoxes);

      if (filteredBoxes.length === 0) {
        tbody.innerHTML = `<tr><td colspan="${allowDelete ? 10 : 9}" class="py-10 px-4 text-center text-sm text-gray-500">No boxes match the current filters.</td></tr>`;
        return;
      }

      tbody.innerHTML = filteredBoxes.map(box => {
        const isSelected = state.selectedBoxIds.includes(box.boxNumber);
        const statusBadge = box.boxStatus === "Picked"
          ? `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-200">Picked</span>`
          : `<span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800 border border-amber-200">Pending</span>`;

        const channelBadge = box.boxChannel === "Marketplace"
          ? `<span class="px-2 py-0.5 rounded-md text-xs font-semibold bg-purple-50 text-purple-800 border border-purple-200">Marketplace</span>`
          : `<span class="px-2 py-0.5 rounded-md text-xs font-semibold bg-orange-50 text-orange-800 border border-orange-200">Retail</span>`;

        const checkboxCell = allowDelete
          ? `<td class="py-3 px-3 text-center no-print"><input type="checkbox" ${isSelected ? "checked" : ""} onchange="toggleBoxSelection('${escapeAttr(box.boxNumber)}', this.checked)" class="w-4 h-4 rounded border-gray-300 text-red-600 cursor-pointer" /></td>`
          : "";

        let workflowBtn = "";
        if (box.boxStatus === "Pending" && allowPick) {
          workflowBtn = `<button type="button" onclick="requestMarkBoxPicked('${escapeAttr(box.boxNumber)}')" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-yellow-300 hover:bg-yellow-400 text-yellow-950 border border-yellow-500 cursor-pointer">Mark Picked</button>`;
        } else if (box.boxStatus === "Picked" && allowRevert) {
          workflowBtn = `<button type="button" onclick="revertBoxToPending('${escapeAttr(box.boxNumber)}')" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-amber-50 hover:bg-amber-100 text-amber-900 border border-amber-300 cursor-pointer">→ Pending</button>`;
        }

        const deleteBtn = allowDelete
          ? `<button type="button" onclick="openSingleBoxDeleteModal('${escapeAttr(box.boxNumber)}')" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 cursor-pointer">Delete</button>`
          : "";

        return `
          <tr class="hover:bg-gray-50/80 transition">
            ${checkboxCell}
            <td class="py-3 px-4 font-mono font-bold text-xs text-jumia-charcoal whitespace-nowrap">${escapeHtml(box.boxNumber)}</td>
            <td class="py-3 px-4 text-xs text-gray-700 whitespace-nowrap"><div class="font-semibold">${escapeHtml(box.poNumber || "—")}</div><div class="text-gray-400 font-mono">${escapeHtml(box.batchId || "—")}</div></td>
            <td class="py-3 px-4 text-xs font-semibold text-gray-800">${escapeHtml(box.vendorName)}</td>
            <td class="py-3 px-4 whitespace-nowrap">${channelBadge}</td>
            <td class="py-3 px-4 text-xs font-medium text-gray-700">${escapeHtml(box.rejectionReason)}</td>
            <td class="py-3 px-4 text-right font-extrabold text-xs text-jumia-charcoal tabular-nums">${box.totalRejectedQty}</td>
            <td class="py-3 px-4 whitespace-nowrap">${statusBadge}</td>
            <td class="py-3 px-4 text-xs text-gray-500 whitespace-nowrap"><div class="truncate max-w-[160px]">${escapeHtml(box.createdBy)}</div><div class="text-[11px] text-gray-400">${escapeHtml(formatShortDate(box.createdAt))}</div></td>
            <td class="py-3 px-4 text-right whitespace-nowrap no-print">
              <div class="inline-flex items-center gap-1.5">
                <button type="button" onclick="openInspectBoxModal('${escapeAttr(box.boxNumber)}')" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-white hover:bg-gray-100 text-gray-800 border border-jumia-border cursor-pointer">Inspect</button>
                ${workflowBtn}
                ${deleteBtn}
              </div>
            </td>
          </tr>`;
      }).join("");
    }

    function renderSkusTable(filteredBoxes) {
      const tbody = document.getElementById("skusTableBody");
      const rollup = new Map();
      filteredBoxes.forEach(box => {
        (box.skus || []).forEach(item => {
          if (!item.sku) return;
          if (!rollup.has(item.sku)) rollup.set(item.sku, { sku: item.sku, boxes: new Set(), channels: new Set(), reasons: new Map(), totalQty: 0 });
          const e = rollup.get(item.sku);
          e.boxes.add(box.boxNumber);
          e.channels.add(box.boxChannel);
          e.reasons.set(box.rejectionReason, (e.reasons.get(box.rejectionReason) || 0) + item.qty);
          e.totalQty += item.qty;
        });
      });
      const list = Array.from(rollup.values()).sort((a, b) => b.totalQty - a.totalQty);
      if (list.length === 0) {
        tbody.innerHTML = `<tr><td colspan="5" class="py-8 px-4 text-center text-sm text-gray-500">No rejected SKUs in the current view.</td></tr>`;
        return;
      }
      tbody.innerHTML = list.map(e => {
        let topReason = "—", maxQ = -1;
        e.reasons.forEach((q, r) => { if (q > maxQ) { maxQ = q; topReason = r; } });
        return `<tr><td class="py-3 px-4 font-mono font-bold text-xs">${escapeHtml(e.sku)}</td><td class="py-3 px-4 text-xs tabular-nums">${e.boxes.size}</td><td class="py-3 px-4 text-xs">${escapeHtml(Array.from(e.channels).join(", "))}</td><td class="py-3 px-4 text-xs">${escapeHtml(topReason)}</td><td class="py-3 px-4 text-right font-extrabold text-xs text-jumia-orangeDark tabular-nums">${e.totalQty}</td></tr>`;
      }).join("");
    }

    function renderAll() {
      populateReasonDropdowns();
      populateSupplierDropdown();
      const filteredBoxes = getFilteredBoxes();
      document.getElementById("filterSummaryText").textContent = `Showing ${filteredBoxes.length} of ${state.boxes.length} boxes`;
      renderKpis(filteredBoxes);
      renderReasonBreakdown(filteredBoxes);
      renderChannelMix(filteredBoxes);
      renderBoxesTable(filteredBoxes);
      renderSkusTable(filteredBoxes);
    }

    function addSkuRow(initialSku = "", initialQty = DEFAULT_REJECTED_QTY) {
      const container = document.getElementById("skuRowsContainer");
      const row = document.createElement("div");
      row.className = "sku-row flex items-center gap-2";
      const skuInput = document.createElement("input");
      skuInput.type = "text"; skuInput.required = true; skuInput.placeholder = "Supplier SKU (press Enter for next)"; skuInput.value = initialSku;
      skuInput.className = "sku-code-input flex-1 px-3 py-2 rounded-xl border border-jumia-border text-xs bg-white";
      skuInput.addEventListener("keydown", e => {
        if (e.key === "Enter") { e.preventDefault(); const r = addSkuRow("", DEFAULT_REJECTED_QTY); r.querySelector(".sku-code-input").focus(); }
      });
      const qtyInput = document.createElement("input");
      qtyInput.type = "number"; qtyInput.min = "1"; qtyInput.max = String(MAX_BOX_QTY); qtyInput.required = true; qtyInput.value = String(initialQty);
      qtyInput.className = "sku-qty-input w-24 px-3 py-2 rounded-xl border border-jumia-border text-xs bg-white tabular-nums";
      qtyInput.addEventListener("input", updateModalTotalQty);
      const removeBtn = document.createElement("button");
      removeBtn.type = "button"; removeBtn.textContent = "✕";
      removeBtn.className = "px-2.5 py-2 rounded-xl text-xs font-bold text-gray-500 hover:text-red-600 cursor-pointer";
      removeBtn.addEventListener("click", () => { if (container.querySelectorAll(".sku-row").length > 1) { row.remove(); updateModalTotalQty(); } });
      row.append(skuInput, qtyInput, removeBtn);
      container.appendChild(row);
      updateModalTotalQty();
      return row;
    }

    function updateModalTotalQty() {
      let total = 0;
      document.querySelectorAll("#skuRowsContainer .sku-qty-input").forEach(inp => { total += Math.max(0, parseInt(inp.value, 10) || 0); });
      const el = document.getElementById("modalTotalQtyDisplay");
      el.textContent = String(total);
      el.classList.toggle("text-red-600", total > MAX_BOX_QTY);
    }

    function openAddBoxModal() {
      if (!getCurrentUserRule()) { openSignInModal(); return; }
      populateReasonDropdowns();
      document.getElementById("modalCreatingAsEmail").textContent = normalizeEmail(state.signedInEmail);
      document.getElementById("boxPoInput").value = "";
      document.getElementById("boxBatchInput").value = "";
      document.getElementById("boxVendorInput").value = "";
      document.getElementById("boxChannelInput").value = DEFAULT_BOX_CHANNEL;
      const skuContainer = document.getElementById("skuRowsContainer");
      skuContainer.innerHTML = "";
      addSkuRow("", DEFAULT_REJECTED_QTY);
      const modal = document.getElementById("addBoxModal");
      modal.classList.remove("hidden"); modal.classList.add("flex");
    }

    function closeAddBoxModal() {
      const modal = document.getElementById("addBoxModal");
      modal.classList.add("hidden"); modal.classList.remove("flex");
    }

    async function handleCreateBoxSubmit(event) {
      event.preventDefault();
      const activeUser = normalizeEmail(state.signedInEmail);
      if (!activeUser || !getCurrentUserRule()) { openSignInModal(); return; }

      const poNumber = document.getElementById("boxPoInput").value.trim();
      const batchId = document.getElementById("boxBatchInput").value.trim();
      const vendorName = document.getElementById("boxVendorInput").value.trim();
      const boxChannel = document.getElementById("boxChannelInput").value.trim();
      const rejectionReason = document.getElementById("boxReasonInput").value.trim();

      const skus = [];
      for (const row of document.querySelectorAll("#skuRowsContainer .sku-row")) {
        const skuCode = row.querySelector(".sku-code-input").value.trim();
        const qty = parseInt(row.querySelector(".sku-qty-input").value || "0", 10) || 0;
        if (skuCode) {
          if (qty < 1) { showBanner("Each SKU quantity must be at least 1.", "error"); return; }
          skus.push({ sku: skuCode, qty });
        }
      }
      if (skus.length === 0) { showBanner("Please enter at least one Supplier SKU.", "error"); return; }
      const totalQty = skus.reduce((s, i) => s + i.qty, 0);
      if (totalQty > MAX_BOX_QTY) { showBanner(`Total rejected quantity exceeds ${MAX_BOX_QTY}.`, "error"); return; }

      const boxNumber = generateNextBoxNumber();
      const newBox = normalizeBoxRecord({
        boxNumber, poNumber, batchId, vendorName, boxChannel, rejectionReason,
        totalRejectedQty: totalQty, boxStatus: DEFAULT_BOX_STATUS,
        createdBy: activeUser, createdAt: new Date().toISOString(), skus
      });

      state.boxes = [newBox, ...state.boxes];
      saveBoxesToStorage();
      closeAddBoxModal();
      renderAll();

      if (isSupabaseConfigured()) {
        try {
          await sbRequest("boxes_rejections", {
            method: "POST",
            headers: { "Prefer": "return=minimal" },
            body: JSON.stringify([{
              box_number: newBox.boxNumber,
              po_number: newBox.poNumber,
              batch_id: newBox.batchId,
              vendor_name: newBox.vendorName,
              box_channel: newBox.boxChannel,
              rejection_reason: newBox.rejectionReason,
              total_rejected_qty: newBox.totalRejectedQty,
              box_status: newBox.boxStatus,
              created_by: newBox.createdBy,
              created_at: newBox.createdAt
            }])
          });
          await sbRequest("rejected_skus", {
            method: "POST",
            headers: { "Prefer": "return=minimal" },
            body: JSON.stringify(newBox.skus.map(item => ({
              box_number: newBox.boxNumber,
              supplier_sku: item.sku,
              rejected_qty: item.qty
            })))
          });
          showBanner(`Created and saved ${newBox.boxNumber} to Supabase.`, "info");
          return;
        } catch (err) {
          console.error(err);
          showBanner(`Saved locally, but Supabase insert failed: ${err.message}`, "warning");
          return;
        }
      }
      showBanner(`Created box ${newBox.boxNumber} locally under ${activeUser}.`, "info");
    }

    let pendingPickTargetBoxNumber = "";

    function requestMarkBoxPicked(boxNumber) {
      if (!canUserPickPendingBox()) { showBanner("Permission denied for Pending → Picked.", "error"); return; }
      const box = state.boxes.find(b => b.boxNumber === boxNumber);
      if (!box) return;
      pendingPickTargetBoxNumber = boxNumber;
      document.getElementById("yellowPickConfirmDetails").textContent = `Box ${box.boxNumber} (${box.vendorName}, ${box.totalRejectedQty} units) will change from Pending to Picked.`;
      const modal = document.getElementById("pendingToPickedYellowModal");
      modal.classList.remove("hidden"); modal.classList.add("flex");
    }

    function closePendingToPickedModal() {
      pendingPickTargetBoxNumber = "";
      const modal = document.getElementById("pendingToPickedYellowModal");
      modal.classList.add("hidden"); modal.classList.remove("flex");
    }

    async function confirmPendingToPickedStatus() {
      if (!canUserPickPendingBox()) { closePendingToPickedModal(); return; }
      const box = state.boxes.find(b => b.boxNumber === pendingPickTargetBoxNumber);
      if (box) {
        box.boxStatus = "Picked";
        saveBoxesToStorage();
        renderAll();
        if (isSupabaseConfigured()) {
          try {
            await sbRequest(`boxes_rejections?box_number=eq.${encodeURIComponent(box.boxNumber)}`, {
              method: "PATCH",
              headers: { "Prefer": "return=minimal" },
              body: JSON.stringify({ box_status: "Picked" })
            });
          } catch (e) { console.error(e); }
        }
        showBanner(`Box ${box.boxNumber} confirmed and marked as Picked.`, "warning");
      }
      closePendingToPickedModal();
      closeInspectBoxModal();
    }

    async function revertBoxToPending(boxNumber) {
      if (!canUserRevertPickedToPending()) { showBanner(`Only ${SOLE_ADMIN_EMAIL} can revert Picked → Pending.`, "error"); return; }
      const box = state.boxes.find(b => b.boxNumber === boxNumber);
      if (!box) return;
      box.boxStatus = "Pending";
      saveBoxesToStorage();
      renderAll();
      closeInspectBoxModal();
      if (isSupabaseConfigured()) {
        try {
          await sbRequest(`boxes_rejections?box_number=eq.${encodeURIComponent(box.boxNumber)}`, {
            method: "PATCH",
            headers: { "Prefer": "return=minimal" },
            body: JSON.stringify({ box_status: "Pending" })
          });
        } catch (e) { console.error(e); }
      }
      showBanner(`Box ${box.boxNumber} reverted to Pending by Admin.`, "warning");
    }

    function openInspectBoxModal(boxNumber) {
      const box = state.boxes.find(b => b.boxNumber === boxNumber);
      if (!box) return;
      document.getElementById("inspectBoxTitle").textContent = `Box ${box.boxNumber}`;
      document.getElementById("inspectBoxSubtitle").textContent = `Status: ${box.boxStatus} · Channel: ${box.boxChannel} · Total Qty: ${box.totalRejectedQty}`;
      document.getElementById("inspectBoxBody").innerHTML = `
        <div class="grid grid-cols-2 gap-2.5 text-xs bg-gray-50 p-3.5 rounded-xl border border-jumia-border">
          <div><span class="text-gray-500">PO:</span> <span class="font-semibold">${escapeHtml(box.poNumber || "—")}</span></div>
          <div><span class="text-gray-500">Batch:</span> <span class="font-mono font-semibold">${escapeHtml(box.batchId || "—")}</span></div>
          <div><span class="text-gray-500">Vendor:</span> <span class="font-semibold">${escapeHtml(box.vendorName)}</span></div>
          <div><span class="text-gray-500">Reason:</span> <span class="font-semibold">${escapeHtml(box.rejectionReason)}</span></div>
          <div class="col-span-2"><span class="text-gray-500">Created By:</span> <span class="font-mono font-semibold">${escapeHtml(box.createdBy)}</span></div>
        </div>
        <div class="space-y-1.5 max-h-44 overflow-y-auto custom-scroll">
          ${(box.skus || []).map(i => `<div class="flex justify-between py-1.5 px-3 rounded-lg bg-gray-50 border border-jumia-border text-xs"><span class="font-mono font-bold">${escapeHtml(i.sku)}</span><span class="font-extrabold tabular-nums">${i.qty} units</span></div>`).join("")}
        </div>`;

      const btns = [];
      if (box.boxStatus === "Pending" && canUserPickPendingBox()) btns.push(`<button type="button" onclick="requestMarkBoxPicked('${escapeAttr(box.boxNumber)}')" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-yellow-300 text-yellow-950 border border-yellow-500 cursor-pointer">Mark Picked</button>`);
      else if (box.boxStatus === "Picked" && canUserRevertPickedToPending()) btns.push(`<button type="button" onclick="revertBoxToPending('${escapeAttr(box.boxNumber)}')" class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-amber-50 text-amber-900 border border-amber-300 cursor-pointer">Revert to Pending</button>`);
      if (canUserDeleteBoxes()) btns.push(`<button type="button" onclick="openSingleBoxDeleteModal('${escapeAttr(box.boxNumber)}')" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-red-600 text-white cursor-pointer">Delete Box</button>`);
      btns.push(`<button type="button" onclick="closeInspectBoxModal()" class="px-4 py-2 rounded-xl text-xs font-semibold border border-jumia-border cursor-pointer">Close</button>`);
      document.getElementById("inspectBoxFooter").innerHTML = btns.join("");
      const modal = document.getElementById("inspectBoxModal");
      modal.classList.remove("hidden"); modal.classList.add("flex");
    }

    function closeInspectBoxModal() {
      const modal = document.getElementById("inspectBoxModal");
      modal.classList.add("hidden"); modal.classList.remove("flex");
    }

    function toggleBoxSelection(boxNumber, checked) {
      if (!canUserDeleteBoxes()) return;
      const set = new Set(state.selectedBoxIds);
      if (checked) set.add(boxNumber); else set.delete(boxNumber);
      state.selectedBoxIds = Array.from(set);
      renderAll();
    }

    function toggleSelectAllBoxes(checked) {
      if (!canUserDeleteBoxes()) return;
      state.selectedBoxIds = checked ? getFilteredBoxes().map(b => b.boxNumber) : [];
      renderAll();
    }

    let pendingDeleteBoxIds = [];
    function openSingleBoxDeleteModal(boxNumber) { if (canUserDeleteBoxes()) { pendingDeleteBoxIds = [boxNumber]; openDeleteTwoStepModalWithIds(pendingDeleteBoxIds); } }
    function openDeleteBoxesTwoStepModal() { if (canUserDeleteBoxes() && state.selectedBoxIds.length > 0) { pendingDeleteBoxIds = [...state.selectedBoxIds]; openDeleteTwoStepModalWithIds(pendingDeleteBoxIds); } }

    function openDeleteTwoStepModalWithIds(ids) {
      const boxes = state.boxes.filter(b => ids.includes(b.boxNumber));
      document.getElementById("deleteSelectedBoxesPreview").innerHTML = boxes.map(b => `<div class="flex justify-between px-3 py-2 rounded-lg bg-gray-50 border border-jumia-border"><span class="font-mono font-bold">${escapeHtml(b.boxNumber)}</span><span>${escapeHtml(b.vendorName)} · ${b.totalRejectedQty} units</span></div>`).join("");
      document.getElementById("deleteFinalSummaryText").textContent = `You are about to permanently delete ${boxes.length} box(es).`;
      backDeleteToStepOne();
      document.getElementById("deleteConfirmCheckbox").checked = false;
      updateDeleteFinalButtonState();
      const modal = document.getElementById("deleteBoxTwoStepModal");
      modal.classList.remove("hidden"); modal.classList.add("flex");
    }

    function closeDeleteBoxTwoStepModal() {
      pendingDeleteBoxIds = [];
      const modal = document.getElementById("deleteBoxTwoStepModal");
      modal.classList.add("hidden"); modal.classList.remove("flex");
    }

    function advanceDeleteToStepTwo() {
      document.getElementById("deleteStepTitle").textContent = "Step 2 of 2: Final Confirmation";
      document.getElementById("deleteStep1Panel").classList.add("hidden");
      document.getElementById("deleteStep2Panel").classList.remove("hidden");
      document.getElementById("deleteStep1Actions").classList.add("hidden");
      const act2 = document.getElementById("deleteStep2Actions");
      act2.classList.remove("hidden"); act2.classList.add("flex");
    }

    function backDeleteToStepOne() {
      document.getElementById("deleteStepTitle").textContent = "Step 1 of 2: Warning Before Deleting Box(es)";
      document.getElementById("deleteStep1Panel").classList.remove("hidden");
      document.getElementById("deleteStep2Panel").classList.add("hidden");
      document.getElementById("deleteStep1Actions").classList.remove("hidden");
      const act2 = document.getElementById("deleteStep2Actions");
      act2.classList.add("hidden"); act2.classList.remove("flex");
    }

    function updateDeleteFinalButtonState() {
      document.getElementById("confirmPermanentDeleteBtn").disabled = !document.getElementById("deleteConfirmCheckbox").checked;
    }

    async function executeConfirmedBoxDeletion() {
      if (!canUserDeleteBoxes() || !document.getElementById("deleteConfirmCheckbox").checked) return;
      const ids = [...pendingDeleteBoxIds];
      const set = new Set(ids);
      state.boxes = state.boxes.filter(b => !set.has(b.boxNumber));
      state.selectedBoxIds = state.selectedBoxIds.filter(id => !set.has(id));
      saveBoxesToStorage();
      closeDeleteBoxTwoStepModal();
      closeInspectBoxModal();
      renderAll();

      if (isSupabaseConfigured()) {
        try {
          const encoded = ids.map(id => `"${encodeURIComponent(id)}"`).join(",");
          await sbRequest(`boxes_rejections?box_number=in.(${encoded})`, { method: "DELETE" });
        } catch (e) { console.error(e); }
      }
      showBanner(`Deleted ${ids.length} box(es).`, "warning");
    }

    function openAccessModal() {
      const isOwner = isSoleAdminSignedIn();
      document.getElementById("soleAdminRoleAssignmentPanel").classList.toggle("hidden", !isOwner);
      document.getElementById("accessReadOnlyNotice").classList.toggle("hidden", isOwner);
      document.getElementById("saveAccessRulesBtn").classList.toggle("hidden", !isOwner);
      if (!state.accessRules.length) loadAccessRules();
      renderAccessRulesList();
      const modal = document.getElementById("accessModal");
      modal.classList.remove("hidden"); modal.classList.add("flex");
    }

    function closeAccessModal() {
      const modal = document.getElementById("accessModal");
      modal.classList.add("hidden"); modal.classList.remove("flex");
    }

    function renderAccessRulesList() {
      const isOwner = isSoleAdminSignedIn();
      document.getElementById("accessRulesList").innerHTML = state.accessRules.map((rule, idx) => {
        const isAdminRow = normalizeEmail(rule.email) === SOLE_ADMIN_EMAIL;
        const removeBtn = isOwner && !isAdminRow ? `<button type="button" onclick="removeAccessRuleAt(${idx})" class="px-2.5 py-1 rounded-lg text-xs font-bold text-red-600 hover:bg-red-50 cursor-pointer">Remove</button>` : "";
        return `<div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-gray-50 border border-jumia-border text-xs"><div><div class="font-mono font-bold">${escapeHtml(rule.email)}</div><div class="text-gray-500 mt-0.5">Role: <b>${escapeHtml(rule.role)}</b> · Channel: <b>${escapeHtml(rule.channel)}</b> · Pick: <b>${rule.canPick ? "Yes" : "No"}</b> · Delete: <b>${rule.canDelete ? "Yes" : "No"}</b></div></div>${removeBtn}</div>`;
      }).join("");
    }

    function addGrantUser() {
      if (!isSoleAdminSignedIn()) return;
      const email = normalizeEmail(document.getElementById("grantEmailInput").value);
      if (!isJumiaEmail(email)) { showBanner("Enter a valid @jumia.com email.", "error"); return; }
      const clean = sanitizeAccessRuleEntry({
        email,
        role: document.getElementById("grantRoleSelect").value,
        channel: document.getElementById("grantChannelSelect").value,
        canPick: document.getElementById("grantCanPickInput").checked,
        canDelete: document.getElementById("grantCanDeleteInput").checked
      });
      state.accessRules = [clean, ...state.accessRules.filter(r => normalizeEmail(r.email) !== email)];
      document.getElementById("grantEmailInput").value = "";
      renderAccessRulesList();
    }

    function removeAccessRuleAt(index) {
      if (!isSoleAdminSignedIn()) return;
      const target = state.accessRules[index];
      if (!target || normalizeEmail(target.email) === SOLE_ADMIN_EMAIL) return;
      state.accessRules.splice(index, 1);
      renderAccessRulesList();
    }

    async function saveAccessRules() {
      if (!isSoleAdminSignedIn()) return;
      const cleanList = state.accessRules.map(sanitizeAccessRuleEntry).filter(Boolean);
      if (!cleanList.some(r => r.email === SOLE_ADMIN_EMAIL)) cleanList.unshift(getDefaultAccessRules()[0]);
      state.accessRules = cleanList;
      localStorage.setItem(STORAGE_KEYS.ACCESS_CONFIG, JSON.stringify(cleanList));

      if (isSupabaseConfigured()) {
        try {
          await sbRequest("access_rules?on_conflict=email", {
            method: "POST",
            headers: { "Prefer": "resolution=merge-duplicates,return=minimal" },
            body: JSON.stringify(cleanList.map(r => ({
              email: r.email,
              role: r.role,
              channel: r.channel,
              can_pick: r.canPick,
              can_delete: r.canDelete,
              updated_at: new Date().toISOString()
            })))
          });
          showBanner("Saved and synced access rules to Supabase.", "info");
        } catch (e) {
          console.error(e);
          showBanner(`Saved locally, but Supabase sync failed: ${e.message}`, "warning");
        }
      } else {
        showBanner("Saved access rules locally.", "info");
      }
      closeAccessModal();
      updateAuthUI();
      renderAll();
    }

    function openSchemaModal() { const m = document.getElementById("schemaModal"); m.classList.remove("hidden"); m.classList.add("flex"); }
    function closeSchemaModal() { const m = document.getElementById("schemaModal"); m.classList.add("hidden"); m.classList.remove("flex"); }
    function openSignInModal() {
      const m = document.getElementById("signInModal");
      document.getElementById("signInErrorText").classList.add("hidden");
      document.getElementById("signInEmailInput").value = state.signedInEmail || "";
      m.classList.remove("hidden"); m.classList.add("flex");
    }
    function closeSignInModal() { const m = document.getElementById("signInModal"); m.classList.add("hidden"); m.classList.remove("flex"); }

    function loadSampleData() {
      const now = new Date().toISOString();
      state.boxes = [
        normalizeBoxRecord({ boxNumber: "JIRB-0000000001", poNumber: "PO-904812", batchId: "BATCH-2026-12A", vendorName: "Nile Electronics", boxChannel: "Retail", rejectionReason: "Damage", boxStatus: "Pending", createdBy: SOLE_ADMIN_EMAIL, createdAt: now, skus: [{ sku: "SKU-ELEC-101", qty: 4 }] }),
        normalizeBoxRecord({ boxNumber: "JIRB-0000000002", poNumber: "PO-904819", batchId: "BATCH-2026-12A", vendorName: "Cairo Home Goods", boxChannel: "Marketplace", rejectionReason: "Wrong Size", boxStatus: "Picked", createdBy: SOLE_ADMIN_EMAIL, createdAt: now, skus: [{ sku: "SKU-HOME-509", qty: 5 }] })
      ];
      saveBoxesToStorage();
      renderAll();
    }

    function resetAllLocalData() { state.boxes = []; state.selectedBoxIds = []; saveBoxesToStorage(); renderAll(); }
    function downloadCsv(filename, rows) {
      const csv = rows.map(r => r.map(c => `"${String(c ?? "").replace(/"/g, '""')}"`).join(",")).join("\n");
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([csv], { type: "text/csv;charset=utf-8;" }));
      a.download = filename; a.click();
    }
    function exportBoxesCsv() { downloadCsv("inbound_rejections_boxes.csv", [["Box Number", "PO", "Batch", "Vendor", "Channel", "Reason", "Qty", "Status", "Created By", "Created At"], ...getFilteredBoxes().map(b => [b.boxNumber, b.poNumber, b.batchId, b.vendorName, b.boxChannel, b.rejectionReason, b.totalRejectedQty, b.boxStatus, b.createdBy, b.createdAt])]); }
    function exportSkusCsv() { downloadCsv("inbound_rejections_skus.csv", [["Box Number", "PO", "Batch", "SKU", "Qty", "Reason", "Created At"], ...getFilteredBoxes().flatMap(b => b.skus.map(i => [b.boxNumber, b.poNumber, b.batchId, i.sku, i.qty, b.rejectionReason, b.createdAt]))]); }
    function formatShortDate(iso) { const d = new Date(iso); return Number.isNaN(d.getTime()) ? String(iso).slice(0, 10) : d.toLocaleDateString(); }
    function escapeHtml(v) { return String(v ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#39;"); }
    function escapeAttr(v) { return escapeHtml(v).replace(/`/g, "&#96;"); }

    document.addEventListener("DOMContentLoaded", async () => {
      loadAccessRules();
      loadBoxesFromStorage();
      const { url, anonKey } = getSupabaseCredentials();
      state.supabaseUrl = url;
      state.supabaseAnonKey = anonKey;
      if (url && /^https:\/\/.+\.supabase\.co$/i.test(url)) {
        localStorage.setItem(STORAGE_KEYS.SUPABASE_URL, url);
      }
      if (anonKey) {
        localStorage.setItem(STORAGE_KEYS.SUPABASE_KEY, anonKey);
      }
      const savedEmail = normalizeEmail(localStorage.getItem(STORAGE_KEYS.SIGNED_IN_EMAIL) || "");
      if (savedEmail && isJumiaEmail(savedEmail)) state.signedInEmail = savedEmail;
      updateAuthUI();
      renderAll();
      if (isSupabaseConfigured()) {
        await syncFromSupabase(true);
      }
    });
  </script>
</body>
</html>
