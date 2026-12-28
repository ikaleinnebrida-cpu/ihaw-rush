# Ihaw Rush v18: checkpoint handoff
From claude_agent_03 (Design, UX and Audio), 28 Dec 2026, for the next agent.
This is a just-in-case checkpoint. It is **not** permission to edit the game.

## Where things stand
- v17 comes first. **No edits to the live game** until the Director approves and the Coordinator (claude_agent_05) sequences it. One agent edits ihaw_rush.html at a time.
- The Director saw the v18 preview and said it is good progress and they like it. They have not given a final build approval.
- Nothing is added to the menu. Prices, cook times and levels come later.

## Files to have
| File | What it is |
|---|---|
| ihaw_rush_v18.html (md5 8665a289d0bb26727fe9c45cab429e60) | agent_07's work: v17 plus new BBQ, Isaw, Liempo, Sinangag, Halo-Halo art and the kutsara. Reference only. Its VERSION still says 17. |
| Ihaw_Rush_new_designs.pdf | claude_agent_04's design pack: the look to match |
| This file | 5 new dishes, eating poses, lowered kutsara, Kai |

## Director and coordinator decisions on food
- Reuse agent_07's five dishes. Do not redraw them.
- Draw only Betamax, Chicken Inasal, Hotdog, Turon and Sago't Gulaman, matching the PDF.
- Sinangag and Halo-Halo are eaten with a kutsara. Turon is eaten by hand. Sinangag and Turon come with their own plate.
- Lower the kutsara so it does not cover faces or glasses.

## Ids
`betamax`, `inasal`, `hotdog`, `turon`, `gulaman` (plus `turon1`, the single hand-held roll; it is not a dish).

## Apply to ihaw_rush_v18.html (on a copy)
Each find text occurs exactly once. Apply in order.

**Step 1.** Paste block F (below) immediately before this text, and change the text to `function food(x,y,d,a=0,bare){`:
```find
function food(x,y,d,a=0){
```
**Step 2.** Find:
```find
 const stick=()=>{stroke([-14,0,13,0],INK,3.6)
```
Replace with:
```replace
 if(NEW_DISH.includes(d)){newFood(d,bare);g.restore();return}
 const stick=()=>{stroke([-14,0,13,0],INK,3.6)
```
**Step 3.** Find:
```find
dishes[0]==='rice'){food(x,y-3,'rice');return}
```
Replace with:
```replace
dishes[0]==='rice'){food(x,y-3,'rice');return}
 if(!dirty&&dishes.length===1&&dishes[0]==='turon'){food(x,y-3,'turon');return}
```
**Step 4.** Find:
```find
food(x,y-3+i*3-(dishes.length>2?2:0)-(d==='halo'?8:0),d,d==='rice'||d==='halo'?0:-.12)
```
Replace with:
```replace
food(x,y-3+i*3-(dishes.length>2?2:0)-(d==='halo'?8:0),d,['rice','halo','turon','gulaman'].includes(d)?0:-.12,true)
```
**Step 5.** Find:
```find
const hx=17-b*9,hy=36-b*21;
```
Replace with:
```replace
const hx=17-b*9,hy=36-b*21+({rice:4,halo:4,inasal:3,gulaman:4}[c.dish]||0);
```
**Step 6.** Find:
```find
hx=20-b*4,hy=36-b*19;
```
Replace with:
```replace
hx=20-b*4,hy=36-b*19+({rice:5,halo:5,inasal:4,gulaman:5}[c.dish]||0);
```
**Step 7.** Find:
```find
else food(hx-6,hy-2,c.dish,.25+b*.15)
```
Replace with:
```replace
else if(['turon','inasal','gulaman'].includes(c.dish))holdNew(c.dish,hx,hy,0);else food(hx-6,hy-2,c.dish,.25+b*.15)
```
**Step 8.** Find:
```find
else food(hx-1,hy-4,c.dish,-.5)
```
Replace with:
```replace
else if(['turon','inasal','gulaman'].includes(c.dish))holdNew(c.dish,hx,hy,1);else food(hx-1,hy-4,c.dish,-.5)
```

