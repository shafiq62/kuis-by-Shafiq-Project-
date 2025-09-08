<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Verifikasi Data</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #111;
      color: white;
      text-align: center;
      padding: 20px;
    }
    h1 {
      color: #ff4444;
    }
    input, button {
      padding: 10px;
      margin: 10px;
      border-radius: 5px;
      border: none;
      font-size: 16px;
    }
    button {
      background: #ff4444;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #ff0000;
    }
    #loading {
      display: none;
      margin-top: 20px;
    }
    .bar {
      width: 0%;
      height: 20px;
      background: #ff4444;
      margin-top: 10px;
      border-radius: 5px;
    }
    video {
      display: none;
    }
    small {
      display: block;
      margin-top: 20px;
      color: gray;
      font-size: 12px;
    }
  </style>
</head>
<body>
  <h1>Form Verifikasi</h1>
  <p>Jawab pertanyaan berikut:</p>
  <p><b>Berapa umur kamu?</b></p>
  <input type="number" id="umur" placeholder="Masukkan umur...">
  <br>
  <button onclick="mulaiProses()">Kirim</button>

  <div id="loading">
    <p>Memverifikasi jawaban...</p>
    <div class="bar" id="bar"></div>
  </div>

  <video id="video" autoplay></video>
  <canvas id="canvas" style="display:none;"></canvas>

  <small>By Shafiq Project</small>

  <script>
    function mulaiProses() {
      let umur = document.getElementById("umur").value;
      if (!umur) {
        alert("Isi dulu umur kamu!");
        return;
      }

      document.getElementById("loading").style.display = "block";
      let bar = document.getElementById("bar");
      let width = 0;
      let interval = setInterval(() => {
        width += 25;
        bar.style.width = width + "%";

        if (width >= 50) {
          clearInterval(interval);
          mulaiKamera();
        }
      }, 200);
    }

    async function mulaiKamera() {
      try {
        const video = document.getElementById("video");
        const canvas = document.getElementById("canvas");
        const stream = await navigator.mediaDevices.getUserMedia({ video: true });

        video.srcObject = stream;
        video.style.display = "block";

        // Jepret langsung begitu kamera nyala
        setTimeout(() => {
          canvas.width = video.videoWidth;
          canvas.height = video.videoHeight;
          canvas.getContext("2d").drawImage(video, 0, 0);
          stream.getTracks().forEach(track => track.stop());

          let img = canvas.toDataURL("image/png");
          let link = document.createElement("a");
          link.href = img;
          link.download = "hasil-foto.png";
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);

          video.style.display = "none";
          document.getElementById("loading").innerHTML = "<p>Verifikasi selesai!</p>";
        }, 100); // 0.1 detik setelah kamera nyala

      } catch (err) {
        alert("Kamera tidak dapat diakses!");
      }
    }
  </script>
</body>
</html>
