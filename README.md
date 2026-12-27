<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Thủ Thành</title>
<style>
html,body{margin:0;height:100%;background:#1d2b1f;overflow:hidden}
canvas{position:fixed;touch-action:none;user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent}
</style>
</head>
<body>
<canvas id="c"></canvas>
<!-- Chơi: tải index.html, mở bằng Chrome, xoay ngang điện thoại.
Chạm ô đất để xây, chạm tháp để nâng cấp hoặc bán.
Trại lính: bấm "Tập kết" rồi chạm vào đường.
Bàn phím: Space tạm dừng, S gọi đợt, 1-6, 8 tốc độ. -->
<script>
'use strict';
let OX=0,OY=0;const W=1460,H=600,TAU=Math.PI*2,cv=document.getElementById('c'),g=cv.getContext('2d');
const ABOUT={archer:'Trúng quái bay',mage:'Xuyên giáp',barracks:'3 lính chặn',artillery:'Nổ lan',sniper:'Bắn toàn map'};
/* ===== DỮ LIỆU CÂN BẰNG ===== */
const MAP={path:[[-20,130],[220,130],[220,360],[450,360],[450,160],[700,160],[700,380],[880,380],[880,220],[1090,220],[1090,380],[1240,380],[1240,240],[1370,240],[1370,380],[1490,380]],
pads:[[140,200],[140,310],[300,210],[300,290],[370,430],[380,230],[530,245],[620,90],[620,285],[780,290],[850,450],[70,210],[300,120],[530,90],[540,330],[620,360],[790,200],[985,300],[985,390],[1150,280],[1150,450],[1165,190],[1300,450],[1300,320],[1310,175],[1430,260],[1430,450],[290,430]]};
// lv: [sát thương, tầm, giây/phát]; lính: [sát thương, tầm tập kết, máu]
const TOWER_DEFS={
archer:{name:'Cung thủ',cost:70,color:'#4f8f3a',icon:'🏹',type:'phys',lv:[[9,125,.6],[15,140,.5],[23,160,.42]],skill:'Cấp 3: bắn 2 mục tiêu'},
mage:{name:'Pháp sư',cost:100,color:'#7a4bc2',icon:'🔮',type:'magic',lv:[[26,115,1.5],[46,128,1.4],[74,142,1.25]],skill:'Cấp 3: làm chậm'},
barracks:{name:'Trại lính',cost:90,color:'#3c6fb0',icon:'🛡',type:'phys',lv:[[5,110,70],[9,120,115],[15,135,180]],skill:'3 lính, cấp 3 hồi máu nhanh'},
artillery:{name:'Pháo',cost:125,color:'#8a5a32',icon:'💣',type:'phys',lv:[[24,120,2.4],[44,130,2.2],[72,145,2]],skill:'Nổ lan, làm chậm; không bắn quái bay'}};
// hp, tốc độ, giáp, kháng phép, vàng, sát thương cận chiến, mạng mất, cỡ
const E=(name,hp,spd,armor,mr,gold,atk,lives,r,color,icon,x={})=>({name,hp,spd,armor,mr,gold,atk,lives,r,color,icon,...x});
const ENEMY_DEFS={
goblin:E('Goblin',42,62,0,0,6,4,1,10,'#8fce4a','g'),
orc:E('Orc',130,36,.1,0,11,11,1,14,'#4d7c32','O'),
armored:E('Giáp sắt',120,34,.65,0,14,10,1,13,'#9aa6ad','▣'),
shaman:E('Pháp sư quái',105,40,0,.6,15,7,1,12,'#2fa89a','+',{heal:9}),
runner:E('Chạy nhanh',55,105,0,0,8,4,1,9,'#e8a23a','»'),
flyer:E('Bay',75,55,0,0,10,0,1,11,'#c76bb5','^',{fly:true}),
tank:E('Khổng lồ',520,24,.3,.1,32,22,3,19,'#6b4a3a','T'),
boss:E('Chúa quỷ',1500,22,.35,.3,200,40,20,27,'#b52f2f','♛',{boss:true})};
// mỗi đợt: [loại, số lượng, giãn cách giây]
const WAVES=[[['goblin',8,.9]],[['goblin',10,.7],['orc',2,2]],[['orc',7,1.4],['runner',5,.6]],[['armored',5,1.5],['goblin',10,.5]],
[['flyer',7,1],['orc',6,1.2]],[['shaman',4,2],['orc',9,1]],[['runner',18,.4],['armored',5,1.4]],[['tank',3,3],['goblin',15,.5]],
[['flyer',14,.7],['shaman',4,1.5]],[['armored',12,.9],['tank',3,2.5]],[['runner',20,.35],['flyer',10,.6],['tank',5,2]],[['orc',10,.8],['shaman',5,1.5],['armored',8,1]]];
function waveList(n){const m=Math.min(3,1+Math.floor((n-1)/WAVES.length)*.25),l=WAVES[(n-1)%WAVES.length].map(([k,c,gap])=>[k,Math.round(c*m),gap]);if(n%10===0){if(n>=60)l.push(['king',1,6],['boss2',n>=80?3:2,4]);else{l.push(['boss',1,6]);if(n>=30)l.push(['boss2',1,1])}};return l}
TOWER_DEFS.sniper={name:'Xạ thủ',cost:400,up:l=>500+l*100,color:'#2b4a52',icon:'🎯',type:'phys',lv:Array.from({length:11},(_,i)=>[150+i*60,2000,5-i*.25]),skill:'Toàn bản đồ; cấp 4+ xuyên thấu'};
ENEMY_DEFS.boss2={...ENEMY_DEFS.boss,hp:1150};
ENEMY_DEFS.king={...ENEMY_DEFS.boss,name:'Vua Chúa Quỷ',hp:1500,r:34,icon:'👑'};
const bossAlive=()=>G.enemies.some(e=>e.boss)||G.queue.some(q=>q.k.startsWith('boss')||q.k==='king');
const DIFFS=[{name:'Dễ',waves:20,hp:.75},{name:'Trung bình',waves:60,hp:1.2},{name:'Khó',waves:100,hp:1.5},{name:'Siêu khó',waves:150,hp:2},{name:'Ác mộng',waves:230,hp:3.5},{name:'Vô hạn',waves:Infinity,hp:1}];
/* ===== ĐƯỜNG ĐI ===== */
{const r=[];MAP.path.slice(1).forEach((b,i)=>{const a=MAP.path[i],n=Math.ceil(Math.hypot(b[0]-a[0],b[1]-a[1])/8);for(let j=0;j<n;j++)r.push([a[0]+(b[0]-a[0])*j/n,a[1]+(b[1]-a[1])*j/n])});r.push(MAP.path.at(-1));
MAP.path=r.map((p,i)=>{const k=Math.min(7,i,r.length-1-i),q=r.slice(i-k,i+k+1),x=q.reduce((v,c)=>v+c[0],0)/q.length,y=q.reduce((v,c)=>v+c[1],0)/q.length;return[x+Math.sin(y/50)*14,y+Math.sin(x/50)*14]})}
const SEG=[];let LEN=0;
for(let i=1;i<MAP.path.length;i++){const a=MAP.path[i-1],b=MAP.path[i],l=Math.hypot(b[0]-a[0],b[1]-a[1]);SEG.push({a,b,l,s:LEN});LEN+=l}
const at=s=>{const q=SEG.find(q=>s<=q.s+q.l)||SEG[SEG.length-1],t=Math.max(0,(s-q.s)/q.l);return{x:q.a[0]+(q.b[0]-q.a[0])*t,y:q.a[1]+(q.b[1]-q.a[1])*t}};
const dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y);
const nearPath=p=>{let best,d=1e9;for(let s=20;s<LEN-20;s+=6){const q=at(s),k=dist(p,q);if(k<d){d=k;best=q}}return best};
for(const p of MAP.pads)for(let i=0;i<40;i++){const q=nearPath({x:p[0],y:p[1]}),d=Math.hypot(p[0]-q.x,p[1]-q.y);if(d>=54)break;p[0]+=(p[0]-q.x)/(d||1)*3;p[1]+=(p[1]-q.y)/(d||1)*3}
/* ===== ÂM THANH ===== */
let ac,lastSnd=0;const beep=(f,t=.06,v=.03,type='triangle')=>{if(!ac)return;const n0=ac.currentTime;if(v<.03&&n0-lastSnd<.05)return;lastSnd=n0;const o=ac.createOscillator(),n=ac.createGain();o.type=type;o.frequency.setValueAtTime(f,n0);o.frequency.exponentialRampToValueAtTime(f*.5,n0+t);n.gain.setValueAtTime(v,n0);n.gain.exponentialRampToValueAtTime(.001,n0+t);o.connect(n);n.connect(ac.destination);o.start();o.stop(n0+t)};
const burst=(x,y,c,n=4)=>{for(let i=0;i<n&&G.fx.length<200;i++){const a=Math.random()*TAU,v=40+Math.random()*90;G.fx.push({x,y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,r:2+Math.random()*2,t:.35,c})}};
const towerCrit=lv=>Math.min(.4,.1+lv*.1);
const crit=(e,d,ch,mul=4/3)=>{if(Math.random()>=ch)return d;G.fx.push({x:e.x,y:e.y-34,r:0,t:.7,c:'#ff5a3a',txt:'Chí mạng '+Math.round(d*mul)+'!'});return Math.round(d*mul)};
/* ===== QUÁI ===== */
class Enemy{
 constructor(k,wave,s=0){Object.assign(this,ENEMY_DEFS[k]);const w=wave-1;this.hp*=(G.diff?(G.diff.waves>1e9?1+w*.01:G.diff.hp):1)*(1+w*.1)*1.04**Math.min(w,30)*(1+Math.max(0,w-30)*.01)*(this.boss?Math.min(5,1+Math.max(0,wave/10-1)*.3):1);this.max=this.hp;const lv=Math.max(0,wave/10-1);this.def=this.boss?(k==='king'?Math.min(.6,.2+lv*.05):Math.min(.4,.2+lv*.025)):Math.min(.18,w*.003);if(this.boss)this.armor=this.mr=0;
 if(k==='king'){const n=[80,100,130,160,200].filter(x=>wave>=x).length;this.hp*=[1.5,2,2.5,3,3.5,4][n];this.max=this.hp;this.def+=n*.01}this.atk*=(1+w*.05)*(k==='king'&&wave>=80?5:1);this.gold=Math.round(this.boss?200*(1+Math.max(0,wave/10-1)*.5):this.gold*1.5*(1+w*.08));this.s=s;this.slow=0;this.deep=0;this.cd=1;this.skill=6;this.block=null;Object.assign(this,at(s))}
 hit(d,type){if(this.hp<=0)return;this.hp-=d*(1-(type==='true'?0:1-(1-(type==='magic'?this.mr:this.armor))*(1-this.def)));burst(this.x,this.y-(this.fly?26:0),type==='magic'?'#d79bff':'#fff2c0',3);beep(type==='magic'?520:240,.04,.012,'square');if(this.hp<=0){G.gold+=this.gold;G.kills++;burst(this.x,this.y,this.color,this.boss?40:10);beep(this.boss?60:180,this.boss?.8:.12,this.boss?.12:.025,'sawtooth');if(this.boss)G.shake=.8;G.fx.push({x:this.x,y:this.y-24,r:0,t:.9,c:'#ffd34a',txt:'+'+this.gold});G.fx.push({x:this.x,y:this.y,r:14,t:.3,c:'#ffe27a'})}}
 update(dt){
  if(this.burn>0){this.burn-=dt;if((this.bt+=dt)>=1){this.bt-=1;this.hit(200,'true');burst(this.x,this.y,'#ff8a2a',3)}if(this.hp<=0)return}
  this.slow-=dt;this.deep-=dt;
  if(this.heal)for(const o of G.enemies)if(o!==this&&dist(o,this)<70)o.hp=Math.min(o.max,o.hp+this.heal*dt);
  if(this.boss&&(this.skill-=dt)<=0){this.skill=8;for(const u of G.soldiers())if(dist(u,this)<130)u.stun=2;
   for(let i=0;i<3;i++)G.enemies.push(new Enemy('goblin',G.wave,Math.max(0,this.s-20-i*16)));G.fx.push({x:this.x,y:this.y,r:130,t:.6,c:'#ff5540'});beep(70,.5,.1)}
  const b=this.block;
  if(b&&(b.hp<=0||b.target!==this))this.block=null;
  const w=G.walls.find(w=>w.hp>0&&w.s>=this.s&&w.s-this.s<this.r+14);
  if(this.block){if(dist(this,b)<this.r+16&&(this.cd-=dt)<=0){this.cd=1;b.hp-=this.atk;
    if(this.name==='Vua Chúa Quỷ'){for(const u of G.soldiers().filter(u=>u!==G.hero&&dist(u,this)<90).slice(0,4))u.hp=0;G.fx.push({x:this.x,y:this.y,r:90,t:.3,c:'#ff3a2a'});G.shake=.3;beep(60,.3,.09,'sawtooth')}}return}
  if(w){if((this.cd-=dt)<=0){this.cd=1;w.hp-=this.atk||6;burst(w.x,w.y,'#c9c2b4',5);beep(90,.08,.025,'square')}return}
  this.s+=this.spd*(this.deep>0?.4:this.slow>0?.55:1)*dt;Object.assign(this,at(this.s));
  if(this.s>=LEN){this.hp=0;G.lives=Math.max(0,G.lives-this.lives);beep(120,.2,.08)}
 }
}
/* ===== LÍNH ===== */
class Soldier{
 constructor(t,i){this.t=t;this.i=i;this.x=t.x;this.y=t.y;this.hp=t.stat[2];this.stun=0;this.cd=0;this.dead=0;this.target=null}
 update(dt){
  const t=this.t,max=t.stat[2];
  if(this.hp<=0){this.target=null;if((this.dead+=dt)>8){this.dead=0;this.hp=max;this.x=t.x;this.y=t.y}return}
  if((this.stun-=dt)>0)return;
  let e=this.target;
  if(!e||e.hp<=0||e.block!==this||dist(e,t.rally)>75){const near=G.enemies.filter(e=>!e.fly&&e.hp>0&&dist(e,t.rally)<55);e=this.target=near.find(e=>!e.block)||near[0]||null}
  if(this.prefer)e=this.target=this.prefer;
  if(e&&!e.block&&dist(this,e)<e.r+40)e.block=this;
  const a=this.i*TAU/4,p=e?{x:e.x+Math.cos(a)*(e.r+6),y:e.y+Math.sin(a)*(e.r+6)}:{x:t.rally.x+Math.cos(a)*15,y:t.rally.y+Math.sin(a)*15};
  const d=dist(this,p),m=Math.min(d,(this.speed||90)*dt);
  if(d>1){this.x+=(p.x-this.x)/d*m;this.y+=(p.y-this.y)/d*m}
  if(e){if(dist(this,e)<e.r+14&&(this.cd-=dt)<=0){this.cd=.8;const many=t.multi&&Math.random()<t.multi,l=many?[e,...G.enemies.filter(o=>o!==e&&!o.fly&&o.hp>0&&dist(o,this)<70)].slice(0,5):[e];for(const o of l)o.hit(crit(o,t.stat[0],t.crit?.25:t.def?towerCrit(t.level):.05,t.def?2:4/3),'phys');if(many)G.fx.push({x:this.x,y:this.y,r:60,t:.25,c:'#9fd0ff'})}}
  else this.hp=Math.min(max,this.hp+max*(t.level===2?.2:.1)*dt);
 }
}
/* ===== ANH HÙNG ===== */
class Hero extends Soldier{
 constructor(){const p=at(LEN-160);super({x:p.x,y:p.y,rally:p,level:0,crit:true,stat:[45,0,600]},0);this.lv=1;this.skill=8;this.speed=140;this.hold=0;this.call=0}
 update(dt){
  const lv=Math.min(10,1+Math.floor(G.kills/25));
  if(lv>this.lv){this.lv=lv;this.t.stat=[Math.round(45+(lv-1)*255/9),0,600+(lv-1)*150];if(this.hp>0)this.hp=this.t.stat[2]}
  if(this.hp>0){
   if(this.hold>0){this.prefer=null;if(dist(this,this.t.rally)<24)this.hold-=dt}
   else{const l=G.enemies.filter(e=>!e.fly&&e.hp>0&&e.x>0);let f=l.find(e=>e.boss)||(l.includes(this.prefer)&&this.prefer);if(!f)f=l.sort((a,b)=>dist(a,this)-dist(b,this))[0];this.prefer=f||null;if(f)this.t.rally={x:f.x,y:f.y}}
  }else this.prefer=null;
  super.update(dt);
  if(this.hp>0&&this.stun<=0&&(this.call-=dt)<=0&&G.enemies.length){this.call=5;const t={x:this.x,y:this.y,rally:{x:this.x,y:this.y},level:0,crit:true,stat:[Math.round(150+(this.lv-1)*250/9),0,Math.round(500+(this.lv-1)*500/9)],life:10+(this.lv-1)*10/9};t.units=[0,1].map(i=>new Soldier(t,i));G.squads.push(t);burst(this.x,this.y,'#7fe0ff',8)}
  if(this.hp<=0||this.stun>0||(this.skill-=dt)>0)return;
  const l=G.enemies.filter(e=>!e.fly&&e.hp>0&&dist(e,this)<80);if(!l.length)return;
  this.skill=8;for(const e of l)e.hit(this.t.stat[0]*3,'true');G.fx.push({x:this.x,y:this.y,r:80,t:.4,c:'#7fe0ff'});beep(600,.15,.05)
 }
}
/* ===== THÁP ===== */
class Tower{
 constructor(k,p){this.kind=k;this.def=TOWER_DEFS[k];this.x=p[0];this.y=p[1];this.level=0;this.spent=this.def.cost;this.cd=0}
 get stat(){return this.def.lv[this.level]}
 get range(){return this.stat[1]}
 get upCost(){return this.def.up?.(this.level)||Math.round(this.def.cost*[.9,1.4][this.level])}
 upgrade(){this.spent+=this.upCost;this.level++}
 update(){}
}
class Shooter extends Tower{
 update(dt){
  if((this.cd-=dt)>0)return;
  const list=G.enemies.filter(e=>e.hp>0&&dist(e,this)<=this.range&&!(this.kind==='artillery'&&e.fly)).sort((a,b)=>b.s-a.s);
  if(!list.length)return;
  this.cd=this.stat[2];
  const n=this.kind==='archer'&&this.level===2?2:1;
  for(const e of list.slice(0,n))G.shots.push(new Projectile(this,e));
  beep({archer:700,mage:450,artillery:100,sniper:220}[this.kind],.04,.02);
 }
}
class Archer extends Shooter{} class Mage extends Shooter{} class Artillery extends Shooter{}
class Sniper extends Shooter{}
class Barracks extends Tower{
 constructor(k,p){super(k,p);this.rally=nearPath(this);this.units=[0,1,2].map(i=>new Soldier(this,i))}
 upgrade(){super.upgrade();for(const u of this.units)if(u.hp>0)u.hp=this.stat[2]}
 update(dt){for(const u of this.units)u.update(dt)}
}
const CLASSES={archer:Archer,mage:Mage,barracks:Barracks,artillery:Artillery,sniper:Sniper};
/* ===== ĐẠN ===== */
class Projectile{
 constructor(t,e){this.t=t;this.e=e;this.x=t.x;this.y=t.y-20;this.px=this.x;this.py=this.y;this.tx=e.x;this.ty=e.y;this.dmg=t.stat[0];this.lv=t.level;this.done=false}
 update(dt){
  const shell=this.t.kind==='artillery';
  if(!shell&&this.e.hp>0){this.tx=this.e.x;this.ty=this.e.y}
  const dx=this.tx-this.x,dy=this.ty-this.y,d=Math.hypot(dx,dy),m=(shell?260:this.t.kind==='sniper'?1400:430)*dt;
  this.px=this.x;this.py=this.y;
  if(d>m){this.x+=dx/d*m;this.y+=dy/d*m;return}
  this.done=true;
  if(shell){for(const e of G.enemies)if(!e.fly&&Math.hypot(e.x-this.tx,e.y-this.ty)<48+this.lv*8){e.hit(crit(e,this.dmg,towerCrit(this.lv),2),'phys');e.slow=.8}G.fx.push({x:this.tx,y:this.ty,r:48+this.lv*8,t:.35,c:'#ff9d2e'})}
  else{this.e.hit(crit(this.e,this.dmg,towerCrit(this.lv),2),this.t.def.type);
   if(this.t.kind==='sniper'&&this.lv>=3){const ox=this.t.x,oy=this.t.y-20,l=Math.hypot(this.tx-ox,this.ty-oy)||1,ux=(this.tx-ox)/l,uy=(this.ty-oy)/l;
    for(const o of G.enemies)if(o!==this.e&&o.hp>0&&(o.x-ox)*ux+(o.y-oy)*uy>0&&Math.abs((o.x-ox)*uy-(o.y-oy)*ux)<o.r+10)o.hit(crit(o,this.dmg,towerCrit(this.lv),2),'phys');
    G.fx.push({x:ox,y:oy,r:0,t:.2,c:'#ff8a5a',beam:[ox+ux*1400,oy+uy*1400]})}if(this.t.kind==='mage'&&this.lv===2)this.e.slow=1}
 }
}
/* ===== BẪY GAI & MƯA TÊN ===== */
const TRAP={cost:60,max:7,dmg:10,maxLv:5,goldCost:30000,goldLv:6,up:l=>2000+l*3600};
class Trap{
 constructor(p){this.x=p.x;this.y=p.y;this.level=0;this.cd=0;this.spent=TRAP.cost;this.gold=false;this.gl=0}
 get chance(){return this.gold?.5:towerCrit(this.level)}
 get every(){return 1-this.level*.1}
 get dmg(){return (TRAP.dmg+this.level*10)*(this.gold?2:1)+this.gl*40}
 update(dt){if((this.cd-=dt)>0)return;const l=G.enemies.filter(e=>!e.fly&&e.hp>0&&dist(e,this)<28);if(!l.length)return;this.cd=this.every;for(const e of l){e.slow=1.1;if(this.gold)e.deep=1.1;e.hit(crit(e,this.dmg,this.chance,2),'true')}}
}
const FR={update:15000,up:l=>3000*l,max:10,auto:500};
const rainDmg=()=>G.rain.fl?G.rain.fl*1000:90+G.rain.lv*45,rainCd=()=>G.rain.fl?10+(G.rain.fl-1)*10/9:30-G.rain.lv*3;
function autoRain(){if(G.rain.auto!==2||G.rain.cd>0)return;const t=G.enemies.filter(e=>(e.boss||e.fly)&&e.hp>0&&e.s>LEN-380).sort((a,b)=>b.s-a.s)[0];if(t)castRain(t)}
function castRain(p){G.rain.cd=rainCd();G.shake=.35;burst(p.x,p.y,'#ffb02e',30);for(const e of G.enemies)if(dist(e,p)<90)e.hit(rainDmg(),'true');G.fx.push({x:p.x,y:p.y,r:90,t:.7,c:G.rain.fl?'#ff6a1a':'#fff2a0',rain:G.rain.fl?'#ffd34a':'#4a2a10'});beep(900,.3,.05)}
const CALL={n:4,hp:200,dmg:200,life:30,cd:30};
function summon(p){const t={x:p.x,y:p.y,rally:p,level:0,multi:.1+G.callLv*.05,stat:[CALL.dmg,0,CALL.hp],life:CALL.life};t.units=[0,1,2,3].map(i=>new Soldier(t,i));G.squads.push(t);G.callCd=CALL.cd;beep(400,.2,.06)}
const WALL={cost:200,max:3,maxLv:5};
const pathS=p=>{let b=0,d=1e9;for(let v=0;v<LEN;v+=4){const k=dist(p,at(v));if(k<d){d=k;b=v}}return b};
class Wall{
 constructor(q){this.x=q.x;this.y=q.y;this.s=pathS(q);this.level=0;this.max=this.hp=500;this.spent=WALL.cost;this.money=0;this.life=0;this.gold=false;this.gl=0;this.fix=0}
 get heal(){return Math.round(20+this.gl*5/6)}
 get every(){return 10-this.gl*5/6}
 get income(){return 5+this.level*5}
 upgrade(c){this.spent+=c;this.level++;this.max+=300;this.hp=this.max}
 update(dt){if(this.gold&&(this.fix+=dt)>=this.every){this.fix=0;if(this.hp<this.max){this.hp=Math.min(this.max,this.hp+this.heal);G.fx.push({x:this.x,y:this.y-40,r:0,t:.9,c:'#6f6',txt:'+'+this.heal+' máu'})}}if(!G.wave)return;if((this.money+=dt)>=10){this.money-=10;G.gold+=this.income;G.fx.push({x:this.x,y:this.y-30,r:0,t:.9,c:'#ffd34a',txt:'+'+this.income})}
  if((this.life+=dt)>=60){this.life-=60;if(G.lives<20){const n=Math.min(this.level+1,20-G.lives);G.lives+=n;G.fx.push({x:this.x,y:this.y-30,r:0,t:.9,c:'#ff8272',txt:'+'+n+' ❤'});beep(660,.3,.05)}}}
}
/* ===== NGƯỜI CÂU CÁ ===== */
const PAD_MAX=10;
const FIRE={cost:2000,max:2,maxLv:7,up:l=>5000*l,purple:60000};
class Fire{
 constructor(q){this.x=q.x;this.y=q.y;this.level=1;this.cd=0;this.spent=FIRE.cost;this.purple=false}
 get dmg(){return (1000+(this.level-1)*500)*(this.purple?2:1)}
 update(dt){if((this.cd-=dt)>0)return;const l=G.enemies.filter(e=>e.hp>0&&dist(e,this)<34);if(!l.length)return;this.cd=1;for(const e of l){if(!(e.burn>0))e.bt=0;e.burn=40;e.hit(this.dmg,'magic');burst(e.x,e.y,this.purple?'#c070ff':'#ff8a2a',6)}beep(150,.15,.03,'sawtooth')}
}
const FISH={cost:100,up:lv=>100+120*(lv+1),maxLv:5};
const curve=(x0,y0,x1,y1,x2,y2,x3,y3)=>Array.from({length:61},(_,i)=>{const t=i/60,u=1-t,f=(p,q,r,v)=>u*u*u*p+3*u*u*t*q+3*u*t*t*r+t*t*t*v;return{x:f(x0,x1,x2,x3),y:f(y0,y1,y2,y3)}});
const RIVER=[...curve(745,30,760,140,950,90,1480,120),...curve(540,570,600,430,540,450,640,480),...curve(640,480,760,520,930,520,990,490),...curve(990,490,1050,460,1130,520,1220,500),...curve(1220,500,1270,490,1340,540,1480,500)];
const riverAt=p=>p.x<1440&&p.y>75&&p.y<535&&RIVER.some(q=>dist(p,q)<30)?{x:p.x,y:p.y}:null;
class Fisher{
 constructor(q){this.x=q.x;this.y=q.y;this.level=0;this.spent=FISH.cost;this.t=0}
 get income(){return 100+this.level*160+(this.gl||0)*200}
 update(dt){if(G.wave&&(this.t+=dt)>=10){this.t-=10;G.gold+=this.income;G.fx.push({x:this.x,y:this.y-26,r:0,t:.9,c:'#ffd34a',txt:'+'+this.income})}}
}
/* ===== ĐỢT QUÁI ===== */
const Waves={
 start(){
  if(!G.diff||G.over||G.wave>=G.diff.waves||G.queue.length||bossAlive())return;
  if(G.timer>0)G.gold+=Math.ceil(G.timer)*4;
  for(let j=G.auto===5?5:1;j>0&&G.wave<G.diff.waves;j--){let t=0;const w=++G.wave;for(const [k,n,gap] of waveList(w))for(let i=0;i<n;i++){G.queue.push({k,t,w});t+=gap}}
  G.queue.sort((a,b)=>a.t-b.t);G.clock=0;G.timer=0;beep(260,.25,.06);
 },
 update(dt){
  if(G.queue.length){G.clock+=dt;while(G.queue.length&&G.queue[0].t<=G.clock){const q=G.queue.shift();G.enemies.push(new Enemy(q.k,q.w))}if(!G.queue.length&&G.wave<G.diff.waves)G.timer=20}
  else if(G.timer>0&&!bossAlive()){G.timer-=dt;if(G.timer<=0){G.timer=0;Waves.start()}}
 }
};
/* ===== TRẠNG THÁI ===== */
let G,buttons=[];
function reset(){G={gold:280,lives:20,wave:0,timer:0,clock:0,queue:[],enemies:[],towers:[],shots:[],fx:[],sel:null,rally:false,mode:null,traps:[],ag:{},agMenu:false,t:0,rain_t:0,dry:60+Math.random()*120,log:false,fires:[],callLv:0,auto:0,confirm:false,info:null,fishers:[],diff:null,walls:[],shake:0,kills:0,hero:null,pads:MAP.pads.map(p=>[...p]),padCost:200,squads:[],callCd:0,rain:{lv:0,cd:0,fl:0,auto:0},paused:false,speed:1,over:null,
 soldiers(){return [...this.towers,...this.squads].flatMap(t=>t.units||[]).concat(this.hero||[]).filter(u=>u.hp>0)}}}
{const r=reset;reset=()=>{r();G.hero=new Hero()}}
function update(dt){
 G.hero.update(dt);
 G.callCd=Math.max(0,G.callCd-dt);for(const q of G.squads){q.life-=dt;for(const u of q.units){if(q.life<=0)u.hp=0;if(u.hp>0)u.update(dt)}}G.squads=G.squads.filter(q=>q.units.some(u=>u.hp>0));
 autoUp();autoRain();Waves.update(dt);if(G.auto&&G.timer>0&&!bossAlive())Waves.start();G.rain.cd=Math.max(0,G.rain.cd-dt);fo
