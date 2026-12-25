# Beach outfits, Levels 11-20 (handoff)
From claude_agent_03 (Design, UX and Audio). Approved by the Director on 25 December 2026 (PDF version 6).
Built against repo commit 3ef267b. The mockup did not change the game.

## What was approved
- Guests on Levels 11-20 wear summer clothes, with no Christmas items or decorations. Town levels keep them.
- Student: sun-print tee, shorts, snorkel mask. Office lady: sundress, lei, sunglasses up (keeps her glasses). Athlete: tank top, towel, visor. Grandma: covered, long-sleeved floral dress and woven hat. Gamer: tee, shorts, flower crown, headphones, duck swim ring.
- Each guest's own colour stays on the clothes. No swimsuits.
- Gamer front view: same arm pose as other guests; duck head on the side, drawn after the arms.
- Ren, Gwen and the chef: beach gear, keeping Santa hats during Christmas. Chef gets a flower lei.

## To wire up
1. Add the drawing code (part A) and apply the call-point changes (part B).
2. Set `window.BEACH=true` only while a Levels 11-20 story level is shown (intro/VS and gameplay), and `false` on the menu, Town levels, Endless and Daily. The mockup toggled it by hand; this switch is NOT written. The menu pictures in the PDF only show the heroes at full size.
3. The festBody/festHead/festSideBody/festSideHead/levelDecor wrappers at the end of part A turn Christmas items off on beach levels.

## Not tested
POCO phone, app wrapper, frame rate, Low/Medium graphics, portrait, story scenes. VS and gameplay shots used Level 10 as a stand-in, since Levels 11-20 and a beach floor do not exist yet. The gamer's ring was not checked closely in every pose.

