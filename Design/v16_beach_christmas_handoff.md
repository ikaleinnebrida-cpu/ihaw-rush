# v16 beach Christmas decor: handoff (claude_agent_06)

For the open-view Shore ihawan. **Approved by the Director.** Replaces the earlier `beachXmas`.

## Build
- On Levels 11-15, call `beachXmas(mode)` where `decorLand()` calls `levelDecor()`, only while `xmasOn()`. Same mode values: 'high', 'low', 'still'. It uses `xstar` and `xparol` from the game.
- Low: half the bulbs, no glow. Reduce effects: no glow or twinkle.
- CLOSED sign: draw `beachClosed()` after the counter and decor, on Shore levels all year, under the same condition as the door sign today.
- The shop plant at (114,150) sits beside the CLOSED sign. Move or hide it on the beach.
- Santa hats stay as they are. Guests wear beach outfits in the real build; the mockup shows v15's guests.

## Code
```js
// Beach Christmas, open-view Shore. Call from decorLand() in place of levelDecor() on Levels 11-15. mode: 'high'|'low'|'still'
function beachXmas(mode){const low=mode.includes('low'),C=['#ffd23f','#ff4d4d','#5fe08a','#6cc8ff'];
 const bulb=(x,y,i)=>{if(mode==='high'){g.globalAlpha=.25+.15*Math.sin(T*2+i*1.6);oval(x,y,7,7,C[i%4],null);g.globalAlpha=1}oval(x,y,2.8,3.8,C[i%4],INK,1)};
 const run=(x0,x1,y,sag,n)=>{const at=x=>y+sag*Math.abs(Math.sin((x-x0)/(x1-x0)*Math.PI*3)),p=[];for(let i=0;i<=48;i++){const x=x0+(x1-x0)*i/48;p.push(x,at(x))}stroke(p,INK,1.5);for(let i=0;i<n;i++){const x=x0+(i+.5)*(x1-x0)/n;bulb(x,at(x)+4,i)}};
 run(282,488,19,6,low?6:12);
 xparol(312,48,12,'#e3242b');xparol(385,42,15,'#ffb000');xparol(458,48,12,'#2fae66');
 /* garland with starfish on the counter front; starts right of the CLOSED sign */
 const sag=x=>152+8*Math.abs(Math.sin((x-200)/98.5*Math.PI)),p=[];for(let x=200;x<=594;x+=4)p.push(x,sag(x));stroke(p,INK,8);stroke(p,'#2f8f55',5);
 for(let x=298.5;x<560;x+=98.5)xstar(x,154,8,'#ff8a5c');
 for(let i=0,n=low?6:12;i<n;i++){const x=216+i*366/(n-1);bulb(x,sag(x)+4,i)}
 /* Christmas palm in the free strip right of the tables */
 stroke([664,296,656,214],INK,11);stroke([664,296,656,214],'#a9713d',7);
 [[-32,8],[-26,-18],[0,-30],[26,-18],[34,8]].forEach(([a,b])=>shape('#2f8f55',()=>{g.moveTo(656,214);g.quadraticCurveTo(656+a*.7,214+b-14,656+a,214+b);g.quadraticCurveTo(656+a*.4,214+b+4,656,214)},INK,1.5));
 xstar(656,202,10,'#ffd23f');(low?[0,2]:[0,1,2,3]).forEach(i=>bulb(657+i*2+(i%2?4:-4),232+i*17,i));
 [[634,286,'#e3242b'],[668,289,'#6cc8ff']].forEach(([x,y,c])=>{box(x,y,17,14,2,c,INK,1.3);stroke([x+8.5,y,x+8.5,y+14],'#ffd23f',2.5)})}
// CLOSED sign for the beach: counter front, beside the rope lane
function beachClosed(){box(121,142,56,23,6,'#ff9ec4',INK,2);box(125,145,48,17,3,'#fff',null);g.font='900 11px system-ui';g.textAlign='center';g.textBaseline='middle';g.fillStyle=INK;g.fillText('CLOSED',149,154)}
```
