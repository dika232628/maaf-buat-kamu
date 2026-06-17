# maaf-buat-kamu
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Untuk Kamu</title>
<script>
const pesan = [
  "Alooo aku Dikaa 🥺",
  "Aku mintaa maaf yaaa udah bikin kamu bete 🙏",
  "Maafin akuu plissss 😭",
  "Aku janji tidak akan melakukannya lagi suerrrr 🤞",
  "Plsss maafkan aku ❤️"
];

let index = 0;

function tampilkanPesan() {
  alert(pesan[index]);

  if (index < pesan.length - 1) {
    index++;
    history.pushState({page:index}, "");
  }
}

window.onload = () => {
  history.pushState({page:0}, "");
  tampilkanPesan();
};

window.onpopstate = () => {
  tampilkanPesan();
};
</script>
</head>
<body>
<h1>❤️ Untuk Kamu ❤️</h1>
<p>Coba pencet tombol back terus yaa...</p>
</body>
</html>
