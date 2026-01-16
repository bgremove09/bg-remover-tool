<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Free Background Remover</title>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@3.21.0"></script>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/body-pix"></script>

<style>
body { font-family: Arial; text-align: center; background:#f4f4f4; }
.container { background:white; padding:20px; max-width:400px; margin:auto; margin-top:50px; border-radius:10px; }
button { padding:10px 20px; background:#000; color:white; border:none; border-radius:5px; }
canvas { max-width:100%; margin-top:10px; }
</style>
</head>

<body>
<div class="container">
<h2>Free Background Remover</h2>
<input type="file" id="upload" accept="image/*">
<br><br>
<button onclick="removeBg()">Remove Background</button>
<br><br>
<canvas id="canvas"></canvas>
</div>

<script>
let net;
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

bodyPix.load().then(model => net = model);

function removeBg() {
  const file = document.getElementById("upload").files[0];
  if (!file) return alert("Upload image first");

  const img = new Image();
  img.src = URL.createObjectURL(file);

  img.onload = async () => {
    canvas.width = img.width;
    canvas.height = img.height;
    ctx.drawImage(img, 0, 0);

    const segmentation = await net.segmentPerson(img);
    const imageData = ctx.getImageData(0,0,canvas.width,canvas.height);

    for(let i=0;i<imageData.data.length;i+=4){
      if(segmentation.data[i/4] === 0){
        imageData.data[i+3] = 0;
      }
    }
    ctx.putImageData(imageData,0,0);
  }
}
</script>
</body>
</html>
