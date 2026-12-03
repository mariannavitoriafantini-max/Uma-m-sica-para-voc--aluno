# Uma-m-sica-para-voc--aluno

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#eee4d2">
<title>Uma Música Para Você</title>
<style>
:root{--paper:#f7f0e4;--ink:#34291f;--muted:#806c55;--gold:#b18b58}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;padding:24px 14px;display:grid;place-items:center;background:radial-gradient(circle at top,#f8f1e6,#e7dac5);color:var(--ink);font-family:Georgia,serif}
main{width:min(100%,430px);padding:30px 23px 24px;text-align:center;background:var(--paper);border:1px solid #cbb99e;box-shadow:0 14px 40px #49372222;position:relative}
main:before{content:"";position:absolute;inset:8px;border:1px solid #d8c9b2;pointer-events:none}
.eyebrow{font:10px/1.5 Arial,sans-serif;letter-spacing:3px;text-transform:uppercase;color:var(--muted)}
h1{font-size:clamp(27px,8vw,36px);font-weight:normal;line-height:1.08;margin:12px 0}
.subtitle{font-style:italic;color:#725e49;font-size:15px;line-height:1.5;margin:0 auto;max-width:290px}
.turntable{margin:27px auto 20px;width:245px;height:245px;max-width:75vw;max-height:75vw;border-radius:50%;background:linear-gradient(145deg,#292929,#080808 65%,#343434);box-shadow:inset 0 0 0 7px #171717,0 10px 20px #0003;display:grid;place-items:center;position:relative}
.turntable:before{content:"";position:absolute;inset:13px;border-radius:50%;border:1px solid #777;opacity:.6}
.disc{width:78%;height:78%;border-radius:50%;background:repeating-radial-gradient(circle,#242424 0 2px,#393939 3px 4px,#171717 5px 6px);display:grid;place-items:center}
.label{width:35%;height:35%;border-radius:50%;background:radial-gradient(circle,#d2b27e,#a47a45);border:4px double #493722;display:grid;place-items:center;font:10px Arial,sans-serif;letter-spacing:1px;color:#302317}
.spindle{position:absolute;width:7px;height:7px;border-radius:50%;background:#eee3ce}
.arm{position:absolute;width:88px;height:7px;background:#b9a88f;right:-4px;top:24px;transform:rotate(42deg);transform-origin:8px center;border-radius:8px;box-shadow:0 1px 2px #0005}
.arm:before{content:"";position:absolute;width:17px;height:17px;border:4px solid #8e7b61;border-radius:50%;left:-5px;top:-5px;background:#d8c7aa}
.playing .disc{animation:spin 4s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
button{position:relative;z-index:1;border:0;background:#49372b;color:#fff8eb;padding:14px 23px;font:15px Georgia,serif;cursor:pointer;box-shadow:0 3px 0 #2e2119}
button:hover{background:#70543b}
button:focus-visible,a:focus-visible{outline:3px solid #b18b58;outline-offset:4px}
#result{display:none;position:relative;z-index:1;margin-top:26px;padding:21px 5px 5px;border-top:1px solid #cbb99e}
#song{font-size:26px;font-weight:normal;margin:9px 0 3px}
#artist{font-style:italic;color:var(--muted)}
#message{font-size:15px;line-height:1.7;margin:18px auto;max-width:330px}
.listen{display:inline-block;color:#49372b;text-decoration:underline;text-underline-offset:4px;margin:5px}
.note{font:11px Arial,sans-serif;color:#897760;margin-top:17px}
footer{position:relative;z-index:1;margin-top:28px;font:9px Arial,sans-serif;letter-spacing:2.5px;color:#806c55}
@media(prefers-reduced-motion:reduce){.playing .disc{animation:none}}
</style>
</head>
<body>
<main>
  <div class="eyebrow">Uma pequena descoberta musical</div>
  <h1>Uma Música<br>Para Você</h1>
  <p class="subtitle">Toda música guarda uma história. Qual será a sua?</p>

  <div class="turntable" id="turntable" aria-label="Ilustração de um disco de vinil">
    <div class="arm"></div>
    <div class="disc"><div class="label">SIDE A<br>♪</div></div>
    <div class="spindle"></div>
  </div>

  <p class="subtitle" style="font-size:14px;margin-bottom:18px">Dê o play e descubra sua música surpresa.</p>
  <button id="draw">Descobrir minha música</button>

  <section id="result" aria-live="polite">
    <div class="eyebrow">Sua música surpresa</div>
    <h2 id="song"></h2>
    <div id="artist"></div>
    <p id="message"></p>
    <a id="listen" class="listen" href="#" target="_blank" rel="noopener noreferrer">Ouvir música ♫</a>
    <div class="note">Se quiser, você pode sortear novamente.</div>
  </section>
  <footer>PRESS PLAY · ENJOY THE MOMENT</footer>
</main>
<script>
const songs = [
 {title:"Billie Jean",artist:"Michael Jackson",message:"Há histórias que começam com mistério e seguem no ritmo da música. Deixe a curiosidade conduzir seus próximos passos.",link:"https://www.youtube.com/results?search_query=Michael+Jackson+Billie+Jean+official"},
 {title:"Don't Stop Me Now",artist:"Queen",message:"Esta é uma lembrança para celebrar a energia dos bons momentos e aproveitar as oportunidades que fazem os olhos brilharem.",link:"https://www.youtube.com/results?search_query=Queen+Dont+Stop+Me+Now+official"},
 {title:"Come As You Are",artist:"Nirvana",message:"Uma pequena lembrança de que você não precisa representar um papel: há valor em ser quem você é, no seu próprio tempo.",link:"https://www.youtube.com/results?search_query=Nirvana+Come+As+You+Are+official"},
 {title:"Here Comes the Sun",artist:"The Beatles",message:"Nem todo dia precisa ser extraordinário. Às vezes, a esperança chega devagar, como a luz de uma manhã nova.",link:"https://www.youtube.com/results?search_query=The+Beatles+Here+Comes+the+Sun+official"},
 {title:"Velha Infância",artist:"Tribalistas",message:"Algumas conexões deixam a vida mais leve. Que você encontre motivos simples para sorrir e guardar com carinho.",link:"https://www.youtube.com/results?search_query=Tribalistas+Velha+Infancia+oficial"},
 {title:"Amei Te Ver",artist:"Tiago Iorc",message:"Há encontros, lugares e instantes que ganham um significado especial. Que hoje você perceba a beleza de um deles.",link:"https://www.youtube.com/results?search_query=Tiago+Iorc+Amei+Te+Ver+oficial"},
 {title:"O Sol",artist:"Vitor Kley",message:"Uma música para lembrar que a alegria também mora nas pequenas coisas: uma conversa boa, uma descoberta ou um novo começo.",link:"https://www.youtube.com/results?search_query=Vitor+Kley+O+Sol+oficial"}
];
let previous=-1;
document.getElementById("draw").addEventListener("click",()=>{
 let index;
 do{index=Math.floor(Math.random()*songs.length)}while(songs.length>1&&index===previous);
 previous=index;
 const s=songs[index];
 document.getElementById("song").textContent=s.title;
 document.getElementById("artist").textContent=s.artist;
 document.getElementById("message").textContent=s.message;
 document.getElementById("listen").href=s.link;
 document.getElementById("result").style.display="block";
 const deck=document.getElementById("turntable");
 deck.classList.remove("playing"); void deck.offsetWidth; deck.classList.add("playing");
});
</script>
</body>
</html>