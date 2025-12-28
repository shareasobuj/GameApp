# GameApp
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dodge the Blocks Game</title>
<style>
body{margin:0;padding:0;font-family:Arial;background:#222;display:flex;justify-content:center;align-items:center;height:100vh;}
#gameArea{position:relative;width:400px;height:600px;background:#111;overflow:hidden;border-radius:15px;box-shadow:0 0 20px #0f0;}
#player{position:absolute;width:50px;height:50px;background:#0f0;bottom:10px;left:175px;border-radius:10px;}
.obstacle{position:absolute;width:50px;height:50px;background:red;border-radius:10px;}
#scoreBoard,#highScoreBoard{position:absolute;color:#fff;font-size:16px;}
#scoreBoard{top:10px;left:10px;}
#highScoreBoard{top:10px;right:10px;}
#startScreen{position:absolute;inset:0;background:rgba(0,0,0,0.85);color:#0f0;display:flex;justify-content:center;align-items:center;text-align:center;font-size:20px;cursor:pointer;}
</style>
</head>
<body>

<div id="gameArea">
    <div id="player"></div>
    <div id="scoreBoard">Score: 0</div>
    <div id="highScoreBoard">High Score: 0</div>
    <div id="startScreen">▶ Start Game<br><small>Click / Touch Anywhere</small></div>
</div>

<script>
const gameArea=document.getElementById("gameArea");
const player=document.getElementById("player");
const scoreBoard=document.getElementById("scoreBoard");
const highScoreBoard=document.getElementById("highScoreBoard");
const startScreen=document.getElementById("startScreen");

let obstacles=[],score=0,highScore=localStorage.getItem("dodgeHighScore")||0;
let playing=false,speed=2,playerX=175;

highScoreBoard.innerText="High Score: "+highScore;

// Start Game
startScreen.onclick=startGame;
function startGame(){
    startScreen.style.display="none";
    obstacles.forEach(o=>gameArea.removeChild(o.el)); obstacles=[];
    score=0; speed=2; playerX=175; updateScore();
    player.style.left=playerX+"px";
    playing=true;
    spawnObstacle();
    requestAnimationFrame(gameLoop);
}

// Player Movement (Mouse / Touch)
gameArea.onmousemove=movePlayer;
gameArea.ontouchmove=(e)=>{
    let rect=gameArea.getBoundingClientRect();
    playerX=e.touches[0].clientX-rect.left-25;
    playerX=Math.max(0,Math.min(gameArea.clientWidth-50,playerX));
    player.style.left=playerX+"px";
};

function movePlayer(e){
    let rect=gameArea.getBoundingClientRect();
    playerX=e.clientX-rect.left-25;
    playerX=Math.max(0,Math.min(gameArea.clientWidth-50,playerX));
    player.style.left=playerX+"px";
}

// Spawn Obstacles
function spawnObstacle(){
    if(!playing) return;
    let el=document.createElement("div");
    el.classList.add("obstacle");
    let x=Math.random()*(gameArea.clientWidth-50);
    el.style.left=x+"px";
    el.style.top="-50px";
    gameArea.appendChild(el);
    obstacles.push({el,x,y:-50});
    setTimeout(spawnObstacle, Math.max(500,1500-speed*50));
}

// Game Loop
function gameLoop(){
    if(!playing) return;
    obstacles.forEach((o,index)=>{
        o.y+=speed;
        o.el.style.top=o.y+"px";
        // Collision
        if(o.y+50>=550 && o.x<playerX+50 && o.x+50>playerX){
            endGame();
        }
        // Remove offscreen
        if(o.y>600){gameArea.removeChild(o.el); obstacles.splice(index,1); score++; updateScore(); speed+=0.02;}
    });
    requestAnimationFrame(gameLoop);
}

// Update Score
function updateScore(){
    scoreBoard.innerText="Score: "+score;
    if(score>highScore){highScore=score; localStorage.setItem("dodgeHighScore",highScore); highScoreBoard.innerText="High Score: "+highScore;}
}

// End Game
function endGame(){
    playing=false;
    alert("Game Over!\nScore: "+score);
    startScreen.style.display="flex";
    startScreen.innerHTML="▶ Restart Game<br><small>Click / Touch Anywhere</small>";
}

</script>
