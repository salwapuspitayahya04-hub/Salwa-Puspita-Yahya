<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>Biodata Salwa Puspita Yahya</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(145deg, #f9f0f0 0%, #ffe6e9 100%);
      font-family: 'Segoe UI', 'Poppins', system-ui, -apple-system, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 20px;
      color: #2c2c2c;
    }

    .card {
      max-width: 580px;
      width: 100%;
      background: rgba(255, 248, 250, 0.9);
      backdrop-filter: blur(18px);
      background: #ffffff;
      border-radius: 40px;
      box-shadow: 0 30px 50px rgba(180, 100, 120, 0.25), 0 10px 25px rgba(0,0,0,0.1);
      padding: 32px 28px 36px;
      border: 1px solid rgba(255, 220, 220, 0.7);
      transition: all 0.3s ease;
    }

    .card:hover {
      box-shadow: 0 35px 55px rgba(190, 90, 110, 0.3);
    }

    .header {
      display: flex;
      flex-direction: column;
      align-items: center;
      margin-bottom: 25px;
    }

    .avatar {
      width: 110px;
      height: 110px;
      background: linear-gradient(135deg, #f7b0b9, #d46f7e);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 15px;
      box-shadow: 0 12px 20px rgba(200, 100, 120, 0.35);
      border: 4px solid #ffffff;
      background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" fill="%23ffffff"><circle cx="50" cy="38" r="18" fill="white" opacity="0.95"/><circle cx="50" cy="82" r="28" fill="white" opacity="0.95"/><circle cx="35" cy="32" r="4.5" fill="%23d46f7e"/><circle cx="65" cy="32" r="4.5" fill="%23d46f7e"/><path d="M42 47 Q50 56 58 47" stroke="%23d46f7e" stroke-width="4" fill="none" stroke-linecap="round"/></svg>');
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
    }

    h1 {
      font-size: 2.4rem;
      font-weight: 700;
      letter-spacing: 1px;
      color: #b13e4b;
      margin-bottom: 6px;
      text-shadow: 2px 2px 0 rgba(255, 220, 220, 0.6);
      text-align: center;
    }

    .nickname {
      font-size: 1rem;
      background: #fde6ea;
      padding: 5px 20px;
      border-radius: 50px;
      color: #a63446;
      font-weight: 500;
      display: inline-block;
      margin-top: 2px;
    }

    .info-grid {
      display: flex;
      flex-direction: column;
      gap: 14px;
      margin: 25px 0 22px;
      background: #fff6f7;
      border-radius: 30px;
      padding: 22px 20px;
      box-shadow: inset 0 2px 6px rgba(210, 150, 150, 0.15);
    }

    .row {
      display: flex;
      align-items: baseline;
      border-bottom: 1px dashed #f0c4c9;
      padding-bottom: 10px;
      flex-wrap: wrap;
    }

    .row:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .label {
      font-weight: 700;
      color: #b94554;
      min-width: 120px;
      font-size: 1rem;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .value {
      font-weight: 500;
      color: #2d2d2d;
      font-size: 1.1rem;
      word-break: break-word;
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 5px;
    }

    .highlight {
      background: #fde2e7;
      padding: 2px 12px;
      border-radius: 20px;
      font-weight: 600;
      color: #a12f3f;
    }

    .motivation-box {
      background: #fbeef1;
      border-left: 5px solid #d45b6b;
      padding: 16px 18px;
      margin: 15px 0 18px;
      border-radius: 18px;
      font-style: italic;
      font-weight: 500;
      color: #5d3a3f;
      font-size: 1.05rem;
      text-align: center;
      box-shadow: 0 4px 8px rgba(200, 120, 140, 0.2);
      line-height: 1.5;
    }

    .motivation-box::before {
      content: "✨ ";
      font-style: normal;
    }

    .motivation-box::after {
      content: " ✨";
      font-style: normal;
    }

    .button-wrapper {
      display: flex;
      justify-content: center;
      margin-top: 20px;
    }

    .project-link {
      background: #c94b5e;
      border: none;
      padding: 14px 32px;
      border-radius: 60px;
      font-size: 1.2rem;
      font-weight: 700;
      color: white;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      background: linear-gradient(135deg, #d45b6e, #b13045);
      box-shadow: 0 12px 22px rgba(190, 70, 90, 0.45);
      transition: all 0.25s ease;
      letter-spacing: 0.5px;
      border: 1px solid rgba(255, 255, 255, 0.3);
      backdrop-filter: blur(4px);
      cursor: pointer;
    }

    .project-link:hover {
      background: linear-gradient(135deg, #e06b7c, #c13e52);
      box-shadow: 0 18px 28px rgba(190, 50, 75, 0.55);
      transform: translateY(-3px);
      color: #fff;
    }

    .project-link:active {
      transform: translateY(2px);
      box-shadow: 0 8px 15px rgba(160, 50, 70, 0.5);
    }

    .project-link i {
      font-size: 1.2rem;
      font-style: normal;
      filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2));
    }

    .footer-note {
      text-align: center;
      font-size: 0.8rem;
      color: #b98b90;
      margin-top: 22px;
      letter-spacing: 0.3px;
    }

    @media (max-width: 450px) {
      .label {
        min-width: 95px;
        font-size: 0.9rem;
      }
      .value {
        font-size: 1rem;
      }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="header">
      <div class="avatar" role="img" aria-label="avatar Salwa"></div>
      <h1>Salwa Puspita Yahya</h1>
      <span class="nickname">✦ 17 tahun ✦</span>
    </div>

    <div class="info-grid">
      <div class="row">
        <span class="label">🏫 Sekolah</span>
        <span class="value"><span class="highlight">SMAN 15 Jakarta</span></span>
      </div>
      <div class="row">
        <span class="label">🎬 Hobi</span>
        <span class="value">Menonton film</span>
      </div>
      <div class="row">
        <span class="label">👩‍⚕️ Cita-cita</span>
        <span class="value">Dokter</span>
      </div>
      <div class="row">
        <span class="label">⭐ Bias</span>
        <span class="value">Ricky</span>
      </div>
      <div class="row">
        <span class="label">🎵 Lagu Favorit</span>
        <span class="value">All Too Well</span>
      </div>
      <div class="row">
        <span class="label">🍜 Makanan Favorit</span>
        <span class="value">Seblak</span>
      </div>
    </div>

    <div class="motivation-box">
      "Dedikasi, disiplin, dan konsistensi adalah kunci utama dalam mewujudkan keunggulan"
    </div>

    <div class="button-wrapper">
      <a href="https://salwapuspitayahya04-hub.github.io/shoot-the-thief/" target="_blank" rel="noopener noreferrer" class="project-link">
        <span>🚀</span> Lihat Proyek Shoot the Thief <span>🎯</span>
      </a>
    </div>

    <div class="footer-note">
      ✧ Dibuat dengan semangat ✧
    </div>
  </div>
</body>
</html>
