# LANDING-PAGE-
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jalan Tunjungan</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #b8d9ff;
        }

        header {
            background-color: #005fbb;
            color: white;
            padding: 20px;
            text-align: center;
        }

        .hero {
            padding: 80px 20px;
            text-align: center;
            color: #003b73;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 20px;
        }

        .grid-section {
            background-color: white;
            padding: 40px 0;
        }

        .grid {
            display: grid;
            gap: 20px;
            max-width: 1100px;
            margin: auto;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        }

        .grid-item {
            background-color: #d7ebff;
            padding: 20px;
            border-radius: 10px;
        }

        footer {
            background-color: #005fbb;
            color: white;
            padding: 20px;
            text-align: center;
            margin-top: 40px;
        }

        .contact-box {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 18px;
        }

        .contact-box i,
        .contact-box span {
            color: #005fbb;
        }
    </style>

    <script src="https://kit.fontawesome.com/a2d9d6a57c.js" crossorigin="anonymous"></script>
</head>
<body>

<header>
    <h1>Jalan Tunjungan</h1>
</header>

<section class="hero">
    <h1>Eksplor Pesona Jalan Tunjungan</h1>
    <p>Wisata ikonik Surabaya dengan suasana klasik dan penuh kehidupan.</p>
</section>

<section class="grid-section">
    <div class="grid">

        <div class="grid-item">
            <h2>Destinasi Populer</h2>
            <ul>
                <li>Pasar Tunjungan</li>
                <li>Cafe Ilegal</li>
                <li>Hotel Majapahit</li>
            </ul>
        </div>

        <div class="grid-item">
            <h2>Tentang Kami</h2>
            <p>Website ini dibuat untuk memperkenalkan keindahan Jalan Tunjungan dan tempat-tempat menarik yang wajib dikunjungi.</p>
        </div>

        <div class="grid-item">
            <h2>Kontak</h2>
            <div class="contact-box">
                <i class="fa-solid fa-envelope"></i>
                <span>kaaish@gmail.com</span>
            </div>

            <div class="contact-box" style="margin-top: 10px;">
                <i class="fa-brands fa-instagram"></i>
                <span>@kaaish</span>
            </div>
        </div>

    </div>
</section>

<footer>
    <p>&copy; 2024 Jalan Tunjungan</p>
</footer>

</body>
</html>
