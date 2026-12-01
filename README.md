<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BLOXBOOST - Dịch Vụ Cày Thuê Roblox</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        body { background-color: #0b0e14; color: #e2e8f0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        .neon-border { box-shadow: 0 0 15px rgba(59, 130, 246, 0.25); }
        .card-hover:hover { transform: translateY(-4px); transition: all 0.2s ease; border-color: #3b82f6; }
    </style>
</head>
<body class="antialiased">

    <!-- Navbar -->
    <nav class="bg-[#111622] border-b border-gray-800 sticky top-0 z-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-gamepad text-blue-500 text-2xl"></i>
                    <span class="font-extrabold text-xl tracking-wider text-white">BLOX<span class="text-blue-500">BOOST</span></span>
                </div>
                <div class="hidden md:flex space-x-6 text-sm font-medium">
                    <a href="#services" class="text-gray-300 hover:text-blue-400">Dịch Vụ</a>
                    <a href="#custom-service" class="text-gray-300 hover:text-blue-400">Theo Yêu Cầu</a>
                    <a href="#order-form" class="text-gray-300 hover:text-blue-400">Đặt Đơn</a>
                    <a href="#history" class="text-gray-300 hover:text-blue-400">Lịch Sử</a>
                </div>
                <div class="flex items-center gap-3">
                    <span class="text-xs bg-gray-800 px-3 py-1.5 rounded-full text-green-400 border border-green-500/30">
                        <i class="fa-solid fa-wallet mr-1"></i> Số dư: <strong id="balanceDisplay">0đ</strong>
                    </span>
                    <button onclick="openDepositModal()" class="bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold px-4 py-2 rounded-lg transition">
                        Nạp Tiền
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero -->
    <header class="bg-gradient-to-b from-[#131b2e] to-[#0b0e14] py-12 border-b border-gray-800/60">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <h1 class="text-3xl md:text-5xl font-extrabold text-white mb-3">
                Cày Thuê Roblox <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-300">Blox Fruits · 99 Nights · GAG · SAE</span>
            </h1>
            <p class="text-gray-400 max-w-2xl mx-auto text-sm md:text-base">
                Hỗ trợ gói có sẵn hoặc đặt dịch vụ theo yêu cầu riêng. Nạp tiền qua chuyển khoản ngân hàng (VietQR) hoặc thẻ cào.
            </p>
        </div>
    </header>

    <!-- Danh mục Game -->
    <section id="services" class="max-w-7xl mx-auto px-4 py-10">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
            <h2 class="text-2xl font-bold text-white"><i class="fa-solid fa-fire text-orange-500 mr-2"></i>Chọn Game</h2>
            <div class="flex flex-wrap gap-2" id="game-tabs">
                <button data-game="bloxfruits" onclick="selectGame('bloxfruits', this)" class="game-btn bg-blue-600 text-white px-4 py-2 rounded-lg text-sm font-semibold">Blox Fruits</button>
                <button data-game="99nights" onclick="selectGame('99nights', this)" class="game-btn bg-gray-800 text-gray-300 hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-semibold">99 Nights in the Forest</button>
                <button data-game="gag" onclick="selectGame('gag', this)" class="game-btn bg-gray-800 text-gray-300 hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-semibold">GAG</button>
                <button data-game="sae" onclick="selectGame('sae', this)" class="game-btn bg-gray-800 text-gray-300 hover:bg-gray-700 px-4 py-2 rounded-lg text-sm font-semibold">SAE</button>
            </div>
        </div>

        <div id="service-cards" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
    </section>

    <!-- Dịch vụ theo yêu cầu -->
    <section id="custom-service" class="max-w-7xl mx-auto px-4 py-6">
        <div class="bg-[#111622] p-6 md:p-8 rounded-2xl border border-cyan-500/30">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-5">
                <div>
                    <h2 class="text-xl font-bold text-white"><i class="fa-solid fa-sliders text-cyan-400 mr-2"></i>Dịch Vụ Theo Yêu Cầu</h2>
                    <p class="text-sm text-gray-400 mt-1">Không có gói khớp với mục tiêu của bạn? Nhập chi tiết yêu cầu và mức ngân sách dự kiến để đẩy thẳng vào form đặt đơn.</p>
                </div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Game áp dụng</label>
                    <select id="customGame" class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-sm text-white">
                        <option value="bloxfruits">Blox Fruits</option>
                        <option value="99nights">99 Nights in the Forest</option>
                        <option value="gag">GAG</option>
                        <option value="sae">SAE</option>
                    </select>
                </div>
                <div class="md:col-span-2">
                    <label class="block text-xs text-gray-400 mb-1">Mô tả chi tiết yêu cầu cày</label>
                    <input type="text" id="customDesc" placeholder="Ví dụ: Cày đêm, farm vật phẩm hiếm, hoàn thành mốc cụ thể..." class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Ngân sách dự kiến (VNĐ)</label>
                    <input type="number" id="customPrice" min="10000" step="5000" value="50000" class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-sm text-white">
                </div>
            </div>
            <div class="mt-4 flex justify-end">
                <button type="button" onclick="applyCustomService()" class="bg-cyan-600 hover:bg-cyan-700 text-white text-sm font-bold px-5 py-2.5 rounded-xl transition">
                    Áp Dụng Vào Đơn Hàng <i class="fa-solid fa-arrow-down ml-1"></i>
                </button>
            </div>
        </div>
    </section>

    <!-- Form Đặt Đơn -->
    <section id="order-form" class="max-w-7xl mx-auto px-4 py-8">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            <div class="lg:col-span-2 bg-[#111622] p-6 md:p-8 rounded-2xl border border-gray-800 neon-border">
                <h3 class="text-xl font-bold text-white mb-6 border-b border-gray-800 pb-3">
                    <i class="fa-solid fa-cart-plus text-blue-500 mr-2"></i>Tạo Đơn Hàng
                </h3>

                <form id="boostForm" onsubmit="submitOrder(event)" class="space-y-5">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">Chọn Game</label>
                            <select id="formGame" onchange="updatePackages()" class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-4 py-2.5 text-white">
                                <option value="bloxfruits">Blox Fruits</option>
                                <option value="99nights">99 Nights in the Forest</option>
                                <option value="gag">GAG</option>
                                <option value="sae">SAE</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">Chọn Gói Dịch Vụ</label>
                            <select id="formPackage" onchange="calculateTotal()" class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-4 py-2.5 text-white"></select>
                        </div>
                    </div>

                    <div id="customFields" class="hidden bg-[#1a2234] p-4 rounded-xl border border-cyan-500/30 space-y-3">
                        <div>
                            <label class="block text-xs font-medium text-cyan-300 mb-1">Nội dung yêu cầu cày riêng</label>
                            <input type="text" id="formCustomDesc" class="w-full bg-[#0b0e14] border border-gray-700 rounded-lg px-3 py-2 text-sm text-white">
                        </div>
                        <div>
                            <label class="block text-xs font-medium text-cyan-300 mb-1">Giá thỏa thuận / dự kiến (VNĐ)</label>
                            <input type="number" id="formCustomPrice" min="10000" step="1000" value="50000" oninput="calculateTotal()" class="w-full bg-[#0b0e14] border border-gray-700 rounded-lg px-3 py-2 text-sm text-white">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">Tên đăng nhập Roblox</label>
                            <input type="text" id="username" required placeholder="Username tài khoản..." class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-4 py-2.5 text-white">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-300 mb-2">Mật khẩu tài khoản</label>
                            <input type="password" id="password" required placeholder="Mật khẩu tài khoản..." class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-4 py-2.5 text-white">
                        </div>
                    </div>

                    <div>
                        <label class="block text-sm font-medium text-gray-300 mb-2">Ghi chú thêm</label>
                        <textarea id="note" rows="2" placeholder="Ví dụ: Liên hệ Zalo/Discord trước khi vào acc..." class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-4 py-2.5 text-white"></textarea>
                    </div>

                    <div class="bg-[#1a2234] p-4 rounded-xl border border-blue-500/30 flex items-center justify-between">
                        <div>
                            <span class="text-sm text-gray-400 block">Tổng thanh toán:</span>
                            <span id="totalPrice" class="text-2xl font-extrabold text-blue-400">30.000đ</span>
                        </div>
                        <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white font-bold px-8 py-3 rounded-xl transition">
                            Thanh Toán & Gửi Đơn
                        </button>
                    </div>
                </form>
            </div>

            <div class="bg-[#111622] p-6 rounded-2xl border border-red-500/30 h-fit">
                <h3 class="text-lg font-bold text-red-400 mb-4"><i class="fa-solid fa-triangle-exclamation mr-2"></i>Lưu Ý Quan Trọng</h3>
                <ul class="space-y-3 text-sm text-gray-300">
                    <li>• Tắt xác minh 2 bước (2FA) hoặc chuẩn bị mã dự phòng để Booster vào cày.</li>
                    <li>• Không đăng nhập vào tài khoản khi đơn đang ở trạng thái <strong>Đang cày</strong>.</li>
                    <li>• Nếu số dư ví chưa đủ, bấm <strong>Nạp Tiền</strong> để chuyển khoản ngân hàng hoặc nạp thẻ cào.</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Lịch sử đơn -->
    <section id="history" class="max-w-7xl mx-auto px-4 pb-14">
        <h3 class="text-xl font-bold text-white mb-4"><i class="fa-solid fa-clock-rotate-left text-blue-500 mr-2"></i>Lịch Sử Đơn Hàng</h3>
        <div class="bg-[#111622] rounded-xl border border-gray-800 overflow-x-auto">
            <table class="w-full text-left text-sm">
                <thead class="bg-[#1a2234] text-gray-400 uppercase text-xs">
                    <tr>
                        <th class="px-6 py-3">Mã Đơn</th>
                        <th class="px-6 py-3">Game</th>
                        <th class="px-6 py-3">Gói / Yêu Cầu</th>
                        <th class="px-6 py-3">Tài Khoản</th>
                        <th class="px-6 py-3">Giá Tiền</th>
                        <th class="px-6 py-3">Trạng Thái</th>
                    </tr>
                </thead>
                <tbody id="orderTableBody" class="divide-y divide-gray-800"></tbody>
            </table>
        </div>
    </section>

    <!-- Modal Nạp Tiền (Ngân hàng & Thẻ cào) -->
    <div id="depositModal" class="fixed inset-0 bg-black/75 hidden items-center justify-center z-50 p-4">
        <div class="bg-[#111622] border border-gray-700 rounded-2xl max-w-lg w-full p-6">
            <div class="flex items-center justify-between border-b border-gray-800 pb-3 mb-5">
                <h3 class="text-lg font-bold text-white"><i class="fa-solid fa-money-bill-transfer text-green-400 mr-2"></i>Nạp Tiền Vào Tài Khoản</h3>
                <button onclick="closeDepositModal()" class="text-gray-400 hover:text-white"><i class="fa-solid fa-xmark text-xl"></i></button>
            </div>

            <!-- Chọn phương thức -->
            <div class="grid grid-cols-2 gap-3 mb-5">
                <button type="button" id="tabBank" onclick="switchDepositTab('bank')" class="py-2.5 rounded-xl font-semibold text-sm bg-blue-600 text-white">
                    Ngân Hàng (VietQR)
                </button>
                <button type="button" id="tabCard" onclick="switchDepositTab('card')" class="py-2.5 rounded-xl font-semibold text-sm bg-gray-800 text-gray-300">
                    Thẻ Cào Điện Thoại
                </button>
            </div>

            <!-- Form Ngân Hàng -->
            <form id="bankDepositForm" onsubmit="handleBankDeposit(event)" class="space-y-4">
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Số tiền muốn nạp (VNĐ)</label>
                    <input type="number" id="bankAmount" min="10000" step="1000" value="50000" required class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-white">
                </div>
                <div id="qrResultBox" class="hidden bg-[#1a2234] p-4 rounded-xl border border-green-500/30 text-sm space-y-2">
                    <p class="font-semibold text-green-400">Thông tin chuyển khoản tự động:</p>
                    <p id="bankInfoText" class="text-gray-300"></p>
                    <img id="vietqrImage" src="" alt="Mã VietQR chuyển khoản" class="w-48 h-48 mx-auto rounded-lg bg-white p-1">
                    <p class="text-xs text-gray-400 text-center">Hệ thống sẽ tự động cộng tiền sau khi Backend nhận xác nhận giao dịch.</p>
                </div>
                <button type="submit" class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-2.5 rounded-xl">
                    Tạo Mã Chuyển Khoản VietQR
                </button>
            </form>

            <!-- Form Thẻ Cào -->
            <form id="cardDepositForm" onsubmit="handleCardDeposit(event)" class="space-y-4 hidden">
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Nhà mạng</label>
                        <select id="cardTelco" class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-white">
                            <option value="VIETTEL">Viettel</option>
                            <option value="VINAPHONE">VinaPhone</option>
                            <option value="MOBIFONE">MobiFone</option>
                            <option value="ZING">Zing</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-gray-400 mb-1">Mệnh giá</label>
                        <select id="cardValue" class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-white">
                            <option value="10000">10.000đ</option>
                            <option value="20000">20.000đ</option>
                            <option value="50000">50.000đ</option>
                            <option value="100000">100.000đ</option>
                            <option value="200000">200.000đ</option>
                            <option value="500000">500.000đ</option>
                        </select>
                    </div>
                </div>
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Mã số thẻ (PIN)</label>
                    <input type="text" id="cardCode" required class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-white">
                </div>
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Số Seri</label>
                    <input type="text" id="cardSerial" required class="w-full bg-[#1a2234] border border-gray-700 rounded-lg px-3 py-2 text-white">
                </div>
                <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-2.5 rounded-xl">
                    Gửi Thẻ Cào
                </button>
            </form>
        </div>
    </div>

    <script>
        // Đổi thành URL backend thật của bạn khi deploy, ví dụ: "https://api.bloxboost.vn"
        const API_BASE = "";

        const gameLabels = {
            bloxfruits: "Blox Fruits",
            "99nights": "99 Nights in the Forest",
            gag: "GAG",
            sae: "SAE"
        };

        const servicesData = {
            bloxfruits: [
                { name: "Cày Level Max", price: 30000, desc: "Cày cấp độ nhanh, hỗ trợ farm tài nguyên cơ bản." },
                { name: "Lấy Melee / Vật Phẩm", price: 50000, desc: "Hoàn thành chuỗi nhiệm vụ mở khóa kỹ năng & trang bị." },
                { name: "Up Tộc V4 Full Gear", price: 120000, desc: "Hỗ trợ gạt cần, thử thách và thức tỉnh tối đa." }
            ],
            "99nights": [
                { name: "Sinh Tồn Đêm Dài (Mốc Cơ Bản)", price: 35000, desc: "Duy trì căn cứ, thu thập tài nguyên và vượt đêm an toàn." },
                { name: "Cày Vật Phẩm & Trang Bị", price: 60000, desc: "Tối ưu nguyên liệu và mở khóa đồ hỗ trợ sinh tồn." },
                { name: "Combo Cày Theo Mục Tiêu", price: 95000, desc: "Thực hiện chuỗi nhiệm vụ/mốc điểm theo yêu cầu." }
            ],
            gag: [
                { name: "Gói Cày Nhanh Cơ Bản", price: 35000, desc: "Cày tiến độ, tài nguyên và nhiệm vụ trong game GAG." },
                { name: "Gói Cày Nâng Cao", price: 70000, desc: "Hoàn thành mốc khó và mở khóa vật phẩm yêu cầu." },
                { name: "Gói Cày Trọn Bộ", price: 110000, desc: "Xử lý chuỗi mục tiêu dài hạn theo thỏa thuận." }
            ],
            sae: [
                { name: "Gói Cày Nhanh SAE", price: 35000, desc: "Cày cấp độ/tiến độ và nhiệm vụ cơ bản trong SAE." },
                { name: "Gói Cày Nâng Cao SAE", price: 70000, desc: "Farm tài nguyên, mốc thành tích hoặc rank theo yêu cầu." },
                { name: "Gói Cày Trọn Bộ SAE", price: 110000, desc: "Hoàn thành toàn bộ mục tiêu lớn trong game SAE." }
            ]
        };

        let currentGame = "bloxfruits";
        let currentBalance = 0;

        function formatMoney(num) {
            return Number(num || 0).toLocaleString("vi-VN") + "đ";
        }

        function setBalance(val) {
            currentBalance = Number(val || 0);
            document.getElementById("balanceDisplay").innerText = formatMoney(currentBalance);
        }

        function selectGame(gameKey, btnEl) {
            currentGame = gameKey;
            document.querySelectorAll(".game-btn").forEach(btn => {
                btn.classList.remove("bg-blue-600", "text-white");
                btn.classList.add("bg-gray-800", "text-gray-300");
            });
            if (btnEl) {
                btnEl.classList.remove("bg-gray-800", "text-gray-300");
                btnEl.classList.add("bg-blue-600", "text-white");
            }
            document.getElementById("formGame").value = gameKey;
            renderCards();
            updatePackages();
        }

        function renderCards() {
            const container = document.getElementById("service-cards");
            container.innerHTML = "";
            servicesData[currentGame].forEach((item, index) => {
                container.innerHTML += `
                    <div class="bg-[#111622] p-6 rounded-2xl border border-gray-800 card-hover flex flex-col justify-between">
                        <div>
                            <div class="flex justify-between items-start gap-2 mb-3">
                                <h4 class="font-bold text-lg text-white">${item.name}</h4>
                                <span class="bg-blue-500/10 text-blue-400 font-bold px-3 py-1 rounded-lg text-sm shrink-0">${formatMoney(item.price)}</span>
                            </div>
                            <p class="text-gray-400 text-sm mb-6">${item.desc}</p>
                        </div>
                        <button onclick="quickOrder(${index})" class="w-full bg-[#1a2234] hover:bg-blue-600 text-white font-semibold py-2.5 rounded-xl border border-gray-700 hover:border-blue-500 transition">
                            Chọn Gói Này
                        </button>
                    </div>
                `;
            });
        }

        function updatePackages(selectCustom = false) {
            const game = document.getElementById("formGame").value;
            const pkgSelect = document.getElementById("formPackage");
            pkgSelect.innerHTML = "";

            servicesData[game].forEach((item, idx) => {
                pkgSelect.innerHTML += `<option value="${idx}">${item.name} - ${formatMoney(item.price)}</option>`;
            });
            pkgSelect.innerHTML += `<option value="custom">Dịch vụ theo yêu cầu</option>`;

            if (selectCustom) {
                pkgSelect.value = "custom";
            }
            toggleCustomFields();
            calculateTotal();
        }

        function toggleCustomFields() {
            const isCustom = document.getElementById("formPackage").value === "custom";
            document.getElementById("customFields").classList.toggle("hidden", !isCustom);
        }

        function calculateTotal() {
            toggleCustomFields();
            const game = document.getElementById("formGame").value;
            const pkgVal = document.getElementById("formPackage").value;
            let price = 0;

            if (pkgVal === "custom") {
                price = Number(document.getElementById("formCustomPrice").value || 0);
            } else {
                price = servicesData[game][Number(pkgVal)].price;
            }
            document.getElementById("totalPrice").innerText = formatMoney(price);
        }

        function quickOrder(idx) {
            document.getElementById("formPackage").value = String(idx);
            toggleCustomFields();
            calculateTotal();
            document.getElementById("order-form").scrollIntoView({ behavior: "smooth" });
        }

        function applyCustomService() {
            const game = document.getElementById("customGame").value;
            const desc = document.getElementById("customDesc").value.trim();
            const price = Number(document.getElementById("customPrice").value || 0);

            if (!desc) {
                alert("Vui lòng nhập mô tả dịch vụ theo yêu cầu.");
                return;
            }
            if (price < 10000) {
                alert("Ngân sách tối thiểu là 10.000đ.");
                return;
            }

            document.getElementById("formGame").value = game;
            updatePackages(true);
            document.getElementById("formCustomDesc").value = desc;
            document.getElementById("formCustomPrice").value = price;
            calculateTotal();
            document.getElementById("order-form").scrollIntoView({ behavior: "smooth" });
        }

        function openDepositModal() {
            const modal = document.getElementById("depositModal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeDepositModal() {
            const modal = document.getElementById("depositModal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        function switchDepositTab(tab) {
            const isBank = tab === "bank";
            document.getElementById("bankDepositForm").classList.toggle("hidden", !isBank);
            document.getElementById("cardDepositForm").classList.toggle("hidden", isBank);
            document.getElementById("tabBank").className = isBank
                ? "py-2.5 rounded-xl font-semibold text-sm bg-blue-600 text-white"
                : "py-2.5 rounded-xl font-semibold text-sm bg-gray-800 text-gray-300";
            document.getElementById("tabCard").className = !isBank
                ? "py-2.5 rounded-xl font-semibold text-sm bg-blue-600 text-white"
                : "py-2.5 rounded-xl font-semibold text-sm bg-gray-800 text-gray-300";
        }

        async function handleBankDeposit(e) {
            e.preventDefault();
            const amount = Number(document.getElementById("bankAmount").value);
            try {
                const res = await fetch(`${API_BASE}/api/deposit/bank`, {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({ amount })
                });
                const data = await res.json();
                if (!res.ok) throw new Error(data.message || "Không tạo được mã chuyển khoản");

                document.getElementById("qrResultBox").classList.remove("hidden");
                document.getElementById("bankInfoText").innerText =
                    `Ngân hàng: ${data.bankName} | STK: ${data.accountNumber} | Chủ TK: ${data.accountName} | Nội dung: ${data.memo} | Số tiền: ${formatMoney(amount)}`;
                if (data.qrUrl) {
                    document.getElementById("vietqrImage").src = data.qrUrl;
                }
            } catch (err) {
                alert("Chưa kết nối được Backend nạp ngân hàng thật (" + err.message + "). Xem phần code Backend bên dưới để chạy thanh toán thật.");
            }
        }

        async function handleCardDeposit(e) {
            e.preventDefault();
            const payload = {
                telco: document.getElementById("cardTelco").value,
                amount: Number(document.getElementById("cardValue").value),
                code: document.getElementById("cardCode").value.trim(),
                serial: document.getElementById("cardSerial").value.trim()
            };
            try {
                const res = await fetch(`${API_BASE}/api/deposit/card`, {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify(payload)
                });
                const data = await res.json();
                if (!res.ok) throw new Error(data.message || "Gửi thẻ thất bại");

                alert(data.message || "Đã gửi thẻ lên hệ thống gạch thẻ, vui lòng chờ đối soát.");
                document.getElementById("cardDepositForm").reset();
                closeDepositModal();
            } catch (err) {
                alert("Chưa kết nối được Backend gạch thẻ thật (" + err.message + "). Xem phần code Backend bên dưới để chạy thanh toán thật.");
            }
        }

        async function submitOrder(e) {
            e.preventDefault();
            const game = document.getElementById("formGame").value;
            const pkgVal = document.getElementById("formPackage").value;
            const isCustom = pkgVal === "custom";
            const pkgName = isCustom
                ? "Theo yêu cầu: " + (document.getElementById("formCustomDesc").value.trim() || "Tùy chỉnh")
                : servicesData[game][Number(pkgVal)].name;
            const price = isCustom
                ? Number(document.getElementById("formCustomPrice").value || 0)
                : servicesData[game][Number(pkgVal)].price;

            const payload = {
                game,
                packageName: pkgName,
                price,
                username: document.getElementById("username").value.trim(),
                password: document.getElementById("password").value,
                note: document.getElementById("note").value.trim()
            };

            try {
                const res = await fetch(`${API_BASE}/api/orders`, {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify(payload)
                });
                const data = await res.json();
                if (!res.ok) throw new Error(data.message || "Tạo đơn thất bại");

                setBalance(data.balance);
                prependOrderRow(data.order);
                alert("Tạo đơn thành công! Mã đơn: " + data.order.id);
                document.getElementById("boostForm").reset();
                updatePackages();
            } catch (err) {
                alert("Không thể tạo đơn thật khi chưa có Backend/số dư hợp lệ: " + err.message);
            }
        }

        function prependOrderRow(order) {
            const tbody = document.getElementById("orderTableBody");
            const row = `
                <tr>
                    <td class="px-6 py-4 font-mono text-blue-400">${order.id}</td>
                    <td class="px-6 py-4 font-semibold">${gameLabels[order.game] || order.game}</td>
                    <td class="px-6 py-4">${order.packageName}</td>
                    <td class="px-6 py-4 text-gray-400">${order.username}</td>
                    <td class="px-6 py-4 font-semibold">${formatMoney(order.price)}</td>
                    <td class="px-6 py-4"><span class="px-2.5 py-1 rounded-full text-xs bg-yellow-500/20 text-yellow-400">${order.status || "Chờ xử lý"}</span></td>
                </tr>
            `;
            tbody.insertAdjacentHTML("afterbegin", row);
        }

        async function loadInitialState() {
            try {
                const res = await fetch(`${API_BASE}/api/me`);
                if (res.ok) {
                    const data = await res.json();
                    setBalance(data.balance);
                    (data.orders || []).forEach(prependOrderRow);
                }
            } catch (_) {
                setBalance(0);
            }
        }

        renderCards();
        updatePackages();
        loadInitialState();
    </script>
</body>
</html>
