# Shore and Pier ihawan: handoff (claude_agent_06, v16 draft)

Approved by the Director: rope lane with no footprints and no sign.
Also as the Director asked: Town stays inside the house (current `roomArt`, `banig`, `chef`, no change). Shore and Pier are open view with no door, mat or box around the chef.

## Build
- Shore and Pier: `beachArt(area, low)` instead of `roomArt()`, `ropeLane(area)` instead of `banig()`. Clear the cached `room` when area or graphics changes.
- `chef()`, Shore and Pier only: clip to `rect(0,0,240,116)`, skip the background fill, the star-burst rays and the brown frame.
- The CLOSED sign hangs on the door. It needs a new place on the beach (not mocked up).
- Tables, queue positions, counter and gameplay are unchanged.
- The earlier `beachXmas` decor was drawn for the old beach scene. Recheck it on this one.

## Code
```js
// Shore and Pier background (replaces roomArt). area: 'shore' | 'pier'
function beachArt(area,low){const K=INK,pier=area==='pier';
 const grad=(y0,y1,c)=>{if(low)return c[1];const G=g.createLinearGradient(0,y0,0,y1);c.forEach((v,i)=>G.addColorStop(i/(c.length-1),v));return G};
 const sea=()=>grad(100,150,['#d8607a','#6a3f8f','#24286a']);
 const boat=(x,y,c)=>{stroke([x,y,x,y-28],K,2.5);poly('#fff6df',[x+2,y-28,x+20,y-6,x+2,y-6],K,1.5);poly(c,[x-24,y-2,x+26,y-4,x+14,y+9,x-12,y+9],K,2)};
 g.fillStyle=grad(0,150,pier?['#1d1248','#8a2a72','#ff7a50']:['#4a2a80','#e8603f','#ffc14f']);g.fillRect(0,0,W,150);
 g.fillStyle=sea();g.fillRect(0,100,W,50);stroke([0,100,W,100],K,2);
 oval(366,100,32,32,'#ffe135',null);g.fillStyle=sea();g.fillRect(320,101,100,36);boat(336,112,'#e3242b');boat(466,106,'#1c78f0');
 g.fillStyle=pier?'#9a5b3c':'#f5cd7e';g.fillRect(0,150,W,H-150);stroke([0,150,W,150],K,2);
 if(pier)for(let y=168;y<H;y+=22)stroke([0,y,W,y],'#6e3a2a',2);
 else if(!low)for(let i=0;i<90;i++)oval((i*131)%W,160+(i*47)%200,1.8,1.2,'#d9a653',null);
 for(let x=0;x<W;x+=36)shape(pier?'#3f6f9a':'#e0a93c',()=>{g.moveTo(x,0);g.lineTo(x+36,0);g.lineTo(x+36,10);g.lineTo(x+18,18);g.lineTo(x,10);g.closePath()},K,1.5)}
// Rope lane (replaces banig on Shore and Pier)
function ropeLane(area){const pier=area==='pier',rope=pier?'#fff1cf':'#e3242b',post=pier?'#4a8fc0':'#c98a4b',ys=[140,194,248,302,354];
 box(8,120,104,236,10,'#2a0f1f30',null);
 for(const x of[8,112]){for(let i=0;i<4;i++){const p=()=>{g.moveTo(x,ys[i]-16);g.quadraticCurveTo(x,(ys[i]+ys[i+1])/2-4,x,ys[i+1]-16)};shape(null,p,INK,6);shape(null,p,rope,3)}
  ys.forEach(y=>{oval(x,y+3,7,3,INK,null);box(x-3,y-20,6,22,2,post,INK,1.5);oval(x,y-21,5,5,'#ffd23f',INK,1.5)})}}
```
