<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Soru</title>
<style>
  body { font-family: Arial, sans-serif; background: #101820; color: white; text-align: center; padding-top: 50px; }
  h2 { margin-bottom: 30px; }
  button {
    padding: 12px 24px;
    margin: 10px;
    font-size: 18px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
  }
  .dogru { background-color: #2ecc71; color: white; }
  .yanlis { background-color: #e74c3c; color: white; opacity: 0.5; cursor: not-allowed; }
</style>
</head>
<body>

<h2>Soru: Bana memeni atarmısın?</h2>

<button class="dogru" onclick="cevapDogru()">Eveet</button>
<button class="yanlis" disabled>Hayır</button>
<button class="yanlis" disabled>Tabikide</button>

<p id="sonuc" style="font-size:24px; margin-top:20px;"></p>

<script>
  function cevapDogru() {
    document.getElementById('sonuc').textContent = "Yeeeeey 🎉";
  }
</script>

</body>
</html>

