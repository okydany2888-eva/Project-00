<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Dashboard Modern | Sidebar Collapsible</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
            background: #f1f5f9;
            height: 100vh;
            overflow: hidden;
        }

        /* ========= TOMBOL HAMBURGER (3 GARIS) ========= */
        .hamburger {
            position: fixed;
            top: 20px;
            left: 20px;
            z-index: 1001;
            background: #0f172a;
            border: none;
            color: white;
            width: 48px;
            height: 48px;
            border-radius: 14px;
            font-size: 26px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .hamburger:hover {
            background: #1e293b;
            transform: scale(1.02);
        }

        .hamburger:active {
            transform: scale(0.96);
        }

        /* ========= SIDEBAR ========= */
        .sidebar {
            position: fixed;
            left: 0;
            top: 0;
            width: 280px;
            height: 100%;
            background: linear-gradient(180deg, #0f172a 0%, #1e1b4b 100%);
            color: #e2e8f0;
            z-index: 1000;
            transform: translateX(-100%);
            transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 4px 0 20px rgba(0,0,0,0.2);
            overflow-y: auto;
            overflow-x: hidden;
        }

        .sidebar.open {
            transform: translateX(0);
        }

        /* Header Sidebar */
        .sidebar-header {
            padding: 28px 20px;
            border-bottom: 1px solid rgba(255,255,255,0.08);
            margin-bottom: 20px;
        }

        .sidebar-header h2 {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 22px;
            font-weight: 600;
            color: white;
        }

        .sidebar-header h2 span:first-child {
            font-size: 28px;
        }

        /* Menu Items */
        .nav-menu {
            padding: 0 12px;
        }

        .menu-item {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 12px 16px;
            margin-bottom: 6px;
            border-radius: 14px;
            cursor: pointer;
            transition: all 0.2s ease;
            color: #cbd5e1;
        }

        .menu-item:hover {
            background: rgba(255,255,255,0.08);
            color: white;
            transform: translateX(4px);
        }

        .menu-item.active {
            background: linear-gradient(135deg, #3b82f6 0%, #8b5cf6 100%);
            color: white;
            box-shadow: 0 4px 12px rgba(59,130,246,0.3);
        }

        .menu-icon {
            font-size: 22px;
            width: 32px;
            text-align: center;
        }

        .menu-text {
            font-size: 15px;
            font-weight: 500;
        }

        /* Divider */
        .divider {
            height: 1px;
            background: rgba(255,255,255,0.08);
            margin: 20px 16px;
        }

        /* Form Tambah Menu */
        .add-menu-section {
            padding: 16px;
            margin-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.08);
        }

        .add-menu-section h4 {
            font-size: 13px;
            color: #94a3b8;
            margin-bottom: 12px;
            letter-spacing: 1px;
        }

        .add-menu-section input {
            width: 100%;
            padding: 10px 14px;
            margin-bottom: 10px;
            background: rgba(255,255,255,0.08);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 12px;
            color: white;
            font-size: 14px;
            outline: none;
            transition: all 0.2s;
        }

        .add-menu-section input:focus {
            border-color: #3b82f6;
            background: rgba(255,255,255,0.12);
        }

        .add-menu-section input::placeholder {
            color: #64748b;
        }

        .add-menu-section button {
            width: 100%;
            padding: 10px;
            background: linear-gradient(135deg, #3b82f6 0%, #8b5cf6 100%);
            border: none;
            border-radius: 12px;
            color: white;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .add-menu-section button:hover {
            opacity: 0.9;
            transform: scale(0.98);
        }

        /* ========= AREA KONTEN UTAMA ========= */
        .main-content {
            margin-left: 0;
            height: 100vh;
            transition: margin-left 0.3s ease;
        }

        /* Saat sidebar terbuka di desktop */
        @media (min-width: 769px) {
            .main-content.shift {
                margin-left: 280px;
            }
        }

        /* Header konten */
        .content-header {
            background: white;
            padding: 16px 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            border-bottom: 1px solid #e2e8f0;
        }

        .content-header h1 {
            font-size: 20px;
            color: #0f172a;
            font-weight: 600;
        }

        /* Iframe container */
        .iframe-container {
            padding: 20px;
            height: calc(100% - 70px);
        }

        iframe {
            width: 100%;
            height: 100%;
            border: none;
            border-radius: 20px;
            background: white;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
        }

        /* ========= OVERLAY (untuk HP) ========= */
        .overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            z-index: 999;
            backdrop-filter: blur(2px);
        }

        .overlay.show {
            display: block;
        }

        /* ========= RESPONSIVE HP ========= */
        @media (max-width: 768px) {
            .content-header {
                padding: 12px 16px;
            }
            
            .content-header h1 {
                font-size: 18px;
                margin-left: 50px;
            }
            
            .iframe-container {
                padding: 12px;
            }
        }

        /* Scrollbar styling */
        .sidebar::-webkit-scrollbar {
            width: 4px;
        }
        
        .sidebar::-webkit-scrollbar-track {
            background: rgba(255,255,255,0.05);
        }
        
        .sidebar::-webkit-scrollbar-thumb {
            background: rgba(255,255,255,0.2);
            border-radius: 10px;
        }
    </style>
</head>
<body>

    <!-- Tombol Hamburger (3 garis) -->
    <button class="hamburger" id="hamburgerBtn" onclick="toggleSidebar()">
        ☰
    </button>

    <!-- Sidebar -->
    <div class="sidebar" id="sidebar">
        <div class="sidebar-header">
            <h2>
                <span>✨</span>
                <span>Dashboard</span>
            </h2>
        </div>

        <div class="nav-menu" id="menuContainer">
            <!-- Menu akan diisi JavaScript -->
        </div>

        <div class="add-menu-section">
            <h4>➕ TAMBAH MENU</h4>
            <input type="text" id="menuName" placeholder="Nama menu (contoh: Laporan)">
            <input type="text" id="menuFile" placeholder="File HTML (contoh: laporan.html)">
            <button onclick="addNewMenu()">
                <span>➕</span> <span>Tambah Menu</span>
            </button>
        </div>
    </div>

    <!-- Overlay (khusus HP) -->
    <div class="overlay" id="overlay" onclick="closeSidebar()"></div>

    <!-- Area Konten Utama -->
    <div class="main-content" id="mainContent">
        <div class="content-header">
            <h1 id="pageTitle">🏠 Beranda</h1>
        </div>
        <div class="iframe-container">
            <iframe id="contentFrame" src="beranda.html"></iframe>
        </div>
    </div>

    <script>
        // ========= DATA MENU DEFAULT =========
        let menus = [
            { name: "🏠 Beranda", file: "beranda.html", icon: "🏠" },
            { name: "📊 Statistik", file: "statistik.html", icon: "📊" },
            { name: "⚙️ Pengaturan", file: "pengaturan.html", icon: "⚙️" },
            { name: "📞 Kontak", file: "kontak.html", icon: "📞" },
            { name: "🎨 Tema", file: "tema.html", icon: "🎨" }
        ];

        // ========= LOCALSTORAGE =========
        function loadData() {
            const saved = localStorage.getItem("dashboardMenusV2");
            if (saved) {
                menus = JSON.parse(saved);
            } else {
                saveData();
            }
        }

        function saveData() {
            localStorage.setItem("dashboardMenusV2", JSON.stringify(menus));
        }

        // ========= RENDER MENU =========
        function renderMenu() {
            const container = document.getElementById("menuContainer");
            if (!container) return;
            
            container.innerHTML = "";

            menus.forEach((menu, index) => {
                const menuDiv = document.createElement("div");
                menuDiv.className = "menu-item";
                if (index === 0) menuDiv.classList.add("active");

                menuDiv.innerHTML = `
                    <div class="menu-icon">${menu.icon || menu.name.charAt(0)}</div>
                    <div class="menu-text">${menu.name}</div>
                `;

                menuDiv.onclick = (function(file, name, idx) {
                    return function() {
                        // Update active class
                        document.querySelectorAll(".menu-item").forEach(item => {
                            item.classList.remove("active");
                        });
                        menuDiv.classList.add("active");
                        
                        // Update iframe dan judul
                        document.getElementById("contentFrame").src = file;
                        document.getElementById("pageTitle").innerHTML = name;
                        
                        // Tutup sidebar di HP
                        if (window.innerWidth <= 768) {
                            closeSidebar();
                        }
                    };
                })(menu.file, menu.name, index);

                container.appendChild(menuDiv);
            });
        }

        // ========= TOGGLE SIDEBAR (BUKA/TUTUP) =========
        function toggleSidebar() {
            const sidebar = document.getElementById("sidebar");
            const overlay = document.getElementById("overlay");
            const mainContent = document.getElementById("mainContent");
            const hamburger = document.getElementById("hamburgerBtn");

            if (sidebar.classList.contains("open")) {
                // Tutup sidebar
                sidebar.classList.remove("open");
                overlay.classList.remove("show");
                mainContent.classList.remove("shift");
                hamburger.innerHTML = "☰";
            } else {
                // Buka sidebar
                sidebar.classList.add("open");
                if (window.innerWidth <= 768) {
                    overlay.classList.add("show");
                } else {
                    mainContent.classList.add("shift");
                }
                hamburger.innerHTML = "✕";
            }
        }

        // ========= TUTUP SIDEBAR =========
        function closeSidebar() {
            const sidebar = document.getElementById("sidebar");
            const overlay = document.getElementById("overlay");
            const mainContent = document.getElementById("mainContent");
            const hamburger = document.getElementById("hamburgerBtn");

            sidebar.classList.remove("open");
            overlay.classList.remove("show");
            mainContent.classList.remove("shift");
            hamburger.innerHTML = "☰";
        }

        // ========= TAMBAH MENU BARU =========
        function addNewMenu() {
            const nameInput = document.getElementById("menuName");
            const fileInput = document.getElementById("menuFile");

            let name = nameInput.value.trim();
            let file = fileInput.value.trim();

            if (name === "" || file === "") {
                alert("⚠️ Harap isi nama menu dan file HTML!");
                return;
            }

            if (!file.endsWith(".html")) {
                file = file + ".html";
            }

            // Cek duplikat
            const exists = menus.some(m => m.file === file);
            if (exists) {
                alert("❌ Menu dengan file ini sudah ada!");
                return;
            }

            // Ambil ikon dari nama (jika ada emoji di awal)
            let icon = "📄";
            if (name.match(/^[🏠📊⚙️📞🎨📈📋👤💡🔧]/)) {
                icon = name.charAt(0);
            }

            menus.push({ name: name, file: file, icon: icon });
            saveData();
            renderMenu();

            // Reset input
            nameInput.value = "";
            fileInput.value = "";

            alert(`✅ Menu "${name}" berhasil ditambahkan!\n📁 Buat file ${file} di folder yang sama.`);
        }

        // ========= RESIZE HANDLER =========
        function handleResize() {
            const sidebar = document.getElementById("sidebar");
            const overlay = document.getElementById("overlay");
            const mainContent = document.getElementById("mainContent");

            if (window.innerWidth > 768) {
                overlay.classList.remove("show");
                if (sidebar.classList.contains("open")) {
                    mainContent.classList.add("shift");
                } else {
                    mainContent.classList.remove("shift");
                }
            } else {
                mainContent.classList.remove("shift");
            }
        }

        // ========= INITIALISASI =========
        function init() {
            loadData();
            renderMenu();
            
            // Load halaman pertama
            if (menus.length > 0) {
                document.getElementById("contentFrame").src = menus[0].file;
                document.getElementById("pageTitle").innerHTML = menus[0].name;
            }
            
            // Event listener resize
            window.addEventListener("resize", handleResize);
            
            // Sidebar default tertutup
            document.getElementById("sidebar").classList.remove("open");
            document.getElementById("hamburgerBtn").innerHTML = "☰";
        }

        // Jalankan saat halaman siap
        init();
    </script>
</body>
</html>
