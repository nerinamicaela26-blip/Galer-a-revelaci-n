[galeria_revelacion.html](https://github.com/user-attachments/files/23639164/galeria_revelacion.html)# Galer-a-revelaci-n
[Uploading galeria_revelacion.html…<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Galería de Fotos - Revelación de Género</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f8f8f8;
      margin: 0;
      padding: 20px;
      text-align: center;
    }
    h1 {
      margin-bottom: 20px;
    }
    .upload-box {
      background: white;
      padding: 20px;
      max-width: 400px;
      margin: 0 auto 30px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    input[type="file"] {
      margin-top: 10px;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
      gap: 10px;
      margin-top: 20px;
    }
    .gallery img {
      width: 100%;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
  </style>
</head>
<body>
  <h1>Galería de la Revelación de Género</h1>

  <div class="upload-box">
    <h3>Subí tu foto 📸</h3>
    <input type="file" id="fileInput" accept="image/*" />
    <p>Las fotos aparecerán en la galería para que todos puedan verlas.</p>
  </div>

  <div class="gallery" id="gallery"></div>

  <script>
    const fileInput = document.getElementById('fileInput');
    const gallery = document.getElementById('gallery');

    fileInput.addEventListener('change', async (event) => {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
         const img = document.createElement('img');
         img.src = e.target.result;
         gallery.appendChild(img);

         const saved = JSON.parse(localStorage.getItem('galleryPhotos') || '[]');
         saved.push(e.target.result);
         localStorage.setItem('galleryPhotos', JSON.stringify(saved));
      };
      reader.readAsDataURL(file);
    });

    window.onload = function() {
      const saved = JSON.parse(localStorage.getItem('galleryPhotos') || '[]');
      saved.forEach(src => {
        const img = document.createElement('img');
        img.src = src;
        gallery.appendChild(img);
      });
    };
  </script>
</body>
</html>
]()
