<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Squishy Blob</title>
<style>
body{
    margin:0;
    overflow:hidden;
    background:#222;
}
canvas{
    display:block;
}
</style>
</head>
<body>

<canvas id="game"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

function resize(){
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
}
resize();
window.onresize = resize;

const blob = {
    x: canvas.width/2,
    y: 100,
    vx: 2,
    vy: 0,

    radius: 40,

    stretchX: 1,
    stretchY: 1,

    targetX:1,
    targetY:1
};

const gravity = 0.5;
const bounce = 0.75;

canvas.addEventListener("click", e=>{
    blob.vx += (Math.random()-0.5)*12;
    blob.vy = -15;
});

function update(){

    blob.vy += gravity;

    blob.x += blob.vx;
    blob.y += blob.vy;

    // walls
    if(blob.x-blob.radius<0){
        blob.x=blob.radius;
        blob.vx*=-bounce;
    }

    if(blob.x+blob.radius>canvas.width){
        blob.x=canvas.width-blob.radius;
        blob.vx*=-bounce;
    }

    // floor
    if(blob.y+blob.radius>canvas.height){

        blob.y=canvas.height-blob.radius;

        blob.vy*=-bounce;

        // squash
        blob.targetX=1.25;
        blob.targetY=0.75;
    }

    // ceiling
    if(blob.y-blob.radius<0){
        blob.y=blob.radius;
        blob.vy*=-bounce;
    }

    // stretch while moving
    if(Math.abs(blob.vy)>2){
        blob.targetX=0.85;
        blob.targetY=1.15;
    }else{
        blob.targetX=1;
        blob.targetY=1;
    }

    // smooth spring back
    blob.stretchX += (blob.targetX-blob.stretchX)*0.15;
    blob.stretchY += (blob.targetY-blob.stretchY)*0.15;

    // slow down
    blob.vx*=0.999;
}

function draw(){

    ctx.clearRect(0,0,canvas.width,canvas.height);

    // floor
    ctx.fillStyle="#555";
    ctx.fillRect(0,canvas.height-8,canvas.width,8);

    ctx.save();

    ctx.translate(blob.x,blob.y);
    ctx.scale(blob.stretchX,blob.stretchY);

    // blob
    ctx.fillStyle="#55ff88";
    ctx.beginPath();
    ctx.arc(0,0,blob.radius,0,Math.PI*2);
    ctx.fill();

    // eyes
    ctx.fillStyle="black";
    ctx.beginPath();
    ctx.arc(-12,-8,4,0,Math.PI*2);
    ctx.arc(12,-8,4,0,Math.PI*2);
    ctx.fill();

    // smile
    ctx.beginPath();
    ctx.arc(0,5,12,0,Math.PI);
    ctx.stroke();

    ctx.restore();

    ctx.fillStyle="white";
    ctx.font="20px Arial";
    ctx.fillText("Click to launch the blob!",20,30);

    update();
    requestAnimationFrame(draw);
}

draw();
</script>

</body>
</html>