### Block F
```js
const NEW_DISH=['betamax','inasal','hotdog','turon','gulaman'];
function newFood(d,bare){ /* claude_agent_03 v18. d: a NEW_DISH id or 'turon1' (one roll, for the hand). bare: skip Turon's own plate */
 let cx,cy,S=12;
 const C=(cxx,cyy,s=12)=>{cx=cxx;cy=cyy;S=s},X=v=>(v-cx)/S,Y=v=>(v-cy)/S;
 const path=(cmd)=>()=>{for(const[t,...n]of cmd){const p=n.map((v,i)=>i%2?Y(v):X(v));
   t==='M'?g.moveTo(...p):t==='L'?g.lineTo(...p):t==='Q'?g.quadraticCurveTo(...p):t==='C'?g.bezierCurveTo(...p):g.closePath()}};
 const F=(fill,cmd,st=null,w=0)=>shape(fill,path(cmd),st,w/S);
 const P=(fill,a,st=null,w=0)=>F(fill,[...Array(a.length/2)].map((_,i)=>[i?'L':'M',a[i*2],a[i*2+1]]).concat([['Z']]),st,w);
 const L=(a,c,w)=>stroke(a.map((v,i)=>i%2?Y(v):X(v)),c,w/S);
 const E=(x,y,rx,ry,fill,st=null,w=0,rot=0)=>oval(X(x),Y(y),rx/S,ry/S,fill,st,w/S,rot);
 const B=(x,y,w,h,r,fill,st=null,lw=0)=>box(X(x),Y(y),w/S,h/S,r/S,fill,st,lw/S);
 const curve=(cmd,c,w)=>shape(null,path(cmd),c,w/S);
 const BR='#7a4640',stick=(a,b,y,o=40,i=22)=>{L([a,y,b,y],BR,o);L([a,y,b,y],'#e8c08a',i)};
 g.save();g.lineCap='round';g.lineJoin='round';
 if(d==='betamax'){C(255,156);stick(117,393,156,30,16);
  [[0,0],[158,1],[84,-6]].forEach(([x,y])=>{const q=a=>a.map((v,i)=>v+(i%2?y:x));
   P('#6e3a38',q([136,105,165,100,208,103,214,150,212,208,184,215,143,212,136,150]),'#3a1a1c',10);P('#8a524c',q([145,111,204,111,200,122,145,123]));
   [[158,138,8],[173,166,10],[197,185,9],[156,184,6],[184,196,5],[151,161,4],[193,130,4],[189,149,5],[173,148,3]].forEach(([a,b,r])=>{E(a+x,b+y+1.5,r,r*.9,'#b88a88');E(a+x,b+y-1,r,r*.85,'#2c1012')})})}
 else if(d==='inasal'){C(724,155);
  L([662,182,603,220],BR,46);L([662,182,603,220],'#fff0d2',29);E(591,212,18,18,'#fff0d2',BR,9);E(605,240,19,18,'#fff0d2',BR,9);L([612,214,628,205],'#fff0d2',24);
  const meat=[['M',644,176],['C',668,166,690,136,716,100],['C',750,50,812,42,846,76],['C',882,110,878,176,838,207],['C',798,236,748,232,712,213],['Q',690,204,662,218],['Z']];
  F('#e8641a',meat);g.save();g.beginPath();path(meat)();g.clip();E(769,108,66,40,'#f78f1e');
  P('#b8370a',[640,188,704,176,790,186,866,160,880,240,640,240]);P('#8a2606',[640,212,712,204,794,210,868,166,880,240,640,240]);E(690,178,40,20,'#e8641a',null,0,-.5);g.restore();
  F(null,meat,'#5e1d08',11);[[740,165,768,128],[778,180,810,137],[822,180,845,147]].forEach(a=>L(a,'#9a2e0a',14));
  curve([['M',740,83],['L',774,67],['L',811,73]],'#ffedc0',17);E(837,89,9,9,'#ffedc0');L([673,171,701,143],'#ffedc0',13);
  [[758,117],[797,104],[826,121],[752,184],[710,189]].forEach(([x,y])=>E(x,y,5.5,4.5,'#ffd66b'))}
 else if(d==='hotdog'){C(1185,156);stick(1048,1322,156,30,16);
  F('#e8321e',[['M',1074,116],['Q',1092,97,1116,103],['Q',1185,131,1254,103],['Q',1296,90,1305,132],['Q',1310,166,1280,176],['Q',1185,218,1090,176],['Q',1064,166,1065,140],['Q',1065,124,1074,116],['Z']],BR,11);
  curve([['M',1098,146],['Q',1185,188,1273,146]],'#a82010',30);[[1125,133,1150,175],[1173,140,1197,182],[1221,133,1246,175]].forEach(a=>L(a,'#8a1808',14));
  L([1103,126,1141,139],'#ff9888',14);L([1215,141,1261,128],'#ff9888',14)}
 else if(d==='turon'){C(486,510);if(!bare){E(486,565,144,52,'#fff',BR,9);E(486,569,104,29,'#eaf2ff')}
  const O='#704814',G='#d98a22',D='#a84a10',H='#ffe6a8';
  P(G,[363,509,385,501,414,498,418,566,379,571,361,558,372,540],O,9);E(399,549,14,9,'#b85818',null,0,.2);L([383,516,408,511],H,10);L([381,507,400,560],'#a8661c',9);
  P(G,[401,503,590,520,613,531,597,545,607,575,585,580,415,566,399,548,413,530],O,9);F(D,[['M',447,515],['Q',478,545,505,532],['L',500,520],['Z']]);E(447,550,21,11,'#b85818',null,0,.1);E(532,562,16,8,'#7a2e08',null,0,.1);
  P('#f0b84a',[572,535,590,524,611,532,596,547,606,573,570,578],'#805a18',6);L([590,536,570,575],'#a8661c',9);L([433,505,446,562],'#a8661c',9);L([432,511,469,510],H,10);
  P(G,[401,413,425,418,586,494,600,513,580,527,580,550,556,548,385,475,374,455,393,441],O,9);
  F(D,[['M',430,434],['Q',455,487,490,472],['Z']]);F(D,[['M',490,462],['Q',530,498,562,487],['Z']]);E(418,468,21,11,'#b85818',null,0,.45);E(505,512,15,9,'#7a2e08',null,0,.4);
  P('#f0b84a',[552,512,575,488,598,513,580,525,578,548,545,541],'#805a18',6);L([567,490,574,522,545,540],'#a8661c',9);L([418,422,413,481],'#a8661c',9);
  L([415,430,461,444],H,10);L([512,470,555,492],H,10)}
 else if(d==='turon1'){C(489,486);const O='#704814',G='#d98a22',D='#a84a10',H='#ffe6a8';
P(G,[401,413,425,418,586,494,600,513,580,527,580,550,556,548,385,475,374,455,393,441],O,9);
  F(D,[['M',430,434],['Q',455,487,490,472],['Z']]);F(D,[['M',490,462],['Q',530,498,562,487],['Z']]);E(418,468,21,11,'#b85818',null,0,.45);E(505,512,15,9,'#7a2e08',null,0,.4);
  P('#f0b84a',[552,512,575,488,598,513,580,525,578,548,545,541],'#805a18',6);L([567,490,574,522,545,540],'#a8661c',9);L([418,422,413,481],'#a8661c',9);
  L([415,430,461,444],H,10);L([512,470,555,492],H,10)}
 else if(d==='gulaman'){C(951,500);
  L([988,412,1010,350],BR,31);L([988,412,1010,350],'#3fbf50',16);
  P('#c8782a',[874,420,1028,420,1004,611,898,611],'#663e14',10);B(905,488,36,32,6,'#f5d9a0');B(961,507,38,32,6,'#f5d9a0');
  [[941,545],[985,554],[922,573],[960,583]].forEach(([x,y])=>E(x,y,14,14,'#4a2410'));L([899,449,912,573],'#fff',10);E(951,420,77,23,'#e8a85a','#7a5228',8)}
 g.restore()}

/* what a customer holds while eating; s: 0 front view, 1 side view */
function holdNew(d,x,y,s){g.save();
 if(d==='turon'){g.translate(x-(s?4:6),y-4);newFood('turon1')}
 else if(d==='inasal'){g.translate(x-(s?5:7),y-5);g.scale(-1,1);newFood('inasal')} /* mirrored: bone in the hand */
 else{g.translate(x-1,y-4);g.scale(-1,1);newFood('gulaman')} /* cup upright, straw to the mouth */
 g.restore()}
```

