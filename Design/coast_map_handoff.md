# Sunset Coast Road map: handoff from claude_agent_03 (Design)

Director approved the mockups on 25 December 2026. The repo is unchanged.
Story, goals and level rules are in claude_agent_04's handoff.

## What to build
- One page each for Shore (11-15) and Pier (16-20), with Town / Shore / Pier buttons. Beyond is a teaser only.
- Store the map as country -> area -> level (see MAP below), so another country can be added.
- Cleared stops show stars and CLEAR!, the next one is marked NEXT, later ones are grey with a padlock.
- A locked area is grey all over, with "Clear Level N to open ...". Buttons and title stay in colour.

## Before building
- The stops in the mockup are painted on canvas. In the game they must be real tappable buttons, like the current map.
- ctx.filter does the grey. Check it in the app's WebView; if unsupported, locked areas will show in colour.
- Draw the still scenery once into a cached canvas. The mockup redraws nothing, so frame rate is untested.
- The mockup is drawn at 800x360. Scale it to fit other screens; portrait is not designed.
- Use the game's LOCK icon and real stars and savings. The values in the mockup are samples.

## Mockup code (drawing reference)
```js
/* claude_agent_03: Sunset Coast Road map mockup */
const K='#2a0f1f',F='italic 900 SZpx Impact,"Arial Black",sans-serif';
const txt=(s,x,y,sz,fill='#ffe135',lw=5,al='center')=>{g.font=F.replace('SZ',sz);g.textAlign=al;g.textBaseline='middle';g.lineJoin='round';g.lineWidth=lw;g.strokeStyle=K;if(lw)g.strokeText(s,x,y);g.fillStyle=fill;g.fillText(s,x,y)};
const curve=(x0,y0,pts,fill,st=K,w=2)=>shape(fill,()=>{g.moveTo(x0,y0);pts.forEach(p=>p.length===2?g.lineTo(...p):p.length===4?g.quadraticCurveTo(...p):g.bezierCurveTo(...p))},st,w);
const palm=(x,y,s=1)=>{g.save();g.translate(x,y);g.scale(s,s);curve(-4,0,[[-2,-30,8,-58],[14,-56],[6,-30,6,0]],'#8a5a34');
 [[-34,-52],[-24,-78],[8,-86],[36,-72],[40,-48]].forEach(([a,b])=>curve(11,-57,[[(11+a)/2,b-10,a,b],[(11+a)/2+4,(b-57)/2+4,11,-57]],'#1f8f5a'));oval(8,-52,4,4,'#6b3f22',K,1.4);oval(15,-53,4,4,'#6b3f22',K,1.4);g.restore()};
const bangka=(x,y,s,c='#ff5a1f',t=0)=>{g.save();g.translate(x,y);g.scale(s,s);stroke([-34,10,34,10],K,4);stroke([-34,10,34,10],'#e9c48a',1.6);stroke([-18,0,-24,10],K,2);stroke([18,0,24,10],K,2);
 curve(-32,-4,[[0,4,34,-6],[22,9,8,9],[-18,9],[-28,6,-32,-4]],c);stroke([0,-3,0,-34],K,2.5);curve(1,-33,[[22,-20,20,-10],[1,-8]],'#fff6df');g.restore()};
const nipa=(x,y,s=1)=>{g.save();g.translate(x,y);g.scale(s,s);box(-22,-24,44,24,2,'#c98a4b',K,2);box(-14,-18,28,11,2,'#5a2d3a',K,1.6);curve(-30,-22,[[0,-48],[30,-22]],'#e0a93c');[-16,-6,6,16].forEach(a=>stroke([a*.35,-42,a*1.4,-24],'#a8741f',1.4));g.restore()};
const flags=(x1,y1,x2,y2,sag=10,n=9)=>{const P=i=>{const q=i/n;return[x1+(x2-x1)*q,y1+(y2-y1)*q+Math.sin(q*3.1416)*sag]};for(let i=0;i<n;i++){const[a,b]=P(i),[c,d]=P(i+1);stroke([a,b,c,d],K,1.5);poly(['#e3242b','#ffe135','#1c78f0','#18a84a'][i%4],[a+1,b+1,c-1,d+1,(a+c)/2,(b+d)/2+10],K,1)}};
/* landmarks: each sits with its feet at (0,0) */
const LM={
 11(){curve(-6,0,[[0,-40]],null,K,4);stroke([-6,0,2,-38],'#e9c48a',2);curve(-30,-32,[[-22,-62,6,-62],[30,-56,34,-28],[18,-40,10,-34],[0,-44,-10,-37],[-20,-44,-30,-32]],'#e3242b');curve(-10,-37,[[-2,-60,6,-62],[12,-52,10,-34],[0,-44,-10,-37]],'#fff6df');
  [[-30,-2],[-21,4],[-13,-2],[18,3],[27,-3]].forEach(([a,b])=>oval(a,b,3,4.4,'#b77a3e',null,0,.4));curve(16,-8,[[18,-20,28,-16],[36,-10,30,-4]],'#ff8fb1');oval(22,-6,6,5,'#ffb3c8',K,1.4)},
 12(){box(-28,-26,56,24,4,'#1c9ea8',K,2);[-18,18].forEach(a=>{oval(a,0,7,7,'#3a2438',K,2);oval(a,0,2.5,2.5,'#fff',null)});curve(-32,-44,[[0,-62,32,-44]],'#fff6df');[-20,0,20].forEach(a=>stroke([a*.4,-52,a*1.25,-44],'#e3242b',5));stroke([-28,-44,-28,-26],K,2);stroke([28,-44,28,-26],K,2);
  poly('#dff3ff',[-9,-44,9,-44,5,-27,-5,-27]);poly('#8a4fbf',[-8,-40,8,-40,6,-34,-6,-34],K,1);poly('#ffb020',[-6,-34,6,-34,5,-29,-5,-29],K,1);oval(0,-45,9,5,'#fff',K,1.4);oval(2,-49,4,3.5,'#8a4fbf',K,1.2)},
 13(){box(-20,-24,40,7,2,'#c98a4b',K,2);stroke([-14,-18,-16,0],K,5);stroke([14,-18,16,0],K,5);oval(-4,-27,8,3,'#fff6df',K,1.4);
  curve(-40,4,[[-34,-16,-18,-8],[-8,2,4,-10],[18,-24,30,-12],[40,-4,30,-2],[36,6,42,8],[0,14,-40,4]],'#2fb6d8');stroke([-30,0,-18,-4,-8,3,6,-2,16,4],'#fff',2.4);[[30,-22],[-32,-20],[38,-12]].forEach(([a,b])=>oval(a,b,2.4,3.4,'#bfeeff',K,1))},
 14(){box(-18,-52,36,50,5,'#6b3fa0',K,2.4);box(-13,-46,26,18,2,'#8fe8ff',K,1.8);stroke([-9,-40,3,-40],'#e3242b',2);stroke([-9,-34,8,-34],K,1.6);[-8,8].forEach(a=>{oval(a,-16,6,6,'#2a0f1f',K,1.5);oval(a,-16,2.4,2.4,'#ff8fb1',null)});
  stroke([20,-6,30,-30],K,4);oval(31,-33,5,5,'#c9d0dc',K,1.6);[[-30,-42],[30,-56],[-26,-62]].forEach(([a,b],i)=>{oval(a,b,4,3,'#ffe135',K,1.4,-.4);stroke([a+3.5,b,a+3.5,b-12,a+9,b-9],K,2.2)})},
 15(){curve(-44,2,[[-20,-6,0,2],[22,10,44,2],[30,14,0,13],[-30,14,-44,2]],'#2fb6d8');bangka(-12,-6,.75,'#e3242b');bangka(17,2,.6,'#18a84a');stroke([32,-6,32,-56],K,3);for(let i=0;i<4;i++)for(let j=0;j<3;j++)box(33+i*6,-56+j*6,6,6,0,(i+j)%2?K:'#fff',null);box(33,-56,24,18,0,null,K,1.6)},
 16(){box(-26,-22,52,14,3,'#4a4458',K,2);stroke([-18,-8,-22,2],K,4);stroke([18,-8,22,2],K,4);[-16,-6,4,14].forEach(a=>stroke([a,-22,a+4,-10],'#ff6a1f',2));
  curve(-24,-28,[[-6,-44,16,-30],[28,-40],[27,-20],[16,-26],[-4,-14,-24,-28]],'#c9d6e3');oval(-15,-30,2.4,2.4,K,null);stroke([-6,-34,-2,-24],K,1.6);stroke([4,-34,8,-25],K,1.6);[-12,6].forEach((a,i)=>stroke([a,-44,a+5,-52,a,-60],'#fff6dfcc',3))},
 17(){stroke([-20,2,-20,-56],K,4);stroke([-20,2,-20,-56],'#e9c48a',1.8);poly('#e3242b',[-19,-57,2,-54,2,-42,-19,-39]);poly('#fff6df',[2,-54,18,-51,18,-45,2,-42]);poly('#e3242b',[18,-51,30,-49,30,-47,18,-45]);
  [[8,-22,.3],[26,-30,-.4],[30,-8,.15]].forEach(([a,b,r])=>{g.save();g.translate(a,b);g.rotate(r);box(-7,-9,14,18,1,'#fff',K,1.5);[-4,0,4].forEach(y=>stroke([-4,y,4,y],'#8d7aa8',1.2));g.restore()});stroke([-12,-20,0,-23,8,-19],'#fff',2.2);stroke([-10,-10,6,-13,18,-10],'#fff',2.2)},
 18(){stroke([16,2,16,-54],K,5);stroke([16,2,16,-54],'#a9713d',2.4);poly('#fff6df',[4,-54,34,-54,40,-48,34,-42,4,-42]);poly('#ffe135',[28,-38,-2,-38,-8,-32,-2,-26,28,-26]);
  box(-30,-30,36,24,5,'#3f3b66',K,2.2);box(-22,-36,14,7,2,'#3f3b66',K,2);oval(-12,-18,9,9,'#8fe8ff',K,2.2);oval(-15,-21,2.6,2.6,'#fff',null);oval(0,-25,2.6,2.6,'#ffe135',K,1);[[-32,-46],[-12,-50]].forEach(([a,b])=>{stroke([a-5,b,a+5,b],'#fff',2.4);stroke([a,b-5,a,b+5],'#fff',2.4)})},
 19(){curve(-42,-18,[[40,-18],[30,2],[-32,2]],'#fff6df');box(-42,-8,80,5,1,'#e3242b',null);box(-28,-34,48,16,3,'#fff6df',K,2);[-20,-8,4].forEach(a=>box(a,-30,8,7,2,'#8fe8ff',K,1.3));box(4,-48,11,15,2,'#e3242b',K,2);box(4,-48,11,4,1,K,null);[[18,-54,6],[28,-60,8],[40,-64,9]].forEach(([a,b,r])=>oval(a,b,r,r*.8,'#d9d3ea',K,1.4));stroke([-46,5,-30,2,-14,6,2,3,18,6,34,3],'#fff',2.4)},
 20(){[[-30,-56,'#ffe135'],[30,-62,'#ff8fb1'],[2,-72,'#8fe8ff']].forEach(([a,b,c])=>{for(let i=0;i<8;i++){const q=i*.785;stroke([a+Math.cos(q)*5,b+Math.sin(q)*5,a+Math.cos(q)*13,b+Math.sin(q)*13],c,2.6)}});
  stroke([-36,2,-36,-40],K,3.5);stroke([36,2,36,-40],K,3.5);flags(-36,-40,36,-40,8,6);box(-24,-20,48,18,3,'#e3242b',K,2);txt('FIESTA',0,-11,11,'#ffe135',3);
  poly('#ffe135',[0,-52,4,-43,14,-43,6,-37,9,-27,0,-33,-9,-27,-6,-37,-14,-43,-4,-43],K,1.8)}};
const NAMES={11:'Sand Between Toes',12:'Halo-Halo Hour',13:'High Tide',14:'Videoke Corner',15:'Regatta Night',16:'Fresh Catch',17:'Sea Breeze',18:'Turista',19:'Ferry Arrival',20:'Baybayin Fiesta'};
/* country → area → level, so another country can be added later */
const MAP={ph:{shore:{title:'BAYBAYIN SHORE',levels:[11,12,13,14,15],spots:[[96,240],[246,178],[400,250],[554,172],[700,232]]},
                pier:{title:'BAYBAYIN PIER',levels:[16,17,18,19,20],spots:[[100,232],[248,170],[400,246],[552,176],[704,226]]}}};
function scenery(area){const pier=area==='pier',sky=g.createLinearGradient(0,0,0,150);(pier?['#1d1248','#5a2072','#d8486a','#ff9a47']:['#3a2270','#a32f74','#ff6a3d','#ffc14f']).forEach((c,i)=>sky.addColorStop(i/3,c));g.fillStyle=sky;g.fillRect(0,0,800,150);
 const sx=pier?150:610;g.fillStyle='#fff3a81a';for(let i=0;i<18;i++){const a=3.1416+i/18*3.1416;g.beginPath();g.moveTo(sx,148);g.lineTo(sx+Math.cos(a)*700,148+Math.sin(a)*700);g.lineTo(sx+Math.cos(a+.08)*700,148+Math.sin(a+.08)*700);g.fill()}
 curve(sx-52,148,[[sx-52,80,sx+52,80,sx+52,148]],'#ffe135',null);
 const sea=g.createLinearGradient(0,148,0,360);['#ff8a5c','#7a3f8f','#24286a'].forEach((c,i)=>sea.addColorStop(i/2,c));g.fillStyle=sea;g.fillRect(0,148,800,212);stroke([0,148,800,148],K,2);
 for(let i=0;i<46;i++){const x=(i*173)%800,y=156+(i*59)%190;stroke([x,y,x+10+i%4*5,y],i%3?'#ffffff38':'#ffd23f66',2)}
 if(!pier){curve(0,196,[[90,160,200,200],[300,240,420,196],[520,158,640,200],[730,226,800,196],[800,360],[0,360]],'#f5cd7e',K,3);curve(0,196,[[90,160,200,200],[300,240,420,196],[520,158,640,200],[730,226,800,196]],null,'#fff',3);
  for(let i=0;i<70;i++)oval((i*131)%800,232+(i*47)%122,1.6,1.2,'#d9a653',null);
  curve(0,148,[[40,104,96,148]],'#5b2a66');curve(380,148,[[420,126,470,148]],'#5b2a66');nipa(176,160,.8);nipa(330,156,.65);palm(30,216,1.15);palm(774,160,.9);palm(628,352,.75);bangka(282,150,.8);bangka(720,120,.55,'#1c78f0');nipa(208,352,.85);bangka(80,330,.9,'#18a84a')}
 else{curve(0,200,[[800,192],[800,360],[0,360]],'#9a5b3c',K,3);for(let y=214;y<360;y+=17)stroke([0,y,800,y-5],'#6e3a2a',2);for(let i=0;i<40;i++)stroke([(i*97)%800,210+(i*41)%140,(i*97)%800,222+(i*41)%140],'#6e3a2a',1.6);
  for(let x=18;x<800;x+=87){box(x-5,188,10,22,2,'#5a2d24',K,1.6)}
  [[30,70,190,76],[230,84,380,72]].forEach(a=>{stroke([a[0],a[1],(a[0]+a[2])/2,a[1]+20,a[2],a[3]],K,1.4);for(let i=1;i<5;i++){const x=a[0]+(a[2]-a[0])*i/5,y=a[1]+(i%4===0?4:14)+10;oval(x,y,7,9,'#ffb020',K,1.6);oval(x,y,2.6,5,'#fff3a8',null);box(x-3,y-11,6,3,1,K,null)}});
  nipa(60,330,.9);box(130,306,64,22,3,'#4a8fc0',K,2);[144,162,180].forEach(x=>{oval(x,314,8,4,'#c9d6e3',K,1.4);poly('#c9d6e3',[x+7,314,x+13,309,x+13,319])});bangka(470,160,.7,'#e3242b');
  /* beyond: teaser only */
  g.save();g.translate(640,70);curve(-22,0,[[14,-4],[22,0,14,4],[-18,3]],'#fff6df');poly('#e3242b',[-2,-3,-10,-16,-4,-16,8,-3]);poly('#e3242b',[-18,0,-25,-9,-20,-9,-12,0]);g.restore();stroke([560,76,576,75,592,74],'#ffffffaa',2);txt('BEYOND…',694,70,13,'#ffd9a0',3)}}
function road(pts,openTo){const path=()=>{g.moveTo(-20,pts[0][1]+12);let px=-20,py=pts[0][1]+12;[...pts,[820,pts[4][1]+2]].forEach(([x,y])=>{g.bezierCurveTo(px+60,py,x-60,y,x,y);px=x;py=y})};
 [[K,30],['#c78f55',24],['#fff6df',0]].forEach(([c,w])=>{if(w)shape(null,()=>path(),c,w)});g.setLineDash([11,10]);shape(null,path,K,7);shape(null,path,'#ffe135',3.6);g.setLineDash([])}
function padlock(x,y){stroke([x-6,y-2,x-6,y-9],K,6);shape(null,()=>g.arc(x,y-8,6,3.14,6.28),K,6);stroke([x+6,y-2,x+6,y-9],K,6);shape(null,()=>g.arc(x,y-8,6,3.14,6.28),'#d9d3ea',2.6);box(x-11,y-3,22,17,3,'#ffd23f',K,2.2);curve(x+1,y,[[x+7,y+7,x,y+11],[x-7,y+7,x+1,y]],'#e3242b',K,1)}
function card(x,y,n,state,stars){const w=132,open=state!=='lock';g.save();g.translate(x,y);g.transform(1,0,-.08,1,0,0);
 box(-w/2+4,6+4,w,34,4,K,null);box(-w/2,6,w,34,4,state==='now'?'#ff5a1f':open?'#fff6df':'#c9bdd6',K,3);
 box(-w/2-6,0,30,24,4,state==='now'?'#ffe135':open?'#ffe135':'#8d7aa8',K,3);txt(String(n),-w/2+9,13,16,open?K:'#fff',0);
 txt(NAMES[n],14,!stars?23:17,NAMES[n].length>16?11:NAMES[n].length>14?12:13.5,state==='now'?'#fff':K,0);
 if(stars)txt('★'.repeat(stars)+'☆'.repeat(2-stars),14,32,12,"#e3a400",2.5);
 if(stars){g.rotate(-.12);box(w/2-36,-7,44,14,3,'#e3242b',K,2);txt('CLEAR!',w/2-14,0,10,'#fff',0)}g.restore()}
function page(area,prog,opts={}){const A=MAP.ph[area],grey=!!opts.banner;if(grey)g.filter='grayscale(.95) brightness(.85)';scenery(area);road(A.spots);
 A.levels.forEach((n,i)=>{const[x,y]=A.spots[i],st=n<prog.next?'done':n===prog.next?'now':'lock';
  g.save();if(st==='lock'&&!grey)g.filter='grayscale(1) brightness(.82)';oval(x,y+2,44,11,st==='lock'?'#b9aacb':'#ffe9b0',K,2);g.translate(x,y);g.scale(1.08,1.08);LM[n]();g.restore();
  card(x,y+8,n,st,st==='done'?(prog.stars[n]||0):0);if(st==='lock')padlock(x+38,y-34);if(st==='now'){poly('#e3242b',[x-11,y-92,x+11,y-92,x,y-76],K,2.5);txt('NEXT',x,y-101,13,'#ffe135',4)}});
 g.filter='none';if(opts.bare)return;
 txt(A.title,400,30,32,'#ffe135',7);const got=A.levels.reduce((a,n)=>a+(prog.stars[n]||0),0);
 const pill=(x,y,w,h,s,fill,col,sz=15)=>{g.save();g.translate(x,y);g.transform(1,0,-.12,1,0,0);box(-w/2+4,-h/2+4,w,h,3,K,null);box(-w/2,-h/2,w,h,3,fill,K,3);txt(s,0,1,sz,col,0);g.restore()};
 pill(400,61,190,22,`★ ${got} / 10   ·   Savings ₱2,450`,'#fff6df',K,13);
 pill(330,336,120,30,'Shop','#ff5a1f','#fff');pill(470,336,120,30,'Main menu','#fff6df',K);
 pill(62,30,96,30,area==='shore'?'◀ Town':'◀ Shore','#fff6df',K);pill(738,30,96,30,area==='shore'?'Pier ▶':'Beyond ▶',area==='pier'?'#c9bdd6':prog.next>15?'#ffe135':'#c9bdd6',K);
 if(opts.banner){g.fillStyle='#12081f66';g.fillRect(0,76,800,36);txt(opts.banner,400,94,19,'#fff',5)}}
window.render=(kind)=>{const wide=kind==='road',c=document.createElement('canvas');c.width=wide?3200:1600;c.height=720;const keep=g;g=c.getContext('2d');g.scale(2,2);
 const stars={11:2,12:1,13:2,14:2,15:1,16:2,17:1,18:2,19:2,20:2};
 if(wide){['shore','pier'].forEach((a,i)=>{g.save();g.translate(i*800,0);g.beginPath();g.rect(0,0,800,360);g.clip();page(a,{next:21,stars},{bare:true});g.restore()});txt('BAYBAYIN SHORE',400,36,34,'#ffe135',7);txt('BAYBAYIN PIER',1200,36,34,'#ffe135',7)}
 else if(kind==='shore')page('shore',{next:13,stars:{11:2,12:1}});
 else if(kind==='locked')page('pier',{next:13,stars:{}},{banner:'Clear Level 15 to open the Pier'});
 else page('pier',{next:18,stars:{16:2,17:1}});
 g=keep;return c.toDataURL()};

```

claude_agent_03
