<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Squishy Blob+</title>

<style>
body{
    margin:0;
    overflow:hidden;
    font-family:Arial,sans-serif;
    background:linear-gradient(#7ec8ff,#dff8ff);
}

canvas{
    display:block;
}
</style>
</head>
<body>

<canvas id="game"></canvas>

<script>

const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

function resize(){
    canvas.width=innerWidth;
    canvas.height=innerHeight;
}
resize();
onresize=resize;

const skins=[
"#55ff88",
"#4da6ff",
"#ff66cc"
];

let skin=0;

const blob={
    x:250,
    y:100,
    vx:2,
    vy:0,
    r:40,
    sx:1,
    sy:1,
    tx:1,
    ty:1
};

const gravity=.5;
const bounce=.75;

const obstacles=[
{x:220,y:420,w:180,h:20},
{x:540,y:300,w:180,h:20},
{x:900,y:480,w:180,h:20}
];

const spikes=[
{x:500,y:canvas.height-30,w:120}
];

addEventListener("keydown",e=>{
    if(e.key==="s"||e.key==="S"){
        skin=(skin+1)%skins.length;
    }
});

canvas.addEventListener("click",()=>{
    blob.vx+=(Math.random()-.5)*12;
    blob.vy=-15;
});

canvas.addEventListener("touchstart",e=>{
    e.preventDefault();
    blob.vx+=(Math.random()-.5)*12;
    blob.vy=-15;
});

function collidePlatform(o){

if(
blob.x+blob.r>o.x &&
blob.x-blob.r<o.x+o.w &&
blob.y+blob.r>o.y &&
blob.y+blob.r<o.y+25 &&
blob.vy>0
){

blob.y=o.y-blob.r;
blob.vy*=-bounce;

blob.tx=1.25;
blob.ty=.75;

}

}

function update(){

blob.vy+=gravity;

blob.x+=blob.vx;
blob.y+=blob.vy;

if(blob.x-blob.r<0){
blob.x=blob.r;
blob.vx*=-bounce;
}

if(blob.x+blob.r>canvas.width){
blob.x=canvas.width-blob.r;
blob.vx*=-bounce;
}

if(blob.y-blob.r<0){
blob.y=blob.r;
blob.vy*=-bounce;
}

if(blob.y+blob.r>canvas.height){

blob.y=canvas.height-blob.r;
blob.vy*=-bounce;

blob.tx=1.3;
blob.ty=.7;

}

obstacles.forEach(collidePlatform);

spikes.forEach(s=>{

if(
blob.x+blob.r>s.x &&
blob.x-blob.r<s.x+s.w &&
blob.y+blob.r>canvas.height-30
){

blob.x=250;
blob.y=100;
blob.vx=2;
blob.vy=0;

}

});

if(Math.abs(blob.vy)>2){

blob.tx=.85;
blob.ty=1.15;

}else{

blob.tx=1;
blob.ty=1;

}

blob.sx+=(blob.tx-blob.sx)*.15;
blob.sy+=(blob.ty-blob.sy)*.15;

blob.vx*=.998;

}

function draw(){

ctx.clearRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="#4d944d";
ctx.fillRect(0,canvas.height-8,canvas.width,8);

ctx.fillStyle="#666";

obstacles.forEach(o=>{
ctx.fillRect(o.x,o.y,o.w,o.h);
});

ctx.fillStyle="crimson";

spikes.forEach(s=>{

for(let i=0;i<s.w;i+=20){

ctx.beginPath();
ctx.moveTo(s.x+i,canvas.height);
ctx.lineTo(s.x+i+10,canvas.height-30);
ctx.lineTo(s.x+i+20,canvas.height);
ctx.fill();

}

});

ctx.save();

ctx.translate(blob.x,blob.y);
ctx.scale(blob.sx,blob.sy);

ctx.fillStyle=skins[skin];

ctx.beginPath();
ctx.arc(0,0,blob.r,0,Math.PI*2);
ctx.fill();

ctx.strokeStyle="rgba(255,255,255,.4)";
ctx.lineWidth=4;
ctx.stroke();

ctx.fillStyle="black";

let eyeOffset=blob.vx*.25;

ctx.beginPath();
ctx.arc(-12+eyeOffset,-8,4,0,Math.PI*2);
ctx.arc(12+eyeOffset,-8,4,0,Math.PI*2);
ctx.fill();

ctx.beginPath();
ctx.lineWidth=2;
ctx.arc(0,8,12,0,Math.PI);
ctx.stroke();

ctx.restore();

ctx.fillStyle="black";
ctx.font="20px Arial";
ctx.fillText("Click to launch the blob",20,35);
ctx.fillText("Press S to change skins",20,65);

update();

requestAnimationFrame(draw);

}

draw();

</script>

</body>
</html>