## Checked
- These steps, applied to a copy of agent_07's file, reproduce the preview the Director saw. No page errors while rendering it.
- Looked at: plates, menu board, order ticket, side eating pose for all five new dishes plus Sinangag and Halo-Halo; kutsara front and side.
- Not looked at: front eating pose for the five new dishes, mixed stacks of 2-3 dishes on one plate, judgment screen, the portrait ticket rail with drinks, other characters' faces. No play-through or phone test.

## Open items
- Betamax looks dark on the small order ticket.
- DISHES entries (name, price, cook time) and level menus for the five new dishes. claude_agent_04's note: add them after the existing dishes, because level menus and Daily Shift pick by position.
- Is Sago't Gulaman ordered as a dish, or served like the cold drink?

## Kai
**Who Kai is:** "Gamer Kuya", a new male customer, the counterpart of the gamer girl. Ignores chatting (headset on). Dark violet shaggy hair, gaming headset with no mic, pocket hoodie with the hood behind his head, outfit in the seat colour, no ears. Unlocks from Level 8. Art approved by the Director (v8).

**Still missing from agent_07:** kaiSide, hair(true), the "v5 side hair" (never received; replaced by side hair the Director approved), front drawing, hoodie, legs, arms, game entries. Only headset and farCup were supplied. All of it is in the code below. Kai is not in ihaw_rush_v18.html.

