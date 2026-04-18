<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>by.agency — Client Portal</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap');
:root{--red:#E8192C;--red-dark:#B50F1F;--red-dim:rgba(232,25,44,0.12);--black:#0A0A0A;--surface:#111;--surface2:#1A1A1A;--surface3:#222;--border:rgba(255,255,255,0.07);--border-red:rgba(232,25,44,0.3);--text:#F0F0F0;--muted:#888;--dim:#555;--green:#22C55E;--amber:#F59E0B;--font:'Space Grotesk',sans-serif;--mono:'DM Mono',monospace}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--black);color:var(--text);font-family:var(--font);min-height:100vh}
::-webkit-scrollbar{width:4px}::-webkit-scrollbar-thumb{background:var(--red-dark)}

/* LOGIN */
#login-screen{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:2rem;background:radial-gradient(ellipse at 50% 0%,rgba(232,25,44,0.08),transparent 60%)}
.login-box{width:100%;max-width:400px;background:var(--surface);border:1px solid var(--border-red);padding:2.5rem;position:relative}
.login-box::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--red)}
.logo{font-size:1.6rem;font-weight:700;letter-spacing:-0.04em;margin-bottom:.2rem}
.logo span{color:var(--red)}
.logo-sub{font-size:.7rem;color:var(--dim);letter-spacing:.15em;text-transform:uppercase;font-family:var(--mono);margin-bottom:2rem}
.tabs{display:flex;border:1px solid var(--border);margin-bottom:1.5rem}
.tab{flex:1;padding:.6rem;background:transparent;border:none;color:var(--muted);font-family:var(--font);font-size:.8rem;font-weight:600;cursor:pointer;text-transform:uppercase;letter-spacing:.08em;transition:all .2s}
.tab.on{background:var(--red);color:#fff}
label{display:block;font-size:.68rem;color:var(--dim);text-transform:uppercase;letter-spacing:.12em;margin-bottom:.4rem;font-family:var(--mono)}
input[type=text],input[type=email],input[type=password]{width:100%;background:var(--surface2);border:1px solid var(--border);color:var(--text);font-family:var(--font);font-size:.9rem;padding:.65rem .8rem;margin-bottom:1rem;outline:none;transition:border-color .2s}
input:focus{border-color:var(--red)}
.btn{width:100%;background:var(--red);color:#fff;border:none;padding:.75rem;font-family:var(--font);font-size:.85rem;font-weight:700;text-transform:uppercase;letter-spacing:.1em;cursor:pointer;margin-top:.5rem;transition:background .2s}
.btn:hover{background:var(--red-dark)}
.err{color:var(--red);font-size:.75rem;margin-top:.5rem;font-family:var(--mono)}

/* APP */
#app{display:none;min-height:100vh}
.sidebar{position:fixed;left:0;top:0;bottom:0;width:220px;background:var(--surface);border-right:1px solid var(--border);display:flex;flex-direction:column;z-index:100}
.s-logo{padding:1.5rem 1.2rem 1rem;border-bottom:1px solid var(--border)}
.s-logo .name{font-size:1.2rem;font-weight:700;letter-spacing:-.03em}
.s-logo .name span{color:var(--red)}
.s-logo .role{font-size:.62rem;color:var(--dim);text-transform:uppercase;letter-spacing:.15em;font-family:var(--mono);margin-top:.2rem}
.s-nav{flex:1;padding:1rem 0;overflow-y:auto}
.s-section{font-size:.62rem;color:var(--dim);text-transform:uppercase;letter-spacing:.15em;padding:.8rem 1.2rem .4rem;font-family:var(--mono)}
.s-item{display:flex;align-items:center;gap:.6rem;padding:.55rem 1.2rem;color:var(--muted);cursor:pointer;font-size:.82rem;font-weight:500;border-left:2px solid transparent;transition:all .15s}
.s-item:hover{color:var(--text);background:var(--surface2)}
.s-item.on{color:var(--red);border-left-color:var(--red);background:var(--red-dim)}
.s-bottom{padding:1rem 1.2rem;border-top:1px solid var(--border)}
.s-logout{width:100%;background:transparent;border:1px solid var(--border);color:var(--muted);font-family:var(--font);font-size:.78rem;padding:.5rem;cursor:pointer;text-transform:uppercase;letter-spacing:.08em;transition:all .2s}
.s-logout:hover{border-color:var(--red);color:var(--red)}
.main{margin-left:220px;min-height:100vh}
.topbar{background:var(--surface);border-bottom:1px solid var(--border);padding:1rem 2rem;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:50}
.page-title{font-size:1rem;font-weight:600}
.user-info{font-size:.72rem;color:var(--muted);font-family:var(--mono)}
.content{padding:2rem}
.view{display:none}
.view.on{display:block}

/* COMPONENTS */
.card{background:var(--surface);border:1px solid var(--border);padding:1.25rem}
.card-label{font-size:.68rem;text-transform:uppercase;letter-spacing:.12em;color:var(--dim);font-family:var(--mono);margin-bottom:1rem}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.g3{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}
.stat{background:var(--surface2);border:1px solid var(--border);padding:1rem}
.stat-lbl{font-size:.68rem;color:var(--dim);text-transform:uppercase;letter-spacing:.1em;font-family:var(--mono);margin-bottom:.3rem}
.stat-val{font-size:1.8rem;font-weight:700;letter-spacing:-.04em}
.stat-val.r{color:var(--red)}

/* PIPELINE */
.pipeline{display:flex;overflow-x:auto;margin-bottom:1.5rem}
.p-step{flex:1;min-width:110px;padding:.8rem .5rem;background:var(--surface2);border:1px solid var(--border);text-align:center;cursor:pointer;transition:all .2s;position:relative}
.p-step:not(:first-child){border-left:none}
.p-step.done{background:var(--red-dim);border-color:var(--border-red)}
.p-step.active{background:var(--red);border-color:var(--red)}
.p-step.active .p-label{color:#fff}
.p-step.active .p-days{color:rgba(255,255,255,.7)}
.p-label{font-size:.7rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em;color:var(--muted)}
.p-step.done .p-label{color:var(--red)}
.p-days{font-size:.6rem;color:var(--dim);font-family:var(--mono);margin-top:.2rem}
.p-ico{font-size:1rem;margin-bottom:.3rem}

/* TASKS */
.t-split{display:grid;grid-template-columns:1fr 1fr;gap:1.5rem}
.t-item{display:flex;align-items:center;gap:.7rem;padding:.55rem 0;border-bottom:1px solid var(--border);font-size:.82rem}
.t-item:last-child{border:none}
.t-cb{width:16px;height:16px;border:1.5px solid var(--border-red);cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .15s;background:transparent}
.t-cb.on{background:var(--red);border-color:var(--red)}
.t-cb.on::after{content:'✓';color:#fff;font-size:.6rem;font-weight:700}
.done-txt{text-decoration:line-through;color:var(--dim)}
.add-row{display:flex;gap:.5rem;margin-top:.8rem}
.add-input{flex:1;background:var(--surface2);border:1px solid var(--border);color:var(--text);font-family:var(--font);font-size:.8rem;padding:.45rem .7rem;outline:none}
.add-input:focus{border-color:var(--red)}
.btn-add{background:var(--red-dim);border:1px solid var(--border-red);color:var(--red);font-family:var(--font);font-size:.75rem;padding:.45rem .8rem;cursor:pointer;font-weight:700;text-transform:uppercase;letter-spacing:.08em;transition:all .2s;white-space:nowrap}
.btn-add:hover{background:var(--red);color:#fff}

/* POSTS */
.post{background:var(--surface2);border:1px solid var(--border);padding:1rem;margin-bottom:.75rem;display:flex;align-items:flex-start;justify-content:space-between;gap:1rem}
.post-plat{font-size:.63rem;font-family:var(--mono);text-transform:uppercase;letter-spacing:.1em;color:var(--dim);margin-bottom:.3rem}
.post-txt{font-size:.83rem;line-height:1.4}
.badge{font-size:.6rem;font-family:var(--mono);text-transform:uppercase;letter-spacing:.1em;padding:.25rem .6rem;white-space:nowrap;flex-shrink:0}
.b-pend{background:rgba(245,158,11,.15);color:var(--amber);border:1px solid rgba(245,158,11,.3)}
.b-ok{background:rgba(34,197,94,.1);color:var(--green);border:1px solid rgba(34,197,94,.25)}
.b-no{background:var(--red-dim);color:var(--red);border:1px solid var(--border-red)}
.post-btns{display:flex;gap:.4rem;margin-top:.6rem}
.btn-ok{background:rgba(34,197,94,.1);border:1px solid rgba(34,197,94,.25);color:var(--green);font-family:var(--font);font-size:.7rem;padding:.3rem .7rem;cursor:pointer;font-weight:700;text-transform:uppercase;letter-spacing:.06em;transition:all .15s}
.btn-ok:hover{background:rgba(34,197,94,.2)}
.btn-no{background:var(--red-dim);border:1px solid var(--border-red);color:var(--red);font-family:var(--font);font-size:.7rem;padding:.3rem .7rem;cursor:pointer;font-weight:700;text-transform:uppercase;letter-spacing:.06em}
.btn-no:hover{background:rgba(232,25,44,.2)}

/* CLIENTS */
.c-row{display:flex;align-items:center;padding:.9rem 1rem;border-bottom:1px solid var(--border);gap:1rem;transition:background .15s}
.c-row:hover{background:var(--surface2)}
.c-av{width:36px;height:36px;background:var(--red-dim);border:1px solid var(--border-red);display:flex;align-items:center;justify-content:center;font-size:.75rem;font-weight:700;color:var(--red);flex-shrink:0;font-family:var(--mono)}
.c-name{font-size:.88rem;font-weight:600}
.c-email{font-size:.7rem;color:var(--dim);font-family:var(--mono);margin-top:.1rem}
.ptag{font-size:.58rem;font-family:var(--mono);text-transform:uppercase;letter-spacing:.08em;padding:.15rem .4rem;background:var(--surface3);border:1px solid var(--border);color:var(--muted)}
.dot{width:7px;height:7px;border-radius:50%;flex-shrink:0}
.dot.on{background:var(--green);box-shadow:0 0 6px rgba(34,197,94,.5)}
.dot.off{background:var(--dim)}

/* SECTION HEADER */
.sh{display:flex;align-items:center;justify-content:space-between;margin-bottom:1rem}
.sh-title{font-size:.9rem;font-weight:700}

/* TOGGLE */
.tgl{position:relative;width:36px;height:20px;cursor:pointer;display:inline-block}
.tgl input{display:none}
.tgl-track{position:absolute;inset:0;background:var(--surface3);border:1px solid var(--border);border-radius:10px;transition:all .2s}
.tgl input:checked~.tgl-track{background:var(--red);border-color:var(--red)}
.tgl-thumb{position:absolute;top:2px;left:2px;width:14px;height:14px;background:#fff;border-radius:50%;transition:transform .2s}
.tgl input:checked~.tgl-thumb{transform:translateX(16px)}
.tgl-row{display:flex;align-items:center;justify-content:space-between;padding:.5rem 0;font-size:.82rem;color:var(--muted)}

/* BACK */
.back{display:flex;align-items:center;gap:.4rem;font-size:.75rem;color:var(--muted);cursor:pointer;margin-bottom:1.5rem;font-family:var(--mono);text-transform:uppercase;letter-spacing:.1em;background:none;border:none;transition:color .15s}
.back:hover{color:var(--red)}

/* BTN-SM */
.bsm{font-size:.68rem;font-family:var(--font);padding:.3rem .7rem;cursor:pointer;font-weight:700;text-transform:uppercase;letter-spacing:.06em;border:1px solid var(--border);background:transparent;color:var(--muted);transition:all .15s}
.bsm:hover{border-color:var(--red);color:var(--red)}

/* MODAL */
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.88);z-index:999;display:flex;align-items:center;justify-content:center;padding:1rem}
.modal{background:var(--surface);border:1px solid var(--border-red);width:100%;max-width:500px;max-height:85vh;overflow-y:auto;position:relative}
.modal::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--red)}
.m-head{padding:1.2rem 1.5rem;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between}
.m-title{font-size:.88rem;font-weight:700;text-transform:uppercase;letter-spacing:.08em}
.m-close{background:transparent;border:none;color:var(--muted);font-size:1.1rem;cursor:pointer;padding:.2rem .4rem;transition:color .15s}
.m-close:hover{color:var(--red)}
.m-body{padding:1.5rem}
.fg{margin-bottom:1rem}
.fr{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
select{width:100%;background:var(--surface2);border:1px solid var(--border);color:var(--text);font-family:var(--font);font-size:.85rem;padding:.65rem .8rem;margin-bottom:1rem;outline:none;cursor:pointer}
select:focus{border-color:var(--red)}
textarea{width:100%;background:var(--surface2);border:1px solid var(--border);color:var(--text);font-family:var(--font);font-size:.85rem;padding:.65rem .8rem;margin-bottom:1rem;outline:none;resize:vertical;min-height:80px}
textarea:focus{border-color:var(--red)}

/* PLATFORM CHECKS */
.plat-checks{display:flex;flex-wrap:wrap;gap:.5rem}
.plat-opt{padding:.35rem .7rem;border:1px solid var(--border);cursor:pointer;font-size:.75rem;font-family:var(--mono);text-transform:uppercase;letter-spacing:.06em;color:var(--muted);transition:all .15s;user-select:none}
.plat-opt.on{border-color:var(--red);color:var(--red);background:var(--red-dim)}

/* CODE */
.code-box{background:var(--surface2);border:1px solid var(--border-red);padding:1.2rem;text-align:center;margin:1rem 0}
.code-val{font-family:var(--mono);font-size:2.2rem;font-weight:700;letter-spacing:.4em;color:var(--red)}
.code-lbl{font-size:.65rem;color:var(--dim);text-transform:uppercase;letter-spacing:.1em;margin-bottom:.5rem}

/* TOAST */
#toast{position:fixed;bottom:2rem;right:2rem;background:var(--surface);border:1px solid var(--border-red);border-left:3px solid var(--red);color:var(--text);font-size:.8rem;padding:.75rem 1rem;z-index:9999;font-family:var(--mono);opacity:0;transform:translateY(10px);transition:all .25s;pointer-events:none;max-width:300px}
#toast.show{opacity:1;transform:translateY(0)}

.empty{text-align:center;padding:2rem;color:var(--dim);font-size:.8rem;font-family:var(--mono)}
.divider{height:1px;background:var(--border);margin:1.5rem 0}

@media(max-width:768px){
.sidebar{width:56px}.s-logo .name,.s-logo .role,.s-item span:not(.nav-ico),.s-bottom span{display:none}
.main{margin-left:56px}.g2,.g3,.t-split,.fr{grid-template-columns:1fr}}
</style>
</head>
<body>

<div id="toast"></div>

<!-- LOGIN -->
<div id="login-screen">
  <div class="login-box">
    <div class="logo">by<span>.</span>agency</div>
    <div class="logo-sub">Client Portal</div>
    <div class="tabs">
      <button class="tab on" id="tab-admin" onclick="switchTab('admin')">Agência</button>
      <button class="tab" id="tab-client" onclick="switchTab('client')">Cliente</button>
    </div>
    <div id="form-admin">
      <div class="fg"><label>Email</label><input type="email" id="a-email" placeholder="seu@email.com"></div>
      <div class="fg"><label>Senha</label><input type="password" id="a-pass" placeholder="••••••••" onkeydown="if(event.key==='Enter')doLogin()"></div>
      <button class="btn" onclick="doLogin()">Entrar</button>
      <div class="err" id="a-err"></div>
    </div>
    <div id="form-client" style="display:none">
      <div class="fg"><label>Código de Acesso (4 letras)</label><input type="text" id="c-code" placeholder="XXXX" maxlength="4" style="text-transform:uppercase;letter-spacing:.3em;font-family:var(--mono);font-size:1.2rem;text-align:center" onkeydown="if(event.key==='Enter')doLoginClient()"></div>
      <button class="btn" onclick="doLoginClient()">Acessar Portal</button>
      <div class="err" id="c-err"></div>
    </div>
  </div>
</div>

<!-- APP -->
<div id="app">
  <div class="sidebar">
    <div class="s-logo">
      <div class="name">by<span>.</span>agency</div>
      <div class="role" id="s-role"></div>
    </div>
    <nav class="s-nav">
      <div id="nav-admin" style="display:none">
        <div class="s-section">Menu</div>
        <div class="s-item on" onclick="go('dashboard')" data-v="dashboard"><span>⬡</span><span>Dashboard</span></div>
        <div class="s-item" onclick="go('clients')" data-v="clients"><span>◈</span><span>Clientes</span></div>
        <div class="s-item" onclick="go('posts-admin')" data-v="posts-admin"><span>◎</span><span>Postagens</span></div>
      </div>
      <div id="nav-client" style="display:none">
        <div class="s-section">Menu</div>
        <div class="s-item on" onclick="go('cdash')" data-v="cdash"><span>⬡</span><span>Overview</span></div>
        <div class="s-item" onclick="go('cposts')" data-v="cposts"><span>◎</span><span>Postagens</span></div>
        <div class="s-item" onclick="go('ctasks')" data-v="ctasks"><span>◈</span><span>Tarefas</span></div>
      </div>
    </nav>
    <div class="s-bottom">
      <button class="s-logout" onclick="doLogout()">→ <span>Sair</span></button>
    </div>
  </div>

  <div class="main">
    <div class="topbar">
      <div class="page-title" id="ptitle">Dashboard</div>
      <div class="user-info" id="uinfo"></div>
    </div>
    <div class="content">
      <div class="view on" id="view-dashboard"></div>
      <div class="view" id="view-clients"></div>
      <div class="view" id="view-cdetail"></div>
      <div class="view" id="view-posts-admin"></div>
      <div class="view" id="view-cdash"></div>
      <div class="view" id="view-cposts"></div>
      <div class="view" id="view-ctasks"></div>
    </div>
  </div>
</div>

<!-- MODAL: Novo Cliente -->
<div class="overlay" id="mo-client" style="display:none">
  <div class="modal">
    <div class="m-head"><div class="m-title">Novo Cliente</div><button class="m-close" onclick="cm('mo-client')">✕</button></div>
    <div class="m-body">
      <div class="fr">
        <div class="fg"><label>Nome</label><input type="text" id="nc-name" placeholder="Nome"></div>
        <div class="fg"><label>Email</label><input type="email" id="nc-email" placeholder="email@cliente.com"></div>
      </div>
      <div class="fg">
        <label>Mídias Sociais</label>
        <div class="plat-checks" id="nc-plats">
          <div class="plat-opt" data-p="instagram" onclick="togPlat(this)">Instagram</div>
          <div class="plat-opt" data-p="facebook" onclick="togPlat(this)">Facebook</div>
          <div class="plat-opt" data-p="tiktok" onclick="togPlat(this)">TikTok</div>
          <div class="plat-opt" data-p="youtube" onclick="togPlat(this)">YouTube</div>
          <div class="plat-opt" data-p="linkedin" onclick="togPlat(this)">LinkedIn</div>
        </div>
      </div>
      <div class="fg">
        <div class="tgl-row"><span>Cliente Ativo</span>
          <label class="tgl"><input type="checkbox" id="nc-active" checked><div class="tgl-track"></div><div class="tgl-thumb"></div></label>
        </div>
      </div>
      <button class="btn" onclick="saveClient()">Criar & Gerar Código</button>
    </div>
  </div>
</div>

<!-- MODAL: Código gerado -->
<div class="overlay" id="mo-code" style="display:none">
  <div class="modal">
    <div class="m-head"><div class="m-title">Cliente Criado!</div><button class="m-close" onclick="cm('mo-code')">✕</button></div>
    <div class="m-body">
      <p style="font-size:.82rem;color:var(--muted);margin-bottom:.5rem">Envie este código para o cliente acessar o portal:</p>
      <div class="code-box"><div class="code-lbl">Código de Acesso</div><div class="code-val" id="show-code">????</div></div>
      <p style="font-size:.7rem;color:var(--dim);font-family:var(--mono)">✓ Notificação registrada para aanaitaca@gmail.com</p>
    </div>
  </div>
</div>

<!-- MODAL: Nova Postagem -->
<div class="overlay" id="mo-post" style="display:none">
  <div class="modal">
    <div class="m-head"><div class="m-title">Nova Postagem</div><button class="m-close" onclick="cm('mo-post')">✕</button></div>
    <div class="m-body">
      <div class="fg"><label>Cliente</label><select id="np-client"></select></div>
      <div class="fr">
        <div class="fg"><label>Plataforma</label>
          <select id="np-plat">
            <option value="instagram">Instagram</option><option value="facebook">Facebook</option>
            <option value="tiktok">TikTok</option><option value="youtube">YouTube</option><option value="linkedin">LinkedIn</option>
          </select>
        </div>
        <div class="fg"><label>Semana</label><input type="text" id="np-week" placeholder="Semana 1"></div>
      </div>
      <div class="fg"><label>Descrição / Legenda</label><textarea id="np-cap" placeholder="Descreva a postagem..."></textarea></div>
      <button class="btn" onclick="savePost()">Criar Postagem</button>
    </div>
  </div>
</div>

<script>
// ===================== STATE =====================
const AE = 'aanaitaca@gmail.com', AP = 'byagency2024';
let S = { ses: null, clients: [], view: 'dashboard', detailId: null, pf: 'all', pcf: 'all' };

function save() { try { localStorage.setItem('bya_v2', JSON.stringify({ clients: S.clients })); } catch(e){} }
function load() {
  try {
    const d = JSON.parse(localStorage.getItem('bya_v2') || '{}');
    if (d.clients && d.clients.length) { S.clients = d.clients; return; }
  } catch(e) {}
  S.clients = [{
    id:'demo1', name:'Demo Cliente', email:'demo@cliente.com',
    platforms:['instagram','facebook'], active:true, code:'DEMO',
    pipeline:{ step:1, steps:[{l:'Onboarding',d:'3 dias'},{l:'Estratégia',d:'3 dias'},{l:'Postagens',d:'3 dias'},{l:'Aprovação',d:'Semanal'}] },
    aTasks:[{id:'a1',t:'Criar briefing inicial',done:true},{id:'a2',t:'Configurar redes sociais',done:true},{id:'a3',t:'Criar estratégia de conteúdo',done:false}],
    cTasks:[{id:'c1',t:'Enviar fotos de referência',done:false},{id:'c2',t:'Aprovar identidade visual',done:false}],
    posts:[
      {id:'p1',plat:'instagram',week:'Semana 1',cap:'Lançamento da nova coleção! ☀️ Confira o link na bio.',status:'pending',ts:Date.now()-1e6},
      {id:'p2',plat:'facebook',week:'Semana 1',cap:'Novidades chegando! Fique de olho nas nossas redes.',status:'approved',ts:Date.now()-2e6}
    ],
    ts:Date.now()
  }];
  save();
}

// ===================== UTILS =====================
function uid() { return 'id'+Math.random().toString(36).substr(2,9) }
function ini(n) { return n.split(' ').slice(0,2).map(w=>w[0]).join('').toUpperCase() }
function genCode() {
  const ch='ABCDEFGHJKLMNPQRSTUVWXYZ'; let c='';
  for(let i=0;i<4;i++) c+=ch[Math.floor(Math.random()*ch.length)];
  return S.clients.find(x=>x.code===c) ? genCode() : c;
}
function toast(m) {
  const t=document.getElementById('toast'); t.textContent=m; t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),2600);
}
function om(id) { document.getElementById(id).style.display='flex'; }
function cm(id) { document.getElementById(id).style.display='none'; }
function gc(id) { return S.clients.find(c=>c.id===id); }
function bstat(s) { return {pending:'<span class="badge b-pend">Pendente</span>',approved:'<span class="badge b-ok">Aprovado</span>',rejected:'<span class="badge b-no">Rejeitado</span>'}[s] }
function blbl(s) { return {pending:'Pendente',approved:'Aprovado',rejected:'Rejeitado'}[s] }

// ===================== AUTH =====================
function switchTab(t) {
  document.getElementById('tab-admin').classList.toggle('on', t==='admin');
  document.getElementById('tab-client').classList.toggle('on', t==='client');
  document.getElementById('form-admin').style.display = t==='admin'?'':'none';
  document.getElementById('form-client').style.display = t==='client'?'':'none';
}
function doLogin() {
  const em = document.getElementById('a-email').value.trim();
  const pw = document.getElementById('a-pass').value;
  document.getElementById('a-err').textContent = '';
  if (em === AE && pw === AP) {
    S.ses = { type:'admin' };
    document.getElementById('login-screen').style.display = 'none';
    document.getElementById('app').style.display = 'block';
    document.getElementById('nav-admin').style.display = '';
    document.getElementById('nav-client').style.display = 'none';
    document.getElementById('s-role').textContent = 'Admin';
    document.getElementById('uinfo').textContent = AE;
    go('dashboard');
  } else {
    document.getElementById('a-err').textContent = 'Email ou senha incorretos.';
  }
}
function doLoginClient() {
  const code = document.getElementById('c-code').value.trim().toUpperCase();
  document.getElementById('c-err').textContent = '';
  const cl = S.clients.find(c=>c.code===code && c.active);
  if (cl) {
    S.ses = { type:'client', cid:cl.id };
    document.getElementById('login-screen').style.display = 'none';
    document.getElementById('app').style.display = 'block';
    document.getElementById('nav-admin').style.display = 'none';
    document.getElementById('nav-client').style.display = '';
    document.getElementById('s-role').textContent = cl.name;
    document.getElementById('uinfo').textContent = cl.name;
    go('cdash');
  } else {
    document.getElementById('c-err').textContent = 'Código inválido ou cliente inativo.';
  }
}
function doLogout() {
  S.ses = null;
  document.getElementById('app').style.display = 'none';
  document.getElementById('login-screen').style.display = '';
  document.getElementById('a-pass').value = '';
  document.getElementById('c-code').value = '';
  document.getElementById('a-err').textContent = '';
  document.getElementById('c-err').textContent = '';
}

// ===================== NAVIGATION =====================
const titles = { dashboard:'Dashboard', clients:'Clientes', cdetail:'Perfil do Cliente', 'posts-admin':'Postagens', cdash:'Overview', cposts:'Postagens', ctasks:'Tarefas' };
function go(v) {
  document.querySelectorAll('.view').forEach(el=>el.classList.remove('on'));
  const el = document.getElementById('view-'+v);
  if (el) el.classList.add('on');
  document.querySelectorAll('.s-item').forEach(it=>it.classList.toggle('on', it.dataset.v===v));
  document.getElementById('ptitle').textContent = titles[v] || v;
  S.view = v;
  render(v);
}
function render(v) {
  if (v==='dashboard') rDash();
  else if (v==='clients') rClients();
  else if (v==='cdetail') rDetail();
  else if (v==='posts-admin') rPostsAdmin();
  else if (v==='cdash') rCDash();
  else if (v==='cposts') rCPosts();
  else if (v==='ctasks') rCTasks();
}

// ===================== DASHBOARD =====================
function rDash() {
  const act = S.clients.filter(c=>c.active).length;
  const pend = S.clients.reduce((a,c)=>a+c.posts.filter(p=>p.status==='pending').length,0);
  let html = `<div class="g3" style="margin-bottom:1.5rem">
    <div class="stat"><div class="stat-lbl">Total Clientes</div><div class="stat-val">${S.clients.length}</div></div>
    <div class="stat"><div class="stat-lbl">Clientes Ativos</div><div class="stat-val r">${act}</div></div>
    <div class="stat"><div class="stat-lbl">Aprovações Pendentes</div><div class="stat-val">${pend}</div></div>
  </div>
  <div class="g2">
    <div class="card"><div class="card-label">Clientes Ativos</div>`;
  const active = S.clients.filter(c=>c.active);
  html += active.length ? active.map(c=>`<div class="c-row" onclick="openDetail('${c.id}')" style="cursor:pointer">
    <div class="c-av">${ini(c.name)}</div>
    <div style="flex:1"><div class="c-name">${c.name}</div><div class="c-email">${c.email}</div></div>
    <div class="dot on"></div>
  </div>`).join('') : '<div class="empty">Nenhum cliente ativo</div>';
  html += `</div><div class="card"><div class="card-label">Aprovações Pendentes</div>`;
  const pends = S.clients.flatMap(c=>c.posts.filter(p=>p.status==='pending').map(p=>({...p,cn:c.name,cid:c.id})));
  html += pends.length ? pends.map(p=>`<div class="post">
    <div style="flex:1"><div class="post-plat">${p.plat} — ${p.cn} — ${p.week}</div>
    <div class="post-txt">${p.cap}</div>
    <div class="post-btns">
      <button class="btn-ok" onclick="setStatus('${p.cid}','${p.id}','approved');rDash()">Aprovar</button>
      <button class="btn-no" onclick="setStatus('${p.cid}','${p.id}','rejected');rDash()">Rejeitar</button>
    </div></div>
    <span class="badge b-pend">Pendente</span>
  </div>`).join('') : '<div class="empty">Nenhuma pendente</div>';
  html += '</div></div>';
  document.getElementById('view-dashboard').innerHTML = html;
}

// ===================== CLIENTS =====================
function rClients() {
  let html = `<div class="sh"><div class="sh-title">Todos os Clientes</div><button class="btn-add" onclick="openNewClient()">+ Novo Cliente</button></div>
  <div class="card" style="padding:0">`;
  html += S.clients.length ? S.clients.map(c=>`<div class="c-row">
    <div class="c-av">${ini(c.name)}</div>
    <div style="flex:1;cursor:pointer" onclick="openDetail('${c.id}')">
      <div class="c-name">${c.name}</div>
      <div class="c-email">${c.email}</div>
      <div style="display:flex;gap:.3rem;flex-wrap:wrap;margin-top:.3rem">${c.platforms.map(p=>`<span class="ptag">${p}</span>`).join('')}</div>
    </div>
    <div style="display:flex;align-items:center;gap:.7rem">
      <label class="tgl"><input type="checkbox" ${c.active?'checked':''} onchange="togActive('${c.id}',this.checked)"><div class="tgl-track"></div><div class="tgl-thumb"></div></label>
      <div class="dot ${c.active?'on':'off'}"></div>
      <button class="bsm" onclick="delClient('${c.id}')">Excluir</button>
    </div>
  </div>`).join('') : '<div class="empty">Nenhum cliente cadastrado</div>';
  html += '</div>';
  document.getElementById('view-clients').innerHTML = html;
}

function openNewClient() {
  document.getElementById('nc-name').value='';
  document.getElementById('nc-email').value='';
  document.getElementById('nc-active').checked=true;
  document.querySelectorAll('#nc-plats .plat-opt').forEach(el=>el.classList.remove('on'));
  om('mo-client');
}
function togPlat(el) { el.classList.toggle('on'); }
function saveClient() {
  const name=document.getElementById('nc-name').value.trim();
  const email=document.getElementById('nc-email').value.trim();
  if(!name||!email){toast('Preencha nome e email');return;}
  const platforms=[...document.querySelectorAll('#nc-plats .plat-opt.on')].map(el=>el.dataset.p);
  const active=document.getElementById('nc-active').checked;
  const code=genCode();
  S.clients.push({
    id:uid(), name, email, platforms, active, code,
    pipeline:{step:0,steps:[{l:'Onboarding',d:'3 dias'},{l:'Estratégia',d:'3 dias'},{l:'Postagens',d:'3 dias'},{l:'Aprovação',d:'Semanal'}]},
    aTasks:[], cTasks:[], posts:[], ts:Date.now()
  });
  save(); cm('mo-client');
  document.getElementById('show-code').textContent=code;
  om('mo-code');
  toast(`Cliente ${name} criado — código: ${code}`);
  if(S.view==='clients') rClients();
}
function togActive(id,v) { const c=gc(id); if(c){c.active=v;save();toast(v?'Cliente ativado':'Desativado');} }
function delClient(id) {
  if(!confirm('Excluir este cliente?'))return;
  S.clients=S.clients.filter(c=>c.id!==id); save(); rClients(); toast('Cliente excluído');
}

// ===================== DETAIL =====================
function openDetail(id) { S.detailId=id; go('cdetail'); }
function rDetail() {
  const c=gc(S.detailId); if(!c)return;
  const ico=['◎','◈','⬡','✓'];
  let html=`<button class="back" onclick="go('clients')">← Voltar</button>
  <div style="display:flex;align-items:center;gap:1rem;margin-bottom:1.5rem">
    <div class="c-av" style="width:46px;height:46px;font-size:.9rem">${ini(c.name)}</div>
    <div>
      <div style="font-size:1.1rem;font-weight:700">${c.name}</div>
      <div style="font-size:.72rem;color:var(--dim);font-family:var(--mono)">${c.email} · Código: <span style="color:var(--red);letter-spacing:.1em">${c.code}</span></div>
      <div style="display:flex;gap:.3rem;flex-wrap:wrap;margin-top:.4rem">${c.platforms.map(p=>`<span class="ptag">${p}</span>`).join('')}</div>
    </div>
  </div>
  <div class="card" style="margin-bottom:1.5rem">
    <div class="card-label">Pipeline do Projeto</div>
    <div class="pipeline">${c.pipeline.steps.map((s,i)=>`<div class="p-step ${i<c.pipeline.step?'done':i===c.pipeline.step?'active':''}" onclick="advPipeline('${c.id}',${i})">
      <div class="p-ico">${ico[i]}</div><div class="p-label">${s.l}</div><div class="p-days">${s.d}</div>
    </div>`).join('')}</div>
    <div style="font-size:.7rem;color:var(--dim);font-family:var(--mono)">Clique na etapa para avançar</div>
  </div>
  <div class="t-split" style="margin-bottom:1.5rem">
    <div class="card">
      <div class="card-label">Tarefas — by.agency</div>
      <div id="det-at">${renderTasks(c.aTasks,'a',c.id)}</div>
      <div class="add-row">
        <input class="add-input" id="inp-at" placeholder="Nova tarefa..." onkeydown="if(event.key==='Enter')addTask('${c.id}','a')">
        <button class="btn-add" onclick="addTask('${c.id}','a')">+</button>
      </div>
    </div>
    <div class="card">
      <div class="card-label">Tarefas — Cliente</div>
      <div id="det-ct">${renderTasks(c.cTasks,'c',c.id)}</div>
      <div class="add-row">
        <input class="add-input" id="inp-ct" placeholder="Nova tarefa..." onkeydown="if(event.key==='Enter')addTask('${c.id}','c')">
        <button class="btn-add" onclick="addTask('${c.id}','c')">+</button>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="sh"><div class="card-label" style="margin:0">Postagens</div><button class="btn-add" onclick="openPostFor('${c.id}')">+ Postagem</button></div>
    <div style="height:.8rem"></div>
    <div id="det-posts">${renderPostsFor(c)}</div>
  </div>`;
  document.getElementById('view-cdetail').innerHTML=html;
}

function renderTasks(arr,type,cid) {
  if(!arr.length) return '<div class="empty" style="padding:.8rem 0">Nenhuma tarefa</div>';
  return arr.map(t=>`<div class="t-item">
    <div class="t-cb ${t.done?'on':''}" onclick="togTask('${cid}','${type}','${t.id}')"></div>
    <span class="${t.done?'done-txt':''}" style="flex:1">${t.t}</span>
    <span style="cursor:pointer;color:var(--dim);font-size:.75rem" onclick="rmTask('${cid}','${type}','${t.id}')">✕</span>
  </div>`).join('');
}

function renderPostsFor(c) {
  if(!c.posts.length) return '<div class="empty">Nenhuma postagem</div>';
  return c.posts.map(p=>`<div class="post">
    <div style="flex:1">
      <div class="post-plat">${p.plat} — ${p.week}</div>
      <div class="post-txt">${p.cap}</div>
      ${p.status==='pending'?`<div class="post-btns">
        <button class="btn-ok" onclick="setStatus('${c.id}','${p.id}','approved');rDetail()">Aprovar</button>
        <button class="btn-no" onclick="setStatus('${c.id}','${p.id}','rejected');rDetail()">Rejeitar</button>
      </div>`:''}
    </div>
    <div style="display:flex;flex-direction:column;align-items:flex-end;gap:.5rem">
      ${bstat(p.status)}
      <span style="cursor:pointer;color:var(--dim);font-size:.75rem" onclick="rmPost('${c.id}','${p.id}')">✕</span>
    </div>
  </div>`).join('');
}

function advPipeline(cid,step) { const c=gc(cid); c.pipeline.step=step; save(); rDetail(); toast('Pipeline atualizado'); }

function togTask(cid,type,tid) {
  const c=gc(cid); const arr=type==='a'?c.aTasks:c.cTasks;
  const t=arr.find(x=>x.id===tid); if(t){t.done=!t.done;save();}
  if(S.view==='cdetail'){document.getElementById(type==='a'?'det-at':'det-ct').innerHTML=renderTasks(arr,type,cid);}
  if(S.view==='ctasks') rCTasks();
  if(S.view==='cdash') rCDash();
}
function rmTask(cid,type,tid) {
  const c=gc(cid);
  if(type==='a') c.aTasks=c.aTasks.filter(x=>x.id!==tid);
  else c.cTasks=c.cTasks.filter(x=>x.id!==tid);
  save(); rDetail();
}
function addTask(cid,type) {
  const inp=document.getElementById(type==='a'?'inp-at':'inp-ct');
  const txt=inp.value.trim(); if(!txt)return;
  const c=gc(cid); const arr=type==='a'?c.aTasks:c.cTasks;
  arr.push({id:uid(),t:txt,done:false}); save(); inp.value='';
  document.getElementById(type==='a'?'det-at':'det-ct').innerHTML=renderTasks(arr,type,cid);
  toast('Tarefa adicionada');
}
function setStatus(cid,pid,st) {
  const c=gc(cid); const p=c.posts.find(x=>x.id===pid);
  if(p){p.status=st;save();toast(st==='approved'?'Aprovado':'Rejeitado');}
}
function rmPost(cid,pid) {
  const c=gc(cid); c.posts=c.posts.filter(p=>p.id!==pid); save();
  if(S.view==='cdetail') rDetail();
  if(S.view==='posts-admin') rPostsAdmin();
  toast('Postagem removida');
}

// ===================== POSTS ADMIN =====================
function rPostsAdmin() {
  const filt = S.pf||'all', cfilt = S.pcf||'all';
  const fbts = ['all','pending','approved','rejected'];
  const flbls = {all:'Todos',pending:'Pendente',approved:'Aprovado',rejected:'Rejeitado'};
  let html=`<div class="sh"><div class="sh-title">Gerenciar Postagens</div><button class="btn-add" onclick="openPost()">+ Nova Postagem</button></div>
  <div style="display:flex;gap:.5rem;flex-wrap:wrap;margin-bottom:1rem;align-items:center">
    ${fbts.map(f=>`<button class="${filt===f?'btn-add':'bsm'}" onclick="S.pf='${f}';rPostsAdmin()">${flbls[f]}</button>`).join('')}
    <select onchange="S.pcf=this.value;rPostsAdmin()" style="width:auto;padding:.3rem .6rem;font-size:.75rem;margin:0">
      <option value="all">Todos os clientes</option>
      ${S.clients.map(c=>`<option value="${c.id}" ${cfilt===c.id?'selected':''}>${c.name}</option>`).join('')}
    </select>
  </div>`;
  let posts = S.clients.flatMap(c=>c.posts.map(p=>({...p,cn:c.name,cid:c.id})));
  if(filt!=='all') posts=posts.filter(p=>p.status===filt);
  if(cfilt!=='all') posts=posts.filter(p=>p.cid===cfilt);
  html += posts.length ? posts.map(p=>`<div class="post">
    <div style="flex:1"><div class="post-plat">${p.plat} — ${p.cn} — ${p.week}</div>
    <div class="post-txt">${p.cap}</div>
    ${p.status==='pending'?`<div class="post-btns">
      <button class="btn-ok" onclick="setStatus('${p.cid}','${p.id}','approved');rPostsAdmin()">Aprovar</button>
      <button class="btn-no" onclick="setStatus('${p.cid}','${p.id}','rejected');rPostsAdmin()">Rejeitar</button>
    </div>`:''}
    </div>
    <div style="display:flex;flex-direction:column;align-items:flex-end;gap:.5rem">
      ${bstat(p.status)}
      <span style="cursor:pointer;color:var(--dim);font-size:.75rem" onclick="rmPost('${p.cid}','${p.id}')">✕</span>
    </div>
  </div>`).join('') : '<div class="empty">Nenhuma postagem encontrada</div>';
  document.getElementById('view-posts-admin').innerHTML=html;
}

function openPost() {
  document.getElementById('np-client').innerHTML=S.clients.map(c=>`<option value="${c.id}">${c.name}</option>`).join('');
  document.getElementById('np-week').value='';
  document.getElementById('np-cap').value='';
  om('mo-post');
}
function openPostFor(cid) {
  document.getElementById('np-client').innerHTML=S.clients.map(c=>`<option value="${c.id}" ${c.id===cid?'selected':''}>${c.name}</option>`).join('');
  document.getElementById('np-week').value='';
  document.getElementById('np-cap').value='';
  om('mo-post');
}
function savePost() {
  const cid=document.getElementById('np-client').value;
  const plat=document.getElementById('np-plat').value;
  const week=document.getElementById('np-week').value.trim()||'—';
  const cap=document.getElementById('np-cap').value.trim();
  if(!cap){toast('Adicione uma descrição');return;}
  gc(cid).posts.unshift({id:uid(),plat,week,cap,status:'pending',ts:Date.now()});
  save(); cm('mo-post'); toast('Postagem criada');
  if(S.view==='posts-admin') rPostsAdmin();
  if(S.view==='cdetail') rDetail();
}

// ===================== CLIENT VIEWS =====================
function rCDash() {
  const c=gc(S.ses.cid); if(!c)return;
  const ico=['◎','◈','⬡','✓'];
  const adone=c.aTasks.filter(t=>t.done).length, cdone=c.cTasks.filter(t=>t.done).length;
  document.getElementById('view-cdash').innerHTML=`
    <div class="card" style="margin-bottom:1.5rem">
      <div class="card-label">Status do Projeto</div>
      <div class="pipeline">${c.pipeline.steps.map((s,i)=>`<div class="p-step ${i<c.pipeline.step?'done':i===c.pipeline.step?'active':''}">
        <div class="p-ico">${ico[i]}</div><div class="p-label">${s.l}</div><div class="p-days">${s.d}</div>
      </div>`).join('')}</div>
      <div style="font-size:.72rem;color:var(--dim);font-family:var(--mono);margin-top:.5rem">
        Etapa atual: <span style="color:var(--red)">${c.pipeline.steps[c.pipeline.step]?.l}</span>
      </div>
    </div>
    <div class="g2">
      <div class="stat"><div class="stat-lbl">Tarefas by.agency</div><div class="stat-val">${adone}<span style="font-size:1rem;color:var(--dim)">/${c.aTasks.length}</span></div></div>
      <div class="stat"><div class="stat-lbl">Suas Tarefas</div><div class="stat-val r">${cdone}<span style="font-size:1rem;color:var(--dim)">/${c.cTasks.length}</span></div></div>
    </div>
  `;
}

function rCPosts() {
  const c=gc(S.ses.cid); if(!c)return;
  let html=`<div class="sh"><div class="sh-title">Aprovação de Postagens</div><span style="font-size:.7rem;color:var(--dim);font-family:var(--mono)">${c.posts.length} postagem(ns)</span></div>`;
  html += c.posts.length ? c.posts.map(p=>`<div class="post">
    <div style="flex:1"><div class="post-plat">${p.plat} — ${p.week}</div>
    <div class="post-txt">${p.cap}</div>
    ${p.status==='pending'?`<div class="post-btns">
      <button class="btn-ok" onclick="setStatus('${c.id}','${p.id}','approved');rCPosts()">✓ Aprovar</button>
      <button class="btn-no" onclick="setStatus('${c.id}','${p.id}','rejected');rCPosts()">✕ Rejeitar</button>
    </div>`:''}
    </div>
    ${bstat(p.status)}
  </div>`).join('') : '<div class="empty">Nenhuma postagem cadastrada</div>';
  document.getElementById('view-cposts').innerHTML=html;
}

function rCTasks() {
  const c=gc(S.ses.cid); if(!c)return;
  document.getElementById('view-ctasks').innerHTML=`<div class="t-split">
    <div class="card"><div class="card-label">Tarefas — by.agency</div>
      ${c.aTasks.length?c.aTasks.map(t=>`<div class="t-item">
        <div class="t-cb ${t.done?'on':''}"></div>
        <span class="${t.done?'done-txt':''}">${t.t}</span>
      </div>`).join(''):'<div class="empty" style="padding:.8rem 0">Nenhuma tarefa</div>'}
    </div>
    <div class="card"><div class="card-label">Suas Tarefas</div>
      ${c.cTasks.length?c.cTasks.map(t=>`<div class="t-item">
        <div class="t-cb ${t.done?'on':''}" onclick="togTask('${c.id}','c','${t.id}')"></div>
        <span class="${t.done?'done-txt':''}">${t.t}</span>
      </div>`).join(''):'<div class="empty" style="padding:.8rem 0">Nenhuma tarefa</div>'}
    </div>
  </div>`;
}

// ===================== INIT =====================
load();
document.getElementById('c-code').addEventListener('input',function(){this.value=this.value.toUpperCase();});
</script>
</body>
</html>
