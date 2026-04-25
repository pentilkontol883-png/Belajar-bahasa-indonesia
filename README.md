<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Belajar Bahasa Indonesia SMP - Lengkap</title>
<style>
:root{--p:#2563eb;--pd:#1d4ed8;--s:#10b981;--d:#ef4444;--w:#f59e0b;--bg:#f1f5f9;--c:#fff;--t:#1e293b;--tl:#64748b;--b:#e2e8f0}
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Segoe UI',system-ui,sans-serif;background:var(--bg);color:var(--t);line-height:1.6}
.container{max-width:850px;margin:0 auto;padding:15px}
header{background:linear-gradient(135deg,var(--p),var(--pd));color:#fff;padding:30px 15px;text-align:center;border-radius:0 0 25px 25px;margin-bottom:25px;box-shadow:0 8px 30px rgba(37,99,235,.25)}
header h1{font-size:1.7rem;margin-bottom:6px}
header p{opacity:.9;font-size:.95rem}
.stats{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-bottom:25px}
.stat{background:var(--c);padding:14px 22px;border-radius:14px;text-align:center;box-shadow:0 2px 12px rgba(0,0,0,.06);min-width:100px}
.stat .n{font-size:1.6rem;font-weight:700;color:var(--p)}
.stat .l{font-size:.8rem;color:var(--tl)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:20px}
@media(max-width:520px){.grid{grid-template-columns:1fr}}
.card{background:var(--c);border-radius:18px;padding:20px;box-shadow:0 2px 12px rgba(0,0,0,.06);margin-bottom:15px}
.card h2{color:var(--p);font-size:1.15rem;margin-bottom:12px;padding-bottom:8px;border-bottom:2px solid var(--b)}
.card h3{font-size:1rem;margin:15px 0 8px;color:var(--t)}
.card p,.card li{color:var(--tl);margin-bottom:8px;font-size:.93rem}
.card ul{margin-left:18px}
.menu-card{background:var(--c);border-radius:18px;padding:20px;cursor:pointer;transition:.25s;border:2px solid transparent;box-shadow:0 2px 12px rgba(0,0,0,.06);position:relative}
.menu-card:hover{border-color:var(--p);transform:translateY(-3px);box-shadow:0 8px 25px rgba(0,0,0,.1)}
.menu-card .i{font-size:2.2rem;margin-bottom:8px}
.menu-card h3{color:var(--p);font-size:1.05rem;margin-bottom:6px}
.menu-card p{font-size:.85rem;color:var(--tl)}
.badge{position:absolute;top:12px;right:12px;background:var(--s);color:#fff;font-size:.72rem;padding:3px 10px;border-radius:20px;font-weight:700}
.btn{display:inline-block;padding:10px 22px;border-radius:10px;border:none;cursor:pointer;font-size:.95rem;font-weight:600;transition:.2s;text-decoration:none;margin:3px}
.btn-p{background:var(--p);color:#fff}.btn-p:hover{background:var(--pd)}
.btn-g{background:var(--s);color:#fff}.btn-r{background:var(--d);color:#fff}
.btn-w{background:var(--w);color:#fff}.btn-y{background:#fbbf24;color:#1e293b}
.btn-gr{background:var(--b);color:var(--t)}
.hidden{display:none!important}
.page{animation:fade .35s ease}@keyframes fade{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:translateY(0)}}
.back{margin-bottom:15px}
.q-box{background:var(--c);border-radius:16px;padding:22px;margin-bottom:14px;border:2px solid var(--b)}
.q-box h3{font-size:1rem;margin-bottom:12px;color:var(--t);line-height:1.5}
.opt{background:#f8fafc;border:2px solid var(--b);border-radius:10px;padding:12px 16px;margin-bottom:8px;cursor:pointer;font-size:.92rem;transition:.15s}
.opt:hover{border-color:var(--p);background:#eff6ff}
.opt.ok{border-color:var(--s);background:#d1fae5}.opt.no{border-color:var(--d);background:#fee2e2}
.opt.off{pointer-events:none;opacity:.7}
.exp{padding:12px;border-radius:8px;margin-top:10px;font-size:.9rem;display:none}
.exp.show{display:block}.exp-ok{background:#d1fae5;border-left:4px solid var(--s)}
.exp-no{background:#fee2e2;border-left:4px solid var(--d)}
.prog{height:6px;background:var(--b);border-radius:10px;margin-bottom:15px;overflow:hidden}
.prog-bar{height:100%;background:linear-gradient(90deg,var(--p),var(--s));transition:.3s}
.nav{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-top:15px}
.score-big{font-size:3.5rem;font-weight:700;color:var(--p);text-align:center;margin:15px 0}
.mistake{background:#fee2e2;border-left:4px solid var(--d);padding:12px;border-radius:0 10px 10px 0;margin-bottom:8px;font-size:.88rem}
.mistake b{color:#991b1b}.ok2{background:#d1fae5;border-left:4px solid var(--s);padding:12px;border-radius:0 10px 10px 0;margin-bottom:8px}
.tabs{display:flex;gap:8px;margin-bottom:15px;flex-wrap:wrap}
.tab{padding:9px 18px;border-radius:9px;border:2px solid var(--b);background:#fff;cursor:pointer;font-weight:600;font-size:.9rem}
.tab.on{background:var(--p);color:#fff;border-color:var(--p)}
.tcon{display:none}.tcon.on{display:block}
.poin{background:var(--w);color:#fff;padding:4px 12px;border-radius:20px;font-size:.82rem;font-weight:700}
.empty{text-align:center;padding:50px 20px}.empty .ic{font-size:3.5rem;margin-bottom:15px}
.ex-box{background:#f1f5f9;border-left:4px solid var(--p);padding:14px 18px;border-radius:0 12px 12px 0;margin:12px 0;font-style:italic;font-size:.9rem}
</style>
<base target="_blank">
</head>
<body>

<!-- BERANDA -->
<div id="home" class="page">
<header><h1>📚 Belajar Bahasa Indonesia</h1><p>Materi Lengkap SMP + Soal + Kunci + Analisis</p></header>
<div class="container">
<div class="stats">
<div class="stat"><div class="n">4</div><div class="l">Materi</div></div>
<div class="stat"><div class="n" id="stSoal">30</div><div class="l">Soal</div></div>
<div class="stat"><div class="n" id="stPoin">0</div><div class="l">Poin</div></div>
<div class="stat"><div class="n" id="stQuiz">0</div><div class="l">Quiz</div></div>
</div>
<div class="grid">
<div class="menu-card" onclick="openMateri('deskripsi')">
<div class="i">📝</div><span class="badge">8 Soal</span>
<h3>Teks Deskripsi</h3><p>Ide pokok, pendukung, istilah, konjungsi, informasi tersurat & tersirat</p>
</div>
<div class="menu-card" onclick="openMateri('eksplanasi')">
<div class="i">🔬</div><span class="badge">8 Soal</span>
<h3>Teks Eksplanasi</h3><p>Prediksi, pesan, sikap, motivasi, urutan paragraf, informasi</p>
</div>
<div class="menu-card" onclick="openMateri('rekon')">
<div class="i">📰</div><span class="badge">6 Soal</span>
<h3>Teks Rekon</h3><p>Fakta, opini, asumsi, tersurat, tersirat, objek, kosa kata</p>
</div>
<div class="menu-card" onclick="openMateri('resensi')">
<div class="i">⭐</div><span class="badge">8 Soal</span>
<h3>Resensi</h3><p>Gagasan pokok & pendukung, latar, nilai, relevansi, majas, pencitraan</p>
</div>
</div>
<div style="text-align:center">
<button class="btn btn-gr" onclick="openReview()">📊 Riwayat & Analisis Kesalahan</button>
</div>
</div>
</div>

<!-- MATERI -->
<div id="materi" class="page hidden">
<div class="container">
<button class="btn btn-gr back" onclick="goHome()">← Kembali ke Beranda</button>
<div id="materiBox"></div>
</div>
</div>

<!-- QUIZ -->
<div id="quiz" class="page hidden">
<div class="container">
<button class="btn btn-gr back" onclick="goHome()">← Beranda</button>
<div class="prog"><div class="prog-bar" id="prog" style="width:0%"></div></div>
<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:8px">
<h2 id="qJudul" style="font-size:1.1rem">Quiz</h2>
<span class="poin">⭐ Poin: <span id="qPoin">0</span></span>
</div>
<div id="qBox"></div>
<div class="nav" id="qNav"></div>
</div>
</div>

<!-- HASIL -->
<div id="hasil" class="page hidden">
<div class="container">
<div class="card" style="text-align:center">
<h2>🎉 Hasil Latihan</h2>
<div class="score-big" id="hSkor">0</div>
<p id="hMsg" style="font-size:1.05rem;margin-bottom:15px"></p>
<p><span class="poin" style="font-size:1rem">⭐ Total Poin: <span id="hPoin">0</span></span></p>
<div id="hDetail" style="text-align:left;margin-top:20px"></div>
<div class="nav">
<button class="btn btn-p" onclick="ulangQuiz()">🔄 Ulangi Quiz</button>
<button class="btn btn-g" onclick="goHome()">🏠 Beranda</button>
<button class="btn btn-gr" onclick="openReview()">📊 Lihat Riwayat</button>
</div>
</div>
</div>
</div>

<!-- REVIEW -->
<div id="review" class="page hidden">
<div class="container">
<button class="btn btn-gr back" onclick="goHome()">← Kembali</button>
<h2 style="margin-bottom:15px">📊 Riwayat & Analisis Kesalahan</h2>
<div id="rBox"></div>
</div>
</div>

<script>
// ===== DATA =====
const db={
deskripsi:{judul:"Teks Deskripsi",materi:`
<div class="card"><h2>📝 Pengertian Teks Deskripsi</h2><p><b>Teks deskripsi</b> adalah teks yang menggambarkan objek, tempat, atau peristiwa secara detail sehingga pembaca seolah-olah melihat, mendengar, atau merasakannya.</p></div>
<div class="card"><h2>📌 Ciri-ciri</h2><ul><li>Menggambarkan objek secara detail dan rinci</li><li>Menggunakan kata-kata yang merangsang panca indra</li><li>Menggunakan konjungsi untuk menghubungkan bagian deskripsi</li><li>Bersifat subjektif (memuat opini penulis)</li></ul></div>
<div class="card"><h2>📌 Struktur</h2><ul><li><b>Ide Pokok:</b> Gambaran umum objek</li><li><b>Ide Pendukung:</b> Penjelasan detail yang menguatkan ide pokok</li></ul></div>
<div class="card"><h2>📌 Konjungsi yang Sering Digunakan</h2><p><em>di samping itu, selain itu, begitu pula, kemudian, lalu, sementara itu, sambil, sambil lalu</em></p>
<div class="ex-box"><b>Contoh:</b><br>"Pantai Kuta adalah surga tersembunyi... <b>(Ide Pokok)</b> Pasir putihnya lembut, ombaknya biru toska... <b>(Ide Pendukung)</b> Angin laut membawa aroma garam."</div></div>
`,soal:[
{q:"Bacalah paragraf:<br><br><i>'Gunung Bromo merupakan gunung berapi yang masih aktif dan menjadi ikon wisata utama di Jawa Timur. Kawasannya dikelilingi lautan pasir berwarna kehitaman. Saat matahari terbit, puncak gunung berwarna keemasan. Udara di sekitarnya sangat sejuk.'</i><br><br>Apa <b>ide pokok</b> paragraf tersebut?",o:["Gunung Bromo menjadi ikon wisata di Jawa Timur","Kawasan Gunung Bromo dikelilingi lautan pasir","Gunung Bromo merupakan gunung berapi yang menjadi ikon wisata dengan keindahan alamnya","Udara di Gunung Bromo sangat sejuk"],c:2,x:"Ide pokok adalah gambaran umum keseluruhan paragraf. Jawaban C mencakup pengertian umum (gunung berapi + ikon wisata) yang dijelaskan detail oleh kalimat berikutnya."},
{q:"Dari paragraf Gunung Bromo di atas, manakah yang termasuk <b>ide pendukung</b>?",o:["Gunung Bromo merupakan gunung berapi","Gunung Bromo menjadi ikon wisata","Kawasannya dikelilingi lautan pasir berwarna kehitaman","Gunung Bromo terletak di Jawa Timur"],c:2,x:"Ide pendukung adalah detail yang menguatkan ide pokok. 'Kawasannya dikelilingi lautan pasir' adalah penjelasan detail keindahan Gunung Bromo."},
{q:"Bacalah paragraf:<br><br><i>'Rumah adat Toraja bernama Tongkonan memiliki atap melengkung seperti perahu terbalik. Di depan terdapat ukiran khas dengan motif pa'barre allo (matahari). Tiang-tiang terbuat dari kayu ulin yang kuat. Di dindingnya tergantung tanduk kerbau.'</i><br><br><b>Informasi penting</b> yang tersurat dalam teks adalah...",o:["Rumah Tongkonan hanya untuk upacara adat","Rumah Tongkonan memiliki atap melengkung, ukiran khas, tiang kayu ulin, dan tanduk kerbau","Rumah Tongkonan terbuat dari kayu jati","Rumah Tongkonan tidak memiliki hiasan"],c:1,x:"Informasi tersurat adalah fakta yang jelas tertulis: atap melengkung, ukiran pa'barre allo, tiang kayu ulin, tanduk kerbau."},
{q:"Istilah <b>'pa'barre allo'</b> pada paragraf di atas merujuk pada...",o:["Nama suku Toraja","Motif ukiran berbentuk matahari","Jenis kayu untuk tiang rumah","Nama upacara adat"],c:1,x:"Teks menyebutkan 'motif pa'barre allo (matahari)', artinya motif ukiran berbentuk matahari."},
{q:"Bacalah paragraf:<br><br><i>'Kampung Naga di Tasikmalaya masih memegang teguh adat istiadat Sunda. Tidak ada listrik dan peralatan elektronik. Warganya menggunakan lampu teplok. <b>Di samping itu</b>, mereka juga mengenakan pakaian adat hitam-putih.'</i><br><br>Konjungsi <b>'di samping itu'</b> berfungsi untuk...",o:["Menyatakan urutan waktu","Menambah informasi yang sejenis","Menyatakan perbedaan","Menyatakan akibat"],c:1,x:"'Di samping itu' menambahkan informasi lain yang masih berkaitan/sejenis dengan informasi sebelumnya."},
{q:"<b>Informasi tersirat</b> dari paragraf Kampung Naga adalah...",o:["Kampung Naga terletak di Tasikmalaya","Warga Kampung Naga sangat menghargai dan melestarikan budaya leluhur","Warga tidak memiliki televisi","Lampu teplok digunakan untuk menerangi rumah"],c:1,x:"Informasi tersirat dapat disimpulkan: warga sangat menghargai budaya leluhur karena mempertahankan tradisi meski zaman modern."},
{q:"Manakah konjungsi tepat untuk melengkapi kalimat:<br><br><i>'Pantai ini memiliki pasir putih yang lembut. _______, air lautnya sangat jernih.'</i>",o:["Kemudian","Di samping itu","Meskipun","Karena"],c:1,x:"'Di samping itu' menambahkan informasi lain yang berkaitan dengan objek yang dideskripsikan."},
{q:"Bacalah paragraf:<br><br><i>'Kue lapis legit adalah kue tradisional Indonesia yang terkenal rasa manis dan tekstur lembut. Memiliki lapisan-lapisan tipis. Proses pembuatannya membutuhkan kesabaran. Aroma rempah seperti kayu manis membuat kue ini sangat khas.'</i><br><br>Pernyataan yang <b>sesuai dengan isi teks</b> adalah...",o:["Kue lapis legit memiliki tekstur kasar","Kue lapis legit dipanggang sekaligus","Kue lapis legit memiliki aroma rempah khas","Kue lapis legit tidak memiliki lapisan"],c:2,x:"Teks menyebutkan 'Aroma rempah seperti kayu manis membuat kue ini sangat khas'."}
]},
eksplanasi:{judul:"Teks Eksplanasi",materi:`
<div class="card"><h2>🔬 Pengertian Teks Eksplanasi</h2><p><b>Teks eksplanasi</b> berisi penjelasan proses terjadinya suatu fenomena alam, sosial, ilmiah, atau budaya. Tujuannya agar pembaca memahami <b>mengapa</b> dan <b>bagaimana</b> sesuatu terjadi.</p></div>
<div class="card"><h2>📌 Ciri-ciri</h2><ul><li>Berisi fakta ilmiah/logis</li><li>Menjelaskan proses sebab-akibat</li><li>Bersifat objektif</li><li>Menggunakan konjungsi kausalitas</li></ul></div>
<div class="card"><h2>📌 Struktur</h2><ul><li><b>Pernyataan Umum:</b> Pengenalan fenomena</li><li><b>Rangkaian Penjelasan:</b> Urutan proses</li><li><b>Interpretasi:</b> Kesimpulan (opsional)</li></ul></div>
<div class="card"><h2>📌 Konjungsi Kausalitas</h2><p><em>karena, sehingga, akibatnya, oleh karena itu, oleh sebab itu, dengan demikian</em></p>
<div class="ex-box"><b>Contoh:</b><br><b>(Pernyataan Umum)</b> Hujan asam adalah fenomena turunnya air hujan dengan keasaman tinggi.<br><b>(Rangkaian)</b> Gas SO2 dan NOx dari industri bereaksi dengan uap air membentuk asam sulfat dan nitrat.<br><b>(Interpretasi)</b> Oleh karena itu, pengurangan emisi gas pencemar sangat penting.</div></div>
`,soal:[
{q:"Bacalah teks:<br><br><i>'Banjir bandang sering melanda pegunungan saat musim hujan. Akumulasi air hujan di puncak tidak dapat diserap tanah karena vegetasi berkurang. Air mengalir deras ke lembah. Akibatnya, permukiman menjadi sasaran bencana.'</i><br><br>Jika vegetasi terus berkurang, peristiwa yang dapat <b>diprediksi</b> adalah...",o:["Musim hujan semakin pendek","Banjir bandang semakin sering dan parah","Air hujan terserap sempurna","Permukiman di puncak gunung aman"],c:1,x:"Vegetasi berkurang → air tidak terserap → banjir. Jika vegetasi terus berkurang, banjir akan semakin sering dan parah."},
{q:"Bacalah pidato:<br><br><i>'Marilah kita bersama-sama menjaga kebersihan lingkungan. Jangan buang sampah sembarangan karena dapat menyumbat saluran air. Mari kita tanam pohon di pekarangan untuk menyegarkan udara. Ingatlah, bumi ini pinjaman dari anak cucu kita.'</i><br><br>Apa <b>pesan tersurat</b> pidato tersebut?",o:["Kita harus membayar hutang","Kita harus menjaga kebersihan dan menanam pohon","Anak cucu akan meminjam bumi","Sampah harus dibakar"],c:1,x:"Pesan utama adalah ajakan menjaga kebersihan lingkungan dan menanam pohon."},
{q:"Dari pidato di atas, <b>informasi tersurat</b> yang dapat disimpulkan adalah...",o:["Nenek moyang punya hutang","Membuang sampah sembarangan dapat menyumbat saluran air","Pohon harus ditanam di hutan","Bumi milik nenek moyang"],c:1,x:"'Jangan buang sampah sembarangan karena dapat menyumbat saluran air' adalah informasi yang tertulis langsung."},
{q:"Bacalah teks:<br><br><i>'Pemanasan global merupakan ancaman serius. Suhu rata-rata bumi meningkat 1,1°C sejak era industri. Es di kutub mencair, menyebabkan kenaikan permukaan air laut. Spesies kehilangan habitatnya. Kita harus bertindak sekarang sebelum terlambat.'</i><br><br><b>Sikap penulis</b> terhadap fenomena tersebut adalah...",o:["Acuh tak acuh","Optimis tanpa syarat","Khawatir dan mengajak bertindak","Skeptis"],c:2,x:"Kata 'ancaman serius' dan 'bertindak sekarang sebelum terlambat' menunjukkan sikap khawatir dan ajakan bertindak."},
{q:"Manakah <b>pertanyaan</b> yang paling tepat sesuai isi teks pemanasan global?",o:["Berapa spesies yang punah?","Berapa kenaikan suhu rata-rata bumi sejak era industri?","Kapan era industri dimulai?","Siapa penemu pemanasan global?"],c:1,x:"Teks menyebutkan 'Suhu rata-rata bumi meningkat 1,1°C sejak era industri'."},
{q:"<b>Motivasi tersirat</b> yang ingin dibangkitkan penulis dari teks pemanasan global adalah...",o:["Motivasi berlibur ke kutub","Motivasi peduli lingkungan dan mengurangi emisi","Motivasi mempelajari sejarah industri","Motivasi pindah ke daerah tinggi"],c:1,x:"Dengan menyebutkan dampak buruk dan ajakan bertindak, penulis ingin memotivasi pembaca peduli lingkungan."},
{q:"Susun paragraf acak berikut secara <b>runtut</b>:<br><br>(1) Akibatnya, tanah longsor menutupi jalan.<br>(2) Hujan deras meresap ke dalam tanah.<br>(3) Longsor mengakibatkan akses jalan terputus.<br>(4) Tanah di lereng menjadi jenuh air.",o:["(2)-(4)-(1)-(3)","(4)-(2)-(1)-(3)","(1)-(2)-(3)-(4)","(3)-(1)-(2)-(4)"],c:0,x:"Urutan: Hujan meresap → Tanah jenuh → Tanah longsor → Akses terputus. Pola sebab-akibat yang runtut."},
{q:"Bacalah teks:<br><br><i>'Proses fotosintesis dimulai saat daun menyerap sinar matahari. Energi cahaya diubah menjadi energi kimia. Karbon dioksida dan air diolah menjadi glukosa. Oksigen dilepaskan sebagai hasil samping.'</i><br><br><b>Informasi tersurat</b> dalam teks adalah...",o:["Fotosintesis hanya terjadi siang hari","Fotosintesis menghasilkan glukosa dan oksigen","Kloroplas hanya di akar","Tumbuhan tidak butuh air"],c:1,x:"Teks menyebutkan 'diolah menjadi glukosa. Oksigen dilepaskan sebagai hasil samping'."}
]},
rekon:{judul:"Teks Rekon (Rekonstruksi)",materi:`
<div class="card"><h2>📰 Pengertian Teks Rekon</h2><p><b>Teks rekon</b> atau <b>rekonstruksi</b> mengembalikan kejadian masa lalu berdasarkan bukti dan data. Biasanya berupa teks sejarah, biografi, atau laporan peristiwa.</p></div>
<div class="card"><h2>📌 Ciri-ciri</h2><ul><li>Menceritakan peristiwa masa lalu</li><li>Berdasarkan fakta dan bukti</li><li>Menggunakan urutan kronologis</li><li>Bersifat objektif namun dapat memuat interpretasi</li></ul></div>
<div class="card"><h2>📌 Membaca Teks Rekon</h2><ul><li><b>Tersurat:</b> Data yang tertulis jelas</li><li><b>Tersirat:</b> Kesimpulan dari membaca antara baris</li><li><b>Fakta:</b> Kejadian yang dapat dibuktikan</li><li><b>Opini:</b> Pendapat subjektif</li><li><b>Asumsi:</b> Dugaan yang belum pasti</li></ul>
<div class="ex-box"><b>Contoh:</b><br>"17 Agustus 1945, Soekarno dan Hatta memproklamasikan kemerdekaan. <b>(Fakta)</b><br>Menurut sejarawan, momen itu sangat emosional. <b>(Opini)</b><br>Diduga proklamasi direncanakan lebih awal. <b>(Asumsi)</b>"</div></div>
`,soal:[
{q:"Bacalah teks:<br><br><i>'Proklamasi Kemerdekaan dilaksanakan 17 Agustus 1945. Teks proklamasi ditulis oleh Sayuti Melik. Soekarno dan Hatta ditunjuk sebagai Presiden dan Wakil Presiden. Upacara pengibaran bendera di Jalan Pegangsaan Timur.'</i><br><br><b>Informasi tersurat</b> dalam teks adalah...",o:["Proklamasi seharusnya lebih awal","Teks proklamasi ditulis oleh Sayuti Melik","Proklamasi momen paling bersejarah di Asia","Soekarno presiden terbaik"],c:1,x:"'Teks proklamasi ditulis oleh Sayuti Melik' adalah fakta yang tertulis langsung dalam teks."},
{q:"Dari teks proklamasi di atas, manakah yang termasuk <b>informasi tersirat</b>?",o:["Proklamasi pada 17 Agustus 1945","Jepang masih b