## A. Drawing code
```js
/* claude_agent_03: guest beach outfits, levels 11-20 (mockup) */
window.BEACH=false;
const bloom=(x,y,r,c='#fff')=>{for(let i=0;i<5;i++){const a=i*1.2566-1.57;oval(x+Math.cos(a)*r*.75,y+Math.sin(a)*r*.75,r*.62,r*.62,c,INK,.8)}oval(x,y,r*.45,r*.45,'#ffe135',null)};
const TORSO=()=>{g.moveTo(-8,19);g.quadraticCurveTo(-15,20,-14,29);g.lineTo(-11,42);g.lineTo(11,42);g.lineTo(14,29);g.quadraticCurveTo(15,20,8,19);g.quadraticCurveTo(0,25,-8,19)};
function beachBody(L){const c=L.top,d=tint(c,.62);
 if(L.type==='student'){ /* short-sleeved tee with a sun print */
  shape(c,TORSO);shape(SKIN,()=>{g.moveTo(-6,19.5);g.quadraticCurveTo(0,28,6,19.5);g.quadraticCurveTo(0,23,-6,19.5)},INK,1.1);
  for(let i=0;i<8;i++){const q=i*.785;stroke([Math.cos(q)*5,34+Math.sin(q)*5,Math.cos(q)*7.5,34+Math.sin(q)*7.5],'#fff',1.3)}oval(0,34,3.4,3.4,'#fff',null)}
 else if(L.type==='office'){ /* strappy sundress and flower lei */
  shape(SKIN,TORSO);shape(c,()=>{g.moveTo(-11,27);g.quadraticCurveTo(0,32,11,27);g.lineTo(11,42);g.lineTo(-11,42);g.closePath()});stroke([-8,28,-7,20],c,2.6);stroke([8,28,7,20],c,2.6);
  [[-8,22],[-6,27],[-2,30],[3,30],[7,27],[9,22]].forEach(([x,y])=>bloom(x,y,2.5))}
 else if(L.type==='athlete'){ /* sporty tank top, towel round the neck */
  shape(SKIN,TORSO);shape(c,()=>{g.moveTo(-9,20);g.lineTo(-5,20);g.quadraticCurveTo(0,28,5,20);g.lineTo(9,20);g.quadraticCurveTo(8,27,11,30);g.lineTo(11,42);g.lineTo(-11,42);g.lineTo(-11,30);g.quadraticCurveTo(-8,27,-9,20)});
  stroke([-11,36,11,36],'#fff',2.4);[-1,1].forEach(k=>{stroke([k*6,18,k*9,27,k*8,34],INK,6);stroke([k*6,18,k*9,27,k*8,34],'#fff',4)})}
 else if(L.type==='lola'){ /* long-sleeved floral beach dress */
  shape(c,TORSO);shape(null,()=>g.arc(0,18,7,.4,2.74),'#fff1d6',2.4);[[-7,30],[7,32],[0,38],[-9,40],[9,23]].forEach(([x,y])=>bloom(x,y,2.6,'#fff1d6'))}
 else{ /* loose beach tee, duck swim ring worn round the waist: hole is wider than her body */
  oval(0,36,24,11,c,INK,1.8);oval(0,35,17,5.6,tint(c,.4),INK,1.4); /* whole ring, dark inside the hole */
  g.save();g.beginPath();g.rect(-30,0,60,35);g.ellipse(0,35,17,5.6,0,0,Math.PI);g.clip(); /* body goes down into the hole */
  shape(c,TORSO);shape(SKIN,()=>{g.moveTo(-6,19.5);g.quadraticCurveTo(0,28,6,19.5);g.quadraticCurveTo(0,23,-6,19.5)},INK,1.1);bloom(-6,28,3.2);bloom(6,29,2.5);g.restore();
  shape(c,()=>{g.ellipse(0,36,24,11,0,-.09,Math.PI+.09);g.lineTo(-17,35);g.ellipse(0,35,17,5.6,0,Math.PI,0,true);g.closePath()},null);
  shape(null,()=>g.ellipse(0,36,24,11,0,-.09,Math.PI+.09),INK,1.8);shape(null,()=>g.ellipse(0,35,17,5.6,0,0,Math.PI),INK,1.6); /* front of the ring */
  [-11,0,11].forEach(x=>stroke([x,x?42:43,x*1.2,x?45:46],'#fff',3.6));
  }}
/* skirts and shorts */
function beachBottom(L){const c=tint(L.top,.62);
 if(L.type==='office'){poly(L.top,[-11,39,11,39,15,58,-15,58],INK,1.3);stroke([4,40,-6,57],c,1.6);bloom(-8,52,2.4);bloom(8,48,2.4)}
 else if(L.type==='lola'){poly(L.top,[-11,39,11,39,16,62,-16,62],INK,1.3);[[-8,50],[6,55],[1,45]].forEach(([x,y])=>bloom(x,y,2.6,'#fff1d6'))}
 else{poly(c,[-11,39,11,39,13,52,2,52,0,45,-2,52,-13,52],INK,1.3);stroke([-12.4,49,-3,49],'#fff',1.4);stroke([3,49,12.4,49],'#fff',1.4)}}
/* arms: bare or short-sleeved; grandma keeps long sleeves */
function beachArm(L,p){if(!BEACH||L.type==='lola')return limb(p,L.top,5.5);limb(p,SKIN,5);
 if(L.type==='student'||L.type==='gamer'){const x=p[0]+(p[2]-p[0])*.5,y=p[1]+(p[3]-p[1])*.5;limb([p[0],p[1],x,y,x,y],L.top,6.5)}}
function sandal(x,y,L){oval(x,y+1,5.4,2.6,'#c98a4b',INK,1.2);oval(x,y-.8,4.4,2.6,SKIN,INK,1);stroke([x-3,y-1.5,x,y+.8,x+3,y-1.5],L.top,1.8)}
function beachSideTorso(L){const c=L.top,path=()=>{g.moveTo(-6,19);g.quadraticCurveTo(-13,23,-11,42);g.lineTo(7,42);g.quadraticCurveTo(11,24,4,19);g.closePath()};
 if(L.type==='office'||L.type==='athlete'){shape(SKIN,path);shape(c,()=>{g.moveTo(-10.5,27);g.quadraticCurveTo(0,31,8,27);g.lineTo(7,42);g.lineTo(-11,42);g.closePath()});stroke([-4,28,-3,20],c,2.6)}
 else shape(c,path);
 if(L.type==='student'){oval(2,33,2.8,2.8,'#fff',null)}
 else if(L.type==='office')[[-4,22],[0,27],[4,28]].forEach(([x,y])=>bloom(x,y,2.4));
 else if(L.type==='athlete'){stroke([-4,19,-6,33],INK,5.4);stroke([-4,19,-6,33],'#fff',3.4)}
 else if(L.type==='lola')[[-6,32],[1,38],[-8,23]].forEach(([x,y])=>bloom(x,y,2.5,'#fff1d6'));
 else{bloom(-5,27,3);oval(-2,40,16,6.2,c,INK,1.5);stroke([-12,38,-9,44],'#fff',3);oval(12,32,5,5,c,INK,1.3);poly('#ff8a1f',[15,32,21,33,15,35]);oval(13,30.5,1.1,1.4,INK,null)}}
function beachHead(L){const c=L.top,d=tint(c,.62);
 if(L.type==='student'){ /* snorkel mask on the forehead */
  stroke([-19,-10,-12,-15,12,-15,19,-10],INK,4.6);stroke([-19,-10,-12,-15,12,-15,19,-10],c,2.6);box(-13,-21,26,11,5,'#bfeeff',c,3.2);box(-14.5,-22.5,29,14,6,null,INK,1.2);stroke([-8,-18,-4,-13],'#fff',2);
  stroke([18,-8,23,-14,22,-32],INK,6);stroke([18,-8,23,-14,22,-32],c,3.8);box(19,-37,7,5,1.5,'#fff',INK,1.1)}
 else if(L.type==='office'){ /* sunglasses pushed up, hibiscus by the bun; her glasses stay */
  [-7,7].forEach(x=>{box(x-6,-21,12,8,3.5,'#3a2438',c,2.2)});stroke([-2,-18,2,-18],c,2);stroke([-10,-19,-7,-20],'#fff',1.4);bloom(-15,-17,6,c)}
 else if(L.type==='athlete'){ /* sports visor in her colour */
  shape(null,()=>g.arc(0,0,20,3.5,5.92),INK,7.4);shape(null,()=>g.arc(0,0,20,3.52,5.9),c,5);
  shape(c,()=>{g.moveTo(-18,-11);g.quadraticCurveTo(0,-19,18,-11);g.quadraticCurveTo(0,-4,-18,-11)},INK,1.6);stroke([-10,-12,10,-12],'#fff',1.6)}
 else if(L.type==='lola'){ /* woven buri hat with a ribbon in her colour */
  oval(0,-15,27,7.5,'#e9c48a',INK,1.6);shape('#e9c48a',()=>{g.moveTo(-15,-15);g.bezierCurveTo(-15,-33,15,-33,15,-15);g.quadraticCurveTo(0,-11,-15,-15)},INK,1.6);
  shape(c,()=>{g.moveTo(-15,-20);g.quadraticCurveTo(0,-16,15,-20);g.lineTo(15,-15);g.quadraticCurveTo(0,-11,-15,-15);g.closePath()},INK,1.1);[-7,0,7].forEach(x=>stroke([x,-28,x*1.2,-22],'#b98f55',1.2));bloom(13,-18,4.5)}
 else{ /* headphones stay; flower crown */ [-11,-3,5,13].forEach((x,i)=>bloom(x,-21+Math.abs(x)*.18,3.6,i%2?'#fff':c))}}
const o0=outfit;outfit=function(L){if(BEACH)beachBody(L);else o0(L)};
const b0=bottom;bottom=function(L){if(BEACH)beachBottom(L);else b0(L)};
const e0=extras;extras=function(L){e0(L);if(BEACH)beachHead(L)};
function beachSideHead(L){const c=L.top;g.save();g.translate(1,0);
 if(L.type==='gamer')[-10,-3,5,12].forEach((x,i)=>bloom(x,-23+Math.abs(x)*.18,3.6,i%2?'#fff':c));else beachHead(L);g.restore()}
/* heroes and chef: beach gear, Santa hats stay during Christmas */
function heroArm(p,w){if(!BEACH)return limb(p,'#fff',w);limb(p,SKIN,w-1.4);const x=p[0]+(p[2]-p[0])*.5,y=p[1]+(p[3]-p[1])*.5;limb([p[0],p[1],x,y,x,y],'#fff',w+1);bloom(p[0]+(x-p[0])*.4,p[1]+(y-p[1])*.4,w*.45,'#ff8a1f')}
function heroLegs(p,c,w){if(!BEACH)return limb(p,c,w);limb(p,SKIN,w-2);limb([p[0],p[1],p[2],p[3],p[2],p[3]],c,w+1.5)}
function heroSandal(x,y,rx){oval(x,y+1,rx,3,'#c98a4b',INK,1.2);oval(x,y-1,rx-1.6,3,SKIN,INK,1);stroke([x-3.5,y-2,x,y+.8,x+3.5,y-2],'#e3242b',1.9)}
/* no Christmas clothes or decorations on beach guests */
for(const n of ['festBody','festHead','festSideBody','festSideHead','levelDecor']){const f=window[n];if(f)window[n]=(...a)=>{if(!BEACH)return f(...a)}}
/* duck head drawn after the arms so it is never half hidden */
function beachDuck(L){const c=L.top;oval(23,41,7.5,7.5,c,INK,1.6);poly('#ff8a1f',[28,41,36,42.5,28,46]);oval(24.5,39,1.4,1.8,INK,null);stroke([19,38,22,35.5],'#ffffffaa',1.4)}
```