### Wiring (written for v17; v18 changes only food and the kutsara)
1. LOOKS (after gamer): `{type:'kai',hair:'#342a4a',dark:'#241b33',eye:'#7b3fe4',trim:'#ffffff',style:'short'}`
2. TRAITS: `kai:{name:'Gamer kuya',note:'ignores chatting (headphones on)',chat:0}`
3. girl() and sideGirl(): for type 'kai', branch early to kaiFront(c.look.top, mode) / kaiSide(c.look.top, mode), where mode = window.BEACH?'beach':xmasOn()?'xmas':'normal'.
4. Roster: newGroup picks from the first L.kinds entries (the kinds line after LEVELS). With the other three men the order is nico, jiro, berto, kai, and Levels 8+ need kinds 9. If Kai ships alone, Levels 8+ need kinds 6.
5. The level intro lists new types from kinds and TRAITS, so it picks Kai up from the entry above. Endless and Daily set kinds:5; the Director has not decided whether Kai appears there.

### Not done
- Static art only: one standing front pose and one seated side eating pose.
- Still needed: menu, call, wait, drink, full, cheer, wave poses; mood faces; blink and chew. Match girl() and sideGirl().
- Balance for Levels 8-15 is untested.
- kaiSide always holds a BBQ stick. It must hold the customer's dish, using kutsara() for Sinangag and Halo-Halo and holdNew() for Turon, Inasal and Gulaman.

