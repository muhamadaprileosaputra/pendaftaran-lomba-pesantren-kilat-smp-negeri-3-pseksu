<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pendaftaran Pesantren Kilat - SMP NEGERI 3 PKSESU</title>
    <style>
        /* RESET & BASE STYLES */
        :root {
            --primary-color: #006847; /* Warna Hijau Pesantren/Islami */
            --secondary-color: #f1c40f; /* Warna Emas/Kuning */
            --text-dark: #333;
            --text-light: #fff;
            --bg-light: #f4f7f6;
            --card-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
            padding-bottom: 50px;
        }

        /* HEADER */
        header {
            background: linear-gradient(135deg, var(--primary-color), #004d33);
            color: var(--text-light);
            padding: 2rem 1rem;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
            position: relative;
            overflow: hidden;
        }

        header h1 {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        /* MAIN CONTAINER */
        .container {
            max-width: 900px;
            margin: -30px auto 0;
            padding: 0 1rem;
            position: relative;
            z-index: 10;
        }

        /* INTRO CARD */
        .intro-card {
            background: white;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: var(--card-shadow);
            text-align: center;
            margin-bottom: 2rem;
            border-top: 5px solid var(--secondary-color);
        }

        .intro-card h2 {
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }

        .cat-item {
            background: #eef5f3;
            padding: 1.5rem;
            border-radius: 8px;
            border-left: 4px solid var(--primary-color);
        }

        .cat-item h3 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
        }

        /* FORM SECTION */
        .form-section {
            background: white;
            padding: 2.5rem;
            border-radius: 12px;
            box-shadow: var(--card-shadow);
        }

        .section-title {
            text-align: center;
            margin-bottom: 2rem;
            color: var(--primary-color);
            font-weight: 600;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: #555;
        }

        .form-control {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #ddd;
            border-radius: 6px;
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-control:focus {
            border-color: var(--primary-color);
            outline: none;
            box-shadow: 0 0 0 3px rgba(0, 104, 71, 0.1);
        }

        /* Custom Checkbox for Lomba Selection */
        .lomba-selection {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
        }

        .lomba-option {
            position: relative;
        }

        .lomba-option input[type="checkbox"] {
            display: none;
        }

        .lomba-card {
            display: block;
            padding: 1rem;
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            text-align: center;
            cursor: pointer;
            transition: var(--transition);
        }

        .lomba-option input:checked + .lomba-card {
            border-color: var(--primary-color);
            background-color: #e8f5e9;
            color: var(--primary-color);
            font-weight: bold;
        }

        .lomba-icon {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            display: block;
        }

        /* Buttons */
        .btn-submit {
            display: block;
            width: 100%;
            padding: 1rem;
            background-color: var(--primary-color);
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            margin-top: 1rem;
        }

        .btn-submit:hover {
            background-color: #004d33;
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0,0,0,0.15);
        }

        /* RESULTS TABLE (Simulasi Database) */
        .results-section {
            margin-top: 3rem;
            background: white;
            padding: 2rem;
            border-radius: 12px;
            box-shadow: var(--card-shadow);
        }

        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 1rem;
        }

        th, td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: var(--primary-color);
            color: white;
            font-weight: 600;
        }

        tr:hover {
            background-color: #f9f9f9;
        }

        .badge {
            display: inline-block;
            padding: 0.25rem 0.6rem;
            font-size: 0.8rem;
            border-radius: 20px;
            background: #eee;
            color: #333;
            margin-right: 4px;
            margin-bottom: 4px;
        }

        /* TOAST NOTIFICATION */
        .toast {
            visibility: hidden;
            min-width: 250px;
            background-color: #333;
            color: #fff;
            text-align: center;
            border-radius: 4px;
            padding: 16px;
            position: fixed;
            z-index: 100;
            left: 50%;
            bottom: 30px;
            transform: translateX(-50%);
            font-size: 1rem;
        }

        .toast.show {
            visibility: visible;
            animation: fadein 0.5s, fadeout 0.5s 2.5s;
        }

        @keyframes fadein {
            from {bottom: 0; opacity: 0;}
            to {bottom: 30px; opacity: 1;}
        }

        @keyframes fadeout {
            from {bottom: 30px; opacity: 1;}
            to {bottom: 0; opacity: 0;}
        }

        /* RESPONSIVE */
        @media (max-width: 600px) {
            header h1 { font-size: 1.5rem; }
            .container { margin-top: -20px; }
            .form-section { padding: 1.5rem; }
            th, td { font-size: 0.9rem; padding: 0.75rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="header-content">
            <h1>SMP NEGERI 3 PKSESU</h1>
            <p>Pendaftaran Lomba Pesantren Kilat</p>
        </div>
    </header>

    <main class="container">
        
        <!-- Intro / Info -->
        <section class="intro-card">
            <h2>Selamat Datang Calon Peserta!</h2>
            <p>Silakan isi formulir di bawah ini untuk mendaftar lomba. Pilih salah satu atau lebih kategori lomba yang Anda minati.</p>
            
            <div class="categories-grid">
                <div class="cat-item">
                    <h3>🕌 Lomba Azan</h3>
                    <p>Menunjukkan keindahan suara dalam panggilan sholat.</p>
                </div>
                <div class="cat-item">
                    <h3>📖 Baca Al-Quran</h3>
                    <p>Tajwid yang benar dan bacaan yang merdu.</p>
                </div>
                <div class="cat-item">
                    <h3>👗 Fashion Show</h3>
                    <p>Kreativitas dalam busana muslim/muslimah.</p>
                </div>
            </div>
        </section>

        <!-- Form Pendaftaran -->
        <section class="form-section">
            <h3 class="section-title">Formulir Pendaftaran</h3>
            <form id="lombaForm">
                
                <div class="form-group">
                    <label for="fullName">Nama Lengkap</label>
                    <input type="text" id="fullName" class="form-control" placeholder="Masukkan nama lengkap Anda" required>
                </div>

                <div class="form-group">
                    <label for="kelas">Kelas</label>
                    <select id="kelas" class="form-control" required>
                        <option value="">-- Pilih Kelas --</option>
                        <option value="7A">Kelas 7A</option>
                        <option value="7B">Kelas 7B</option>
                        <option value="7C">Kelas 7C</option>
                        <option value="8A">Kelas 8A</option>
                        <option value="8B">Kelas 8B</option>
                        <option value="9A">Kelas 9A</option>
                        <option value="9B">Kelas 9B</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="whatsapp">Nomor WhatsApp (Aktif)</label>
                    <input type="tel" id="whatsapp" class="form-control" placeholder="Contoh: 081234567890" required>
                </div>

                <div class="form-group">
                    <label>Pilih Lomba yang Diikuti:</label>
                    <div class="lomba-selection">
                        <label class="lomba-option">
                            <input type="checkbox" name="lomba" value="Azan">
                            <span class="lomba-card">
                                <span class="lomba-icon">🕌</span>
                                Azan
                            </span>
                        </label>

                        <label class="lomba-option">
                            <input type="checkbox" name="lomba" value="Baca Al-Quran">
                            <span class="lomba-card">
                                <span class="lomba-icon">📖</span>
                                Baca Al-Quran
                            </span>
                        </label>

                        <label class="lomba-option">
                            <input type="checkbox" name="lomba" value="Fashion Show">
                            <span class="lomba-card">
                                <span class="lomba-icon">👗</span>
                                Fashion Show
                            </span>
                        </label>
                    </div>
                    <small id="lombaError" style="color: red; display: none; margin-top: 5px;">Harap pilih minimal satu lomba!</small>
                </div>

                <button type="submit" class="btn-submit">Daftar Sekarang</button>
            </form>
        </section>

        <!-- Tabel Hasil (Live Data Preview) -->
        <section class="results-section">
            <h3 class="section-title">Data Pendaftar Terbaru</h3>
            <div class="table-responsive">
                <table id="dataTable">
                    <thead>
                        <tr>
                            <th>No</th>
                            <th>Nama</th>
                            <th>Kelas</th>
                            <th>WhatsApp</th>
                            <th>Lomba Diikuti</th>
                        </tr>
                    </thead>
                    <tbody>
                        <!-- Data akan muncul di sini -->
                        <tr id="emptyRow">
                            <td colspan="5" style="text-align: center; color: #777;">Belum ada data pendaftar.</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

    </main>

    <!-- Toast Notification -->
    <div id="toast" class="toast">Pendaftaran Berhasil!</div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const form = document.getElementById('lombaForm');
            const tableBody = document.querySelector('#dataTable tbody');
            const emptyRow = document.getElementById('emptyRow');
            const lombaError = document.getElementById('lombaError');
            const toast = document.getElementById('toast');

            // State sederhana untuk menyimpan data di memori (browser)
            let registrations = [];

            // Fungsi menampilkan notifikasi toast
            function showToast(message) {
                toast.textContent = message;
                toast.className = "toast show";
                setTimeout(function(){ 
                    toast.className = toast.className.replace("show", ""); 
                }, 3000);
            }

            // Fungsi Render Tabel
            function renderTable() {
                // Bersihkan tabel kecuali header
                tableBody.innerHTML = '';

                if (registrations.length === 0) {
                    tableBody.appendChild(emptyRow);
                    return;
                }

                // Loop data dan buat baris baru
                registrations.forEach((data, index) => {
                    const row = document.createElement('tr');
                    
                    // Format badge lomba
                    const lombaBadges = data.lomba.map(l => `<span class="badge">${l}</span>`).join('');

                    row.innerHTML = `
                        <td>${index + 1}</td>
                        <td><strong>${data.name}</strong></td>
                        <td>${data.kelas}</td>
                        <td>${data.wa}</td>
                        <td>${lombaBadges}</td>
                    `;
                    
                    // Efek animasi baris baru
                    row.style.animation = "fadein 0.5s";
                    tableBody.appendChild(row);
                });
            }

            // Event Listener Submit Form
            form.addEventListener('submit', (e) => {
                e.preventDefault();

                // Ambil nilai input
                const name = document.getElementById('fullName').value.trim();
                const kelas = document.getElementById('kelas').value;
                const wa = document.getElementById('whatsapp').value.trim();
                
                // Ambil checkbox yang dipilih
                const checkedBoxes = document.querySelectorAll('input[name="lomba"]:checked');
                const selectedLomba = Array.from(checkedBoxes).map(cb => cb.value);

                // Validasi: Minimal pilih satu lomba
                if (selectedLomba.length === 0) {
                    lombaError.style.display = 'block';
                    return;
                } else {
                    lombaError.style.display = 'none';
                }

                // Buat Object Data
                const newRegistration = {
                    name: name,
                    kelas: kelas,
                    wa: wa,
                    lomba: selectedLomba
                };

                // Simpan ke array (simulasi database)
                registrations.push(newRegistration);

                // Update Tampilan Tabel
                renderTable();

                // Reset Form
                form.reset();
                
                // Tampilkan Pesan Sukses
                showToast(`Terima kasih, ${name}! Pendaftaran berhasil.`);
            });

            // Validasi realtime untuk checkbox (sembunyikan error jika user mencentang)
            const checkboxes = document.querySelectorAll('input[name="lomba"]');
            checkboxes.forEach(cb => {
                cb.addEventListener('change', () => {
                    const anyChecked = document.querySelectorAll('input[name="lomba"]:checked').length > 0;
                    if (anyChecked) {
                        lombaError.style.display = 'none';
                    }
                });
            });
        });
    </script>
</body>
</html>
