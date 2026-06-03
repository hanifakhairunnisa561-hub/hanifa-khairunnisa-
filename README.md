<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodata - Hanifa Khairunnisa</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .card {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            max-width: 500px;
            width: 100%;
            overflow: hidden;
        }

        .card-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 40px 30px 30px;
            text-align: center;
            color: white;
        }

        .avatar {
            width: 100px;
            height: 100px;
            background: white;
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            color: #764ba2;
            font-weight: bold;
            border: 4px solid white;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .card-header h1 {
            font-size: 28px;
            margin-bottom: 5px;
        }

        .card-header .age {
            font-size: 16px;
            opacity: 0.9;
        }

        .card-body {
            padding: 30px;
        }

        .info-item {
            display: flex;
            align-items: center;
            padding: 15px;
            margin-bottom: 10px;
            background: #f8f9fa;
            border-radius: 12px;
            transition: all 0.3s ease;
        }

        .info-item:hover {
            background: #e9ecef;
            transform: translateX(5px);
        }

        .info-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            font-size: 20px;
            color: white;
            flex-shrink: 0;
        }

        .info-content {
            flex: 1;
        }

        .info-label {
            font-size: 12px;
            color: #6c757d;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 3px;
        }

        .info-value {
            font-size: 16px;
            color: #2d3436;
            font-weight: 500;
        }

        .motivasi-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            font-style: italic;
            margin-top: 20px;
            margin-bottom: 25px;
            position: relative;
        }

        .motivasi-box::before {
            content: '"';
            position: absolute;
            top: -15px;
            left: 15px;
            font-size: 60px;
            color: rgba(255, 255, 255, 0.3);
            font-family: Georgia, serif;
        }

        .motivasi-label {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 8px;
            opacity: 0.9;
        }

        .motivasi-text {
            font-size: 16px;
            line-height: 1.6;
        }

        .btn-container {
            text-align: center;
        }

        .btn-proyek {
            display: inline-block;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-decoration: none;
            padding: 15px 35px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: 600;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .btn-proyek:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.6);
        }

        .btn-proyek:active {
            transform: translateY(-1px);
        }

        .btn-icon {
            margin-right: 8px;
        }

        @media (max-width: 480px) {
            .card-header {
                padding: 30px 20px 25px;
            }
            
            .card-body {
                padding: 20px;
            }
            
            .info-item {
                padding: 12px;
            }
        }
    </style>
</head>
<body>
    <div class="card">
        <!-- Header -->
        <div class="card-header">
            <div class="avatar">HK</div>
            <h1>Hanifa Khairunnisa</h1>
            <p class="age">17 Tahun</p>
        </div>

        <!-- Body -->
        <div class="card-body">
            <!-- Asal Sekolah -->
            <div class="info-item">
                <div class="info-icon">🏫</div>
                <div class="info-content">
                    <div class="info-label">Asal Sekolah</div>
                    <div class="info-value">SMAN 15 JAKARTA</div>
                </div>
            </div>

            <!-- Hobi -->
            <div class="info-item">
                <div class="info-icon">📚</div>
                <div class="info-content">
                    <div class="info-label">Hobi</div>
                    <div class="info-value">Membaca Novel & Menonton Film</div>
                </div>
            </div>

            <!-- Cita-cita -->
            <div class="info-item">
                <div class="info-icon">⭐</div>
                <div class="info-content">
                    <div class="info-label">Cita-cita</div>
                    <div class="info-value">Sukses</div>
                </div>
            </div>

            <!-- Makanan Favorit -->
            <div class="info-item">
                <div class="info-icon">🥟</div>
                <div class="info-content">
                    <div class="info-label">Makanan Favorit</div>
                    <div class="info-value">Dimsum</div>
                </div>
            </div>

            <!-- Motivasi -->
            <div class="motivasi-box">
                <div class="motivasi-label">💫 Motivasi 💫</div>
                <div class="motivasi-text">
                    "Menjadikan setiap tantangan sebagai batu loncatan menuju pencapaian tertinggi."
                </div>
            </div>

            <!-- Tombol Proyek -->
            <div class="btn-container">
                <a href="https://hanifakhairunnisa561-hub.github.io/get-the-fish/" 
                   class="btn-proyek" 
                   target="_blank" 
                   rel="noopener noreferrer">
                    <span class="btn-icon">🎮</span> Lihat Proyek Get The Fish
                </a>
            </div>
        </div>
    </div>
</body>
</html>