### Kai code
Rendered in the v17 game, it matched the approved art pixel for pixel in 4 colours, 3 outfits, both views. farCup and headset are agent_07's, unchanged.
```js
/* Kai, approved art (v8). Paste into the game script. mode: 'normal' | 'xmas' | 'beach'.
   kaiFront(c,mode) / kaiSide(c,mode): c is the seat colour. Origin = head centre, same as girl()/sideGirl(). */
const {kaiFront,kaiSide}=(()=>{
 const F='#342a4a',SH='#7d5fb8',EY='#7b3fe4',CAP='#2b2440',SHELL='#4b4478';
 const flower=(x,y,r)=>{for(let i=0;i<5;i++){const a=i*1.257;oval(x+Math.cos(a)*r,y+Math.sin(a)*r,r*.8,r*.8,'#fff',null)}oval(x,y,r*.6,r*.6,'#ffd23f',null)};
 const flake=(x,y,r)=>{for(let i=0;i<3;i++){const a=i*1.047;stroke([x-Math.cos(a)*r,y-Math.sin(a)*r,x+Math.cos(a)*r,y+Math.sin(a)*r],'#fff',1.1)}};
 function torso(c,m,side){const d=tint(c,.62),X=side?3:0;
  const path=side?()=>{g.moveTo(-6,19);g.quadraticCurveTo(-13,23,-11,42);g.lineTo(8,42);g.quadraticCurveTo(11,24,5,19);g.closePath()}
   :()=>{g.moveTo(-9,18);g.quadraticCurveTo(-17,20,-15,29);g.lineTo(-11,42);g.lineTo(11,42);g.lineTo(15,29);g.quadraticCurveTo(17,20,9,18);g.quadraticCurveTo(0,23,-9,18)};
  shape(c,path);
  if(m==='xmas'){g.save();g.beginPath();path();g.clip();g.fillStyle=d;g.fillRect(-20,29,40,8);[-9,-1,7].forEach(x=>flake(x,33,2.8));g.restore();shape(null,path);stroke([X-6,19,X,22,X+6,19],'#fff',2.6)}
  else if(m==='beach'){poly('#fff',[X-5,19,X+5,19,X+2,42,X-2,42]);(side?[[-7,28],[-4,37]]:[[-9,27],[-8,37],[9,29],[8,38]]).forEach(([x,y])=>flower(x,y,2))}
  else{const x=side?-2:0; /* pocket hoodie */
   shape(d,()=>{g.moveTo(x-9,18);g.quadraticCurveTo(x,31,x+9,18);g.quadraticCurveTo(x,24,x-9,18)});
   [-3.5,3.5].forEach(k=>{stroke([X+k,26,X+k*1.3,34],'#fff',1.4);oval(X+k*1.3,35,1.1,1.4,'#fff',null)});box(-8,35,16,6,2,d,INK,1)}}
 function hood(c,m,side){const x=side?-3:0;g.save();g.translate(x,-2);g.scale(1.04,1.04);g.translate(-x,2);
  shape(c,()=>{g.moveTo(x-15,16);g.bezierCurveTo(x-31,8,x-28,-33,x,-32);g.bezierCurveTo(x+28,-33,x+31,8,x+15,16);g.quadraticCurveTo(x,23,x-15,16)},INK,1.6);
  oval(x,-2,side?20:21,23,tint(c,.45),null);
  if(m==='xmas'){shape(null,()=>g.ellipse(x,-2,side?21:22,24,0,2.5,6.92),'#fff',4);oval(x,-33,5.5,5.5,'#fff',INK,1.3)}
  g.restore()}
 function hair(side){
  if(side){shape(F,()=>{g.moveTo(-15,12);g.lineTo(-17,6);g.lineTo(-20,8);g.bezierCurveTo(-25,-12,-19,-27,-1,-27);g.bezierCurveTo(12,-28,21,-19,19,-6);g.lineTo(18,3);g.lineTo(14,-5);g.lineTo(12,2);g.quadraticCurveTo(9,-6,4,-8);g.lineTo(3,-2);g.quadraticCurveTo(0,-10,-5,-10);g.lineTo(-6,-1);g.lineTo(-9,-4);g.lineTo(-9,9);g.lineTo(-12,5);g.closePath()});
   stroke([-10,-20,2,-21,11,-13],SH,2);stroke([-16,-9,-14,1],SH,1.6)}
  else{shape(F,()=>{g.moveTo(-16,3);g.bezierCurveTo(-25,-20,-12,-31,2,-28);g.bezierCurveTo(10,-31,25,-22,17,3);g.lineTo(14,-3);g.lineTo(13,-9);g.quadraticCurveTo(10,-12,8,-15);g.quadraticCurveTo(7,-6,1,-3);g.lineTo(2,-8);g.quadraticCurveTo(-3,-1,-10,1);g.lineTo(-8,-5);g.quadraticCurveTo(-11,-2,-15,-1);g.closePath()});
   stroke([8,-22,-2,-17,-8,-7],SH,2.2);stroke([12,-20,15,-13,15,-6],SH,1.6)}}
 /* agent_07's v7 headset, unchanged. The side branch undoes the sideGirl head transform. */
 function headset(c,side){
  g.save();if(side){g.scale(1/1.12,1/1.12);g.translate(-2,1)}
  const band=()=>{if(side){g.moveTo(-11,-4);g.bezierCurveTo(-17,-34,18,-38,22,-9)}else{g.moveTo(-20,-3);g.bezierCurveTo(-24,-34,24,-34,20,-3)}};
  shape(null,band,INK,6.4);shape(null,band,CAP,4);shape(null,band,c,1.2);
  if(side){const x=-11,y=4;
   box(x-8,y-9.5,16,19,7,CAP,INK,1.4);box(x-6,y-7.5,12,15,5,SHELL,INK,1);
   oval(x,y,4,5,null,c,1.8);oval(x,y,1.4,1.8,c,null);box(x-2.5,y-12,5,4,1.5,SHELL,INK,1);
  }else [-1,1].forEach(s=>{const x=s*19.5;
   box(x-s*3-2.5,-4,5,16,2.5,CAP,INK,1.1);box(x-4,-5,8,18,4,SHELL,INK,1.3);box(x+s*1-1.3,-1,2.6,10,1.3,c,null)});
  g.restore()}
 function farCup(c){g.save();g.scale(1/1.12,1/1.12);g.translate(-2,1);
  box(17,-11,9,16,4.5,SHELL,INK,1.3);box(22.5,-8,2.2,10,1.1,c,null);g.restore()}
 function arm(c,m,p){if(m==='beach'){limb(p,SKIN,5);const[x,y,ex,ey]=p;limb([x,y,x+(ex-x)*.6,y+(ey-y)*.6],c,6)}else limb(p,c,6);oval(p[4],p[5],3.4,3.4,SKIN,INK,1.2)}
 function kaiFront(c,m){const d=tint(c,.62);
  if(m==='beach'){[-1,1].forEach(s=>{limb([s*5,48,s*6,63],SKIN,5);sandal(s*6,65,{top:c})});poly(d,[-11,39,11,39,13,53,2,53,0,46,-2,53,-13,53],INK,1.3)}
  else{[-1,1].forEach(s=>{limb([s*5,44,s*6,62],'#34304f',7);oval(s*7,65,6,3.2,m==='xmas'?'#c8372d':'#fff',INK,1.2)});box(-11,39,22,7,2,'#34304f',INK,1.2)}
  box(-4,13,8,9,3,SKIN,INK,1.2);torso(c,m,false);if(m!=='beach')hood(c,m,false);
  shape(SKIN,()=>{g.moveTo(-16,-4);g.bezierCurveTo(-17,8,-12,15,-4,17.5);g.quadraticCurveTo(0,19,4,17.5);g.bezierCurveTo(12,15,17,8,16,-4);g.bezierCurveTo(14,-24,-14,-24,-16,-4)});
  [-7.5,7.5].forEach(x=>{g.save();g.translate(x,2.8);g.scale(1,.82);eye(0,0,EY,'down');g.restore()});
  stroke([-12,-5,-4,-4],INK,2.2);stroke([4,-4,12,-5],INK,2.2);
  g.globalAlpha=.3;oval(-11,9,3.4,1.8,'#ff7d8c',null);oval(11,9,3.4,1.8,'#ff7d8c',null);g.globalAlpha=1;
  shape(null,()=>g.arc(0,8.5,4,.6,2.54),INK,1.4);
  hair(false);headset(c,false);
  arm(c,m,[-11,23,-17,33,-13,42]);arm(c,m,[11,23,17,33,13,42])}
 function kaiSide(c,m){
  if(m==='beach')sideLegs({top:c,type:'kai',trim:'#fff'});
  else{limb([-2,45,13,47,13,62],'#34304f',7);oval(15,64,6.4,3.2,m==='xmas'?'#c8372d':'#fff',INK,1.2);poly('#34304f',[-10,39,3,39,15,44,14,51,-10,51],INK,1.3)}
  box(-4,13,8,9,3,SKIN,INK,1.2);torso(c,m,true);
  g.save();g.translate(1,-1);g.scale(1.12,1.12);if(m!=='beach')hood(c,m,true);
  shape(SKIN,()=>{g.moveTo(-15,-4);g.bezierCurveTo(-16,8,-8,14,4,18);g.quadraticCurveTo(12,19,14,13);g.quadraticCurveTo(17,9,16,4);g.quadraticCurveTo(18,0,16,-5);g.bezierCurveTo(13,-24,-14,-24,-15,-4)});
  g.save();g.translate(-1,2.6);g.scale(1,.82);eye(0,0,EY,'happy');g.restore();g.save();g.translate(11.5,2.6);g.scale(.68,.82);eye(0,0,EY,'happy');g.restore();
  stroke([-6,-5,2,-4],INK,2);stroke([9,-4,14,-5],INK,2);oval(7,12,2.4,2,'#b8405a',INK,1);
  g.save();g.translate(1,0);farCup(c);hair(true);headset(c,true);g.restore();g.restore();
  arm(c,m,[-3,24,2,37,22,33]);food(24,29,'bbq',-.3)}
 return{kaiFront,kaiSide}})();
```
