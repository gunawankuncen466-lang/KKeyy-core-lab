# KKeyy-core-lab
Komputasi
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mengenal Komputasi Kuantum - Masa Depan Teknologi</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --text-color: #e2e8f0;
            --accent-color: #38bdf8;
            --card-bg: #1e293b;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            margin: 0;
            padding: 0;
        }
        header {
            background: linear-gradient(135deg, #1e1b4b 0%, #0f172a 100%);
            padding: 4rem 2rem;
            text-align: center;
            border-bottom: 2px solid #334155;
        }
        header h1 {
            color: var(--accent-color);
            margin: 0;
            font-size: 2.5rem;
        }
        header p {
            font-size: 1.1rem;
            color: #94a3b8;
        }
        main {
            max-width: 800px;
            margin: 2rem auto;
            padding: 0 1.5rem;
        }
        .intro {
            font-size: 1.2rem;
            color: #cbd5e1;
            border-left: 4px solid var(--accent-color);
            padding-left: 1rem;
            margin-bottom: 2rem;
        }
        h2 {
            color: var(--accent-color);
            margin-top: 2rem;
        }
        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.5rem;
            margin-top: 1.5rem;
        }
        @media (max-width: 600px) {
            .grid { grid-template-columns: 1fr; }
        }
        .card {
            background-color: var(--card-bg);
            padding: 1.5rem;
            border-radius: 8px;
            border: 1px solid #334155;
        }
        .card h3 {
            margin-top: 0;
            color: #f8fafc;
        }
        code {
            background-color: #334155;
            padding: 0.2rem 0.4rem;
            border-radius: 4px;
            font-family: monospace;
        }
        footer {
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
            color: #64748b;
            border-top: 1px solid #334155;
        }
    </style>
</head>
<body>

    <header>
        <h1>Mengenal Komputasi Kuantum</h1>
        <p>Melangkah Melampaui Batas Komputer Klasik</p>
    </header>

    <main>
        <p class="intro">
            Komputasi kuantum adalah bidang studi yang berfokus pada pengembangan teknologi komputer berdasarkan prinsip-prinsip teori kuantum. Teknologi ini mampu menyelesaikan masalah rumit jauh lebih cepat daripada superkomputer tercanggih saat ini.
        </p>

        <h2>Bagaimana Cara Kerjanya?</h2>
        <p>Jika komputer biasa (klasik) menggunakan <strong>Bit</strong> yang hanya bernilai 0 atau 1, komputer kuantum menggunakan <strong>Qubit</strong> (Quantum Bit). Qubit memiliki dua kemampuan unik:</p>
        
        <div class="grid">
            <div class="card">
                <h3>1. Superposisi</h3>
                <p>Kemampuan qubit untuk berada di posisi 0, 1, atau <strong>keduanya sekaligus</strong> secara bersamaan. Ini membuat komputer kuantum bisa memproses jutaan data dalam satu waktu.</p>
            </div>
            <div class="card">
                <h3>2. Keterikatan (Entanglement)</h3>
                <p>Kondisi di mana dua qubit saling terhubung secara gaib. Perubahan pada satu qubit akan langsung memengaruhi qubit pasangannya, mempercepat komunikasi antar data.</p>
            </div>
        </div>

        <h2>Mengapa Ini Penting?</h2>
        <p>Komputasi kuantum bukan sekadar komputer yang "lebih cepat", melainkan jenis komputer yang bekerja dengan cara yang sepenuhnya berbeda. Beberapa pemanfaatannya di masa depan meliputi:</p>
        <ul>
            <li><strong>Kriptografi modern:</strong> Menciptakan sistem keamanan data yang mustahil diretas.</li>
            <li><strong>Penemuan Obat Baru:</strong> Mensimulasikan struktur molekul kimia untuk menemukan obat dalam hitungan hari, bukan tahun.</li>
            <li><strong>Optimasi Logistik:</strong> Menyusun rute pengiriman barang global yang paling efisien secara instan.</li>
        </ul>
    </main>

    <footer>
        <p>&copy; 2026 Blog Kuantum Anda. Dibuat dengan HTML & CSS di GitHub, di-deploy oleh Netlify.</p>
    </footer>

</body>
</html>
