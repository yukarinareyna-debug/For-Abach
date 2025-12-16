<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Untuk Abach DWN - Dari Achy</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap');
        
        /* Gaya Dasar */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #F8E3E9; /* Pink Pastel */
            color: #4B4B4B; /* Warna teks lembut */
            transition: background-color 0.5s ease;
        }

        .container {
            background-color: #FFFFFF; /* Konten di dalam kotak putih/transparan */
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            text-align: center;
            max-width: 90%;
            width: 500px;
            min-height: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            /* Animasi masuk */
            animation: fadeIn 1s ease-out;
        }

        /* Gaya Khusus untuk Font Classy (Playfair Display) */
        .classy-font {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
            color: #D3758F; /* Warna pink yang lebih gelap */
            margin-bottom: 20px;
        }

        h1, h2 {
            margin-top: 0;
        }

        p {
            line-height: 1.8;
            margin-bottom: 30px;
        }

        /* Gaya Tombol */
        .btn {
            background-color: #FFB3C1; /* Pink tombol */
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: background-color 0.3s ease, transform 0.2s ease;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }

        .btn:hover {
            background-color: #FF8BA6; /* Pink lebih gelap saat hover */
            transform: translateY(-2px);
        }

        /* Animasi */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Untuk mengganti halaman */
        .page {
            display: none;
        }

        .page.active {
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            height: 100%;
        }

        .text-signer {
            margin-top: 30px;
            font-style: italic;
            color: #A0526B;
        }
    </style>
</head>
<body>
    <div class="container" id="websiteContainer">
        
        <div id="page1" class="page active">
            <h1 class="classy-font" style="font-size: 2.5em;">Halo Abach</h1>
            <p style="font-size: 1.1em;">
                Ada Kesan Pesan nih untuk Abach.
                Silahkan **click tombol lanjutan dibawah** untuk membaca.
            </p>
            <button class="btn" onclick="nextPage(2)">Lanjutkan</button>
        </div>

        <div id="page2" class="page">
            <h2 class="classy-font" style="font-size: 2em;">KESAN DI DWN</h2>
            <p>
                Terima kasih sudah menerima aku menjadi bagian dalam keluarga DWN ini. 
                Jujur selama disini kesan yang aku dapat Sq yang sangat aktif baik para Abach maupun member. 
                Sangat sangat kuat kekeluargaannya dan disini aku ketemu banyak temen. 
                **Terimakasih abach.**
            </p>
            <button class="btn" onclick="nextPage(3)">Lanjutkan Ke Pesan</button>
        </div>

        <div id="page3" class="page">
            <h2 class="classy-font" style="font-size: 2em;">Pesan Untuk DWN</h2>
            <div>
                <p>
                    Hai abach semoga DWN tetap menjadi keluarga yang harmonis dan tanpa ada gangguan buruk dari manapun. 
                    Aku berterima kasih karena sudah mau menerima aku disini. 
                    Maaf kalau aku banyak salah abach semoga abach tetap sehat selalu dan sukses ya. 
                    **Sayang DWN banyak banyak.**
                </p>
                <div class="text-signer">
                    Tertanda Achy
                </div>
            </div>
            <button class="btn" onclick="nextPage(1)" style="margin-top: 20px;">Kembali ke Awal</button>
        </div>

    </div>

    <script>
        function nextPage(pageNumber) {
            // Sembunyikan semua halaman
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Tampilkan halaman yang diminta
            const nextPageElement = document.getElementById('page' + pageNumber);
            if (nextPageElement) {
                nextPageElement.classList.add('active');
                
                // Tambahkan animasi (opsional, untuk memastikan animasi berjalan saat transisi)
                const container = document.getElementById('websiteContainer');
                container.style.animation = 'none';
                container.offsetHeight; /* Trigger reflow */
                container.style.animation = null; 
            }
        }

        // Catatan: Untuk Lagu, Anda bisa menyertakan tag <audio> di body, 
        // tapi memerlukan interaksi pengguna (click) untuk mulai memutar di banyak browser modern.
        /* Contoh tag audio (hapus tanda komentar jika ingin mencobanya)
        document.body.onload = function() {
            const audio = document.createElement('audio');
            audio.src = 'nama_lagu_anda.mp3'; // Ganti dengan path lagu yang lembut
            audio.loop = true;
            audio.autoplay = true; // Ini mungkin tidak bekerja otomatis, butuh click pertama
            document.body.appendChild(audio);

            // Minta pengguna untuk klik untuk memutar audio
            document.addEventListener('click', function() {
                audio.play().catch(e => console.log("Audio play prevented:", e));
            }, { once: true });
        }
        */
    </script>
</body>
</html>

