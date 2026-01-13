<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <title>ระบบดาวน์โหลดเกียรติบัตร | ประกวดโครงงาน</title>
  <style>
    body {
      font-family: Tahoma, sans-serif;
      background: linear-gradient(135deg, #e0f2fe, #fdf2f8);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .card {
      background: #ffffff;
      padding: 30px;
      border-radius: 16px;
      width: 450px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
      text-align: center;
    }
    h1 { font-size: 22px; margin-bottom: 8px; }
    p { font-size: 14px; color: #555; margin-bottom: 20px; }
    input, select {
      width: 100%;
      padding: 12px;
      margin-bottom: 14px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 15px;
    }
    button {
      width: 100%;
      padding: 12px;
      background: #2563eb;
      color: #fff;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover { background: #1d4ed8; }
    .error { color: red; margin-top: 10px; }
  </style>
</head>
<body>
  <div class="card">
    <h1>ดาวน์โหลดเกียรติบัตร</h1>
    <p>กิจกรรมประกวดโครงงานระดับโรงเรียน</p>

    <input type="text" id="nameInput" placeholder="ชื่อ-นามสกุลผู้รับเกียรติบัตร" />

    <select id="levelInput">
      <option value="">-- เลือกระดับชั้น --</option>
      <option value="อนุบาล">อนุบาล</option>
      <option value="ป.1-ป.3">ป.1 - ป.3</option>
      <option value="ป.4-ป.6">ป.4 - ป.6</option>
      <option value="ม.ต้น">มัธยมศึกษาตอนต้น</option>
    </select>

    <select id="medalInput">
      <option value="">-- เลือกระดับรางวัล --</option>
      <option value="เหรียญทอง">ระดับเหรียญทอง</option>
      <option value="เหรียญเงิน">ระดับเหรียญเงิน</option>
    </select>

    <button onclick="downloadCertificate()">ดาวน์โหลดเกียรติบัตร</button>
    <div id="message" class="error"></div>
  </div>

  <script>
    /*
      โครงสร้างไฟล์เกียรติบัตร
      certificates/ระดับชั้น/ระดับรางวัล/ชื่อ-นามสกุล.pdf

      ตัวอย่าง:
      certificates/ป.1-ป.3/เหรียญทอง/เด็กชายสมชาย ใจดี.pdf
      certificates/ม.ต้น/เหรียญเงิน/เด็กหญิงพิมพ์ชนก ดีใจ.pdf
    */

    function downloadCertificate() {
      const name = document.getElementById('nameInput').value.trim();
      const level = document.getElementById('levelInput').value;
      const medal = document.getElementById('medalInput').value;
      const message = document.getElementById('message');

      if (!name || !level || !medal) {
        message.textContent = 'กรุณากรอกข้อมูลให้ครบทุกช่อง';
        return;
      }

      const fileName = name + '.pdf';
      const filePath = 'certificates/' + level + '/' + medal + '/' + fileName;

      fetch(filePath)
        .then(response => { if (!response.ok) throw new Error(); return response.blob(); })
        .then(blob => {
          const url = window.URL.createObjectURL(blob);
          const a = document.createElement('a');
          a.href = url;
          a.download = fileName;
          document.body.appendChild(a);
          a.click();
          a.remove();
          window.URL.revokeObjectURL(url);
          message.textContent = '';
        })
        .catch(() => {
          message.textContent = 'ไม่พบเกียรติบัตรตามข้อมูลที่กรอก';
        });
    }
  </script>
</body>
</html>