## B. Call-point changes (diff: repo ihaw_rush.html to mockup)
```diff
664c664
<  if(o.legs){const s=Math.sin(o.step||0)*4;limb([-6,44,-6-s,64],SKIN,5);limb([6,44,6+s,64],SKIN,5);oval(-6-s,65,5,3,L.trim,INK,1.2);oval(6+s,65,5,3,L.trim,INK,1.2);
---
>  if(o.legs){const s=Math.sin(o.step||0)*4;limb([-6,44,-6-s,64],SKIN,5);limb([6,44,6+s,64],SKIN,5);if(window.BEACH){sandal(-6-s,65,L);sandal(6+s,65,L)}else{oval(-6-s,65,5,3,L.trim,INK,1.2);oval(6+s,65,5,3,L.trim,INK,1.2)}
684c684
<  const arm=(s,ex,ey,hx,hy)=>{limb([s*11,23,ex,ey,hx,hy],L.top,5.5);oval(hx,hy,3.4,3.4,SKIN,INK,1.2)};
---
>  const arm=(s,ex,ey,hx,hy)=>{window.BEACH?beachArm(L,[s*11,23,ex,ey,hx,hy]):limb([s*11,23,ex,ey,hx,hy],L.top,5.5);oval(hx,hy,3.4,3.4,SKIN,INK,1.2)};
696c696
<  g.restore()}
---
>  if(window.BEACH&&L.type==='gamer')beachDuck(L);g.restore()}
715c715
<  limb([-6,38,-6-s*5,50-Math.max(0,s)*3],'#2b3560',7);limb([6,38,6+s*5,50-Math.max(0,-s)*3],'#2b3560',7);
---
>  if(window.BEACH){[-1,1].forEach(k=>{const fx=k*6+k*s*5,fy=50-Math.max(0,-k*s)*3;limb([k*6,38,fx,fy],SKIN,5);limb([k*6,38,(k*6+fx)/2,(38+fy)/2],'#2b3560',8.5);heroSandal(fx,fy+1,5)})}else{limb([-6,38,-6-s*5,50-Math.max(0,s)*3],'#2b3560',7);limb([6,38,6+s*5,50-Math.max(0,-s)*3],'#2b3560',7)}
731c731
<  const arm=(a,ex,ey,hx,hy)=>{limb([ex,ey,hx,hy],SKIN,3.6);limb([a*11,23,ex,ey],'#fff',4.4);oval(hx,hy,3,3,SKIN,INK,1.2)};
---
>  const arm=(a,ex,ey,hx,hy)=>{limb([ex,ey,hx,hy],SKIN,3.6);if(window.BEACH)heroArm([a*11,23,ex,ey],4.4);else limb([a*11,23,ex,ey],'#fff',4.4);oval(hx,hy,3,3,SKIN,INK,1.2)};
769a770
>  if(window.BEACH)[[-14,89],[-10,94],[-4,97],[3,97],[9,94],[13,89]].forEach(([x,y],i)=>bloom(x,y,4,i%2?'#ff8a1f':'#fff'));
894,895c895,896
<  limb([-2,45,13,47,13,62],SKIN,5.5);oval(15,64,6,3,L.trim,INK,1.2);
<  poly(L.type==='office'?'#2b2440':L.type==='gamer'?'#3f3b66':d,[-10,37,3,37,14,43,13,51,-10,51],INK,1.3);}
---
>  limb([-2,45,13,47,13,62],SKIN,5.5);if(window.BEACH)sandal(15,64,L);else oval(15,64,6,3,L.trim,INK,1.2);
>  poly(window.BEACH?(L.type==='office'||L.type==='lola'?L.top:d):L.type==='office'?'#2b2440':L.type==='gamer'?'#3f3b66':d,[-10,37,3,37,14,43,13,51,-10,51],INK,1.3);}
902a904
>  if(window.BEACH)beachSideTorso(L);else{
909a912
>  }
933c936
<  if(xmasOn())festSideHead(L);
---
>  if(xmasOn())festSideHead(L);if(window.BEACH)beachSideHead(L);
936c939
<  const arm=(ex,ey,hx,hy)=>{limb([-3,24,ex,ey,hx,hy],L.top,5.5);oval(hx,hy,3.4,3.4,SKIN,INK,1.2)};
---
>  const arm=(ex,ey,hx,hy)=>{window.BEACH?beachArm(L,[-3,24,ex,ey,hx,hy]):limb([-3,24,ex,ey,hx,hy],L.top,5.5);oval(hx,hy,3.4,3.4,SKIN,INK,1.2)};
1168c1171
<  limb([4,-47,6,-26,3,-5],P,7);limb([-4,-47,-8,-27,-17,-7],P,7);oval(6,-3,7,3.4,'#e8503a',INK,1.2);oval(-20,-5,7,3.4,'#e8503a',INK,1.2,-.25);
---
>  if(window.BEACH){heroLegs([4,-47,6,-26,3,-5],P,7);heroLegs([-4,-47,-8,-27,-17,-7],P,7);heroSandal(6,-3,7);heroSandal(-20,-5,7)}else{limb([4,-47,6,-26,3,-5],P,7);limb([-4,-47,-8,-27,-17,-7],P,7);oval(6,-3,7,3.4,'#e8503a',INK,1.2);oval(-20,-5,7,3.4,'#e8503a',INK,1.2,-.25)}
1171,1172c1174,1175
<  limb([-10,-71,-21,-60],'#fff',5);limb([-21,-60,-9,-52],SKIN,3.4);oval(-9,-52,3,3,SKIN,INK,1.1);
<  limb([10,-71,22,-62],'#fff',5);limb([22,-62,26,-78],SKIN,3.4);oval(26,-79,3,2.5,SKIN,INK,1.1);oval(28,-82,15,3.5,'#d5dde6',INK,1.3);[-3,0,3].forEach(v=>skewer(29,-84+v,-.05));
---
>  window.BEACH?heroArm([-10,-71,-21,-60],5):limb([-10,-71,-21,-60],'#fff',5);limb([-21,-60,-9,-52],SKIN,3.4);oval(-9,-52,3,3,SKIN,INK,1.1);
>  window.BEACH?heroArm([10,-71,22,-62],5):limb([10,-71,22,-62],'#fff',5);limb([22,-62,26,-78],SKIN,3.4);oval(26,-79,3,2.5,SKIN,INK,1.1);oval(28,-82,15,3.5,'#d5dde6',INK,1.3);[-3,0,3].forEach(v=>skewer(29,-84+v,-.05));
1183c1186
<  limb([-4,-47,-8,-25,-9,-5],P,7.5);limb([5,-47,11,-26,18,-6],P,7.5);oval(-11,-3,8,3.8,'#fff6df',INK,1.2);oval(21,-4,8,3.8,'#fff6df',INK,1.2,-.15);
---
>  if(window.BEACH){heroLegs([-4,-47,-8,-25,-9,-5],P,7.5);heroLegs([5,-47,11,-26,18,-6],P,7.5);heroSandal(-11,-3,8);heroSandal(21,-4,8)}else{limb([-4,-47,-8,-25,-9,-5],P,7.5);limb([5,-47,11,-26,18,-6],P,7.5);oval(-11,-3,8,3.8,'#fff6df',INK,1.2);oval(21,-4,8,3.8,'#fff6df',INK,1.2,-.15)}
1188c1191
<  limb([-11,-71,-20,-58],'#fff',5.5);limb([-20,-58,-11,-47],SKIN,3.8);
---
>  window.BEACH?heroArm([-11,-71,-20,-58],5.5):limb([-11,-71,-20,-58],'#fff',5.5);limb([-20,-58,-11,-47],SKIN,3.8);
1197c1200
<  limb([10,-72,24,-60],'#fff',5.5);limb([24,-60,19,-71],SKIN,3.8);
---
>  window.BEACH?heroArm([10,-72,24,-60],5.5):limb([10,-72,24,-60],'#fff',5.5);limb([24,-60,19,-71],SKIN,3.8);
```
