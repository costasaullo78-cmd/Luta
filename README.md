# Luta
Jogo de luta
<meta charset="utf-8">
<title>Duelo no Telhado</title>
<meta name="claude:search" content="Jogo de luta 3D para teclado, contra o computador ou em 2 jogadores. Dois lutadores, Brasa e Maré, trocam socos, chutes, defesas e golpes especiais num telhado ao anoitecer, em melhor de 3 rounds.">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<style>
[hidden]{display:none!important}
:root{color-scheme:dark;--fundo:#0b0918;--painel:#201d42e8;--texto:#f3efff;--borda:#aaa4d0;--brasa:#ff7a2f}
html,body{height:100%;margin:0;overflow:hidden;background:var(--fundo);color:var(--texto);font-family:system-ui,sans-serif}
#arena{position:fixed;top:0;left:0;width:100%;height:100%;overflow:hidden;background:var(--fundo);transform-origin:0 0;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;touch-action:none}
canvas{position:absolute;inset:0;width:100%;height:100%}
#c{object-fit:contain;pointer-events:none}
button{font:700 15px system-ui;padding:10px 18px;border:2px solid var(--borda);border-radius:10px;background:var(--painel);color:var(--texto);cursor:pointer;touch-action:none}
button:hover,button:focus-visible{border-color:var(--brasa);outline:none}
.tela{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;gap:10px;padding:3% 12px}
#menu{justify-content:space-between;padding-bottom:58px;box-sizing:border-box}
#menu strong{font:italic 900 46px/1 Impact,"Arial Black",sans-serif;text-transform:uppercase;text-align:center;color:#ffb14d;text-shadow:0 0 18px #ff3fb4,3px 3px 0 #14122b}
.linha{display:flex;flex-wrap:wrap;gap:8px;justify-content:center}
#fim{justify-content:flex-end;padding-bottom:6%;pointer-events:none}
#fim button{pointer-events:auto}
#cantos{position:absolute;right:10px;bottom:10px;display:flex;gap:8px;z-index:3}
#cantos button{width:36px;height:36px;padding:0;border-radius:50%;opacity:.5}
.toque #cantos{right:auto;left:50%;transform:translateX(-50%)}
.painel{z-index:4;background:#0b0918f2;justify-content:safe center;overflow:auto;touch-action:pan-y}
.painel p{max-width:560px;margin:0;line-height:1.45;text-align:center}
.pad{position:absolute;bottom:12px;display:flex;gap:8px;z-index:2}
.pad button{width:54px;height:54px;padding:0;border-radius:50%;font-size:13px;opacity:.6}
.pad button.on{opacity:1;background:var(--brasa)}
#m0{left:12px}#a0{right:12px}
.dois .pad button{width:44px;height:44px;font-size:11px}
.dois #a0{right:auto;left:12px;bottom:64px}
.dois #m1{right:12px}.dois #a1{right:12px;bottom:64px}
</style>
<div id="arena">
<canvas id="c3" aria-label="Arena de luta em 3D"></canvas><canvas id="c" width="960" height="540"></canvas>
<div id="menu" class="tela"><strong>Duelo no Telhado</strong>
<div class="linha"><button id="b1">Jogar contra o computador</button><button id="b2">2 jogadores</button></div>
<div class="linha"><button id="bn">Dificuldade: Normal</button></div></div>
<div id="fim" class="tela" hidden><div class="linha"><button id="br">Revanche</button><button id="bm2">Menu</button></div></div>
<div id="m0" class="pad" hidden></div><div id="a0" class="pad" hidden></div><div id="m1" class="pad" hidden></div><div id="a1" class="pad" hidden></div>
<div id="cantos"><button id="bi" aria-label="Instruções">?</button><button id="bc" aria-label="Opções e pausa">⚙</button></div>
<div id="ajuda" class="tela painel" hidden>
<p><b>Toque:</b> use os botões na tela. ◀ ▶ andam, ▲ pula, ▼ defende.</p>
<p><b>Teclado, jogador 1:</b> A D andam, W pula, S defende, F soco, G chute, H especial.<br><b>Jogador 2:</b> setas, J soco, K chute, L especial.</p>
<p><b>Golpes:</b> defender + soco dá o gancho. Defender + chute dá a rasteira. Chute no ar ataca pulando. Aperte soco de novo ao acertar para fazer combo. Dois toques numa direção avançam rápido. O especial gasta metade da barra de energia.</p>
<p>Vence quem ganhar 2 rounds.</p>
<button class="fechar">Voltar</button></div>
<div id="opcoes" class="tela painel" hidden>
<div class="linha"><button class="bg">Gráficos: altos</button><button id="bv">Visual: Cinema</button><button id="bs">Som: ligado</button></div>
<div class="linha"><button id="bf">Tela cheia</button><button id="bm">Menu principal</button><button class="fechar">Continuar</button></div></div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/CopyShader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/LuminosityHighPassShader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/EffectComposer.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/RenderPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/ShaderPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/UnrealBloomPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/objects/Reflector.js"></script>
<script>addEventListener("error",()=>{const a=document.getElementById("arena");if(a&&!a.dataset.erro){a.dataset.erro=1;a.insertAdjacentHTML("beforeend",'<p style="position:absolute;inset:auto 12px 12px;background:#000c;color:#fff;padding:8px">O 3D não carregou. Verifique a internet e se o navegador tem WebGL ativado.</p>')}});</script>
<script>
const cv=document.getElementById('c'),g=cv.getContext('2d'),$=id=>document.getElementById(id);
const CHAO=460,GRAV=.9;
const GOLPES={
 soco:{ini:5,ativo:4,fim:10,alc:88,y:-145,dano:5,emp:5},
 soco2:{ini:5,ativo:4,fim:11,alc:92,y:-140,dano:6,emp:6},
 soco3:{ini:8,ativo:5,fim:18,alc:98,y:-125,dano:9,emp:13,derruba:true},
 chute:{ini:11,ativo:6,fim:17,alc:112,y:-105,dano:11,emp:12},
 gancho:{ini:9,ativo:6,fim:22,alc:80,y:-150,dano:12,emp:6,derruba:true,sobe:-11},
 rasteira:{ini:10,ativo:7,fim:20,alc:115,y:-20,dano:8,emp:6,derruba:true},
 aereo:{ini:6,ativo:18,fim:8,alc:100,y:-75,dano:10,emp:11},
 especial:{ini:20,ativo:2,fim:24,alc:0,y:-120,dano:18,emp:14,derruba:true}};
const CTRL=[{e:'KeyA',d:'KeyD',p:'KeyW',b:'KeyS',soco:'KeyF',chute:'KeyG',especial:'KeyH'},
 {e:'ArrowLeft',d:'ArrowRight',p:'ArrowUp',b:'ArrowDown',soco:'KeyJ',chute:'KeyK',especial:'KeyL'}];
const NIVEIS=[{nome:'Fácil',pausa:24,defesa:.2,ataque:.4},{nome:'Normal',pausa:13,defesa:.5,ataque:.65},{nome:'Difícil',pausa:6,defesa:.8,ataque:.85}];
let teclas={},novas={},lut,tiros=[],faiscas=[],modo=1,nivel=1,estado='menu',tempo=3600,espera=0,round=1,msg='',pausa=false,som=true,ac,iaT=0,iaCmd={},tremor=0,parar=0,quadro=0;

function bip(f,d,t='square',vol=.08){if(!som)return;try{ac=ac||new AudioContext();const o=ac.createOscillator(),v=ac.createGain();o.type=t;o.frequency.setValueAtTime(f,ac.currentTime);o.frequency.exponentialRampToValueAtTime(f/2+1,ac.currentTime+d);v.gain.setValueAtTime(vol,ac.currentTime);v.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(v).connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
function musica(){if(estado=='menu'||pausa||quadro%13)return;const p=quadro/13%16;
 if(p%4==0)bip(110,.14,'sine',.12);if(p%4==2)bip(1800,.03,'square',.012);bip([55,55,65,55,73,55,65,49][p>>1],.11,'sawtooth',.025)}

function novo(i){return{i,x:i?650:310,y:CHAO,vx:0,vy:0,dir:i?-1:1,vida:100,rastro:100,en:0,golpe:null,t:0,acertou:false,atordoado:0,caido:0,defende:false,vit:0,passo:0,combo:0,comboT:0,dash:0,dashD:0,toque:{},fila:null,nome:i?'Maré':'Brasa',cor:i?'#2fd0c0':'#ff7a2f'}}
function iniciar(m){modo=m;lut=[novo(0),novo(1)];round=1;pausa=false;$('menu').hidden=true;novoRound()}
function novoRound(){lut=lut.map(l=>Object.assign(novo(l.i),{vit:l.vit}));tiros=[];faiscas=[];tempo=3600;espera=170;estado='intro';msg='';parar=0;teclas={};novas={}}
function menu(){estado='menu';pausa=false;lut=[novo(0),novo(1)];tiros=[];faiscas=[];$('menu').hidden=false}

function ia(eu,o){
 if(--iaT>0)return iaCmd;
 const n=NIVEIS[nivel];iaT=n.pausa*(.6+Math.random()*.8);
 const dist=Math.abs(o.x-eu.x),c={},r=Math.random(),para=o.x>eu.x?'d':'e',foge=para=='d'?'e':'d';
 if((o.golpe&&dist<140||tiros.some(t=>t.dono!=eu.i&&Math.abs(t.x-eu.x)<180))&&r<n.defesa)c.b=true;
 else if(eu.en>=50&&dist>260&&r<n.ataque)c.especial=true;
 else if(dist>110){c[para]=true;if(r<.08)c.p=true}
 else if(r<n.ataque){const q=Math.random();if(q<.45)c.soco=true;else if(q<.7)c.chute=true;else if(q<.85){c.b=true;c.soco=true}else{c.b=true;c.chute=true}}
 else if(r>.85)c[foge]=true;
 return iaCmd=c}

function comando(l){
 if(l.i==1&&modo==1){const c=ia(l,lut[0]),r={...c};delete c.soco;delete c.chute;delete c.especial;delete c.p;return r}
 const k=CTRL[l.i];return{e:teclas[k.e],d:teclas[k.d],b:teclas[k.b],p:novas[k.p],soco:novas[k.soco],chute:novas[k.chute],especial:novas[k.especial],te:novas[k.e],td:novas[k.d]}}

function atacar(a,v,m,dir){
 if(v.caido||v.vida<=0)return false;
 const bloq=v.defende&&v.dir==-dir&&!v.golpe,d=bloq?Math.ceil(m.dano*.15):m.dano;
 v.vida=Math.max(0,v.vida-d);v.vx=dir*(bloq?m.emp*.6:m.emp);
 if(!bloq){a.combo=a.comboT>0?a.combo+1:1;a.comboT=45;v.atordoado=18;v.golpe=null;
  if(m.sobe)v.vy=m.sobe;
  if(m.derruba||v.y<CHAO||v.vida<=0){v.caido=70;if(v.y>=CHAO&&!m.sobe)v.vy=-6}}
 a.en=Math.min(100,a.en+d*1.6);v.en=Math.min(100,v.en+d*.9);
 for(let n=0;n<(bloq?8:26);n++)faiscas.push({x:v.x-dir*20,y:v.y+m.y,vx:(Math.random()-.5)*14,vy:(Math.random()-.6)*13,v:22,cor:bloq?'#9fd8ff':n%3?'#ffd24d':'#ff5a2a'});
 tremor=bloq?3:d+3;parar=bloq?3:4+(d>8?4:0);bip(bloq?600:d>8?90:150,.14,bloq?'triangle':'sawtooth',.14);return true}

function golpear(l,g1){l.golpe=g1;l.t=0;l.acertou=false;l.fila=null;if(g1=='especial'){l.en-=50;bip(200,.35,'sawtooth')}else bip(320,.05,'triangle')}

function mover(l,o,c){
 const noChao=l.y>=CHAO;
 l.rastro=Math.max(l.vida,l.rastro-.4);if(l.comboT>0&&!o.atordoado)l.comboT--;
 if(noChao&&!l.golpe&&!l.atordoado&&!l.caido)l.dir=o.x>=l.x?1:-1;
 l.defende=false;
 for(const [k,s] of[['te',-1],['td',1]])if(c[k]){if(quadro-(l.toque[k]||-99)<15&&noChao&&!l.golpe&&!l.caido){l.dash=11;l.dashD=s;bip(240,.1,'sine')}l.toque[k]=quadro}
 if(l.caido){if(noChao&&l.vida>0)l.caido--;l.atordoado=0;if(noChao)l.vx*=.85}
 else if(l.atordoado>0){l.atordoado--;if(noChao)l.vx*=.86}
 else if(l.golpe){
  const m=GOLPES[l.golpe];l.t++;
  if(c.soco)l.fila='soco';if(c.chute)l.fila='chute';
  if(l.golpe=='especial'&&l.t==m.ini){tiros.push({x:l.x+l.dir*70,y:l.y+m.y,dir:l.dir,dono:l.i,cor:l.cor});bip(420,.4,'sawtooth',.12)}
  else if(!l.acertou&&m.alc&&l.t>=m.ini&&l.t<m.ini+m.ativo){
   const dx=(o.x-l.x)*l.dir,hy=l.y+m.y;
   if(dx>-10&&dx<m.alc+24&&hy>o.y-185&&hy<o.y+5)l.acertou=atacar(l,o,m,l.dir)}
  if(l.acertou&&l.fila&&l.t>=m.ini+m.ativo){
   const prox=l.fila=='soco'?{soco:'soco2',soco2:'soco3'}[l.golpe]:l.golpe.startsWith('soco')?'chute':null;
   if(prox)golpear(l,prox)}
  if(l.golpe&&l.t>=GOLPES[l.golpe].ini+GOLPES[l.golpe].ativo+GOLPES[l.golpe].fim)l.golpe=null;
  if(noChao)l.vx*=.8}
 else{
  l.defende=!!c.b&&noChao;
  let g1=c.especial&&l.en>=50?'especial':c.chute?(!noChao?'aereo':c.b?'rasteira':'chute'):c.soco?(c.b&&noChao?'gancho':'soco'):null;
  if(g1){golpear(l,g1);if(g1=='soco'&&noChao)l.vx=l.dir*3}
  else if(noChao){l.vx=l.defende?0:((c.d?1:0)-(c.e?1:0))*((c.d?1:-1)==l.dir?4.6:3.6);if(c.p&&!l.defende){l.vy=-17;l.vx*=1.3;bip(300,.09,'sine')}}}
 if(l.dash>0){l.dash--;if(!l.golpe&&!l.atordoado)l.vx=l.dashD*13}
 l.vy+=GRAV;l.x+=l.vx;l.y+=l.vy;
 if(l.y>=CHAO){if(l.vy>8)bip(70,.1,'sine',.1);l.y=CHAO;l.vy=0;if(l.golpe=='aereo')l.golpe=null}
 l.x=Math.max(50,Math.min(910,l.x));
 if(noChao&&l.vx&&!l.golpe)l.passo+=.22*Math.sign(l.vx)*l.dir}

function atualizar(){
 quadro++;musica();
 if(parar>0){parar--;return true}
 for(const f of faiscas){f.x+=f.vx;f.y+=f.vy;f.vy+=.5;f.v--}
 faiscas=faiscas.filter(f=>f.v>0);tremor*=.85;
 if(estado=='intro'){espera--;msg=espera>70?'':espera>30?'Round '+round:'Lutem!';if(espera==30)bip(520,.3);if(espera<=0){estado='luta';msg=''}return}
 if(estado=='ko'){
  if(quadro%3==0){const[a,b]=lut;mover(a,b,{});mover(b,a,{})}
  if(--espera<=0){if(lut.some(l=>l.vit>=2)){estado='fim';msg=''}else{round++;novoRound()}}return}
 if(estado!='luta')return;
 const [a,b]=lut,ca=comando(a),cb=comando(b);
 mover(a,b,ca);mover(b,a,cb);
 if(Math.abs(a.x-b.x)<62&&Math.abs(a.y-b.y)<120&&!a.caido&&!b.caido){const s=a.x<b.x?1:-1,e=(62-Math.abs(a.x-b.x))/2;
  a.x=Math.max(50,Math.min(910,a.x-s*e));b.x=Math.max(50,Math.min(910,b.x+s*e))}
 for(const t of tiros){t.x+=t.dir*11;const v=lut[1-t.dono];
  if(Math.abs(t.x-v.x)<40&&t.y>v.y-185&&t.y<v.y)t.fim=atacar(lut[t.dono],v,GOLPES.especial,t.dir)}
 tiros=tiros.filter(t=>!t.fim&&t.x>-60&&t.x<1020);
 tempo--;
 if(a.vida<=0||b.vida<=0||tempo<=0){
  const w=a.vida==b.vida?null:a.vida>b.vida?a:b;
  if(w)w.vit++;
  estado='ko';espera=200;tiros=[];
  msg=w?(tempo<=0?'Tempo! ':'Nocaute! ')+w.nome+' vence':'Empate';bip(120,1,'sawtooth',.16)}}

/* ---------- texturas PBR procedurais ---------- */
const T=THREE,W=960,H=540;
const rend=new T.WebGLRenderer({canvas:document.getElementById('c3'),antialias:true});
rend.setSize(1280,720,false);rend.shadowMap.enabled=true;rend.shadowMap.type=T.PCFSoftShadowMap;
const cena=new T.Scene();cena.fog=new T.FogExp2(0x2a1740,.028);cena.background=new T.Color(0x140c2c);
const cam=new T.PerspectiveCamera(40,16/9,.1,120);
const cor=h=>new T.Color(h).convertSRGBToLinear();
let semente=7;const rnd=()=>(semente=(semente*16807)%2147483647)/2147483647;

function ruido(n){ // ruído fractal que repete sem emendas
 const out=new Float32Array(n*n);
 for(let oit=4,amp=.5;oit<=64;oit*=2,amp*=.55){
  const gr=Array.from({length:oit*oit},rnd);
  for(let y=0;y<n;y++)for(let x=0;x<n;x++){
   const fx=x/n*oit,fy=y/n*oit,x0=fx|0,y0=fy|0,u=fx-x0,v=fy-y0,su=u*u*(3-2*u),sv=v*v*(3-2*v);
   const p=(i,j)=>gr[(j%oit)*oit+(i%oit)];
   out[y*n+x]+=amp*((p(x0,y0)*(1-su)+p(x0+1,y0)*su)*(1-sv)+(p(x0,y0+1)*(1-su)+p(x0+1,y0+1)*su)*sv)}}
 return out}

function pbr(tipo,base,rep){
 const n=256,h=ruido(n),manchas=ruido(n);
 const tela=()=>{const c=document.createElement('canvas');c.width=c.height=n;return c};
 const a=tela(),nm=tela(),r=tela(),al=tela();
 const d=[a,nm,r,al].map(c=>c.getContext('2d').createImageData(n,n));
 const altura=(x,y)=>{x=(x+n)%n;y=(y+n)%n;let v=h[y*n+x];
  if(tipo=='piso'&&(x%128<3||y%128<3))v-=.25;
  if(tipo=='metal'&&x%32<4)v+=.3;
  if(tipo=='pele')v=.5+v*.2;
  if(tipo=='tecido')v=v*.4+((x%4<2)^(y%4<2))*.18;
  return v};
 for(let y=0;y<n;y++)for(let x=0;x<n;x++){
  const i=(y*n+x)*4,v=altura(x,y),poca=tipo=='piso'&&manchas[y*n+x]<.45;
  const tom=.55+v*.7;
  for(let k=0;k<3;k++)d[0].data[i+k]=Math.min(255,base[k]*tom*(poca?.8:1));
  let dx=poca?0:(altura(x-1,y)-altura(x+1,y))*4,dy=poca?0:(altura(x,y+1)-altura(x,y-1))*4,l=Math.hypot(dx,dy,1);
  d[1].data[i]=(dx/l*.5+.5)*255;d[1].data[i+1]=(dy/l*.5+.5)*255;d[1].data[i+2]=(1/l*.5+.5)*255;
  const rug=poca?18:tipo=='metal'?90+v*90:170+v*80;
  for(let k=0;k<3;k++){d[2].data[i+k]=rug;d[3].data[i+k]=poca?95:215}
  for(let m=0;m<4;m++)d[m].data[i+3]=255}
 const tx=[a,nm,r,al].map((c,m)=>{c.getContext('2d').putImageData(d[m],0,0);const t=new T.CanvasTexture(c);
  t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(rep[0],rep[1]);t.anisotropy=8;if(m==0)t.encoding=T.sRGBEncoding;return t});
 return{map:tx[0],normalMap:tx[1],roughnessMap:tx[2],alpha:tx[3]}}

const mat=(tex,o={})=>new T.MeshStandardMaterial(Object.assign({map:tex.map,normalMap:tex.normalMap,roughnessMap:tex.roughnessMap,roughness:1},o));
const brilho=(h,f)=>new T.MeshBasicMaterial({color:cor(h).multiplyScalar(f)});
function malha(geo,m,x=0,y=0,z=0,pai=cena){const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=o.receiveShadow=true;pai.add(o);return o}

/* ---------- piso molhado com reflexo planar ---------- */
const espelho=new T.Reflector(new T.PlaneGeometry(13,6),{textureWidth:1024,textureHeight:1024,color:0x888899,clipBias:.003});
espelho.rotation.x=-Math.PI/2;cena.add(espelho);
const tPiso=pbr('piso',[105,100,125],[4,2]);
const piso=malha(new T.PlaneGeometry(13,6),mat(tPiso,{alphaMap:tPiso.alpha,transparent:true,metalness:.25}),0,.004,0);
piso.rotation.x=-Math.PI/2;piso.castShadow=false;
malha(new T.BoxGeometry(13,3,6),mat(pbr('piso',[70,60,80],[4,1])),0,-1.51,0);

/* ---------- instanciamento procedural ---------- */
const aux=new T.Object3D();
function instancias(geo,m,n,f){const im=new T.InstancedMesh(geo,m,n);for(let i=0;i<n;i++){aux.position.set(0,0,0);aux.rotation.set(0,0,0);aux.scale.set(1,1,1);f(aux,i);aux.updateMatrix();im.setMatrixAt(i,aux.matrix)}cena.add(im);return im}
const caixa=new T.BoxGeometry(1,1,1);
const predios=Array.from({length:70},(_,i)=>{const fila=i%3;return{x:-24+rnd()*48,z:-10-fila*7-rnd()*3,l:1.4+rnd()*2,a:2+rnd()*(4+fila*3)}});
instancias(caixa,mat(pbr('metal',[60,48,95],[1,3]),{metalness:.4}),70,(o,i)=>{const p=predios[i];o.position.set(p.x,p.a/2-4,p.z);o.scale.set(p.l,p.a,1.4)});
for(const [tom,forca] of [['#ffc56b',1.7],['#4fe8ff',1.9],['#ff4fa0',1.9]])
 instancias(new T.PlaneGeometry(.12,.18),brilho(tom,forca),260,o=>{const p=predios[rnd()*70|0];
  o.position.set(p.x+(Math.floor(rnd()*5)-2)*p.l/6,-4+Math.floor(rnd()*p.a/.4)*.4+.2,p.z+.71)});
instancias(caixa,mat(pbr('piso',[120,108,135],[1,1])),22,(o,i)=>{o.position.set(-6.3+i*.6,.17,-3);o.scale.set(.55,.34+rnd()*.05,.4)});
instancias(new T.CylinderGeometry(.035,.035,1,8),mat(pbr('metal',[150,140,160],[1,1]),{metalness:.85}),22,(o,i)=>{o.position.set(-6.3+i*.6,.65,-3)});
for(const x of[-5.6,5.6]){const tm=mat(pbr('metal',[130,95,90],[2,1]),{metalness:.7});
 malha(new T.CylinderGeometry(.6,.6,1.3,24),tm,x,1.35,-2.3);malha(new T.ConeGeometry(.68,.4,24),tm,x,2.2,-2.3);
 for(const dx of[-.35,.35])malha(caixa,tm,x+dx,.35,-2.3).scale.set(.1,.7,.1)}
malha(new T.BoxGeometry(11,.05,.05),brilho('#ff3fb4',3),0,.88,-3);
malha(new T.BoxGeometry(12.6,.04,.06),brilho('#35e6ff',2.5),0,.03,2.9);
malha(new T.CircleGeometry(3.2,48),new T.MeshBasicMaterial({color:cor('#ff9a5c').multiplyScalar(1.5),fog:false}),7,5,-34);
const poeira=new T.InstancedMesh(new T.SphereGeometry(.012,4,4),brilho('#ffd9a0',1.8),240);cena.add(poeira);
const graos=Array.from({length:240},()=>[rnd()*14-7,rnd()*4.5,rnd()*6-3.5,rnd()*6.28]);
const fagulhas=new T.InstancedMesh(new T.SphereGeometry(.035,6,6),new T.MeshBasicMaterial({color:0xffffff}),300);fagulhas.frustumCulled=false;cena.add(fagulhas);
const corAux=new T.Color();for(let i=0;i<300;i++)fagulhas.setColorAt(i,corAux);

/* ---------- luzes e feixes volumétricos ---------- */
cena.add(new T.HemisphereLight(0x8f8cff,0x2a1420,.55));
const sol=new T.DirectionalLight(0xffc08a,1.3);sol.position.set(3,6,5);sol.castShadow=true;sol.shadow.mapSize.set(2048,2048);
Object.assign(sol.shadow.camera,{left:-7,right:7,top:5,bottom:-3});sol.shadow.bias=-.0005;cena.add(sol);
const feixes=[];
for(const [x,tom] of[[-3.6,'#ff8a3d'],[0,'#b58cff'],[3.6,'#35e6d8']]){
 const luz=new T.SpotLight(cor(tom),2.2,14,.42,.6,1.5);luz.position.set(x,5.6,-1.8);luz.target.position.set(x*.8,0,.3);cena.add(luz,luz.target);
 const geo=new T.ConeGeometry(1.7,6,40,1,true);geo.translate(0,-3,0);
 const m=new T.ShaderMaterial({transparent:true,depthWrite:false,blending:T.AdditiveBlending,side:T.DoubleSide,
  uniforms:{cor:{value:cor(tom)},t:{value:0}},
  vertexShader:`varying vec3 n,v;varying vec2 u;varying vec3 w;void main(){u=uv;w=(modelMatrix*vec4(position,1.)).xyz;vec4 p=modelViewMatrix*vec4(position,1.);v=-p.xyz;n=normalMatrix*normal;gl_Position=projectionMatrix*p;}`,
  fragmentShader:`uniform vec3 cor;uniform float t;varying vec3 n,v;varying vec2 u;varying vec3 w;
   void main(){float borda=pow(abs(dot(normalize(n),normalize(v))),2.5);
   float nevoa=.75+.25*sin(w.x*3.+t)*sin(w.y*2.3-t*.7);
   gl_FragColor=vec4(cor,borda*pow(u.y,1.6)*smoothstep(0.,.25,w.y)*nevoa*.3);}`});
 const f=new T.Mesh(geo,m);f.position.copy(luz.position);
 f.quaternion.setFromUnitVectors(new T.Vector3(0,-1,0),luz.target.position.clone().sub(luz.position).normalize());
 cena.add(f);feixes.push(m);
 malha(new T.SphereGeometry(.14,16,16),brilho(tom,4),x,5.6,-1.8)}

/* ---------- lutadores detalhados ---------- */
const bola=new T.SphereGeometry(1,20,14),cima=new T.Vector3(0,1,0),baixoV=new T.Vector3(0,-1,0),va=new T.Vector3();
const tTec=pbr('tecido',[235,235,235],[3,3]),tPele=pbr('pele',[225,225,225],[2,2]);
const std=(h,r=.6,o={})=>new T.MeshStandardMaterial(Object.assign({color:cor(h),roughness:r},o));
function peca(pai,m,p,s,geo=bola,fino=false){const o=new T.Mesh(geo,m);o.position.set(p[0],p[1],p[2]);if(s)o.scale.set(s[0],s[1],s[2]);o.castShadow=!fino;o.receiveShadow=true;pai.add(o);return o}
const grupoEm=(pai,x=0,y=0,z=0)=>{const gr=new T.Group();gr.position.set(x,y,z);pai.add(gr);return gr};
const torno=(raios,lados=20)=>new T.LatheGeometry(raios.map((r,i)=>new T.Vector2(r,i/(raios.length-1))),lados);
const G={braco:torno([.001,.064,.072,.074,.062,.05,.001]),ante:torno([.001,.052,.062,.054,.04,.031,.001]),
 coxa:torno([.001,.1,.112,.103,.085,.064,.001]),canela:torno([.001,.063,.078,.07,.048,.037,.001]),
 bainha:torno([.11,.119,.11,.096]),tronco:torno([.001,.135,.128,.142,.172,.188,.17,.09,.001],28),
 barriga:torno([.126,.122,.128,.142],28),pelve:torno([.001,.12,.148,.144,.132,.001],28),
 dedo:torno([.001,.012,.0115,.0095,.001],8),cabelo:new T.ConeGeometry(.022,.09,7),
 touca:new T.SphereGeometry(1,28,16,0,Math.PI*2,0,Math.PI*.4),
 palpebra:new T.SphereGeometry(1,16,8,0,Math.PI*2,0,Math.PI*.34),
 cilio:new T.TorusGeometry(.021,.0022,6,16,Math.PI),labio:new T.TorusGeometry(.027,.0065,8,20,Math.PI),
 orelha:new T.TorusGeometry(.026,.01,8,18),faixa:new T.TorusGeometry(1,.075,8,32),caixa:new T.BoxGeometry(1,1,1)};

function criarCabeca(pai,i,pele,pelos){
 const h=grupoEm(pai),branco=std('#f4f0ea',.25),iris=std(i?'#2a7d6f':'#6b3d17',.3),preto=std('#050305',.3),
  boca=std('#2a0608',.8),dente=std('#efe8d8',.3),gengiva=std('#b4585f',.5),lingua=std('#c4535c',.45),labio=std(i?'#a3434e':'#8d4a42',.4),
  cornea=new T.MeshStandardMaterial({color:0xffffff,transparent:true,opacity:.18,roughness:.02,metalness:.3,depthWrite:false});
 peca(h,pele,[0,.012,0],[.122,.138,.114]);                 // crânio, testa e têmporas
 peca(h,pele,[.028,-.058,0],[.09,i?.064:.07,i?.078:.09]);  // mandíbula
 peca(h,pele,[.09,-.104,0],[.028,.022,i?.026:.038]);       // queixo
 for(const s of[-1,1]){
  peca(h,pele,[.066,-.016,s*.056],[.044,.036,.036]);       // bochecha
  const z=s*.043;
  peca(h,branco,[.096,.022,z],[.023,.021,.023],bola,true);
  peca(h,iris,[.116,.021,z],[.005,.0105,.0105],bola,true);
  peca(h,preto,[.1205,.021,z],[.002,.0048,.0048],bola,true);
  peca(h,cornea,[.115,.021,z],[.008,.012,.012],bola,true);
  peca(h,branco,[.1225,.026,z+.004],[.0015,.0025,.0025],bola,true);
  peca(h,pele,[.096,.022,z],[.026,.025,.026],G.palpebra,true).rotation.z=-.32;
  peca(h,pele,[.096,.022,z],[.0255,.0245,.0255],G.palpebra,true).rotation.z=Math.PI+.22;
  const c=peca(h,pelos,[.119,.026,z],[1,.55,1],G.cilio,true);c.rotation.y=Math.PI/2;
  peca(h,pele,[.099,.05,z],[.022,.012,.032]);
  peca(h,pelos,[.12,.058,z*1.05],[.008,i?.006:.01,.048],G.caixa,true).rotation.x=s*(i?.12:-.14);
  peca(h,pele,[.133,-.034,s*.015],[.012,.011,.012],bola,true);   // asa do nariz
  peca(h,preto,[.138,-.042,s*.01],[.006,.003,.0045],bola,true);  // narina
  const o=peca(h,pele,[-.008,0,s*.113],[1,1.3,1],G.orelha,true);o.rotation.y=s*.3;
  peca(h,pele,[-.008,0,s*.11],[.018,.026,.006],bola,true);
  peca(h,preto,[-.002,-.004,s*.119],[.006,.008,.004],bola,true)}
 const dorso=peca(h,pele,[.126,.004,0],[.014,.04,.013]);dorso.rotation.z=.42;
 peca(h,pele,[.142,-.028,0],[.017,.015,.015]);
 const dentro=grupoEm(h,.005,0,0);
 peca(dentro,boca,[.107,-.068,0],[.01,.009,.025],bola,true);
 peca(dentro,gengiva,[.111,-.0615,0],[.007,.005,.032],G.caixa,true);
 for(let k=-3;k<=3;k++)peca(dentro,dente,[.1145-Math.abs(k)*.0012,-.0665,k*.0056],[.005,.0065,.0048],G.caixa,true);
 const ls=peca(h,labio,[.123,-.064,0],[1,.3,1],G.labio,true);ls.rotation.y=Math.PI/2;
 const q=grupoEm(h,.006,0,0);
 peca(q,lingua,[.108,-.075,0],[.012,.004,.016],bola,true);
 for(let k=-3;k<=3;k++)peca(q,dente,[.113-Math.abs(k)*.0012,-.0725,k*.0054],[.004,.005,.0046],G.caixa,true);
 peca(q,gengiva,[.11,-.077,0],[.006,.004,.03],G.caixa,true);
 const li=peca(q,labio,[.116,-.075,0],[1,.36,1],G.labio,true);li.rotation.set(0,Math.PI/2,0);li.rotateZ(Math.PI);
 // couro cabeludo e cabelo
 const t=peca(h,pelos,[-.006,.018,0],[.129,.146,.122],G.touca);t.rotation.z=.3;
 peca(h,pelos,[-.042,.022,0],[.094,.11,.108]);
 for(let k=0;k<(i?26:60);k++){
  const a=rnd()*6.28,e=rnd()*.85,nx=Math.sin(e)*Math.cos(a)-.25,ny=Math.cos(e),nz=Math.sin(e)*Math.sin(a);
  const f=peca(h,pelos,[nx*.12,.015+ny*.137,nz*.113],i?[.7,.8,.7]:[1,.7+rnd()*.6,1],G.cabelo,true);
  f.quaternion.setFromUnitVectors(cima,va.set(nx-.55,ny*(i?.2:.9),nz).normalize())}
 if(i)for(let k=0;k<9;k++)peca(h,pelos,[-.12-k*.022,.07-k*k*.0032,0],[.05-k*.0035,.045-k*.003,.048-k*.0033]);
 return{h,queixo:q,dentro}}

function criarMao(pai,pele,unha,faixa){
 const m=grupoEm(pai),dedos=[];
 peca(m,pele,[0,.038,0],[.022,.046,.043]);                  // palma e dorso
 peca(m,faixa,[0,.012,0],[.03,.032,.042]);
 for(let k=0;k<4;k++){                                       // indicador ao mínimo
  const c=[.9,1,.94,.76][k],a=grupoEm(m,0,.072,.03-k*.0205);
  peca(a,pele,[0,0,0],[1,.042*c,1],G.dedo);
  const b=grupoEm(a,0,.038*c,0);peca(b,pele,[0,0,0],[.92,.036*c,.92],G.dedo);
  peca(b,unha,[-.01,.026*c,0],[.003,.01,.0065],bola,true);
  dedos.push([a,b])}
 const p=grupoEm(m,.012,.025,.04);p.rotation.x=.65;
 peca(p,pele,[0,0,0],[1.35,.045,1.35],G.dedo);
 const p2=grupoEm(p,0,.04,0);peca(p2,pele,[0,0,0],[1.15,.034,1.15],G.dedo);
 peca(p2,unha,[-.012,.022,0],[.0035,.01,.008],bola,true);
 return{m,dedos,p2}}

function criarPe(pai,pele,unha,faixa){
 const f=grupoEm(pai);
 peca(f,pele,[-.025,-.035,0],[.052,.045,.047]);             // calcanhar
 peca(f,pele,[.05,-.04,0],[.098,.038,.052]).rotation.z=-.16; // peito do pé
 peca(f,pele,[.045,-.064,0],[.11,.016,.052]);               // planta
 peca(f,faixa,[.005,-.012,0],[.052,.05,.05]);               // tornozelo
 for(let k=0;k<5;k++){const z=-.037+k*.0185,x=.145-k*.008,r=k?.0105:.0145;
  peca(f,pele,[x,-.062,z],[.024,r,r]);
  peca(f,unha,[x+.01,-.062+r*.9,z],[.009,.003,r*.65],bola,true)}
 return f}

const bonecos=[0,1].map(i=>{
 semente=31+i*97;
 const grupo=grupoEm(cena),corpo=grupoEm(grupo);
 const pele=std(i?'#a0603f':'#d99a70',.55,{normalMap:tPele.normalMap,normalScale:new T.Vector2(.18,.18)});
 const roupa=mat(tTec,{color:cor(i?'#1fae9f':'#d95a16')}),escura=mat(tTec,{color:cor('#1b1830')});
 const pelos=std(i?'#120c18':'#3a1a0c',.45),unha=std(i?'#c98379':'#e2a89a',.25),neon=brilho(i?'#35ffe6':'#ff8a2a',2.2);
 const b={grupo,corpo,pele,pelos,pose:null};
 const tr=b.tronco=grupoEm(corpo),larg=i?.93:1.08;
 peca(tr,roupa,[0,i?.2:.04,0],[.76,i?.42:.58,1.08*larg],G.tronco);   // tórax e dorso
 if(i){peca(tr,pele,[0,.05,0],[.76,.18,1.02*larg],G.barriga);peca(tr,std('#3a1710',.9),[.097,.11,0],[.004,.011,.008],bola,true)}
 for(const s of[-1,1]){
  peca(tr,roupa,[.073,.4,s*.072],[.062,.068,.084]);         // peitoral coberto
  peca(tr,roupa,[-.072,.38,s*.072],[.055,.12,.085]);        // escápulas
  peca(tr,pele,[0,.51,s*.11],[.062,.05,.11]);               // trapézio e ombro
  peca(tr,pele,[0,.45,s*.19],[.06,.06,.055])}               // axila
 peca(tr,pele,[.005,.6,0],[.056,.09,.056]);                 // pescoço, garganta e nuca
 peca(tr,pele,[.045,.585,0],[.014,.024,.014],bola,true);
 const q=peca(tr,neon,[0,.035,0],[.115,.152*larg,.11],G.faixa);q.rotation.x=Math.PI/2;
 peca(corpo,escura,[0,0,0],null,bola).visible=false;
 const pv=b.pelve=grupoEm(corpo);
 peca(pv,escura,[0,-.12,0],[.82,.17,1.05],G.pelve);
 for(const s of[-1,1])peca(pv,escura,[-.055,-.055,s*.066],[.088,.09,.08]); // glúteos
 const cab=criarCabeca(corpo,i,pele,pelos);b.cabeca=cab.h;b.queixo=cab.queixo;b.dentro=cab.dentro;
 b.lados=[-1,1].map(s=>{
  const l={s,ombro:peca(corpo,pele,[0,0,0],[.083,.08,.078]),braco:peca(corpo,pele,[0,0,0],null,G.braco),
   cotovelo:peca(corpo,pele,[0,0,0],[.047,.047,.047]),ante:peca(corpo,pele,[0,0,0],null,G.ante),
   pulseira:peca(corpo,neon,[0,0,0],[.037,.037,.075],G.faixa),
   coxa:peca(corpo,i?pele:escura,[0,0,0],null,G.coxa),joelho:peca(corpo,i?pele:escura,[0,0,0],[.062,.066,.062]),
   patela:peca(corpo,i?pele:escura,[0,0,0],[.03,.038,.034]),canela:peca(corpo,pele,[0,0,0],null,G.canela),
   mao:criarMao(corpo,pele,unha,roupa),pe:criarPe(corpo,pele,unha,roupa)};
  if(i)l.short=peca(corpo,escura,[0,0,0],null,G.bainha);
  return l});
 return b});

/* esqueleto: cinemática inversa e poses (metros, +x é a frente) */
const soma=(a,b,k=1)=>[a[0]+b[0]*k,a[1]+b[1]*k,a[2]+b[2]*k],norma=a=>{const l=Math.hypot(...a)||1;return[a[0]/l,a[1]/l,a[2]/l]};
const meio=(a,b,k)=>soma(a,soma(b,a,-1),k);
function ik(r,alvo,a,b,polo){
 let d=soma(alvo,r,-1);const dist=Math.max(.08,Math.min(Math.hypot(...d),(a+b)*.999));d=norma(d);
 const x=(a*a-b*b+dist*dist)/(2*dist),h=Math.sqrt(Math.max(0,a*a-x*x));
 const esc=polo[0]*d[0]+polo[1]*d[1]+polo[2]*d[2],p=norma(soma(polo,d,-esc));
 return[soma(soma(r,d,x),p,h),soma(r,d,dist)]}
function segmento(o,a,b){o.position.set(...a);const d=soma(b,a,-1),l=Math.hypot(...d);o.scale.y=l;o.quaternion.setFromUnitVectors(cima,va.set(...norma(d)))}

function poseAlvo(l){
 const t=performance.now()/1000,resp=Math.sin(t*3+l.i*2)*.012;
 const p={quadril:[0,.9+resp,0],peito:[.05,1.45+resp,0],cab:[.09,1.69+resp,0],
  m0:[.27,1.36+resp,-.12],m1:[.36,1.43+resp,.1],f0:[-.27,.08,-.14],f1:[.25,.08,.14],aberta:0,boca:0,giro:0};
 if(l.vx&&l.y>=CHAO&&!l.golpe){const s=Math.sin(l.passo),c=Math.cos(l.passo);p.f0=[-.14+s*.28,.08+Math.max(0,c)*.13,-.14];p.f1=[.12-s*.28,.08+Math.max(0,-c)*.13,.14];p.quadril[1]-=Math.abs(c)*.025}
 if(l.dash){p.peito[0]+=l.dashD*l.dir*.2;p.cab[0]+=l.dashD*l.dir*.23}
 if(l.y<CHAO){p.f0=[-.25,.42,-.14];p.f1=[.2,.55,.14];p.quadril[1]=.98}
 if(l.defende){p.quadril=[-.05,.72,0];p.peito=[.02,1.24,0];p.cab=[.06,1.47,0];p.m0=[.27,1.43,-.05];p.m1=[.3,1.33,.07]}
 const m=l.golpe&&GOLPES[l.golpe];
 if(m){
  const e=l.t<m.ini?(l.t/m.ini)**3*.35:l.t<m.ini+m.ativo?1:Math.max(0,1-(l.t-m.ini-m.ativo)/m.fim),A=(k,v)=>p[k]=meio(p[k],v,e);
  p.boca=e*.6;
  if(l.golpe=='soco'){A('m1',[.82,1.47,.03]);A('peito',[.14,1.44,0]);A('cab',[.19,1.67,0])}
  if(l.golpe=='soco2'){A('m0',[.86,1.42,0]);A('peito',[.2,1.42,0]);A('cab',[.25,1.64,0]);A('m1',[.22,1.38,.14])}
  if(l.golpe=='soco3'){A('m1',[.9,1.28,.02]);A('peito',[.27,1.35,0]);A('cab',[.36,1.56,0]);A('quadril',[.14,.83,0])}
  if(l.golpe=='gancho'){const sobe=l.t>=m.ini;A('m1',sobe?[.48,1.8,.06]:[.2,.85,.2]);A('quadril',[.04,sobe?.93:.66,0]);A('peito',[.08,sobe?1.49:1.18,0]);A('cab',[.12,sobe?1.73:1.41,0])}
  if(l.golpe=='chute'){A('f1',[1,1.08,.08]);A('quadril',[.08,.94,0]);A('peito',[-.2,1.42,0]);A('cab',[-.26,1.66,0]);A('m0',[-.35,1.15,-.25])}
  if(l.golpe=='rasteira'){A('quadril',[-.1,.42,0]);A('peito',[-.18,.94,0]);A('cab',[-.14,1.17,0]);A('f0',[-.3,.08,-.14]);A('f1',[.85,.1,.12]);A('m0',[-.42,.5,-.25]);A('m1',[.12,.9,.18])}
  if(l.golpe=='aereo'){A('f1',[.82,.58,.08]);A('f0',[-.1,.55,-.14]);A('peito',[-.14,1.44,0]);A('cab',[-.17,1.68,0])}
  if(l.golpe=='especial'){const s=l.t>=m.ini;A('m0',s?[.7,1.25,-.06]:[-.2,1.05,.05]);A('m1',s?[.7,1.33,.06]:[-.08,1.1,.16]);A('quadril',[s?.08:-.1,.8,0]);A('peito',[s?.18:-.08,1.33,0]);A('cab',[s?.23:-.02,1.57,0]);p.aberta=s?1:.4;p.boca=1}}
 if(l.atordoado&&!l.caido){p.peito=[-.16,1.4,0];p.cab=[-.26,1.62,0];p.m0=[0,1.1,-.3];p.m1=[.12,1.15,.3];p.boca=1;p.aberta=.6}
 if(l.caido){const chao=l.y>=CHAO;p.giro=l.vida>0&&l.caido<18?l.caido/18*1.5:1.5;p.m0=[.1,.95,-.45];p.m1=[.15,1.05,.45];p.aberta=1;p.boca=chao&&l.vida<=0?.3:.8;p.f0=[-.12,.08,-.16];p.f1=[.14,.12,.16]}
 if(estado=='fim'&&l.vit>=2){p.m1=[.12,2.02,.2];p.aberta=0;p.boca=.5}
 return p}

function lutador(l){
 const b=bonecos[l.i],a=poseAlvo(l),k=l.golpe?.6:.3;
 const p=b.pose=b.pose||a;
 for(const n in a)p[n]=Array.isArray(a[n])?meio(p[n],a[n],k):p[n]+(a[n]-p[n])*k;
 b.grupo.position.set((l.x-480)/100,(CHAO-l.y)/100,0);b.grupo.scale.x=l.dir;
 // deitado: gira o corpo em torno dos pés
 b.corpo.rotation.z=p.giro;b.corpo.position.set(Math.sin(p.giro)*.6,p.giro*.11,0);
 b.pele.emissive.setScalar(l.atordoado>13?.5:0);
 const eixo=norma(soma(p.peito,p.quadril,-1));
 b.tronco.position.set(...p.quadril);b.tronco.quaternion.setFromUnitVectors(cima,va.set(...eixo));
 b.pelve.position.set(...p.quadril);
 b.cabeca.position.set(...p.cab);b.cabeca.rotation.set(0,-.42,(p.peito[0]-.05)*-.5);
 b.queixo.position.y=.007-.022*p.boca;b.dentro.visible=p.boca>.25;
 b.queixo.children.forEach((o,n,f)=>o.visible=n==f.length-1||p.boca>.25);
 b.lados.forEach((q,j)=>{
  const s=q.s,om=soma(soma(p.quadril,eixo,.5),[0,0,1],s*.235);
  const[cot,mao]=ik(om,p['m'+j],.31,.28,[-.4,-1,s*.7]);
  q.ombro.position.set(...om);q.cotovelo.position.set(...cot);
  segmento(q.braco,om,cot);segmento(q.ante,cot,mao);
  const dir=norma(soma(mao,cot,-1));
  q.mao.m.position.set(...mao);q.mao.m.quaternion.setFromUnitVectors(cima,va.set(...dir));
  // palmas voltadas uma para a outra
  q.mao.m.rotateY(s*Math.PI/2);q.mao.m.scale.set(1.08,1.08,1.08);
  const fecha=1.55*(1-p.aberta)+.12;
  q.mao.dedos.forEach(([d1,d2])=>{d1.rotation.z=-fecha;d2.rotation.z=-fecha*1.15});q.mao.p2.rotation.x=(1-p.aberta)*.8;
  q.pulseira.position.set(...soma(mao,dir,-.025));q.pulseira.quaternion.setFromUnitVectors(va.set(0,0,1),new T.Vector3(...dir));
  const qd=soma(p.quadril,[0,-.02,s*.098]);
  const[jo,tz]=ik(qd,p['f'+j],.45,.45,[1,.2,s*.15]);
  segmento(q.coxa,qd,jo);segmento(q.canela,jo,tz);q.joelho.position.set(...jo);q.patela.position.set(...soma(jo,[.04,.005,0]));
  if(q.short)segmento(q.short,qd,meio(qd,jo,.45));
  const canela=norma(soma(tz,jo,-1)),livre=Math.min(1,Math.max(0,(tz[1]-.2)*2.5));
  q.pe.position.set(...tz);q.pe.quaternion.setFromUnitVectors(baixoV,va.set(...norma(meio([0,-1,0],canela,livre))))})}

const esferas=[0,1,2,3].map(()=>{const o=new T.Group(),m=new T.Mesh(bola,brilho('#ffffff',3)),h=new T.Mesh(bola,new T.MeshBasicMaterial({transparent:true,opacity:.5,blending:T.AdditiveBlending,depthWrite:false})),luz=new T.PointLight(0xffffff,3,5,2);
 m.scale.setScalar(.12);h.scale.setScalar(.28);o.add(m,h,luz);cena.add(o);o.visible=false;return{o,h,luz}});

/* ---------- bloom e color grading ---------- */
const alvo=rend.capabilities.isWebGL2?new T.WebGLMultisampleRenderTarget(1280,720,{type:T.HalfFloatType}):new T.WebGLRenderTarget(1280,720,{type:T.HalfFloatType});
const comp=new T.EffectComposer(rend,alvo);comp.addPass(new T.RenderPass(cena,cam));
comp.addPass(new T.UnrealBloomPass(new T.Vector2(1280,720),.85,.5,.85));
const LOOKS=[{nome:'Cinema',sombra:[.93,1,1.12],luz:[1.1,1,.9],sat:1.08,contr:1.12},
 {nome:'Neon',sombra:[1.05,.9,1.25],luz:[1.08,.98,1.08],sat:1.35,contr:1.15},
 {nome:'Natural',sombra:[1,1,1],luz:[1,1,1],sat:1,contr:1}];
const grade=new T.ShaderPass({uniforms:{tDiffuse:{value:null},sombra:{value:new T.Vector3()},luz:{value:new T.Vector3()},sat:{value:1},contr:{value:1},t:{value:0}},
 vertexShader:'varying vec2 u;void main(){u=uv;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
 fragmentShader:`uniform sampler2D tDiffuse;uniform vec3 sombra,luz;uniform float sat,contr,t;varying vec2 u;
  void main(){vec3 c=texture2D(tDiffuse,u).rgb*1.05;
  c=clamp((c*(2.51*c+.03))/(c*(2.43*c+.59)+.14),0.,1.);
  c=pow(c,vec3(1./2.2));
  float y=dot(c,vec3(.2126,.7152,.0722));
  c=mix(vec3(y),c,sat)*mix(sombra,luz,smoothstep(.15,.75,y));
  c=(c-.5)*contr+.5;
  c*=1.-.45*pow(length(u-.5)*1.3,2.5);
  c+=(fract(sin(dot(u+fract(t),vec2(12.9898,78.233)))*43758.5453)-.5)*.025;
  gl_FragColor=vec4(c,1.);}`});
comp.addPass(grade);
let look=0;
function aplicarLook(){const k=LOOKS[look],u=grade.uniforms;u.sombra.value.fromArray(k.sombra);u.luz.value.fromArray(k.luz);u.sat.value=k.sat;u.contr.value=k.contr}
aplicarLook();

/* ---------- tela cheia e toque ---------- */
const toque=matchMedia('(pointer:coarse)').matches;
function ajustar(){
 const vw=innerWidth,vh=innerHeight,gira=toque&&vh>vw,w=gira?vh:vw,h=gira?vw:vh,ar=$('arena');
 ar.style.width=w+'px';ar.style.height=h+'px';ar.style.transform=gira?`translateX(${vw}px) rotate(90deg)`:'none';
 const k=Math.min(Math.min(devicePixelRatio||1,2),(baixo?960:1600)/Math.max(w,h,1)),W3=Math.round(w*k)||2,H3=Math.round(h*k)||2;
 rend.setSize(W3,H3,false);comp.setSize(W3,H3);cam.aspect=w/(h||1);cam.updateProjectionMatrix()}
function telaCheia(){try{const r=document.documentElement.requestFullscreen();r&&r.then(()=>screen.orientation.lock('landscape')).catch(()=>{})}catch(e){}}
const TECLAS_PAD=[['m','e','◀'],['m','b','▼'],['m','d','▶'],['m','p','▲'],['a','soco','Soco'],['a','chute','Chute'],['a','especial','Poder']];
CTRL.forEach((k,i)=>TECLAS_PAD.forEach(([lado,acao,rotulo])=>{
 const bt=document.createElement('button'),cod=k[acao];bt.textContent=rotulo;bt.style.borderColor=i?'#2fd0c0':'#ff7a2f';
 const solta=()=>{teclas[cod]=false;bt.classList.remove('on')};
 bt.addEventListener('pointerdown',e=>{e.preventDefault();teclas[cod]=true;novas[cod]=true;bt.classList.add('on')});
 for(const n of['pointerup','pointercancel','pointerleave'])bt.addEventListener(n,solta);
 bt.addEventListener('contextmenu',e=>e.preventDefault());
 $(lado+i).appendChild(bt)}));
function interfaceTela(){
 const jogando=estado!='menu'&&estado!='fim';
 for(let i=0;i<2;i++)for(const l of['m','a'])$(l+i).hidden=!(toque&&jogando&&(i==0||modo==2));
 $('arena').classList.toggle('dois',modo==2);$('arena').classList.toggle('toque',toque);
 $('menu').hidden=estado!='menu';$('fim').hidden=estado!='fim'}
let pausaAntes=false;
function abrir(id){if($('ajuda').hidden&&$('opcoes').hidden)pausaAntes=pausa;fechar(false);$(id).hidden=false;pausa=true;teclas={}}
function fechar(volta=true){$('ajuda').hidden=$('opcoes').hidden=true;if(volta)pausa=pausaAntes}

/* ---------- gráficos altos ou baixos ---------- */
let baixo=matchMedia('(pointer:coarse)').matches;try{const v=localStorage.getItem('duelo-baixo');if(v)baixo=v=='1'}catch(e){}
function graficos(v){
 baixo=v;try{localStorage.setItem('duelo-baixo',v?'1':'0')}catch(e){}
 ajustar();rend.shadowMap.enabled=!v;
 rend.toneMapping=v?T.ACESFilmicToneMapping:T.NoToneMapping;rend.outputEncoding=v?T.sRGBEncoding:T.LinearEncoding;
 espelho.visible=!v;poeira.visible=!v;piso.material.transparent=!v;
 cena.traverse(o=>{if(o.material)o.material.needsUpdate=true});
 document.querySelectorAll('.bg').forEach(b=>b.textContent='Gráficos: '+(v?'baixos':'altos'))}

let camP=[0,2,7],camA=[0,1.2,0];
function cena3d(){
 const t=performance.now()/1000;
 lut.forEach(lutador);
 feixes.forEach((m,i)=>m.uniforms.t.value=t);
 cena.children.forEach(o=>{if(o.material&&o.material.uniforms&&o.material.uniforms.cor)o.visible=!baixo});
 esferas.forEach((e,i)=>{const s=tiros[i];e.o.visible=!!s;e.luz.intensity=s?3:0;if(s){e.o.position.set((s.x-480)/100,(CHAO-s.y)/100,0);e.o.scale.setScalar(1+Math.sin(t*30)*.12);e.h.material.color.copy(cor(s.cor));e.luz.color.copy(cor(s.cor))}});
 fagulhas.count=Math.min(baixo?60:300,faiscas.length);
 for(let i=0;i<fagulhas.count;i++){const f=faiscas[i];aux.position.set((f.x-480)/100,(CHAO-f.y)/100,.3);aux.rotation.set(0,0,0);aux.scale.setScalar(f.v/18);aux.updateMatrix();fagulhas.setMatrixAt(i,aux.matrix);fagulhas.setColorAt(i,corAux.copy(cor(f.cor)).multiplyScalar(3))}
 fagulhas.instanceMatrix.needsUpdate=true;if(fagulhas.instanceColor)fagulhas.instanceColor.needsUpdate=true;
 if(!baixo){graos.forEach((p,i)=>{aux.position.set(p[0]+Math.sin(t*.3+p[3])*.4,(p[1]+t*.08)%4.5,p[2]);aux.rotation.set(0,0,0);aux.scale.setScalar(1);aux.updateMatrix();poeira.setMatrixAt(i,aux.matrix)});poeira.instanceMatrix.needsUpdate=true}
 grade.uniforms.t.value=t;
 // câmera: apresentação dos rostos, luta e nocaute
 const x=l=>(l.x-480)/100,[a,b]=lut,m=(x(a)+x(b))/2,dist=Math.abs(x(a)-x(b));
 let P=[m*.75,1.7,Math.max(3.9,(dist/2+.95)/(.364*cam.aspect))],A=[m*.8,1.08,0],v=.09;
 if(estado=='menu'){const s=Math.sin(t*.25);P=[s*1.6,1.6,5.3];A=[0,.95,0];v=.04}
 if(estado=='intro'&&espera>70){const l=espera>120?a:b;P=[x(l)+l.dir*.85,1.72,1.15];A=[x(l),1.63,0];v=Math.abs(camP[0]-P[0])>1?1:.12}
 if(estado=='ko'){const l=a.vida<b.vida?a:b;P=[x(l)*.8+.8,1.3,3.6];A=[x(l),.7,0];v=.05}
 camP=meio(camP,P,v);camA=meio(camA,A,v);
 const tr=tremor>.5?tremor/350:0;
 cam.position.set(camP[0]+(Math.random()-.5)*tr,camP[1]+(Math.random()-.5)*tr,camP[2]);cam.lookAt(...camA);
 if(baixo)rend.render(cena,cam);else comp.render()}

function texto(t,x,y,tam,cor='#fff',al='center'){g.font=`italic 900 ${tam}px Impact,"Arial Black",sans-serif`;g.textAlign=al;g.lineWidth=tam/7;g.strokeStyle='#14122b';g.lineJoin='round';g.strokeText(t,x,y);g.fillStyle=cor;g.fillText(t,x,y)}
function barra(x,y,w,h,cor){g.fillStyle=cor;g.beginPath();g.moveTo(x+h*.4,y);g.lineTo(x+w+h*.4,y);g.lineTo(x+w-h*.4,y+h);g.lineTo(x-h*.4,y+h);g.fill()}
function hud(){
 for(const l of lut){const esq=!l.i,pos=(x,w,v)=>esq?x+w-v:x,X=esq?30:540;
  barra(X-4,20,398,30,'#0b0918dd');
  barra(pos(X,390,l.rastro*3.9),24,l.rastro*3.9,22,'#ffffffcc');
  barra(pos(X,390,l.vida*3.9),24,l.vida*3.9,22,l.vida>25?l.cor:'#ff3355');
  const ex=esq?X:X+190;barra(ex,58,200,9,'#0b0918dd');barra(pos(ex,200,l.en*2),59,l.en*2,7,l.en>=50?'#ffe14d':'#8d86b8');
  texto(l.nome+(l.i&&modo==1?' (CPU)':''),esq?30:930,96,26,l.cor,esq?'left':'right');
  for(let n=0;n<2;n++){g.fillStyle=n<l.vit?'#ffe14d':'#0b0918';g.beginPath();g.arc(esq?405-n*22:555+n*22,88,7,0,7);g.fill()}
  if(l.combo>1&&l.comboT>0)texto(l.combo+' golpes!',esq?40:920,180,34,'#ffe14d',esq?'left':'right')}
 texto(Math.ceil(tempo/60),480,52,42,tempo<600?'#ff5a6e':'#fff')}

function desenhar(){
 cena3d();interfaceTela();g.clearRect(0,0,960,540);
 if(estado=='menu')return;
 if(!(estado=='intro'&&espera>70))hud();
 else texto(lut[espera>120?0:1].nome,480,470,64,lut[espera>120?0:1].cor);
 if(estado=='fim'){const w=lut.find(l=>l.vit>=2);texto(w.nome+' é o campeão!',480,190,60,w.cor);if(!toque)texto('Enter: revanche   ·   M: menu',480,500,28)}
 else if(msg)texto(msg,480,220,64,'#ffe14d');
 if(pausa){texto('Pausado',480,280,60);texto(toque?'Toque em ⚙ para continuar':'P: continuar   ·   M: menu',480,330,26)}}

addEventListener('keydown',e=>{
 if(e.target.tagName=='BUTTON'&&(e.code=='Enter'||e.code=='Space'))return;
 if(e.code.startsWith('Arrow')||e.code=='Space')e.preventDefault();
 if(!e.repeat)novas[e.code]=true;teclas[e.code]=true;
 if(e.code=='Enter'&&(estado=='menu'||estado=='fim'))iniciar(estado=='menu'?1:modo);
 if(e.code=='Digit2'&&estado=='menu')iniciar(2);
 if(e.code=='KeyM'&&(estado=='fim'||pausa))menu();
 if(e.code=='KeyP'&&estado!='menu')pausa=!pausa});
addEventListener('keyup',e=>teclas[e.code]=false);
addEventListener('blur',()=>{teclas={};if(estado=='luta')pausa=true});
const botao=(sel,f)=>document.querySelectorAll(sel).forEach(el=>el.onclick=()=>{f(el);el.blur()});
botao('#b1',()=>{telaCheia();iniciar(1)});botao('#b2',()=>{telaCheia();iniciar(2)});
botao('#br',()=>iniciar(modo));botao('#bm2',()=>menu());
botao('#bi',()=>abrir('ajuda'));botao('#bc',()=>abrir('opcoes'));botao('.fechar',()=>{fechar();pausa=false});
botao('#bn',b=>{nivel=(nivel+1)%3;b.textContent='Dificuldade: '+NIVEIS[nivel].nome});
botao('.bg',()=>graficos(!baixo));
botao('#bm',()=>{fechar();menu()});
botao('#bf',telaCheia);
addEventListener('resize',ajustar);
botao('#bv',b=>{look=(look+1)%3;aplicarLook();b.textContent='Visual: '+LOOKS[look].nome});
botao('#bs',b=>{som=!som;b.textContent='Som: '+(som?'ligado':'desligado')});

lut=[novo(0),novo(1)];graficos(baixo);
let ant=0,acum=0;
function loop(ts){
 acum+=Math.min(100,ts-ant);ant=ts;
 while(acum>=1000/60){if(!pausa){if(!atualizar())novas={}}else novas={};acum-=1000/60}
 desenhar();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
</script>
