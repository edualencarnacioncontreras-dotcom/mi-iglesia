<!DOCTYPE html>
<!--
=======================================================
SISTEMA DE GESTIÓN MINISTERIAL - VERSIÓN NUBE
Centro Cristiano Sublime Gracia de Dios
=======================================================

INSTRUCCIONES PARA PUBLICAR EN INTERNET (GRATIS):

PASO 1 — Crear proyecto Firebase (GRATIS):
  1. Ve a https://console.firebase.google.com
  2. Clic en "Agregar proyecto" → Nombra tu proyecto
  3. Ve a "Configuración del proyecto" → "Tus apps" → Ícono </> (web)
  4. Copia los datos de configuración

PASO 2 — Configurar este archivo:
  Busca "window.FIREBASE_CONFIG" en este archivo y reemplaza los valores con los tuyos.

PASO 3 — Configurar Firestore:
  1. En Firebase Console → "Firestore Database" → Crear base de datos
  2. Elegir "Modo de producción" o "Modo de prueba" (prueba es más fácil al inicio)
  3. En "Reglas" poner:
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /{document=**} {
           allow read, write: if true;
         }
       }
     }

PASO 4 — Publicar el archivo (2 opciones GRATIS):
  
  OPCIÓN A - GitHub Pages:
  1. Crea cuenta en https://github.com
  2. Crea repositorio nuevo (ej: "mi-iglesia")
  3. Sube este archivo como "index.html"
  4. Ve a Settings → Pages → Branch: main → Save
  5. Tu link: https://TU_USUARIO.github.io/mi-iglesia

  OPCIÓN B - Netlify (más fácil, drag and drop):
  1. Ve a https://netlify.com y crea cuenta gratis
  2. Arrastra este archivo HTML a la página
  3. ¡Listo! Te da un link público en segundos

=======================================================
-->
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Centro Cristiano Sublime Gracia - Sistema v2</title>
<style>

*{margin:0;padding:0;box-sizing:border-box}
:root{--do:#d4af37;--doc:#f4d03f;--doo:#b8941f;--ng:#0a0a0a;--nc:#141414;--go:#1c1c1c;--gr:#252525;--gm:#323232;--ex:#27ae60;--pe:#e74c3c;--in:#2980b9;--ad:#f39c12;--pu:#8e44ad}
body{font-family:Lato,sans-serif;background:var(--ng);color:#ccc;min-height:100vh;overflow-x:hidden}
::-webkit-scrollbar{width:5px}::-webkit-scrollbar-track{background:var(--nc)}::-webkit-scrollbar-thumb{background:var(--doo);border-radius:3px}
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700;900&family=Lato:wght@300;400;700&display=swap');
#loginBox{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:radial-gradient(ellipse at 30% 50%,#1a1400,var(--ng));z-index:9999}
.lcard{width:410px;background:var(--nc);border:1px solid rgba(212,175,55,.25);border-radius:20px;padding:46px 36px;text-align:center;box-shadow:0 30px 80px rgba(0,0,0,.6),0 0 40px rgba(212,175,55,.1);animation:fadeUp .5s ease}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
.lcross{width:74px;height:74px;margin:0 auto 20px;background:linear-gradient(135deg,var(--do),var(--doo));border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:32px;box-shadow:0 0 34px rgba(212,175,55,.35)}
.lcard h1{font-family:Cinzel,serif;color:var(--do);font-size:18px;letter-spacing:3px;text-transform:uppercase}
.lcard h2{color:#777;font-size:11px;font-weight:300;margin-bottom:30px;margin-top:3px;letter-spacing:1px}
.lg{margin-bottom:13px;text-align:left}
.lg label{display:block;color:var(--do);font-size:10px;text-transform:uppercase;letter-spacing:1px;margin-bottom:5px;font-weight:700}
.lg select,.lg input{width:100%;padding:11px 13px;background:var(--gr);border:1px solid var(--gm);border-radius:10px;color:#fff;font-size:13px;font-family:Lato,sans-serif;transition:all .3s}
.lg select:focus,.lg input:focus{outline:none;border-color:var(--do);box-shadow:0 0 0 3px rgba(212,175,55,.1)}
.lg select option{background:var(--gr)}
.btnl{width:100%;margin-top:16px;padding:12px;border:none;border-radius:10px;background:linear-gradient(135deg,var(--do),var(--doo));color:var(--ng);font-weight:700;font-size:13px;font-family:Cinzel,serif;letter-spacing:2px;cursor:pointer;text-transform:uppercase;transition:all .3s}
.btnl:hover{transform:translateY(-2px);box-shadow:0 8px 22px rgba(212,175,55,.32)}
.lhint{color:#555;font-size:11px;margin-top:16px;line-height:2}.lhint b{color:var(--do)}
#mainApp{display:none;min-height:100vh;flex-direction:column}
.hdr{background:linear-gradient(90deg,var(--nc),var(--go));border-bottom:2px solid rgba(212,175,55,.28);padding:10px 20px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:500}
.hdr-b{display:flex;align-items:center;gap:12px}
.hdr-ico{width:44px;height:44px;background:linear-gradient(135deg,var(--do),var(--doo));border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:19px;box-shadow:0 0 16px rgba(212,175,55,.28);flex-shrink:0}
.hdr-title{font-family:Cinzel,serif;color:var(--do);font-size:14px;letter-spacing:1px}
.hdr-sub{color:#666;font-size:10px;font-weight:300;margin-top:1px}
.hdr-r{display:flex;align-items:center;gap:11px}
.ub{display:flex;align-items:center;gap:8px;padding:6px 13px;background:rgba(212,175,55,.07);border:1px solid rgba(212,175,55,.16);border-radius:50px;color:var(--do);font-size:11px}
.ur{padding:2px 8px;border-radius:20px;font-size:9px;font-weight:700;text-transform:uppercase}
.btnlo{padding:6px 14px;background:rgba(231,76,60,.12);border:1px solid rgba(231,76,60,.25);color:var(--pe);border-radius:8px;cursor:pointer;font-size:11px;font-weight:700;text-transform:uppercase;transition:all .3s;font-family:Lato,sans-serif}
.btnlo:hover{background:var(--pe);color:#fff}
.hcumple{color:var(--ad);font-size:11px;display:none}
.app-body{display:flex;flex:1;height:calc(100vh - 68px);overflow:hidden}
.sidebar{width:215px;background:var(--nc);border-right:1px solid rgba(212,175,55,.1);overflow-y:auto;flex-shrink:0}
.sb-sec{padding:17px 13px 3px;color:#555;font-size:9px;text-transform:uppercase;letter-spacing:2px;font-weight:700}
.ni{display:flex;align-items:center;gap:10px;padding:10px 17px;color:#777;cursor:pointer;transition:all .2s;border-left:3px solid transparent;font-size:12px}
.ni:hover{color:var(--do);background:rgba(212,175,55,.04);border-left-color:rgba(212,175,55,.2)}
.ni.activo{color:var(--do);background:rgba(212,175,55,.07);border-left-color:var(--do)}
.ni .ico{font-size:16px;width:20px;text-align:center;flex-shrink:0}
.ndv{height:1px;background:rgba(212,175,55,.07);margin:7px 13px}
.contenido{flex:1;overflow-y:auto;background:#0d0d0d}
.vp{display:none;padding:22px;animation:fadeIn .22s ease}
.vp.activa{display:block}
@keyframes shake{0%,100%{transform:translateX(0)}20%,60%{transform:translateX(-6px)}40%,80%{transform:translateX(6px)}}
@keyframes fadeIn{from{opacity:0;transform:translateY(3px)}to{opacity:1;transform:translateY(0)}}
.ph{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;padding-bottom:16px;border-bottom:1px solid rgba(212,175,55,.1)}
.ph-t{font-family:Cinzel,serif;color:var(--do);font-size:19px;letter-spacing:1px}
.ph-s{color:#666;font-size:11px;margin-top:2px}
.sg{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:14px;margin-bottom:20px}
.sc{background:var(--nc);border:1px solid rgba(212,175,55,.1);border-radius:13px;padding:18px;position:relative;overflow:hidden;transition:all .3s}
.sc:hover{transform:translateY(-2px);border-color:rgba(212,175,55,.25);box-shadow:0 0 24px rgba(212,175,55,.07)}
.sc::before{content:'';position:absolute;top:0;right:0;width:65px;height:65px;border-radius:0 13px 0 65px;opacity:.1}
.sc.do::before{background:var(--do)}.sc.ve::before{background:var(--ex)}.sc.az::before{background:var(--in)}.sc.ro::before{background:var(--pe)}.sc.pu::before{background:var(--pu)}.sc.na::before{background:var(--ad)}
.sc-ico{font-size:24px;margin-bottom:9px}.sc-num{font-size:28px;font-weight:700;color:#fff;font-family:Cinzel,serif}.sc-lbl{color:#777;font-size:10px;text-transform:uppercase;letter-spacing:1px;margin-top:2px}
.panel{background:var(--nc);border:1px solid rgba(212,175,55,.1);border-radius:13px;margin-bottom:16px;overflow:hidden}
.ph2{background:rgba(212,175,55,.05);padding:12px 17px;border-bottom:1px solid rgba(212,175,55,.1);display:flex;align-items:center;justify-content:space-between;font-family:Cinzel,serif;color:var(--do);font-size:12px;letter-spacing:1px}
.pb{padding:17px}
.fg{display:grid;grid-template-columns:repeat(auto-fit,minmax(185px,1fr));gap:12px;margin-bottom:12px}
.ff{display:flex;flex-direction:column}.ff.full{grid-column:1/-1}
.ff label{font-size:9px;color:#777;text-transform:uppercase;letter-spacing:1px;margin-bottom:4px;font-weight:700}
.ff input,.ff select,.ff textarea{padding:9px 12px;background:var(--gr);border:1px solid var(--gm);border-radius:9px;color:#fff;font-size:13px;font-family:Lato,sans-serif;transition:all .3s}
.ff input:focus,.ff select:focus,.ff textarea:focus{outline:none;border-color:var(--do);box-shadow:0 0 0 3px rgba(212,175,55,.09)}
.ff select option{background:var(--gr)}.ff textarea{resize:vertical;min-height:75px}
input[type=date],input[type=time]{color-scheme:dark}
.btn{padding:8px 18px;border:none;border-radius:8px;cursor:pointer;font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:1px;transition:all .2s;font-family:Lato,sans-serif;display:inline-flex;align-items:center;gap:6px}
.btn:hover{transform:translateY(-1px);box-shadow:0 5px 15px rgba(0,0,0,.3)}
.btn-p{background:linear-gradient(135deg,var(--do),var(--doo));color:var(--ng)}
.btn-s{background:rgba(255,255,255,.07);color:#bbb;border:1px solid rgba(255,255,255,.1)}
.btn-d{background:rgba(231,76,60,.1);color:var(--pe);border:1px solid rgba(231,76,60,.22)}
.btn-d:hover{background:var(--pe);color:#fff}
.btn-e{background:rgba(39,174,96,.1);color:var(--ex);border:1px solid rgba(39,174,96,.22)}
.btn-e:hover{background:var(--ex);color:#fff}
.btn-i{background:rgba(41,128,185,.1);color:var(--in);border:1px solid rgba(41,128,185,.22)}
.btn-i:hover{background:var(--in);color:#fff}
.btn-w{background:rgba(243,156,18,.1);color:var(--ad);border:1px solid rgba(243,156,18,.22)}
.btn-w:hover{background:var(--ad);color:var(--ng)}
.btn-wa{background:rgba(37,211,102,.1);color:#25d366;border:1px solid rgba(37,211,102,.22)}
.btn-wa:hover{background:#25d366;color:#fff}
.btn-xl{background:rgba(33,115,70,.1);color:var(--ex);border:1px solid rgba(33,115,70,.22)}
.btn-xl:hover{background:var(--ex);color:#fff}
.btn-sm{padding:6px 12px;font-size:10px}.btn-xs{padding:4px 8px;font-size:9px}
.bgrp{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.tc{overflow-x:auto;border-radius:9px;border:1px solid rgba(212,175,55,.07);margin-top:12px}
table{width:100%;border-collapse:collapse;font-size:12px}
thead th{background:rgba(212,175,55,.05);color:var(--do);padding:11px 12px;text-align:left;font-size:10px;text-transform:uppercase;letter-spacing:1px;font-weight:700;white-space:nowrap;border-bottom:1px solid rgba(212,175,55,.1)}
tbody td{padding:10px 12px;border-bottom:1px solid rgba(255,255,255,.03);color:#ccc;vertical-align:middle}
tbody tr:hover{background:rgba(212,175,55,.03)}tbody tr:last-child td{border-bottom:none}
.badge{display:inline-flex;align-items:center;padding:3px 9px;border-radius:20px;font-size:9px;font-weight:700;text-transform:uppercase;letter-spacing:.5px}
.ba{background:rgba(39,174,96,.1);color:var(--ex);border:1px solid rgba(39,174,96,.22)}
.bi{background:rgba(231,76,60,.1);color:var(--pe);border:1px solid rgba(231,76,60,.22)}
.bv{background:rgba(41,128,185,.1);color:var(--in);border:1px solid rgba(41,128,185,.22)}
.bvh{background:rgba(243,156,18,.1);color:var(--ad);border:1px solid rgba(243,156,18,.22)}
.bvn{background:rgba(142,68,173,.1);color:var(--pu);border:1px solid rgba(142,68,173,.22)}
.badm{background:rgba(231,76,60,.1);color:var(--pe);border:1px solid rgba(231,76,60,.22)}
.bpas{background:rgba(212,175,55,.1);color:var(--do);border:1px solid rgba(212,175,55,.22)}
.btes{background:rgba(39,174,96,.1);color:var(--ex);border:1px solid rgba(39,174,96,.22)}
.bsec{background:rgba(41,128,185,.1);color:var(--in);border:1px solid rgba(41,128,185,.22)}
.blid{background:rgba(142,68,173,.1);color:var(--pu);border:1px solid rgba(142,68,173,.22)}
.bvol{background:rgba(255,255,255,.05);color:#aaa;border:1px solid rgba(255,255,255,.1)}
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.82);z-index:1000;justify-content:center;align-items:center;padding:17px;backdrop-filter:blur(4px)}
.modal-overlay.activo{display:flex}
.mv{background:var(--nc);border:1px solid rgba(212,175,55,.18);border-radius:17px;width:100%;max-width:720px;max-height:90vh;overflow:hidden;display:flex;flex-direction:column;box-shadow:0 30px 80px rgba(0,0,0,.7),0 0 50px rgba(212,175,55,.07);animation:mIn .26s cubic-bezier(.34,1.56,.64,1)}
@keyframes mIn{from{opacity:0;transform:scale(.88) translateY(-14px)}to{opacity:1;transform:scale(1) translateY(0)}}
.mh{background:rgba(212,175,55,.05);padding:14px 20px;border-bottom:1px solid rgba(212,175,55,.16);display:flex;align-items:center;justify-content:space-between;font-family:Cinzel,serif;color:var(--do);font-size:14px;letter-spacing:1px}
.mx{width:28px;height:28px;background:rgba(231,76,60,.1);border:1px solid rgba(231,76,60,.22);color:var(--pe);border-radius:50%;font-size:16px;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .22s}
.mx:hover{background:var(--pe);color:#fff;transform:rotate(90deg)}
.mbody{padding:20px;overflow-y:auto;flex:1}
.mf{padding:12px 20px;border-top:1px solid rgba(212,175,55,.1);display:flex;justify-content:flex-end;gap:8px;background:rgba(0,0,0,.18)}
.sb{position:relative;flex:1;max-width:300px}
.sb input{width:100%;padding:8px 12px 8px 34px;background:var(--gr);border:1px solid var(--gm);border-radius:9px;color:#fff;font-size:12px;font-family:Lato,sans-serif;transition:all .3s}
.sb input:focus{outline:none;border-color:var(--do)}
.sb::before{content:'🔍';position:absolute;left:9px;top:50%;transform:translateY(-50%);font-size:12px}
.ag{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:9px;max-height:420px;overflow-y:auto;padding:3px}
.ac{background:var(--gr);border:2px solid transparent;border-radius:10px;padding:12px;display:flex;align-items:center;gap:10px;cursor:pointer;transition:all .2s}
.ac:hover{transform:translateY(-1px)}
.ac.presente{border-color:var(--ex);background:rgba(39,174,96,.07)}
.ac.ausente{border-color:var(--pe);background:rgba(231,76,60,.07)}
.ac.justificado{border-color:var(--ad);background:rgba(243,156,18,.07)}
.ava{width:38px;height:38px;border-radius:50%;background:linear-gradient(135deg,var(--do),var(--doo));display:flex;align-items:center;justify-content:center;color:var(--ng);font-weight:700;font-size:13px;flex-shrink:0}
.an2{font-weight:700;font-size:12px;color:#fff}.am2{font-size:10px;color:#777;margin-top:1px}
.aest{margin-left:auto;padding:3px 8px;border-radius:13px;font-size:9px;font-weight:700;text-transform:uppercase}
.ep{background:rgba(39,174,96,.16);color:var(--ex);border:1px solid rgba(39,174,96,.3)}
.ea{background:rgba(231,76,60,.16);color:var(--pe);border:1px solid rgba(231,76,60,.3)}
.ej{background:rgba(243,156,18,.16);color:var(--ad);border:1px solid rgba(243,156,18,.3)}
.en{background:#3a3a3a;color:#888}
.tg{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.tb{padding:10px 16px;border:2px solid var(--gm);background:transparent;border-radius:10px;cursor:pointer;font-size:11px;font-weight:700;color:#777;transition:all .2s;font-family:Lato,sans-serif}
.tb:hover{border-color:var(--do);color:var(--do)}.tb.activo{border-color:var(--do);background:rgba(212,175,55,.09);color:var(--do)}
.calg{display:grid;grid-template-columns:repeat(7,1fr);gap:2px}
.cdh{text-align:center;font-size:9px;font-weight:700;color:var(--do);padding:6px;text-transform:uppercase}
.cd{aspect-ratio:1;display:flex;align-items:center;justify-content:center;border-radius:6px;font-size:11px;cursor:pointer;transition:all .16s;position:relative}
.cd:hover{background:rgba(212,175,55,.1)}.cd.hoy{background:var(--do);color:var(--ng);font-weight:700}
.cd.te::after{content:'';position:absolute;bottom:2px;left:50%;transform:translateX(-50%);width:3px;height:3px;background:var(--ex);border-radius:50%}
.cd.om{color:#333}
.cel-card{background:var(--gr);border:1px solid rgba(212,175,55,.09);border-radius:12px;padding:15px;transition:all .3s;cursor:pointer}
.cel-card:hover{border-color:rgba(212,175,55,.25);transform:translateY(-2px);box-shadow:0 0 20px rgba(212,175,55,.06)}
.cel-n{font-family:Cinzel,serif;color:var(--do);font-size:13px;margin-bottom:4px}.cel-l{color:#777;font-size:10px;margin-bottom:8px}
.cel-st{display:flex;gap:12px}.cel-sn{font-size:17px;font-weight:700;color:#fff;text-align:center}.cel-sl{font-size:9px;color:#666;text-transform:uppercase;text-align:center}
.seg-c{background:var(--gr);border-left:4px solid var(--do);border-radius:0 10px 10px 0;padding:13px;margin-bottom:10px}
.seg-c.fr{border-left-color:var(--ex)}.seg-c.oc{border-left-color:var(--ad)}.seg-c.in2{border-left-color:var(--pe)}
.seg-n{font-weight:700;color:#fff;font-size:13px}.seg-p{font-size:20px;font-weight:700;font-family:Cinzel,serif}
.pbar{width:100%;height:6px;background:var(--gm);border-radius:3px;overflow:hidden;margin-top:6px}
.pfill{height:100%;border-radius:3px;transition:width .5s ease}
.tcw{position:fixed;top:72px;right:16px;z-index:9000;display:flex;flex-direction:column;gap:8px}
.toast{background:var(--nc);border-radius:10px;padding:12px 15px;box-shadow:0 8px 28px rgba(0,0,0,.4);display:flex;align-items:center;gap:10px;font-size:12px;color:#fff;min-width:250px;max-width:330px;border-left:4px solid var(--ex);animation:tIn .32s ease}
.toast.error{border-left-color:var(--pe)}.toast.warning{border-left-color:var(--ad)}.toast.info{border-left-color:var(--in)}
@keyframes tIn{from{opacity:0;transform:translateX(100%)}to{opacity:1;transform:translateX(0)}}
.txb{margin-left:auto;cursor:pointer;color:#777;font-size:16px;background:none;border:none}
.evc{background:var(--gr);border:1px solid rgba(212,175,55,.07);border-radius:10px;padding:13px;display:flex;gap:12px;align-items:flex-start;margin-bottom:9px;transition:all .2s}
.evc:hover{border-color:rgba(212,175,55,.22)}.evfb{width:46px;height:46px;background:rgba(212,175,55,.07);border:1px solid rgba(212,175,55,.22);border-radius:8px;display:flex;flex-direction:column;align-items:center;justify-content:center;flex-shrink:0}
.evd{font-family:Cinzel,serif;color:var(--do);font-size:18px;font-weight:700;line-height:1}.evm{color:#777;font-size:8px;text-transform:uppercase}
.evt{font-weight:700;color:#fff;font-size:12px;margin-bottom:2px}.evds{color:#777;font-size:10px}.evh{color:var(--do);font-size:9px;margin-top:4px;font-weight:700}
.orc{background:var(--gr);border-radius:10px;padding:13px;margin-bottom:9px;border-left:4px solid var(--pu)}
.ort{font-weight:700;color:#fff;font-size:12px}.orx{color:#999;font-size:11px;margin-top:4px;font-style:italic}.orm{color:#666;font-size:10px;margin-top:6px}
.prc{background:var(--gr);border-radius:10px;padding:13px;margin-bottom:9px;border-left:4px solid var(--in)}
.prc.vc{border-left-color:var(--pe)}.prc.pg{border-left-color:var(--ex)}
.cui{display:flex;align-items:center;gap:11px;padding:9px 0;border-bottom:1px solid rgba(255,255,255,.04)}
.cui:last-child{border-bottom:none}
.cuav{width:36px;height:36px;border-radius:50%;background:linear-gradient(135deg,var(--pu),#c39bd3);display:flex;align-items:center;justify-content:center;font-size:14px}
.cun{font-weight:700;color:#fff;font-size:12px}.cuf{font-size:10px;color:#777}.cud{margin-left:auto;font-size:11px;font-weight:700}
.plt-g{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:12px;margin-bottom:16px}
.pltc{border:2px solid rgba(212,175,55,.1);border-radius:12px;overflow:hidden;cursor:pointer;transition:all .3s}
.pltc:hover{transform:translateY(-3px);border-color:var(--do);box-shadow:0 0 20px rgba(212,175,55,.1)}
.pltpv{height:115px;display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:12px;text-align:center;padding:8px}
.plti{padding:9px;background:var(--gr)}.pltn{font-weight:700;color:#fff;font-size:11px}
.dsg{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-bottom:12px}
.dsb{padding:8px 3px;border:2px solid var(--gm);background:transparent;border-radius:8px;cursor:pointer;font-size:10px;font-weight:700;color:#777;text-align:center;transition:all .2s;font-family:Lato,sans-serif}
.dsb.activo{border-color:var(--do);color:var(--do);background:rgba(212,175,55,.07)}
.clg{display:grid;grid-template-columns:repeat(8,1fr);gap:6px;margin-bottom:10px}
.cls{height:33px;border-radius:6px;cursor:pointer;border:3px solid transparent;transition:all .16s}
.cls:hover{transform:scale(1.08)}.cls.activo{border-color:var(--do);box-shadow:0 0 9px rgba(212,175,55,.38)}
.pvbox{background:var(--ng);border-radius:10px;padding:12px;text-align:center}
canvas{max-width:100%;height:auto;border-radius:6px}
.tabs{display:flex;gap:0;border-bottom:1px solid rgba(212,175,55,.1);margin-bottom:16px}
.tab{padding:10px 16px;cursor:pointer;color:#777;font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:1px;border-bottom:3px solid transparent;transition:all .2s;margin-bottom:-1px}
.tab:hover{color:var(--do)}.tab.activo{color:var(--do);border-bottom-color:var(--do)}
.alr{border-radius:9px;padding:12px 15px;margin-bottom:12px;display:flex;align-items:flex-start;gap:10px;font-size:12px}
.alr-i{background:rgba(41,128,185,.09);border:1px solid rgba(41,128,185,.2);color:#7ec8e3}
.alr-w{background:rgba(243,156,18,.09);border:1px solid rgba(243,156,18,.2);color:#f0c96c}
.donbox{background:rgba(41,128,185,.05);border:1px solid rgba(41,128,185,.16);border-radius:10px;padding:14px;margin-top:10px}
.empty{text-align:center;padding:46px 16px;color:#555}.empty-ico{font-size:42px;margin-bottom:12px}.empty-txt{font-size:12px}
input[type=range]{-webkit-appearance:none;width:100%;height:4px;background:var(--gm);border-radius:2px;outline:none}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:14px;height:14px;background:var(--do);border-radius:50%;cursor:pointer}
input[type=color]{width:100%;height:36px;border:none;border-radius:7px;cursor:pointer;background:none}
@media(max-width:768px){
  .sidebar{position:fixed;left:-220px;top:0;bottom:0;z-index:600;transition:left .3s ease;box-shadow:4px 0 20px rgba(0,0,0,.5)}
  .sidebar.open{left:0}
  .sidebar-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:599}
  .sidebar-overlay.open{display:block}
  .sg{grid-template-columns:1fr 1fr}
  .fg{grid-template-columns:1fr}
  .hdr-title{font-size:12px}
  .hdr-sub{display:none}
  .hdr-ico{width:36px;height:36px;font-size:16px}
  .vp{padding:14px}
  .ph{flex-direction:column;gap:10px;align-items:flex-start}
  .ph-t{font-size:16px}
  .modal-overlay{padding:8px}
  .mv{border-radius:12px;max-height:95vh}
  .mbody{padding:14px}
  .app-body{height:calc(100vh - 58px)}
  .hdr{padding:8px 14px}
  .contenido{width:100%}
  .hamburger{display:flex!important}
  .ub{padding:4px 9px;font-size:10px}
  .btnlo{padding:5px 10px;font-size:10px}
  .ag{grid-template-columns:1fr}
  table{font-size:11px}
  thead th{padding:8px 8px;font-size:9px}
  tbody td{padding:7px 8px}
  .sc-num{font-size:22px}
}
@media(max-width:480px){
  .sg{grid-template-columns:1fr}
  .sc{padding:14px}
  .btn{padding:7px 12px;font-size:10px}
}
.hamburger{display:none;width:36px;height:36px;background:rgba(212,175,55,.1);border:1px solid rgba(212,175,55,.2);border-radius:8px;align-items:center;justify-content:center;cursor:pointer;font-size:18px;color:var(--do);flex-shrink:0}
.sidebar-overlay{display:none}


.perm-card{background:var(--gr);border:1px solid rgba(255,255,255,.06);border-radius:9px;padding:10px 12px;transition:all .2s}
.perm-card:hover{border-color:rgba(212,175,55,.2)}
.perm-card.activo{border-color:rgba(212,175,55,.4);background:rgba(212,175,55,.06)}
.perm-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px}
.perm-title{font-size:12px;font-weight:700;color:#fff;display:flex;align-items:center;gap:6px}
.perm-sub{display:flex;gap:4px;flex-wrap:wrap;margin-top:4px}
.perm-btn{padding:3px 8px;border-radius:5px;font-size:9px;font-weight:700;cursor:pointer;border:1px solid;transition:all .2s;font-family:Lato,sans-serif;text-transform:uppercase;letter-spacing:.5px}
.perm-btn.ver{background:rgba(41,128,185,.1);color:#2980b9;border-color:rgba(41,128,185,.3)}
.perm-btn.ver.on{background:#2980b9;color:#fff}
.perm-btn.crear{background:rgba(39,174,96,.1);color:#27ae60;border-color:rgba(39,174,96,.3)}
.perm-btn.crear.on{background:#27ae60;color:#fff}
.perm-btn.editar{background:rgba(243,156,18,.1);color:#f39c12;border-color:rgba(243,156,18,.3)}
.perm-btn.editar.on{background:#f39c12;color:#141414}
.perm-btn.eliminar{background:rgba(231,76,60,.1);color:#e74c3c;border-color:rgba(231,76,60,.3)}
.perm-btn.eliminar.on{background:#e74c3c;color:#fff}
.perm-btn.exportar{background:rgba(142,68,173,.1);color:#8e44ad;border-color:rgba(142,68,173,.3)}
.perm-btn.exportar.on{background:#8e44ad;color:#fff}

/* Reportes mejorados */
.rep-tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:16px}
.rep-tab{padding:8px 16px;border-radius:9px;cursor:pointer;font-size:11px;font-weight:700;border:2px solid transparent;transition:all .2s;font-family:Lato,sans-serif;text-transform:uppercase;letter-spacing:.5px;display:flex;align-items:center;gap:6px}
.rep-tab.fr{background:rgba(39,174,96,.1);color:#27ae60;border-color:rgba(39,174,96,.25)}
.rep-tab.fr.on{background:#27ae60;color:#fff}
.rep-tab.si{background:rgba(41,128,185,.1);color:#2980b9;border-color:rgba(41,128,185,.25)}
.rep-tab.si.on{background:#2980b9;color:#fff}
.rep-tab.oc{background:rgba(243,156,18,.1);color:#f39c12;border-color:rgba(243,156,18,.25)}
.rep-tab.oc.on{background:#f39c12;color:#141414}
.rep-tab.in2{background:rgba(231,76,60,.1);color:#e74c3c;border-color:rgba(231,76,60,.25)}
.rep-tab.in2.on{background:#e74c3c;color:#fff}
.rep-tab.seg{background:rgba(142,68,173,.1);color:#8e44ad;border-color:rgba(142,68,173,.25)}
.rep-tab.seg.on{background:#8e44ad;color:#fff}
/* Alertas de seguimiento en dashboard */
.alerta-seg{background:rgba(231,76,60,.07);border:1px solid rgba(231,76,60,.25);border-radius:11px;padding:13px 15px;margin-bottom:8px;display:flex;align-items:center;gap:12px;transition:all .2s;cursor:pointer}
.alerta-seg:hover{background:rgba(231,76,60,.12)}
.alerta-seg.oc{background:rgba(243,156,18,.07);border-color:rgba(243,156,18,.25)}
.alerta-seg.oc:hover{background:rgba(243,156,18,.12)}
.alerta-ico{font-size:22px;flex-shrink:0}
.alerta-info{flex:1}
.alerta-nom{font-weight:700;color:#fff;font-size:13px}
.alerta-det{font-size:10px;color:#888;margin-top:2px}
.alerta-badge{padding:4px 10px;border-radius:20px;font-size:9px;font-weight:700;text-transform:uppercase;white-space:nowrap}
.badge-peligro{background:rgba(231,76,60,.15);color:#e74c3c;border:1px solid rgba(231,76,60,.3)}
.badge-aviso{background:rgba(243,156,18,.15);color:#f39c12;border:1px solid rgba(243,156,18,.3)}
/* Tarjeta miembro en reporte */
.mcard{background:var(--nc);border:1px solid rgba(255,255,255,.05);border-radius:11px;padding:14px;margin-bottom:8px;transition:all .2s}
.mcard:hover{border-color:rgba(212,175,55,.2);transform:translateY(-1px)}
.mcard.fr{border-left:3px solid #27ae60}
.mcard.si{border-left:3px solid #2980b9}
.mcard.oc{border-left:3px solid #f39c12}
.mcard.in2{border-left:3px solid #e74c3c}
.mcard-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.mcard-nom{font-weight:700;color:#fff;font-size:13px}
.mcard-pct{font-size:22px;font-weight:700;font-family:Cinzel,serif}
.mcard-det{display:flex;gap:12px;font-size:10px;color:#888;flex-wrap:wrap;margin-bottom:8px}
.mcard-det span b{color:#ccc}
.pbar{height:5px;background:#222;border-radius:3px;overflow:hidden;margin-bottom:8px}
.pfill{height:100%;border-radius:3px;transition:width .4s ease}

/* Foto avatar en tabla */
.mava{width:38px;height:38px;border-radius:50%;background:#2a2a2a;border:2px solid rgba(212,175,55,.25);display:flex;align-items:center;justify-content:center;overflow:hidden;font-size:16px;color:#666;flex-shrink:0}
.mava img{width:100%;height:100%;object-fit:cover}
/* Tema pendiente card */
.tema-card{border-radius:9px;padding:10px 12px;margin-bottom:7px;border:1px solid;transition:all .2s}
.tema-card.alta{background:rgba(231,76,60,.07);border-color:rgba(231,76,60,.25)}
.tema-card.media{background:rgba(243,156,18,.07);border-color:rgba(243,156,18,.25)}
.tema-card.baja{background:rgba(39,174,96,.07);border-color:rgba(39,174,96,.2)}
.tema-card.resuelto{background:rgba(255,255,255,.02);border-color:rgba(255,255,255,.06);opacity:.6}
.tema-top{display:flex;align-items:flex-start;justify-content:space-between;gap:8px;margin-bottom:4px}
.tema-tit{font-weight:700;color:#fff;font-size:12px}
.tema-det{font-size:10px;color:#888;line-height:1.5}
.tema-meta{display:flex;gap:8px;margin-top:6px;flex-wrap:wrap;align-items:center}
.alerta-cnt{background:rgba(231,76,60,.2);color:#e74c3c;border-radius:20px;padding:2px 7px;font-size:9px;font-weight:700}
/* Tab form miembro */
.mftab.activo{background:var(--do) !important;color:#fff !important}

/* Historial de acciones del miembro */
.hist-item{display:flex;gap:10px;padding:10px 0;border-bottom:1px solid rgba(255,255,255,.05);align-items:flex-start}
.hist-item:last-child{border-bottom:none}
.hist-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0;margin-top:4px}
.hist-body{flex:1}
.hist-accion{font-size:12px;font-weight:700;color:#fff}
.hist-det{font-size:10px;color:#777;margin-top:2px;line-height:1.5}
.hist-meta{font-size:9px;color:#444;margin-top:4px;display:flex;gap:10px;flex-wrap:wrap}
/* Política contraseña custom */
.pw-req{display:flex;align-items:center;gap:7px;padding:6px 0;font-size:11px;border-bottom:1px solid rgba(255,255,255,.04)}
.pw-req:last-child{border-bottom:none}
.pw-req-ico{font-size:14px;flex-shrink:0}
.pw-req-lbl{flex:1;color:#aaa}
.pw-toggle{display:flex;align-items:center;gap:8px}
.pw-toggle input[type=checkbox]{width:16px;height:16px;accent-color:#d4af37;cursor:pointer}
.pw-toggle label{font-size:11px;color:#aaa;cursor:pointer}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>
</head>
<body>
<div class="tcw" id="toastC"></div>

<!-- PANTALLA SELECTOR DE EMPRESA -->
<div id="empresaBox" style="position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:radial-gradient(ellipse at 30% 50%,#1a1400,#0a0a0a);z-index:10000">
  <div style="width:500px;max-width:95vw;background:#141414;border:1px solid rgba(212,175,55,.25);border-radius:20px;padding:40px 36px;text-align:center;box-shadow:0 30px 80px rgba(0,0,0,.6),0 0 40px rgba(212,175,55,.1);animation:fadeUp .5s ease">
    <div style="width:70px;height:70px;margin:0 auto 20px;background:linear-gradient(135deg,#d4af37,#b8941f);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:30px;box-shadow:0 0 34px rgba(212,175,55,.35)">✝</div>
    <h1 style="font-family:Cinzel,serif;color:#d4af37;font-size:18px;letter-spacing:3px;text-transform:uppercase;margin-bottom:4px">Sistema de Gestión</h1>
    <h2 style="color:#666;font-size:11px;font-weight:300;margin-bottom:28px;letter-spacing:1px">Ministerial Multi-Organización</h2>
    
    <div id="loadingEmpresas" style="color:#666;padding:20px;font-size:13px">Cargando organizaciones... ⏳</div>
    
    <div id="listaEmpresas" style="display:none;margin-bottom:20px;max-height:260px;overflow-y:auto">
      <!-- Se llena dinámicamente -->
    </div>
    
    <div style="border-top:1px solid rgba(212,175,55,.15);padding-top:20px;margin-top:4px">
      <div style="font-size:11px;color:#555;margin-bottom:14px;letter-spacing:.5px">¿Primera vez? Crea una nueva organización</div>
      <div id="crearEmpresaForm" style="display:none">
        <div style="text-align:left;margin-bottom:12px">
          <label style="display:block;color:#d4af37;font-size:10px;text-transform:uppercase;letter-spacing:1px;margin-bottom:5px;font-weight:700">Nombre de la Organización *</label>
          <input type="text" id="newEmpNom" placeholder="Ej: Centro Cristiano Sublime Gracia" style="width:100%;padding:10px 13px;background:#252525;border:1px solid #323232;border-radius:10px;color:#fff;font-size:13px;box-sizing:border-box">
        </div>
        <div style="text-align:left;margin-bottom:12px">
          <label style="display:block;color:#d4af37;font-size:10px;text-transform:uppercase;letter-spacing:1px;margin-bottom:5px;font-weight:700">Código de Acceso (clave de administrador) *</label>
          <input type="password" id="newEmpClave" placeholder="Mínimo 6 caracteres" style="width:100%;padding:10px 13px;background:#252525;border:1px solid #323232;border-radius:10px;color:#fff;font-size:13px;box-sizing:border-box">
        </div>
        <div style="display:flex;gap:8px;justify-content:center">
          <button onclick="crearEmpresa()" style="padding:10px 20px;border:none;border-radius:10px;background:linear-gradient(135deg,#d4af37,#b8941f);color:#0a0a0a;font-weight:700;font-size:12px;font-family:Cinzel,serif;letter-spacing:2px;cursor:pointer;text-transform:uppercase">✝ Crear</button>
          <button onclick="document.getElementById('crearEmpresaForm').style.display='none';document.getElementById('btnCrear').style.display='inline-block'" style="padding:10px 16px;border:1px solid rgba(255,255,255,.1);border-radius:10px;background:transparent;color:#888;font-size:12px;cursor:pointer">Cancelar</button>
        </div>
      </div>
      <button id="btnCrear" onclick="document.getElementById('crearEmpresaForm').style.display='block';this.style.display='none'" style="padding:10px 22px;border:1px solid rgba(212,175,55,.3);border-radius:10px;background:rgba(212,175,55,.07);color:#d4af37;font-size:12px;font-weight:700;cursor:pointer;letter-spacing:1px;font-family:Cinzel,serif;text-transform:uppercase">➕ Nueva Organización</button>
    </div>
    
    <div id="empresaError" style="color:#e74c3c;font-size:11px;margin-top:12px;display:none"></div>
    
    <!-- CONFIG Firebase -->
    <div style="margin-top:24px;border-top:1px solid rgba(255,255,255,.04);padding-top:16px">
      <div id="firebaseStatus" style="font-size:10px;color:#555">⚙️ Verificando conexión Firebase...</div>
    </div>
  </div>
</div>

<div id="loginBox">
<div class="lcard">
  <div class="lcross">✝</div>
  <h1>Centro Cristiano</h1>
  <h2>Sublime Gracia de Dios</h2>
  <div class="lg"><label>Seleccionar Usuario</label><select id="selUsr" onchange="selUsr2()"><option value="">-- Seleccione --</option></select></div>
  <div class="lg"><label>Usuario</label><input type="text" id="usrInput" placeholder="Usuario" readonly></div>
  <div class="lg"><label>Contraseña</label><input type="password" id="pwInput" placeholder="Contraseña" onkeydown="if(event.key==='Enter')login()"></div>
  <button class="btnl" onclick="login()">✝ Ingresar al Sistema</button>
  <div class="lhint">Sistema Integral de Gestión Ministerial<br><b>Versión Nube</b> — Firebase Cloud<br><b>Ingresa con tu usuario y contraseña</b></div>
</div>
</div>

<div id="mainApp">
  <div class="hdr">
    <div class="hdr-b">
      <div class="hamburger" id="hambBtn" onclick="toggleSidebar()">☰</div>
      <div class="hdr-ico">✝</div>
      <div><div class="hdr-title">Centro Cristiano Sublime Gracia</div><div class="hdr-sub">Sistema Integral de Gestión Ministerial</div></div>
    </div>
    <div class="hdr-r">
      <div class="hcumple" id="hCumple">🎂 <span id="cumpleTxt"></span></div>
      <div class="ub"><span>👤</span><span id="nomUsr"></span><span id="rolUsr" class="ur"></span></div>
      <button class="btnlo" onclick="logout()">⏻ Salir</button>
    </div>
  </div>

  <div class="app-body">
    <div class="sidebar">
      <div class="sb-sec">Principal</div>
      <div class="ni" id="nav-dashboard" onclick="go('dashboard')"><span class="ico">📊</span>Dashboard</div>
      <div class="ni" id="nav-calendario" onclick="go('calendario')"><span class="ico">📅</span>Calendario</div>
      <div class="sb-sec">Membresía</div>
      <div class="ni" id="nav-membresia" onclick="go('membresia')"><span class="ico">👥</span>Miembros</div>
      <div class="ni" id="nav-visitas" onclick="go('visitas')"><span class="ico">👁️</span>Visitas</div>
      <div class="ni" id="nav-celulas" onclick="go('celulas')"><span class="ico">🏠</span>Células</div>
      <div class="ni" id="nav-ninos" onclick="go('ninos')"><span class="ico">👶</span>Área Infantil</div>
      <div class="ni" id="nav-oracion" onclick="go('oracion')"><span class="ico">🙏</span>Peticiones</div>
      <div class="sb-sec">Operaciones</div>
      <div class="ni" id="nav-asistencia" onclick="go('asistencia')"><span class="ico">📋</span>Asistencia</div>
      <div class="ni" id="nav-finanzas" onclick="go('finanzas')"><span class="ico">💰</span>Finanzas</div>
      <div class="ni" id="nav-prestamos" onclick="go('prestamos')"><span class="ico">💳</span>Préstamos</div>
      <div class="sb-sec">Reportes</div>
      <div class="ni" id="nav-reportes" onclick="go('reportes')"><span class="ico">📈</span>Reportes</div>
      <div class="sb-sec">Comunicación</div>
      <div class="ni" id="nav-publicidad" onclick="go('publicidad')"><span class="ico">📢</span>Publicidad</div>
      <div class="ni" id="nav-comunicacion" onclick="go('comunicacion')"><span class="ico">📧</span>Comunicación</div>
      <div class="ndv"></div>
      <div class="ni" id="nav-auditoria" onclick="go('auditoria')"><span class="ico">🔍</span>Auditoría</div>
      <div class="ni" id="nav-admin" onclick="go('admin')"><span class="ico">⚙️</span>Administración</div>
    </div>
    <div class="sidebar-overlay" id="sidebarOverlay" onclick="closeSidebar()"></div>

    <div class="contenido">

      <!-- DASHBOARD -->
      <div id="vp-dashboard" class="vp">
        <div class="ph"><div><div class="ph-t">📊 Dashboard</div><div class="ph-s" id="dashFecha"></div></div><button class="btn btn-s btn-sm" onclick="renderDash()">🔄 Actualizar</button></div>
        <div class="sg">
          <div class="sc do"><div class="sc-ico">👥</div><div class="sc-num" id="dMiembros">0</div><div class="sc-lbl">Miembros Activos</div></div>
          <div class="sc ve"><div class="sc-ico">💰</div><div class="sc-num" id="dFinanzas">$0</div><div class="sc-lbl">Finanzas del Mes</div></div>
          <div class="sc az"><div class="sc-ico">👶</div><div class="sc-num" id="dNinos">0</div><div class="sc-lbl">Niños Registrados</div></div>
          <div class="sc ro"><div class="sc-ico">📋</div><div class="sc-num" id="dAsist">0%</div><div class="sc-lbl">Asistencia Promedio</div></div>
          <div class="sc pu"><div class="sc-ico">🏠</div><div class="sc-num" id="dCelulas">0</div><div class="sc-lbl">Células Activas</div></div>
          <div class="sc na"><div class="sc-ico">👁️</div><div class="sc-num" id="dVisitas">0</div><div class="sc-lbl">Visitas Este Mes</div></div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
          <div class="panel"><div class="ph2">🎂 Cumpleaños Próximos</div><div class="pb"><div id="dashCumple"></div></div></div>
          <div class="panel"><div class="ph2">📅 Próximos Eventos</div><div class="pb"><div id="dashEv"></div></div></div>
          <div class="panel"><div class="ph2">💰 Resumen Financiero</div><div class="pb">
            <div style="display:flex;justify-content:space-between;margin-bottom:8px"><span style="color:#aaa;font-size:12px">Diezmos</span><span id="db_d" style="color:var(--do);font-weight:700">$0</span></div>
            <div style="display:flex;justify-content:space-between;margin-bottom:8px"><span style="color:#aaa;font-size:12px">Ofrendas</span><span id="db_o" style="color:var(--do);font-weight:700">$0</span></div>
            <div style="display:flex;justify-content:space-between;margin-bottom:8px"><span style="color:#aaa;font-size:12px">Primicias</span><span id="db_pr" style="color:var(--do);font-weight:700">$0</span></div>
            <div style="display:flex;justify-content:space-between;margin-bottom:8px"><span style="color:#aaa;font-size:12px">Donaciones</span><span id="db_dn" style="color:var(--do);font-weight:700">$0</span></div>
            <hr style="border-color:rgba(212,175,55,.1);margin:10px 0">
            <div style="display:flex;justify-content:space-between"><span style="color:#fff;font-weight:700">Total</span><span id="db_t" style="color:var(--ex);font-size:16px;font-weight:700">$0</span></div>
          </div></div>
          <div class="panel"><div class="ph2">🙏 Peticiones Recientes</div><div class="pb"><div id="dashOra"></div></div></div>
        </div>
      </div>

      <!-- CALENDARIO -->
      
        <!-- Alertas de Seguimiento Pastoral -->
        <div class="panel" style="margin-top:4px">
          <div class="ph2" style="display:flex;align-items:center;justify-content:space-between">
            <span>🔔 Alertas de Seguimiento Pastoral <span id="dashAlertasCnt" style="background:rgba(231,76,60,.2);color:#e74c3c;border-radius:20px;padding:2px 8px;font-size:10px;margin-left:6px">0</span></span>
            <button class="btn btn-s btn-xs" onclick="go('reportes')">Ver todos →</button>
          </div>
          <div class="pb" id="dashAlertas">
            <div style="color:#555;font-size:12px;padding:4px">Genera un reporte en la sección Reportes para ver las alertas aquí.</div>
          </div>
        </div>
        <!-- Alertas Temas Pendientes con Miembros -->
        <div class="panel" style="margin-top:4px">
          <div class="ph2" style="display:flex;align-items:center;justify-content:space-between">
            <span>📌 Temas Urgentes con Miembros <span id="dashTemasCnt" style="background:rgba(231,76,60,.2);color:#e74c3c;border-radius:20px;padding:2px 8px;font-size:10px;margin-left:6px">0</span></span>
            <button class="btn btn-s btn-xs" onclick="go('membresia')">Ver miembros →</button>
          </div>
          <div class="pb" id="dashTemasPend">
            <div style="color:#555;font-size:11px;padding:6px">Los temas de alta prioridad o vencidos aparecerán aquí.</div>
          </div>
        </div>
      <div id="vp-calendario" class="vp">
        <div class="ph"><div><div class="ph-t">📅 Calendario de Eventos</div><div class="ph-s">Gestiona los eventos de la iglesia</div></div><button class="btn btn-p btn-sm" onclick="openM('mEvento');document.getElementById('evId').value='';document.getElementById('evFecha').valueAsDate=new Date()">➕ Nuevo</button></div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
          <div class="panel">
            <div class="ph2"><div style="display:flex;align-items:center;justify-content:space-between;width:100%"><button class="btn btn-s btn-xs" onclick="navCal(-1)">◀</button><span id="calMes" style="font-family:Cinzel,serif;color:var(--do)"></span><button class="btn btn-s btn-xs" onclick="navCal(1)">▶</button></div></div>
            <div class="pb"><div class="calg" id="calGrid"></div></div>
          </div>
          <div class="panel"><div class="ph2">📋 Eventos del Mes</div><div class="pb" style="max-height:400px;overflow-y:auto"><div id="listaEv"></div></div></div>
        </div>
      </div>

      <!-- MEMBRESÍA -->
      <div id="vp-membresia" class="vp">
        <div class="ph">
          <div><div class="ph-t">👥 Miembros</div><div class="ph-s" id="subMiem"></div></div>
          <div style="display:flex;gap:8px;align-items:center"><div class="sb"><input type="text" id="buscarM" placeholder="Buscar..." onkeyup="filtrarM()"></div><button class="btn btn-xl btn-sm" onclick="if(!puedeExportar('membresia')){toast('Sin permiso de exportar','error');return}exportMiembrosCSV()">📊 CSV</button><button class="btn btn-p btn-sm" onclick="limpiarM()">➕ Nuevo</button></div>
        </div>
        <div class="panel">
          <div class="ph2">📝 Formulario<span id="editLbl" style="font-size:10px;color:var(--ad);display:none"> — EDITANDO</span></div>
          <div class="pb">
            <input type="hidden" id="mId">
            <div style="display:flex;gap:6px;margin-bottom:14px;flex-wrap:wrap">
              <button class="btn btn-p btn-sm mftab activo" onclick="tabMForm('general',this)">👤 General</button>
              <button class="btn btn-s btn-sm mftab" onclick="tabMForm('identidad',this)">🪪 Identidad y Foto</button>
              <button class="btn btn-s btn-sm mftab" onclick="tabMForm('temas',this)">📌 Temas Pendientes</button>
              <button class="btn btn-s btn-sm mftab" onclick="tabMForm('historial',this)">📋 Historial</button>
            </div>
            <div id="mfGeneral">
              <div class="fg">
                <div class="ff"><label>Nombre Completo *</label><input type="text" id="mNom" placeholder="Nombre y apellido"></div>
                <div class="ff"><label>Teléfono</label><input type="tel" id="mTel" placeholder="000-000-0000"></div>
                <div class="ff"><label>Email</label><input type="email" id="mEmail" placeholder="correo@ejemplo.com"></div>
                <div class="ff"><label>Dirección</label><input type="text" id="mDir" placeholder="Dirección completa"></div>
                <div class="ff"><label>Fecha Nacimiento</label><input type="date" id="mFNac"></div>
                <div class="ff"><label>Fecha Ingreso</label><input type="date" id="mFIng"></div>
                <div class="ff"><label>Estado Civil</label><select id="mECiv"><option value="soltero">Soltero/a</option><option value="casado">Casado/a</option><option value="divorciado">Divorciado/a</option><option value="viudo">Viudo/a</option></select></div>
                <div class="ff"><label>Ministerio</label><select id="mMin"><option value="ninguno">Ninguno</option><option value="alabanza">Alabanza</option><option value="intercesion">Intercesión</option><option value="ensenanza">Enseñanza</option><option value="evangelismo">Evangelismo</option><option value="jovenes">Jóvenes</option><option value="ninos">Niños</option><option value="damas">Damas</option><option value="caballeros">Caballeros</option><option value="mantenimiento">Mantenimiento</option><option value="pastora">Pastora</option><option value="pastores">Pastores</option><option value="musicos">Músicos</option><option value="danzarinas">Danzarinas</option><option value="profesoras-eb">Profesoras EB</option><option value="servicios">Servicios</option><option value="multimedia">🎬 Multimedia</option><option value="otros">Otros</option></select></div>
                <div class="ff"><label>Estado</label><select id="mEst"><option value="activo">Activo</option><option value="inactivo">Inactivo</option><option value="visitante">Visitante</option></select></div>
                <div class="ff"><label>Célula</label><select id="mCel"><option value="">Sin célula</option></select></div>
                <div class="ff full"><label>Notas</label><textarea id="mNotas" placeholder="Notas adicionales..."></textarea></div>
              </div>
            </div>
            <div id="mfIdentidad" style="display:none">
              <div class="fg">
                <div class="ff"><label>Cédula / ID Nacional</label><input type="text" id="mCedula" placeholder="000-0000000-0" maxlength="20"></div>
                <div class="ff"><label>Pasaporte (opcional)</label><input type="text" id="mPasaporte" placeholder="Número de pasaporte"></div>
                <div class="ff"><label>Fecha Vencimiento ID</label><input type="date" id="mCedulaVence"></div>
                <div class="ff"><label>Nacionalidad</label><input type="text" id="mNacionalidad" placeholder="Ej: Dominicana"></div>
              </div>
              <div style="margin-top:14px;border:1px solid rgba(255,255,255,.07);border-radius:10px;padding:14px">
                <div style="font-weight:700;color:#d4af37;font-size:12px;margin-bottom:12px">📷 Foto del Miembro</div>
                <div style="display:flex;align-items:flex-start;gap:16px;flex-wrap:wrap">
                  <div id="fotoPreview" style="width:100px;height:100px;border-radius:50%;background:#2a2a2a;border:2px solid rgba(212,175,55,.3);display:flex;align-items:center;justify-content:center;overflow:hidden;flex-shrink:0">
                    <span style="font-size:36px;color:#555" id="fotoPlaceholder">👤</span>
                    <img id="fotoImg" style="display:none;width:100%;height:100%;object-fit:cover" src="">
                  </div>
                  <div style="flex:1">
                    <input type="file" id="fotoFile" accept="image/*" style="display:none" onchange="cargarFoto(event)">
                    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:8px">
                      <button class="btn btn-s btn-sm" onclick="document.getElementById('fotoFile').click()">📷 Seleccionar foto</button>
                      <button class="btn btn-d btn-sm" onclick="borrarFoto()">🗑️ Quitar foto</button>
                    </div>
                    <div style="font-size:10px;color:#555">Formatos: JPG, PNG, WEBP. La foto se comprime y guarda en la base de datos.</div>
                    <input type="hidden" id="mFoto">
                  </div>
                </div>
              </div>
            </div>
            <div id="mfTemas" style="display:none">
              <div style="margin-bottom:12px">
                <div style="font-size:10px;color:#888;font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:10px">➕ Nuevo tema pendiente</div>
                <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:8px">
                  <input type="text" id="temaTitulo" placeholder="Ej: Consejería, seguimiento bautismo, problema familiar..." style="flex:1;min-width:180px">
                  <select id="temaPrioridad" style="padding:8px 10px;background:#2a2a2a;border:1px solid #444;border-radius:8px;color:#fff;font-size:12px">
                    <option value="alta">🔴 Alta prioridad</option>
                    <option value="media" selected>🟡 Media</option>
                    <option value="baja">🟢 Baja</option>
                  </select>
                </div>
                <textarea id="temaDetalle" placeholder="Detalles del tema, problema o situación a tratar..." rows="2" style="width:100%;padding:8px 10px;background:#2a2a2a;border:1px solid #444;border-radius:8px;color:#fff;font-size:12px;resize:vertical;box-sizing:border-box;margin-bottom:8px"></textarea>
                <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
                  <input type="date" id="temaFechaLimite" style="padding:8px 10px;background:#2a2a2a;border:1px solid #444;border-radius:8px;color:#fff;font-size:12px">
                  <label style="font-size:11px;color:#888">Fecha límite (opcional)</label>
                  <button class="btn btn-p btn-sm" onclick="agregarTema()">➕ Agregar</button>
                </div>
              </div>
              <div id="listaTemasPend">
                <div style="color:#555;font-size:12px;padding:12px;text-align:center">Guarda el miembro primero, luego agrega temas aquí.</div>
              </div>
              <input type="hidden" id="mTemas">
            </div>
            <div id="mfHistorial" style="display:none">
              <div style="margin-bottom:12px">
                <div style="font-size:10px;color:#888;font-weight:700;text-transform:uppercase;letter-spacing:1px;margin-bottom:10px">➕ Registrar acción manual</div>
                <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:8px">
                  <select id="histTipo" style="padding:8px 10px;background:#2a2a2a;border:1px solid #444;border-radius:8px;color:#fff;font-size:12px">
                    <option value="visita">🏠 Visita domiciliaria</option>
                    <option value="llamada">📞 Llamada telefónica</option>
                    <option value="consejeria">🤝 Consejería</option>
                    <option value="oracion">🙏 Oración personal</option>
                    <option value="bautismo">💧 Bautismo</option>
                    <option value="membresia">📜 Membresía</option>
                    <option value="disciplina">⚠️ Disciplina</option>
                    <option value="restauracion">✅ Restauración</option>
                    <option value="capacitacion">📚 Capacitación</option>
                    <option value="ministerio">🎤 Cambio de ministerio</option>
                    <option value="otro">📝 Otro</option>
                  </select>
                  <input type="date" id="histFecha" style="padding:8px 10px;background:#2a2a2a;border:1px solid #444;border-radius:8px;color:#fff;font-size:12px">
                </div>
                <textarea id="histDetalle" placeholder="Describe la acción, observaciones o resultado..." rows="2" style="width:100%;padding:8px 10px;background:#2a2a2a;border:1px solid #444;border-radius:8px;color:#fff;font-size:12px;resize:vertical;box-sizing:border-box;margin-bottom:8px"></textarea>
                <button class="btn btn-p btn-sm" onclick="agregarHistorial()">➕ Registrar acción</button>
              </div>
              <div id="listaHistorial" style="margin-top:8px">
                <div style="color:#555;font-size:12px;padding:8px;text-align:center">No hay acciones registradas para este miembro.</div>
              </div>
              <input type="hidden" id="mHistorial">
            </div>
            <div class="bgrp" style="margin-top:14px">
              <button class="btn btn-p" onclick="guardarM()">💾 Guardar miembro</button>
              <button class="btn btn-s" onclick="limpiarM()">🔄 Limpiar</button>
            </div>
          </div>
        </div>
        <div class="panel"><div class="ph2">👥 Lista <span id="cuentaM" style="font-size:10px;color:#666"></span></div>
          <div class="tc" style="margin-top:0;border:none;border-radius:0"><table><thead><tr><th style="width:50px">Foto</th><th>Nombre / Cédula</th><th>Ministerio</th><th>Estado</th><th>Alertas</th><th>Acciones</th></tr></thead><tbody id="tbM"></tbody></table></div>
        </div>
      </div>

      <!-- VISITAS -->
      <div id="vp-visitas" class="vp">
        <div class="ph"><div><div class="ph-t">👁️ Control de Visitas</div><div class="ph-s">Seguimiento de personas que visitan</div></div><button class="btn btn-p btn-sm" onclick="openM('mVisita');document.getElementById('visId').value=''">➕ Registrar</button></div>
        <div class="sg">
          <div class="sc az"><div class="sc-ico">👁️</div><div class="sc-num" id="vTot">0</div><div class="sc-lbl">Total Visitas</div></div>
          <div class="sc ve"><div class="sc-ico">🔄</div><div class="sc-num" id="vHab">0</div><div class="sc-lbl">Habituales</div></div>
          <div class="sc do"><div class="sc-ico">✨</div><div class="sc-num" id="vNuv">0</div><div class="sc-lbl">Visitas Nuevas</div></div>
          <div class="sc pu"><div class="sc-ico">✅</div><div class="sc-num" id="vConv">0</div><div class="sc-lbl">Convertidos</div></div>
        </div>
        <div class="panel"><div class="ph2">📋 Registro de Visitas</div>
          <div class="tc" style="margin-top:0;border:none;border-radius:0"><table><thead><tr><th>Nombre</th><th>Teléfono</th><th>Fecha</th><th>¿Cómo llegó?</th><th>Estado</th><th>Notas</th><th>Acciones</th></tr></thead><tbody id="tbVis"></tbody></table></div>
        </div>
      </div>

      <!-- CÉLULAS -->
      <div id="vp-celulas" class="vp">
        <div class="ph"><div><div class="ph-t">🏠 Grupos y Células</div><div class="ph-s">Gestión de grupos pequeños</div></div><button class="btn btn-p btn-sm" onclick="openM('mCelula');document.getElementById('celId').value=''">➕ Nueva Célula</button></div>
        <div id="celGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:16px;margin-bottom:18px"></div>
        <div class="panel"><div class="ph2">📋 Todas las Células</div>
          <div class="tc" style="margin-top:0;border:none;border-radius:0"><table><thead><tr><th>Nombre</th><th>Líder</th><th>Día/Hora</th><th>Lugar</th><th>Miembros</th><th>Acciones</th></tr></thead><tbody id="tbCel"></tbody></table></div>
        </div>
      </div>

      <!-- NIÑOS -->
      <div id="vp-ninos" class="vp">
        <div class="ph"><div><div class="ph-t">👶 Área Infantil</div></div></div>
        <div class="panel"><div class="ph2">📝 Registrar Niño</div><div class="pb">
          <div class="fg">
            <div class="ff"><label>Nombre *</label><input type="text" id="nNom" placeholder="Nombre completo"></div>
            <div class="ff"><label>Edad</label><input type="number" id="nEdad" placeholder="0" min="0" max="17"></div>
            <div class="ff"><label>Fecha Nacimiento</label><input type="date" id="nFNac"></div>
            <div class="ff"><label>Padre/Tutor *</label><select id="nPadre"><option value="">-- Seleccione --</option></select></div>
            <div class="ff"><label>Grado Escolar</label><input type="text" id="nGrado" placeholder="2do grado"></div>
            <div class="ff"><label>Tel. Emergencia</label><input type="tel" id="nEmerg" placeholder="000-000-0000"></div>
            <div class="ff full"><label>Alergias / Condiciones</label><input type="text" id="nAler" placeholder="Especifique alergias"></div>
          </div>
          <div class="bgrp"><button class="btn btn-p" onclick="guardarN()">💾 Guardar</button><button class="btn btn-s" onclick="limpiarN()">🔄 Limpiar</button></div>
        </div></div>
        <div class="panel"><div class="ph2">👶 Niños Registrados</div>
          <div class="tc" style="margin-top:0;border:none;border-radius:0"><table><thead><tr><th>Nombre</th><th>Edad</th><th>Grado</th><th>Padre/Tutor</th><th>Alergias</th><th>Tel. Emergencia</th><th>Acciones</th></tr></thead><tbody id="tbNin"></tbody></table></div>
        </div>
      </div>

      <!-- ORACIÓN -->
      <div id="vp-oracion" class="vp">
        <div class="ph"><div><div class="ph-t">🙏 Peticiones de Oración</div></div><button class="btn btn-p btn-sm" onclick="openM('mOracion');document.getElementById('orId').value=''">➕ Nueva Petición</button></div>
        <div class="tabs"><div class="tab activo" onclick="filtOra('todas',this)">Todas</div><div class="tab" onclick="filtOra('activa',this)">Activas</div><div class="tab" onclick="filtOra('respondida',this)">Respondidas</div><div class="tab" onclick="filtOra('urgente',this)">Urgentes</div></div>
        <div id="listaOra"></div>
      </div>

      <!-- ASISTENCIA -->
      <div id="vp-asistencia" class="vp">
        <div class="ph">
          <div><div class="ph-t">📋 Control de Asistencia</div></div>
          <input type="date" id="aFecha" style="padding:8px 12px;background:var(--gr);border:1px solid var(--gm);border-radius:9px;color:#fff;font-family:Lato,sans-serif;font-size:12px" onchange="cargarAsist()">
        </div>
        <div class="sg">
          <div class="sc ve"><div class="sc-ico">✅</div><div class="sc-num" id="aP">0</div><div class="sc-lbl">Presentes</div></div>
          <div class="sc ro"><div class="sc-ico">❌</div><div class="sc-num" id="aA">0</div><div class="sc-lbl">Ausentes</div></div>
          <div class="sc na"><div class="sc-ico">📝</div><div class="sc-num" id="aJ">0</div><div class="sc-lbl">Justificados</div></div>
          <div class="sc az"><div class="sc-ico">👥</div><div class="sc-num" id="aT">0</div><div class="sc-lbl">Total</div></div>
        </div>
        <div class="panel">
          <div class="ph2">Lista de Asistencia<div style="display:flex;gap:7px"><button class="btn btn-e btn-xs" onclick="marcarT('presente')">✅ Todos</button><button class="btn btn-d btn-xs" onclick="marcarT('ausente')">❌ Ninguno</button></div></div>
          <div class="pb">
            <div class="ag" id="listaAsist"></div>
            <div class="bgrp" style="justify-content:center;margin-top:18px">
              <button class="btn btn-p" onclick="guardarAsist()">💾 Guardar</button>
              <button class="btn btn-xl" onclick="if(!puedeExportar('asistencia')){toast('Sin permiso de exportar','error');return}exportAsistCSV()">📊 Exportar</button>
            </div>
          </div>
        </div>
      </div>

      <!-- FINANZAS -->
      <div id="vp-finanzas" class="vp">
        <div class="ph"><div><div class="ph-t">💰 Gestión de Finanzas</div></div><button class="btn btn-xl btn-sm" onclick="if(!puedeExportar('finanzas')){toast('Sin permiso de exportar','error');return}exportFinCSV()">📊 CSV</button></div>
        <div class="sg">
          <div class="sc do"><div class="sc-ico">📖</div><div class="sc-num" id="fDi">$0</div><div class="sc-lbl">Diezmos</div></div>
          <div class="sc az"><div class="sc-ico">🙏</div><div class="sc-num" id="fOf">$0</div><div class="sc-lbl">Ofrendas</div></div>
          <div class="sc pu"><div class="sc-ico">🌾</div><div class="sc-num" id="fPr">$0</div><div class="sc-lbl">Primicias</div></div>
          <div class="sc na"><div class="sc-ico">🎁</div><div class="sc-num" id="fDn">$0</div><div class="sc-lbl">Donaciones</div></div>
          <div class="sc ve"><div class="sc-ico">💵</div><div class="sc-num" id="fTo">$0</div><div class="sc-lbl">Total</div></div>
        </div>
        <div class="panel"><div class="ph2">➕ Nuevo Registro</div><div class="pb">
          <div class="tg">
            <button class="tb activo" onclick="selTipo('diezmo',this)">📖 Diezmo</button>
            <button class="tb" onclick="selTipo('ofrenda',this)">🙏 Ofrenda</button>
            <button class="tb" onclick="selTipo('primicia',this)">🌾 Primicia</button>
            <button class="tb" onclick="selTipo('donacion',this)">🎁 Donación</button>
            <button class="tb" onclick="selTipo('gasto',this)">📤 Gasto</button>
            <button class="tb" onclick="selTipo('otro',this)">📋 Otro</button>
          </div>
          <div class="fg">
            <div class="ff"><label>Fecha *</label><input type="date" id="fFecha"></div>
            <div class="ff"><label>Miembro/Donante</label><select id="fMiem"><option value="">-- Anónimo --</option></select></div>
            <div class="ff"><label>Monto *</label><input type="number" id="fMonto" placeholder="0.00" step="0.01" min="0"></div>
            <div class="ff"><label>Método</label><select id="fMet"><option value="efectivo">💵 Efectivo</option><option value="transferencia">🏦 Transferencia</option><option value="cheque">📄 Cheque</option><option value="tarjeta">💳 Tarjeta</option></select></div>
            <div class="ff full"><label>Descripción</label><input type="text" id="fDesc" placeholder="Notas adicionales..."></div>
          </div>
          <div id="donBox" class="donbox" style="display:none">
            <div class="fg"><div class="ff"><label>Tipo Donación</label><select id="donTipo" onchange="cambDon()"><option value="dinero">💵 Dinero</option><option value="articulos">📦 Artículos</option></select></div>
            <div class="ff" id="artBox" style="display:none"><label>Descripción Artículos</label><textarea id="donArt" placeholder="Artículos donados..."></textarea></div></div>
          </div>
          <div class="bgrp"><button class="btn btn-p" onclick="guardarFin()">💾 Guardar</button><button class="btn btn-s" onclick="limpiarFin()">🔄 Limpiar</button></div>
        </div></div>
        <div class="panel"><div class="ph2">📋 Historial</div>
          <div class="tc" style="margin-top:0;border:none;border-radius:0"><table><thead><tr><th>Fecha</th><th>Tipo</th><th>Miembro</th><th>Monto</th><th>Método</th><th>Descripción</th><th>Acciones</th></tr></thead><tbody id="tbFin"></tbody></table></div>
        </div>
      </div>

      <!-- PRÉSTAMOS -->
      <div id="vp-prestamos" class="vp">
        <div class="ph"><div><div class="ph-t">💳 Préstamos</div><div class="ph-s">Control de préstamos y pagos</div></div><button class="btn btn-p btn-sm" onclick="openM('mPrestamo');document.getElementById('preId').value='';document.getElementById('preFecha').valueAsDate=new Date()">➕ Nuevo</button></div>
        <div class="sg">
          <div class="sc az"><div class="sc-ico">💳</div><div class="sc-num" id="pTot">0</div><div class="sc-lbl">Total</div></div>
          <div class="sc na"><div class="sc-ico">⏳</div><div class="sc-num" id="pAct">0</div><div class="sc-lbl">Activos</div></div>
          <div class="sc ro"><div class="sc-ico">⚠️</div><div class="sc-num" id="pVen">0</div><div class="sc-lbl">Vencidos</div></div>
          <div class="sc ve"><div class="sc-ico">✅</div><div class="sc-num" id="pPag">0</div><div class="sc-lbl">Pagados</div></div>
        </div>
        <div id="listaPres"></div>
      </div>

      <!-- REPORTES -->
      <div id="vp-reportes" class="vp">
        <div class="ph">
          <div><div class="ph-t">📈 Reportes y Estadísticas</div><div class="ph-s">Visualiza, filtra y exporta en PDF o Excel</div></div>
        </div>

        <!-- Filtros -->
        <div class="panel"><div class="ph2">⚙️ Filtros del Reporte</div><div class="pb">
          <div class="fg">
            <div class="ff"><label>Fecha Inicio</label><input type="date" id="rFI"></div>
            <div class="ff"><label>Fecha Fin</label><input type="date" id="rFF"></div>
            <div class="ff"><label>Ministerio</label>
              <select id="rMin">
                <option value="">Todos</option>
                <option value="alabanza">Alabanza</option>
                <option value="intercesion">Intercesión</option>
                <option value="ensenanza">Enseñanza</option>
                <option value="evangelismo">Evangelismo</option>
                <option value="jovenes">Jóvenes</option>
                <option value="ninos">Niños</option>
                <option value="damas">Damas</option>
                <option value="caballeros">Caballeros</option>
              </select>
            </div>
            <div class="ff"><label>Estado miembro</label>
              <select id="rEst"><option value="">Todos</option><option value="activo">Activo</option><option value="inactivo">Inactivo</option><option value="visita">Visita</option></select>
            </div>
          </div>
          <div class="bgrp">
            <button class="btn btn-p" onclick="genReporte()">📊 Generar Reporte</button>
          </div>
        </div></div>

        <!-- Resumen por categoría -->
        <div class="sg" style="margin-bottom:14px">
          <div class="sc ve" style="cursor:pointer" onclick="filtrarReporte('siempre')">
            <div class="sc-ico">✅</div><div class="sc-num" id="rSi">0</div><div class="sc-lbl">Siempre asisten</div>
          </div>
          <div class="sc az" style="cursor:pointer" onclick="filtrarReporte('frecuente')">
            <div class="sc-ico">📅</div><div class="sc-num" id="rFr">0</div><div class="sc-lbl">Frecuentes 70%+</div>
          </div>
          <div class="sc na" style="cursor:pointer" onclick="filtrarReporte('ocasional')">
            <div class="sc-ico">🔄</div><div class="sc-num" id="rOc">0</div><div class="sc-lbl">Ocasionales</div>
          </div>
          <div class="sc ro" style="cursor:pointer" onclick="filtrarReporte('casinunca')">
            <div class="sc-ico">⚠️</div><div class="sc-num" id="rIn">0</div><div class="sc-lbl">Casi nunca</div>
          </div>
          <div class="sc pu" style="cursor:pointer" onclick="filtrarReporte('noasiste')">
            <div class="sc-ico">❌</div><div class="sc-num" id="rNo">0</div><div class="sc-lbl">No asisten</div>
          </div>
        </div>

        <!-- Tabs de vista + botones de exportar -->
        <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px;margin-bottom:14px">
          <div class="rep-tabs" id="repTabs">
            <button class="rep-tab si on" onclick="filtrarReporte('siempre',this)">✅ Siempre</button>
            <button class="rep-tab fr" onclick="filtrarReporte('frecuente',this)">📅 Frecuentes</button>
            <button class="rep-tab oc" onclick="filtrarReporte('ocasional',this)">🔄 Ocasionales</button>
            <button class="rep-tab in2" onclick="filtrarReporte('casinunca',this)">⚠️ Casi nunca</button>
            <button class="rep-tab in2" onclick="filtrarReporte('noasiste',this)">❌ No asisten</button>
            <button class="rep-tab seg" onclick="filtrarReporte('seguimiento',this)">📌 Seguimiento</button>
            <button class="rep-tab" style="background:rgba(255,255,255,.05);color:#aaa;border-color:rgba(255,255,255,.1)" onclick="filtrarReporte('todos',this)">📋 Todos</button>
          </div>
          <div style="display:flex;gap:6px;flex-wrap:wrap">
            <button class="btn btn-e btn-sm" onclick="exportarReporteActualPDF()">📄 PDF</button>
            <button class="btn btn-xl btn-sm" onclick="exportarReporteActualExcel()">📊 Excel</button>
          </div>
        </div>

        <!-- Lista de resultados -->
        <div id="listaSeg"><div class="empty"><div class="empty-ico">📊</div><div class="empty-txt">Presiona "Generar Reporte" para ver resultados</div></div></div>
      </div>

      <!-- PUBLICIDAD -->
      <div id="vp-publicidad" class="vp">
        <div class="ph"><div><div class="ph-t">📢 Centro de Publicidad</div></div><div style="display:flex;gap:8px"><button class="btn btn-p btn-sm" onclick="openM('mAnuncio')">🎨 Crear Anuncio</button><button class="btn btn-s btn-sm" onclick="openM('mAnunciosG')">📂 Guardados</button></div></div>
        <div class="sg">
          <div class="sc az"><div class="sc-ico">📝</div><div class="sc-num" id="totAnu">0</div><div class="sc-lbl">Anuncios</div></div>
          <div class="sc do"><div class="sc-ico">🎨</div><div class="sc-num">6</div><div class="sc-lbl">Plantillas</div></div>
        </div>
        <div class="panel"><div class="ph2">🎨 Plantillas</div><div class="pb"><div class="plt-g" id="pltContainer"></div></div></div>
      </div>

      <!-- COMUNICACIÓN -->
      <div id="vp-comunicacion" class="vp">
        <div class="ph"><div><div class="ph-t">📧 Comunicación</div><div class="ph-s">Envía mensajes a tu congregación</div></div></div>
        <div class="panel"><div class="ph2">✉️ Nuevo Mensaje</div><div class="pb">
          <div class="fg">
            <div class="ff"><label>Título / Asunto</label><input type="text" id="comTit" placeholder="Asunto del mensaje"></div>
            <div class="ff"><label>Destinatarios</label><select id="comTipo"><option value="todos">Todos</option><option value="activos">Solo activos</option></select></div>
            <div class="ff full"><label>Mensaje</label><textarea id="comMsg" placeholder="Escriba su mensaje aquí..." style="height:130px"></textarea></div>
          </div>
          <div class="alr alr-i">💡 WhatsApp: se abrirá en el navegador. Email: se abrirá su cliente de correo.</div>
          <div class="bgrp"><button class="btn btn-wa" onclick="envWA()">📱 WhatsApp</button><button class="btn btn-i" onclick="envEmail()">📧 Email</button><button class="btn btn-s" onclick="limpCom()">🔄 Limpiar</button></div>
        </div></div>
        <div class="panel"><div class="ph2">📋 Plantillas Rápidas</div><div class="pb">
          <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:11px">
            <div class="btn btn-s" style="text-align:left;display:block;padding:14px;cursor:pointer;height:auto" onclick="pltMsg('bienvenida')"><div style="font-size:18px;margin-bottom:7px">🎉</div><div style="font-size:12px;font-weight:700;color:#fff">Bienvenida</div><div style="font-size:10px;color:#888;margin-top:3px">Para nuevos miembros</div></div>
            <div class="btn btn-s" style="text-align:left;display:block;padding:14px;cursor:pointer;height:auto" onclick="pltMsg('culto')"><div style="font-size:18px;margin-bottom:7px">⛪</div><div style="font-size:12px;font-weight:700;color:#fff">Recordatorio Culto</div><div style="font-size:10px;color:#888;margin-top:3px">Servicio dominical</div></div>
            <div class="btn btn-s" style="text-align:left;display:block;padding:14px;cursor:pointer;height:auto" onclick="pltMsg('cumple')"><div style="font-size:18px;margin-bottom:7px">🎂</div><div style="font-size:12px;font-weight:700;color:#fff">Feliz Cumpleaños</div><div style="font-size:10px;color:#888;margin-top:3px">Saludo personalizado</div></div>
            <div class="btn btn-s" style="text-align:left;display:block;padding:14px;cursor:pointer;height:auto" onclick="pltMsg('oracion')"><div style="font-size:18px;margin-bottom:7px">🙏</div><div style="font-size:12px;font-weight:700;color:#fff">Cadena de Oración</div><div style="font-size:10px;color:#888;margin-top:3px">Petición grupal</div></div>
          </div>
        </div></div>
      </div>

      <!-- ADMIN -->
      <div id="vp-admin" class="vp">
        <div class="ph"><div><div class="ph-t">⚙️ Administración</div></div></div>
        <div class="tabs"><div class="tab activo" onclick="tabAdm('usuarios',this)">👤 Usuarios</div><div class="tab" onclick="tabAdm('backup',this)">💾 Respaldos</div><div class="tab" onclick="tabAdm('config',this)">⚙️ Config</div></div>
        <div id="admUsuarios">
          <div class="panel"><div class="ph2">➕ Crear / Editar Usuario</div><div class="pb">
            <input type="hidden" id="admId">
            <div class="fg">
              <div class="ff"><label>Nombre *</label><input type="text" id="admNom" placeholder="Nombre completo"></div>
              <div class="ff"><label>Usuario *</label><input type="text" id="admUsr" placeholder="Usuario de acceso"></div>
              <div class="ff"><label>Contraseña *</label><input type="password" id="admPw" placeholder="Mín. 8 chars, mayús, núm, símbolo" oninput="mostrarIndicadorPw('admPw','pwIndicator')"><div id="pwIndicator"></div></div>
              <div class="ff"><label>Rol base</label>
                <select id="admRol" onchange="cargarPermisosPorRol()">
                  <option value="administrador">Administrador</option>
                  <option value="pastor">Pastor</option>
                  <option value="tesorero">Tesorero</option>
                  <option value="secretario">Secretario</option>
                  <option value="lider">Líder</option>
                  <option value="voluntario">Voluntario</option>
                </select>
              </div>
              <div class="ff"><label>Estado</label><select id="admEst"><option value="true">Activo</option><option value="false">Inactivo</option></select></div>
            </div>

            <!-- PERMISOS GRANULARES -->
            <div style="margin-top:16px;border:1px solid rgba(212,175,55,.2);border-radius:10px;overflow:hidden">
              <div style="background:rgba(212,175,55,.07);padding:10px 14px;display:flex;align-items:center;justify-content:space-between">
                <span style="font-family:Cinzel,serif;color:#d4af37;font-size:12px;letter-spacing:1px">🔐 PERMISOS PERSONALIZADOS</span>
                <div style="display:flex;gap:6px">
                  <button class="btn btn-s btn-xs" onclick="cargarPermisosPorRol()">↺ Restaurar por rol</button>
                  <button class="btn btn-e btn-xs" onclick="marcarTodosPermisos(true)">✅ Todos</button>
                  <button class="btn btn-d btn-xs" onclick="marcarTodosPermisos(false)">❌ Ninguno</button>
                </div>
              </div>
              <div style="padding:14px">
                <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:8px" id="permisosGrid"></div>
              </div>
            </div>

            <div class="bgrp" style="margin-top:14px">
              <button class="btn btn-p" onclick="guardarUsr()">💾 Guardar usuario</button>
              <button class="btn btn-s" onclick="limpiarUsr()">🔄 Limpiar</button>
            </div>
          </div></div>

          <div class="panel"><div class="ph2">👥 Usuarios del Sistema</div>
            <div class="tc" style="margin-top:0;border:none;border-radius:0">
              <table><thead><tr><th>Nombre</th><th>Usuario</th><th>Rol</th><th>Estado</th><th>Permisos</th><th>Acciones</th></tr></thead>
              <tbody id="tbUsr"></tbody></table>
            </div>
          </div>
        </div>
        <div id="admBackup" style="display:none">

          <!-- Estado actual -->
          <div class="panel" style="margin-bottom:14px">
            <div class="ph2">📍 Ubicación actual de la base de datos</div>
            <div class="pb">
              <div id="bdEstadoPanel" style="border-radius:9px;padding:12px 14px;background:rgba(39,174,96,.07);border:1px solid rgba(39,174,96,.25);margin-bottom:12px">
                <div style="display:flex;align-items:center;gap:10px;flex-wrap:wrap">
                  <span id="bdEstadoIcono" style="font-size:22px">💾</span>
                  <div style="flex:1">
                    <div style="font-weight:700;color:#fff;font-size:12px" id="bdEstadoNombre">Cargando...</div>
                    <div style="font-size:10px;color:#888;margin-top:2px;font-family:monospace" id="bdRutaTexto">—</div>
                    <div style="font-size:10px;color:#666;margin-top:2px" id="bdSyncEstado">Verificando sincronización...</div>
                  </div>
                  <button class="btn btn-i btn-xs" onclick="toast('Datos guardados en Firebase Cloud','info')">☁️ Ver en nube</button>
                </div>
              </div>
              <div class="bgrp">
                <button class="btn btn-e" onclick="exportDB()">💾 Exportar copia</button>
                <button class="btn btn-w" onclick="importDB()">📥 Importar copia</button>
                <button class="btn btn-d" onclick="limpiarTodo()">🗑️ Limpiar Todo</button>
              </div>
              <input type="file" id="impFile" style="display:none" accept=".json" onchange="procImport(event)">
            </div>
          </div>

          <!-- Info de empresa en nube -->
          <div class="panel" style="margin-bottom:14px">
            <div class="ph2">☁️ Organización Activa</div>
            <div class="pb">
              <div style="background:rgba(39,174,96,.07);border:1px solid rgba(39,174,96,.25);border-radius:9px;padding:13px;margin-bottom:12px">
                <div style="font-size:13px;font-weight:700;color:#27ae60;margin-bottom:4px">✅ Guardado en Firebase Cloud</div>
                <div style="font-size:11px;color:#888">ID Organización: <span id="empIdDisplay" style="color:#d4af37;font-family:monospace"></span></div>
                <div style="font-size:10px;color:#555;margin-top:8px">Los datos se guardan en tiempo real en la nube. Accesible desde cualquier dispositivo.</div>
              </div>
              <button class="btn btn-s btn-sm" onclick="location.reload()">🔄 Cambiar organización</button>
            </div>
          </div>

          <!-- DISABLED: Local path selector
            <div class="pb">
              <div style="margin-bottom:14px">
                <div style="font-size:10px;color:#666;text-transform:uppercase;letter-spacing:1px;margin-bottom:8px;font-weight:700">Servicios detectados en esta PC</div>
                <div id="nubeDetectada" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:8px">
                  <div style="color:#555;font-size:12px;padding:8px">Detectando servicios...</div>
                </div>
              </div>
              <div style="border-top:1px solid rgba(255,255,255,.05);padding-top:14px">
                <div style="font-size:10px;color:#666;text-transform:uppercase;letter-spacing:1px;margin-bottom:8px;font-weight:700">O escribe la ruta manualmente</div>
                <div class="ff" style="margin-bottom:10px">
                  <input type="text" id="nuevaRutaBD" placeholder="Ej: C:\Users\Juan\Google Drive\Iglesia" style="font-family:monospace;font-size:12px">
                </div>
                <div style="font-size:11px;color:#555;margin-bottom:12px;line-height:1.8">
                  🟢 <b style="color:#888">Google Drive:</b> C:\Users\TuNombre\Google Drive\SublimeGracia<br>
                  🔵 <b style="color:#888">OneDrive:</b> C:\Users\TuNombre\OneDrive\SublimeGracia<br>
                  🔴 <b style="color:#888">MEGA:</b> C:\Users\TuNombre\MEGA\SublimeGracia<br>
                  🟦 <b style="color:#888">Dropbox:</b> C:\Users\TuNombre\Dropbox\SublimeGracia
                </div>
                <button class="btn btn-p" onclick="cambiarRutaBD()">💾 Aplicar nueva ruta</button>
              </div>
            </div>
          </div>

          --> <!-- Instrucciones multi-PC -->
          <div class="panel">
            <div class="ph2">📱 Acceso desde cualquier dispositivo</div>
            <div class="pb">
              <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px">
                <div style="background:rgba(39,174,96,.07);border:1px solid rgba(39,174,96,.15);border-radius:9px;padding:12px">
                  <div style="font-weight:700;color:#27ae60;margin-bottom:6px">📱 Celular / Tablet</div>
                  <div style="font-size:11px;color:#888;line-height:1.7">Abre el enlace de tu sistema en el navegador del celular. Funciona como app web.</div>
                </div>
                <div style="background:rgba(41,128,185,.07);border:1px solid rgba(41,128,185,.15);border-radius:9px;padding:12px">
                  <div style="font-weight:700;color:#2980b9;margin-bottom:6px">🖥️ Cualquier PC</div>
                  <div style="font-size:11px;color:#888;line-height:1.7">Solo necesitan el enlace del sistema. Los datos se sincronizan automáticamente en la nube.</div>
                </div>
                <div style="background:rgba(212,175,55,.07);border:1px solid rgba(212,175,55,.15);border-radius:9px;padding:12px">
                  <div style="font-weight:700;color:#d4af37;margin-bottom:6px">☁️ Firebase Cloud</div>
                  <div style="font-size:11px;color:#888;line-height:1.7">Todos los datos se guardan en Firebase en tiempo real. Sin instalaciones, sin archivos.</div>
                </div>
              </div>
            </div>
          </div>

        </div>
        <div id="admConfig" style="display:none">
          <div class="panel" style="margin-bottom:14px"><div class="ph2">⚙️ Configuración General</div><div class="pb">
            <div class="fg">
              <div class="ff full"><label>Nombre de la Iglesia</label><input type="text" id="cfgNom" value="Centro Cristiano Sublime Gracia de Dios"></div>
              <div class="ff"><label>Teléfono</label><input type="text" id="cfgTel" placeholder="000-000-0000"></div>
              <div class="ff"><label>Email</label><input type="email" id="cfgEmail" placeholder="iglesia@correo.com"></div>
              <div class="ff"><label>Dirección</label><input type="text" id="cfgDir" placeholder="Dirección"></div>
              <div class="ff"><label>Pastor Principal</label><input type="text" id="cfgPas" placeholder="Nombre del pastor"></div>
              <div class="ff"><label>Horario Principal</label><input type="text" id="cfgHor" placeholder="Domingos 10:00 AM"></div>
            </div>
            <div class="bgrp"><button class="btn btn-p" onclick="guardarCfg()">💾 Guardar configuración</button></div>
          </div></div>

          <!-- POLÍTICA DE CONTRASEÑA PERSONALIZABLE -->
          <div class="panel">
            <div class="ph2">🔒 Política de Contraseñas</div>
            <div class="pb">
              <div style="font-size:11px;color:#666;margin-bottom:14px">Configura qué requisitos deben cumplir las contraseñas de los usuarios del sistema.</div>

              <div style="display:grid;grid-template-columns:1fr 1fr;gap:0;border:1px solid rgba(255,255,255,.07);border-radius:10px;overflow:hidden;margin-bottom:16px">
                <!-- Longitud mínima -->
                <div style="padding:12px 14px;border-bottom:1px solid rgba(255,255,255,.05);border-right:1px solid rgba(255,255,255,.05)">
                  <div style="font-size:10px;color:#888;font-weight:700;text-transform:uppercase;margin-bottom:8px">📏 Longitud mínima</div>
                  <div style="display:flex;align-items:center;gap:10px">
                    <input type="range" id="pwMinLen" min="4" max="20" value="8" oninput="document.getElementById('pwMinLenVal').textContent=this.value;previewPolicy()" style="flex:1;accent-color:#d4af37">
                    <span id="pwMinLenVal" style="font-size:18px;font-weight:700;color:#d4af37;min-width:25px">8</span>
                    <span style="font-size:10px;color:#666">chars</span>
                  </div>
                </div>
                <!-- Longitud máxima -->
                <div style="padding:12px 14px;border-bottom:1px solid rgba(255,255,255,.05)">
                  <div style="font-size:10px;color:#888;font-weight:700;text-transform:uppercase;margin-bottom:8px">📐 Longitud máxima</div>
                  <div style="display:flex;align-items:center;gap:10px">
                    <input type="range" id="pwMaxLen" min="8" max="64" value="32" oninput="document.getElementById('pwMaxLenVal').textContent=this.value;previewPolicy()" style="flex:1;accent-color:#d4af37">
                    <span id="pwMaxLenVal" style="font-size:18px;font-weight:700;color:#d4af37;min-width:25px">32</span>
                    <span style="font-size:10px;color:#666">chars</span>
                  </div>
                </div>
              </div>

              <!-- Requisitos de caracteres -->
              <div style="border:1px solid rgba(255,255,255,.07);border-radius:10px;overflow:hidden;margin-bottom:16px">
                <div style="padding:8px 14px;background:rgba(212,175,55,.05);font-size:10px;color:#d4af37;font-weight:700;text-transform:uppercase;letter-spacing:1px">Requisitos de caracteres</div>
                <div style="padding:4px 14px">
                  <div class="pw-req">
                    <span class="pw-req-ico">🔠</span>
                    <span class="pw-req-lbl">Mayúsculas (A-Z)</span>
                    <div class="pw-toggle"><input type="checkbox" id="pwReqUpper" checked onchange="previewPolicy()"><label for="pwReqUpper">Requerido</label></div>
                  </div>
                  <div class="pw-req">
                    <span class="pw-req-ico">🔡</span>
                    <span class="pw-req-lbl">Minúsculas (a-z)</span>
                    <div class="pw-toggle"><input type="checkbox" id="pwReqLower" checked onchange="previewPolicy()"><label for="pwReqLower">Requerido</label></div>
                  </div>
                  <div class="pw-req">
                    <span class="pw-req-ico">🔢</span>
                    <span class="pw-req-lbl">Números (0-9)</span>
                    <div class="pw-toggle"><input type="checkbox" id="pwReqNum" checked onchange="previewPolicy()"><label for="pwReqNum">Requerido</label></div>
                  </div>
                  <div class="pw-req">
                    <span class="pw-req-ico">🔣</span>
                    <span class="pw-req-lbl">Símbolos (!@#$%...)</span>
                    <div class="pw-toggle"><input type="checkbox" id="pwReqSym" onchange="previewPolicy()"><label for="pwReqSym">Requerido</label></div>
                  </div>
                  <div class="pw-req">
                    <span class="pw-req-ico">🚫</span>
                    <span class="pw-req-lbl">No permitir espacios</span>
                    <div class="pw-toggle"><input type="checkbox" id="pwNoSpaces" checked onchange="previewPolicy()"><label for="pwNoSpaces">Activado</label></div>
                  </div>
                  <div class="pw-req">
                    <span class="pw-req-ico">🔁</span>
                    <span class="pw-req-lbl">No repetir 3 chars iguales seguidos</span>
                    <div class="pw-toggle"><input type="checkbox" id="pwNoRepeat" onchange="previewPolicy()"><label for="pwNoRepeat">Activado</label></div>
                  </div>
                </div>
              </div>

              <!-- Intentos antes de bloqueo -->
              <div style="border:1px solid rgba(255,255,255,.07);border-radius:10px;padding:12px 14px;margin-bottom:16px">
                <div style="font-size:10px;color:#888;font-weight:700;text-transform:uppercase;margin-bottom:10px">🔐 Seguridad de acceso</div>
                <div style="display:flex;gap:16px;flex-wrap:wrap">
                  <div style="flex:1;min-width:150px">
                    <label style="font-size:11px;color:#aaa;display:block;margin-bottom:5px">Intentos antes de bloqueo</label>
                    <div style="display:flex;align-items:center;gap:8px">
                      <input type="range" id="pwMaxIntentos" min="2" max="10" value="5" oninput="document.getElementById('pwMaxIntentosVal').textContent=this.value" style="flex:1;accent-color:#d4af37">
                      <span id="pwMaxIntentosVal" style="font-size:16px;font-weight:700;color:#d4af37">5</span>
                    </div>
                  </div>
                  <div style="flex:1;min-width:150px">
                    <label style="font-size:11px;color:#aaa;display:block;margin-bottom:5px">Minutos de bloqueo</label>
                    <div style="display:flex;align-items:center;gap:8px">
                      <input type="range" id="pwMinBloqueo" min="1" max="60" value="5" oninput="document.getElementById('pwMinBloqueoVal').textContent=this.value" style="flex:1;accent-color:#d4af37">
                      <span id="pwMinBloqueoVal" style="font-size:16px;font-weight:700;color:#d4af37">5</span>
                      <span style="font-size:10px;color:#666">min</span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Preview en vivo -->
              <div id="pwPolicyPreview" style="background:rgba(212,175,55,.05);border:1px solid rgba(212,175,55,.15);border-radius:9px;padding:12px 14px;margin-bottom:14px">
                <div style="font-size:10px;color:#d4af37;font-weight:700;margin-bottom:6px">👁️ Vista previa de los requisitos activos</div>
                <div id="pwPolicyList" style="font-size:11px;color:#888;line-height:1.8"></div>
              </div>

              <div class="bgrp">
                <button class="btn btn-p" onclick="guardarPoliticaPw()">🔒 Guardar política</button>
                <button class="btn btn-s" onclick="cargarPoliticaPw()">↺ Restaurar</button>
              </div>
            </div>
          </div>
        </div>
      </div>


        <!-- AUDITORÍA -->
        <div id="vp-auditoria" class="vp">
          <div class="ph"><div><div class="ph-t">🔍 Auditoría del Sistema</div><div class="ph-s">Registro de todas las acciones realizadas</div></div>
            <div style="display:flex;gap:8px;flex-wrap:wrap">
              <select id="audFiltroUser" onchange="renderAudit()" style="padding:6px 10px;background:#323232;border:1px solid #444;border-radius:8px;color:#fff;font-size:11px">
                <option value="">Todos los usuarios</option>
              </select>
              <select id="audFiltroAcc" onchange="renderAudit()" style="padding:6px 10px;background:#323232;border:1px solid #444;border-radius:8px;color:#fff;font-size:11px">
                <option value="">Todas las acciones</option>
                <option value="LOGIN">Login</option>
                <option value="LOGOUT">Logout</option>
                <option value="CREATE">Crear</option>
                <option value="UPDATE">Actualizar</option>
                <option value="DELETE">Eliminar</option>
                <option value="EXPORT">Exportar</option>
                <option value="IMPORT">Importar</option>
                <option value="CONFIG">Configuracion</option>
                <option value="FAIL_LOGIN">Login fallido</option>
              </select>
              <button class="btn btn-d btn-sm" onclick="limpiarAudit()">🗑️ Limpiar log</button>
              <button class="btn btn-xl btn-sm" onclick="exportAuditPDF()">📄 Exportar PDF</button>
            </div>
          </div>
          <div class="panel">
            <div class="tc"><table>
              <thead><tr><th>Fecha / Hora</th><th>Usuario</th><th>Rol</th><th>Accion</th><th>Detalle</th></tr></thead>
              <tbody id="tbAudit"></tbody>
            </table></div>
          </div>
        </div>
    </div><!-- fin contenido -->
  </div><!-- fin app-body -->
</div><!-- fin mainApp -->

<!-- MODALES -->
<div id="mEvento" class="modal-overlay">
  <div class="mv"><div class="mh">📅 Evento<button class="mx" onclick="closeM('mEvento')">×</button></div>
  <div class="mbody">
    <input type="hidden" id="evId">
    <div class="fg">
      <div class="ff full"><label>Título *</label><input type="text" id="evTit" placeholder="Nombre del evento"></div>
      <div class="ff"><label>Fecha *</label><input type="date" id="evFecha"></div>
      <div class="ff"><label>Hora</label><input type="time" id="evHora"></div>
      <div class="ff"><label>Tipo</label><select id="evTipo"><option value="culto">Culto Dominical</option><option value="estudio">Estudio Bíblico</option><option value="jovenes">Jóvenes</option><option value="ninos">Niños</option><option value="especial">Evento Especial</option><option value="otro">Otro</option></select></div>
      <div class="ff"><label>Lugar</label><input type="text" id="evLugar" placeholder="Ubicación"></div>
      <div class="ff full"><label>Descripción</label><textarea id="evDesc" placeholder="Descripción..."></textarea></div>
    </div>
  </div>
  <div class="mf"><button class="btn btn-s" onclick="closeM('mEvento')">Cancelar</button><button class="btn btn-p" onclick="guardarEv()">💾 Guardar</button></div>
  </div>
</div>

<div id="mVisita" class="modal-overlay">
  <div class="mv"><div class="mh">👁️ Registrar Visita<button class="mx" onclick="closeM('mVisita')">×</button></div>
  <div class="mbody">
    <input type="hidden" id="visId">
    <div class="fg">
      <div class="ff"><label>Nombre *</label><input type="text" id="visNom" placeholder="Nombre y apellido"></div>
      <div class="ff"><label>Teléfono</label><input type="tel" id="visTel" placeholder="000-000-0000"></div>
      <div class="ff"><label>Email</label><input type="email" id="visEmail" placeholder="correo@ejemplo.com"></div>
      <div class="ff"><label>Fecha de Visita</label><input type="date" id="visFecha"></div>
      <div class="ff"><label>¿Cómo llegó?</label><select id="visLleg"><option value="invitado">Fue invitado</option><option value="redes">Redes sociales</option><option value="caminando">Pasando cerca</option><option value="familiar">Familiar de miembro</option><option value="otro">Otro</option></select></div>
      <div class="ff"><label>Estado</label><select id="visEst"><option value="visita-nueva">Visita Nueva</option><option value="visitante-habitual">Visitante Habitual</option><option value="convertido">Convertido</option></select></div>
      <div class="ff full"><label>Notas / Seguimiento</label><textarea id="visNotas" placeholder="Notas de seguimiento..."></textarea></div>
    </div>
  </div>
  <div class="mf"><button class="btn btn-s" onclick="closeM('mVisita')">Cancelar</button><button class="btn btn-p" onclick="guardarVis()">💾 Guardar</button></div>
  </div>
</div>

<div id="mCelula" class="modal-overlay">
  <div class="mv"><div class="mh">🏠 Célula / Grupo<button class="mx" onclick="closeM('mCelula')">×</button></div>
  <div class="mbody">
    <input type="hidden" id="celId">
    <div class="fg">
      <div class="ff full"><label>Nombre *</label><input type="text" id="celNom" placeholder="Ej: Célula Norte"></div>
      <div class="ff"><label>Líder *</label><select id="celLid"><option value="">-- Seleccione --</option></select></div>
      <div class="ff"><label>Día</label><select id="celDia"><option value="lunes">Lunes</option><option value="martes">Martes</option><option value="miercoles">Miércoles</option><option value="jueves">Jueves</option><option value="viernes">Viernes</option><option value="sabado">Sábado</option><option value="domingo">Domingo</option></select></div>
      <div class="ff"><label>Hora</label><input type="time" id="celHora"></div>
      <div class="ff full"><label>Lugar</label><input type="text" id="celLugar" placeholder="Dirección de reunión"></div>
      <div class="ff full"><label>Descripción</label><textarea id="celDesc" placeholder="Descripción..."></textarea></div>
    </div>
  </div>
  <div class="mf"><button class="btn btn-s" onclick="closeM('mCelula')">Cancelar</button><button class="btn btn-p" onclick="guardarCel()">💾 Guardar</button></div>
  </div>
</div>

<div id="mOracion" class="modal-overlay">
  <div class="mv"><div class="mh">🙏 Petición de Oración<button class="mx" onclick="closeM('mOracion')">×</button></div>
  <div class="mbody">
    <input type="hidden" id="orId">
    <div class="fg">
      <div class="ff"><label>Solicitante</label><select id="orMiem"><option value="">-- Anónimo --</option></select></div>
      <div class="ff"><label>Urgencia</label><select id="orUrg"><option value="normal">Normal</option><option value="urgente">Urgente</option><option value="confidencial">Confidencial</option></select></div>
      <div class="ff full"><label>Título / Motivo *</label><input type="text" id="orTit" placeholder="Título de la petición"></div>
      <div class="ff full"><label>Descripción</label><textarea id="orTxt" placeholder="Descripción..." style="height:110px"></textarea></div>
      <div class="ff"><label>Estado</label><select id="orEst"><option value="activa">Activa</option><option value="respondida">Respondida</option></select></div>
    </div>
  </div>
  <div class="mf"><button class="btn btn-s" onclick="closeM('mOracion')">Cancelar</button><button class="btn btn-p" onclick="guardarOra()">🙏 Guardar</button></div>
  </div>
</div>

<div id="mPrestamo" class="modal-overlay">
  <div class="mv"><div class="mh">💳 Registrar Préstamo<button class="mx" onclick="closeM('mPrestamo')">×</button></div>
  <div class="mbody">
    <input type="hidden" id="preId">
    <div class="fg">
      <div class="ff"><label>Miembro *</label><select id="preMiem"><option value="">-- Seleccione --</option></select></div>
      <div class="ff"><label>Monto *</label><input type="number" id="preMonto" placeholder="0.00" step="0.01" min="0"></div>
      <div class="ff"><label>Fecha Otorgado</label><input type="date" id="preFecha"></div>
      <div class="ff"><label>Fecha Vencimiento</label><input type="date" id="preVenc"></div>
      <div class="ff full"><label>Motivo</label><textarea id="preMot" placeholder="Motivo del préstamo..."></textarea></div>
    </div>
  </div>
  <div class="mf"><button class="btn btn-s" onclick="closeM('mPrestamo')">Cancelar</button><button class="btn btn-p" onclick="guardarPre()">💾 Guardar</button></div>
  </div>
</div>

<div id="mAnuncio" class="modal-overlay">
  <div class="mv" style="max-width:920px">
    <div class="mh">🎨 Crear Anuncio<button class="mx" onclick="closeM('mAnuncio')">×</button></div>
    <div class="mbody">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
        <div>
          <div class="panel" style="margin-bottom:13px"><div class="ph2">📅 Día</div><div class="pb"><div class="dsg" id="diasCont"></div></div></div>
          <div class="panel" style="margin-bottom:13px"><div class="ph2">🎨 Color</div><div class="pb"><div class="clg" id="colorCont"></div><div class="ff"><label>Color Personalizado</label><input type="color" id="colPers" value="#1e3c72" onchange="colPers2()"></div></div></div>
          <div class="panel"><div class="ph2">📝 Contenido</div><div class="pb">
            <div class="ff" style="margin-bottom:9px"><label>Plantilla</label><select id="pltBase" onchange="cargarPlt()"><option value="">-- Seleccionar --</option><option value="domingo-culto">Domingo de Culto</option><option value="discipulado">Discipulado</option><option value="bible-study">Bible Study</option><option value="adoracion">Adoración</option><option value="evento-dorado">Evento Especial</option><option value="jovenes">Jóvenes</option></select></div>
            <div class="ff" style="margin-bottom:9px"><label>Título *</label><input type="text" id="anTit" placeholder="Título principal" oninput="updPrev()"></div>
            <div class="ff" style="margin-bottom:9px"><label>Subtítulo</label><input type="text" id="anSub" placeholder="Subtítulo" oninput="updPrev()"></div>
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:9px">
              <div class="ff"><label>Fecha</label><input type="date" id="anFecha" onchange="updPrev()"></div>
              <div class="ff"><label>Hora</label><input type="time" id="anHora" onchange="updPrev()"></div>
            </div>
            <div class="ff" style="margin-bottom:9px"><label>Lugar</label><input type="text" id="anLugar" placeholder="Ubicación" oninput="updPrev()"></div>
            <div class="ff" style="margin-bottom:9px"><label>Horarios</label><input type="text" id="anHors" placeholder="8:30 AM, 10:30 AM" oninput="updPrev()"></div>
            <div class="ff" style="margin-bottom:9px"><label>Versículo</label><input type="text" id="anVers" placeholder="Texto bíblico" oninput="updPrev()"></div>
            <div class="ff" style="margin-bottom:9px"><label>Referencia</label><input type="text" id="anRef" placeholder="Juan 3:16" oninput="updPrev()"></div>
            <div class="ff"><label>Contacto</label><input type="text" id="anCont" placeholder="Tel/email" oninput="updPrev()"></div>
          </div></div>
        </div>
        <div>
          <div class="panel" style="margin-bottom:13px">
            <div class="ph2">👁️ Vista Previa</div>
            <div class="pb"><div class="pvbox"><canvas id="pvCanvas" width="580" height="435" style="max-width:100%;height:auto;border-radius:7px"></canvas></div>
            <div class="bgrp" style="justify-content:center;margin-top:9px">
              <button class="btn btn-e btn-sm" onclick="expJPG()">📷 JPG</button>
              <button class="btn btn-i btn-sm" onclick="expPNG()">🖼️ PNG</button>
              <button class="btn btn-p btn-sm" onclick="guardarAnu()">💾 Guardar</button>
            </div></div>
          </div>
          <div class="panel"><div class="ph2">⚙️ Diseño</div><div class="pb">
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:9px">
              <div class="ff"><label>Fuente</label><select id="anFuente" onchange="updPrev()"><option value="Georgia">Georgia</option><option value="Impact">Impact</option><option value="Arial">Arial</option><option value="Times New Roman">Times New Roman</option></select></div>
              <div class="ff"><label>Alineación</label><select id="anAlin" onchange="updPrev()"><option value="center">Centro</option><option value="left">Izquierda</option><option value="right">Derecha</option></select></div>
              <div class="ff"><label>Color Título</label><input type="color" id="anColT" value="#ffffff" onchange="updPrev()"></div>
              <div class="ff"><label>Color Texto</label><input type="color" id="anColX" value="#ffffff" onchange="updPrev()"></div>
            </div>
            <div class="ff" style="margin-bottom:9px"><label>Imagen de Fondo</label><input type="file" id="anImgFondo" accept="image/*" style="background:var(--gr);border:1px solid var(--gm);border-radius:9px;padding:7px;width:100%;color:#ccc;font-size:11px" onchange="cargarImgFondo(event)"></div>
            <div class="ff"><label>Logo (opcional)</label><input type="file" id="anLogo" accept="image/*" style="background:var(--gr);border:1px solid var(--gm);border-radius:9px;padding:7px;width:100%;color:#ccc;font-size:11px" onchange="cargarLogo(event)"></div>
          </div></div>
        </div>
      </div>
    </div>
    <div class="mf"><button class="btn btn-s" onclick="closeM('mAnuncio')">Cerrar</button></div>
  </div>
</div>

<div id="mAnunciosG" class="modal-overlay">
  <div class="mv"><div class="mh">📂 Anuncios Guardados<button class="mx" onclick="closeM('mAnunciosG')">×</button></div>
  <div class="mbody"><div id="listaAnuG" style="max-height:480px;overflow-y:auto"></div></div>
  <div class="mf"><button class="btn btn-s" onclick="closeM('mAnunciosG')">Cerrar</button></div>
  </div>
</div>

<script>
// ===== FIREBASE CONFIG =====
// Para activar Firebase, reemplaza estos valores con los de tu proyecto
// Ve a: https://console.firebase.google.com → Tu proyecto → Configuración → SDK web
window.FIREBASE_CONFIG = {
  apiKey: "AIzaSyDEMO-REEMPLAZA-CON-TU-KEY",
  authDomain: "tu-proyecto.firebaseapp.com",
  projectId: "tu-proyecto-id",
  storageBucket: "tu-proyecto.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};

let _fb_app = null, _db_fs = null;
window._empresaId = null;

// Firebase functions (will be loaded dynamically)
let _fb_initializeApp, _fb_getFirestore, _fb_collection, _fb_doc, _fb_setDoc, _fb_getDoc, _fb_getDocs, _fb_deleteDoc;

async function initFirebase(){
  if(_fb_app) return;
  const cfg = window.FIREBASE_CONFIG;
  if(!cfg.apiKey || cfg.apiKey.includes('DEMO')) throw new Error('Firebase no configurado');
  
  // Dynamic import Firebase modules
  const fbApp = await import('https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js');
  const fbStore = await import('https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js');
  
  _fb_initializeApp = fbApp.initializeApp;
  _fb_getFirestore = fbStore.getFirestore;
  _fb_collection = fbStore.collection;
  _fb_doc = fbStore.doc;
  _fb_setDoc = fbStore.setDoc;
  _fb_getDoc = fbStore.getDoc;
  _fb_getDocs = fbStore.getDocs;
  _fb_deleteDoc = fbStore.deleteDoc;
  
  _fb_app = _fb_initializeApp(cfg);
  _db_fs = _fb_getFirestore(_fb_app);
  window._db_fs = _db_fs;
}

// Expose firebase functions for use in empresa functions
function collection(db,path){ return _fb_collection(db,path); }
function doc(db,...args){ return _fb_doc(db,...args); }
function setDoc(ref,data){ return _fb_setDoc(ref,data); }
function getDoc(ref){ return _fb_getDoc(ref); }
function getDocs(ref){ return _fb_getDocs(ref); }
function deleteDoc(ref){ return _fb_deleteDoc(ref); }

// ===== BASE DE DATOS - Firebase Firestore en la nube =====
let _db = {};

function _pk(s){ return s==='asistencia'?'fecha':s==='configuracion'?'clave':'id'; }

async function initDB(){
  if(!window._empresaId || window._empresaId === 'demo_local'){
    await initDB_local(); return;
  }
  if(!_db_fs) throw new Error('Firebase no inicializado');
  const stores = ['usuarios','miembros','finanzas','ninos','anuncios','eventos','visitas','celulas','oraciones','prestamos','asistencia','configuracion','auditoria'];
  _db = {};
  for(const s of stores){
    try{
      const snap = await getDocs(_fb_collection(_db_fs, `empresas/${window._empresaId}/${s}`));
      _db[s] = snap.docs.map(d => ({...d.data()}));
    }catch(e){ _db[s]=[]; }
  }
}

async function dbP(s,d){
  if(!_db[s]) _db[s]=[];
  const k=_pk(s);
  const idx=_db[s].findIndex(x=>x[k]===d[k]);
  if(idx>=0) _db[s][idx]=d; else _db[s].push(d);
  if(window._empresaId && window._empresaId !== 'demo_local' && _db_fs){
    try{
      await _fb_setDoc(_fb_doc(_db_fs, `empresas/${window._empresaId}/${s}/${String(d[k])}`), d);
    }catch(e){ console.error('dbP error:',e); }
  } else {
    // Local mode: save to localStorage
    try{ localStorage.setItem('sublimegracia_db', JSON.stringify(_db)); }catch(e){}
  }
  return d[k];
}
async function dbG(s,k){
  return (_db[s]||[]).find(x=>x[_pk(s)]===k)||null;
}
async function dbA(s){
  return JSON.parse(JSON.stringify(_db[s]||[]));
}
async function dbD(s,k){
  if(_db[s]) _db[s]=_db[s].filter(x=>x[_pk(s)]!==k);
  if(window._empresaId && window._empresaId !== 'demo_local' && _db_fs){
    try{
      await _fb_deleteDoc(_fb_doc(_db_fs, `empresas/${window._empresaId}/${s}/${String(k)}`));
    }catch(e){ console.error('dbD error:',e); }
  } else {
    try{ localStorage.setItem('sublimegracia_db', JSON.stringify(_db)); }catch(e){}
  }
}

// ===== GLOBALS =====
let usuarios=[],miembros=[],finanzas=[],ninos=[],anuncios=[],eventos=[],visitas=[],celulas=[],oraciones=[],prestamos=[],asistData={},config={};
let usrActual=null,tipoFin='diezmo',diaPub='domingo',colorPub=['#1e3c72','#2a5298'],logoD=null,imgFondoD=null,calF=new Date(),filtroOra='todas';

const MINS={ninguno:'Ninguno',alabanza:'Alabanza',intercesion:'Intercesión',ensenanza:'Enseñanza',evangelismo:'Evangelismo',jovenes:'Jóvenes',ninos:'Niños',damas:'Damas',caballeros:'Caballeros',mantenimiento:'Mantenimiento',pastora:'Pastora',pastores:'Pastores',musicos:'Músicos',danzarinas:'Danzarinas','profesoras-eb':'Profesoras EB',servicios:'Servicios',multimedia:'Multimedia',otros:'Otros'};
const TIPO_LBL={diezmo:'📖 Diezmo',ofrenda:'🙏 Ofrenda',primicia:'🌾 Primicia',donacion:'🎁 Donación',gasto:'📤 Gasto',otro:'📋 Otro'};
const COLORES=[['#1e3c72','#2a5298'],['#cb2d3e','#ef473a'],['#0f0f0f','#2c2c2c'],['#11998e','#38ef7d'],['#d4af37','#f4d03f'],['#667eea','#764ba2'],['#f12711','#f5af19'],['#232526','#414345']];
const DIAS=[{id:'lunes',n:'Lun'},{id:'martes',n:'Mar'},{id:'miercoles',n:'Mié'},{id:'jueves',n:'Jue'},{id:'viernes',n:'Vie'},{id:'sabado',n:'Sáb'},{id:'domingo',n:'Dom'}];
const PLTS=[{id:'domingo-culto',n:'Domingo',c:['#cb2d3e','#ef473a']},{id:'discipulado',n:'Discipulado',c:['#0f0f0f','#2c2c2c']},{id:'bible-study',n:'Bible Study',c:['#0f0f0f','#d4af37']},{id:'adoracion',n:'Adoración',c:['#1e3c72','#667eea']},{id:'evento-dorado',n:'Evento Especial',c:['#d4af37','#f4d03f']},{id:'jovenes',n:'Jóvenes',c:['#f12711','#f5af19']}];

// ===== TOAST =====
function toast(msg,tipo='ok'){const t=document.createElement('div');t.className='toast'+(tipo==='error'?' error':tipo==='warning'?' warning':tipo==='info'?' info':'');t.innerHTML=`<span>${{ok:'✅',error:'❌',warning:'⚠️',info:'ℹ️'}[tipo]||'✅'}</span><span>${msg}</span><button class="txb" onclick="this.parentElement.remove()">×</button>`;document.getElementById('toastC').appendChild(t);setTimeout(()=>t.remove(),4000)}

// ===== INIT =====
// ===== FUNCIONES SIDEBAR MOBILE =====
window.toggleSidebar = function(){
  const s=document.querySelector('.sidebar');
  const o=document.getElementById('sidebarOverlay');
  s.classList.toggle('open');
  o.classList.toggle('open');
};
window.closeSidebar = function(){
  document.querySelector('.sidebar').classList.remove('open');
  document.getElementById('sidebarOverlay').classList.remove('open');
};

// Cerrar sidebar al hacer click en nav item en móvil
document.querySelectorAll && document.addEventListener('DOMContentLoaded', ()=>{
  document.querySelectorAll('.ni').forEach(ni=>{
    ni.addEventListener('click', ()=>{ if(window.innerWidth<=768) closeSidebar(); });
  });
});

// ===== INIT CON EMPRESA =====
document.addEventListener('DOMContentLoaded',async()=>{
  document.querySelectorAll('.modal-overlay').forEach(m=>{m.addEventListener('click',e=>{if(e.target===m)m.classList.remove('activo')})});
  await iniciarSelectorEmpresas();
});

async function iniciarSelectorEmpresas(){
  // Verificar si Firebase está configurado
  const cfg = window.FIREBASE_CONFIG;
  const statusEl = document.getElementById('firebaseStatus');
  
  if(!cfg || cfg.apiKey === 'AIzaSyDEMO-REEMPLAZA-CON-TU-KEY'){
    statusEl.innerHTML = '⚠️ <span style="color:#f39c12">Firebase no configurado — usando modo demo local</span>';
    // Modo demo: usar localStorage sin empresa
    window._empresaId = 'demo_local';
    document.getElementById('empresaBox').style.display = 'none';
    try{
      await initDB_local();
      await cargarDatos();
      poblarSelUsr();
    }catch(e){ console.error(e); }
    return;
  }
  
  statusEl.innerHTML = '✅ <span style="color:#27ae60">Firebase conectado</span>';
  
  // Cargar lista de empresas desde Firebase
  try{
    await initFirebase();
    await cargarListaEmpresas();
  }catch(e){
    statusEl.innerHTML = '❌ <span style="color:#e74c3c">Error conectando Firebase: ' + e.message + '</span>';
    // Fallback a modo local
    window._empresaId = 'demo_local';
    document.getElementById('empresaBox').style.display = 'none';
    await initDB_local();
    await cargarDatos();
    poblarSelUsr();
  }
}

async function cargarListaEmpresas(){
  const loadEl = document.getElementById('loadingEmpresas');
  const listaEl = document.getElementById('listaEmpresas');
  
  try{
    const snap = await getDocs(collection(_db_fs, 'empresas'));
    const empresas = snap.docs.map(d => ({id: d.id, ...d.data()}));
    
    loadEl.style.display = 'none';
    listaEl.style.display = 'block';
    
    if(!empresas.length){
      listaEl.innerHTML = '<div style="color:#555;font-size:12px;padding:12px">No hay organizaciones registradas. Crea la primera abajo.</div>';
    } else {
      listaEl.innerHTML = '<div style="font-size:10px;color:#777;text-transform:uppercase;letter-spacing:1px;margin-bottom:10px;font-weight:700">Selecciona tu organización</div>' +
        empresas.map(e => `
          <div onclick="seleccionarEmpresa('${e.id}','${(e.nombre||'').replace(/'/g,'\'')}')" 
               style="display:flex;align-items:center;gap:12px;padding:12px 14px;background:#1c1c1c;border:1px solid rgba(212,175,55,.12);border-radius:11px;cursor:pointer;margin-bottom:8px;transition:all .2s"
               onmouseover="this.style.borderColor='rgba(212,175,55,.35)';this.style.background='rgba(212,175,55,.07)'"
               onmouseout="this.style.borderColor='rgba(212,175,55,.12)';this.style.background='#1c1c1c'">
            <div style="width:40px;height:40px;border-radius:50%;background:linear-gradient(135deg,#d4af37,#b8941f);display:flex;align-items:center;justify-content:center;font-size:16px;flex-shrink:0">✝</div>
            <div style="flex:1;text-align:left">
              <div style="font-weight:700;color:#fff;font-size:13px">${e.nombre || e.id}</div>
              <div style="font-size:10px;color:#666;margin-top:2px">ID: ${e.id}</div>
            </div>
            <div style="color:#d4af37;font-size:18px">→</div>
          </div>`).join('');
    }
  }catch(e){
    loadEl.innerHTML = '<div style="color:#e74c3c;font-size:12px">Error cargando organizaciones: '+e.message+'</div>';
  }
}

window._empresaLoginClave = null;
window.seleccionarEmpresa = async function(id, nombre){
  const clave = prompt(`Ingresa el código de acceso para:
"${nombre}"`);
  if(!clave) return;
  
  // Verificar clave
  try{
    const empDoc = await getDoc(doc(_db_fs, `empresas/${id}`));
    if(!empDoc.exists()){ alert('Empresa no encontrada'); return; }
    const data = empDoc.data();
    if(data.clave !== clave){ 
      document.getElementById('empresaError').textContent = '❌ Código incorrecto';
      document.getElementById('empresaError').style.display = 'block';
      return;
    }
    // Acceso correcto
    window._empresaId = id;
    document.getElementById('empresaBox').style.display = 'none';
    document.getElementById('loadingEmpresas').textContent = 'Cargando datos...';
    document.getElementById('loadingEmpresas').style.display = 'block';
    
    await initDB();
    await cargarDatos();
    poblarSelUsr();
  }catch(e){ alert('Error: '+e.message); }
};

window.crearEmpresa = async function(){
  const nom = document.getElementById('newEmpNom').value.trim();
  const clave = document.getElementById('newEmpClave').value.trim();
  if(!nom || nom.length < 3){ alert('Ingresa un nombre válido (mínimo 3 caracteres)'); return; }
  if(!clave || clave.length < 6){ alert('La clave debe tener mínimo 6 caracteres'); return; }
  
  const id = 'empresa_' + Date.now();
  try{
    await setDoc(doc(_db_fs, `empresas/${id}`), {
      nombre: nom,
      clave: clave,
      creada: new Date().toISOString()
    });
    alert('✅ Organización "' + nom + '" creada correctamente.

Anota tu ID: ' + id);
    window._empresaId = id;
    document.getElementById('empresaBox').style.display = 'none';
    await initDB();
    await cargarDatos();
    poblarSelUsr();
  }catch(e){ alert('Error al crear: '+e.message); }
};

// Modo local (fallback sin Firebase)
async function initDB_local(){
  // Usa localStorage como respaldo si Firebase no está configurado
  try{
    const saved = localStorage.getItem('sublimegracia_db');
    _db = saved ? JSON.parse(saved) : {};
  }catch(e){ _db={}; }
}

// Override dbP and dbD for local mode
const _orig_dbP = dbP, _orig_dbD = dbD;

async function cargarDatos(){
  await cargarAudit();
  const u=await dbA('usuarios');
  if(u.length)usuarios=u;
  else{usuarios=[{id:'admin_001',nombre:'Administrador',usuario:'admin',clave:'12345',rol:'administrador',activo:true},{id:'pastor_001',nombre:'Pastor Principal',usuario:'pastor',clave:'12345',rol:'pastor',activo:true},{id:'tesorero_001',nombre:'Tesorero',usuario:'tesorero',clave:'12345',rol:'tesorero',activo:true},{id:'secretario_001',nombre:'Secretario',usuario:'secretario',clave:'12345',rol:'secretario',activo:true}];for(let u of usuarios)await dbP('usuarios',u)}
  miembros=await dbA('miembros');finanzas=await dbA('finanzas');ninos=await dbA('ninos');anuncios=await dbA('anuncios');eventos=await dbA('eventos');visitas=await dbA('visitas');celulas=await dbA('celulas');oraciones=await dbA('oraciones');prestamos=await dbA('prestamos');
  (await dbA('asistencia')).forEach(a=>asistData[a.fecha]=a.datos);
  const c=await dbG('configuracion','general');if(c)config=c;
}

// ===== AUTH =====
function poblarSelUsr(){const s=document.getElementById('selUsr');s.innerHTML='<option value="">-- Seleccione --</option>';usuarios.filter(u=>u.activo).forEach(u=>{const o=document.createElement('option');o.value=u.usuario;o.textContent=u.nombre+' ('+u.rol+')';s.appendChild(o)})}
function selUsr2(){document.getElementById('usrInput').value=document.getElementById('selUsr').value;document.getElementById('pwInput').value='';document.getElementById('pwInput').focus()}
// intentos fallidos por usuario
const _loginIntentos = {};

function login(){
  const u=document.getElementById('usrInput').value.trim(),p=document.getElementById('pwInput').value.trim();
  if(!u||!p){toast('Ingrese usuario y contraseña','error');return}

  // Bloqueo temporal tras 5 intentos fallidos
  const ahora = Date.now();
  if(_loginIntentos[u] && _loginIntentos[u].bloqueadoHasta > ahora){
    const seg = Math.ceil((_loginIntentos[u].bloqueadoHasta - ahora)/1000);
    toast('Cuenta bloqueada temporalmente. Intente en '+seg+' segundos.','error');
    return;
  }

  // Verificar si usuario existe pero está inactivo
  const usrExiste = usuarios.find(x=>x.usuario===u);
  const usr = usuarios.find(x=>x.usuario===u && x.clave===p && x.activo);

  if(usr){
    // Login exitoso — resetear intentos
    _loginIntentos[u] = {count:0, bloqueadoHasta:0};
    usrActual = usr;
    document.getElementById('loginBox').style.display='none';
    document.getElementById('mainApp').style.display='flex';
    document.getElementById('nomUsr').textContent = usr.nombre;
    const rb = document.getElementById('rolUsr');
    rb.textContent = usr.rol;
    rb.className = 'ur badge b'+usr.rol.substring(0,3);
    // Aplicar permisos personalizados o por rol
    aplicarRol(usr.rol, usr.permisos);
    go('dashboard');
    checkCumples();
    logAudit('LOGIN','Inicio de sesión exitoso');
    const empDisp=document.getElementById('empIdDisplay');if(empDisp)empDisp.textContent=window._empresaId||'';
  } else {
    // Login fallido
    if(!_loginIntentos[u]) _loginIntentos[u]={count:0,bloqueadoHasta:0};
    _loginIntentos[u].count++;
    const intentos = _loginIntentos[u].count;
    const restantes = 5 - intentos;

    logAuditFail(u, 'Contraseña incorrecta (intento '+intentos+')');

    if(!usrExiste){
      toast('Usuario no encontrado','error');
    } else if(!usrExiste.activo){
      toast('Esta cuenta está desactivada. Contacte al administrador.','error');
    } else if(intentos >= (_pwPolicy.maxIntentos||5)){
      _loginIntentos[u].bloqueadoHasta = Date.now() + (_pwPolicy.minBloqueo||5)*60*1000;
      _loginIntentos[u].count = 0;
      toast('Demasiados intentos fallidos. Cuenta bloqueada '+(_pwPolicy.minBloqueo||5)+' minutos.','error');
    } else {
      toast('Contraseña incorrecta. '+(restantes>0?restantes+' intentos restantes antes del bloqueo':''),'error');
      // Sacudir el campo de contraseña visualmente
      const pw = document.getElementById('pwInput');
      pw.style.borderColor='#e74c3c';
      pw.style.animation='shake 0.4s ease';
      setTimeout(()=>{pw.style.borderColor='';pw.style.animation='';},600);
    }
  }
}
function logout(){if(confirm('¿Cerrar sesión?')){logAudit('LOGOUT','Cierre de sesión');setTimeout(()=>location.reload(),300);}}

// ===== NAVEGACIÓN =====
function go(v){
  if(usrActual && !puedeAcceder(v)){toast('No tienes permiso para acceder a este módulo','error');return;}
  document.querySelectorAll('.vp').forEach(e=>e.classList.remove('activa'));
  document.querySelectorAll('.ni').forEach(e=>e.classList.remove('activo'));
  const el=document.getElementById('vp-'+v);if(el)el.classList.add('activa');
  const nv=document.getElementById('nav-'+v);if(nv)nv.classList.add('activo');
  const act={dashboard:renderDash,calendario:renderCal,membresia:()=>{renderM();actCelSel()},finanzas:()=>{renderFin();resumen();selFinMiem();document.getElementById('fFecha').valueAsDate=new Date()},ninos:()=>{renderN();selPadres()},asistencia:()=>{document.getElementById('aFecha').valueAsDate=new Date();cargarAsist()},reportes:()=>{const fi=new Date();fi.setMonth(fi.getMonth()-3);document.getElementById('rFI').valueAsDate=fi;document.getElementById('rFF').valueAsDate=new Date();if(_repData.length)renderListaRep()},publicidad:initPub,admin:()=>{renderUsr();if(!document.getElementById("pcard-dashboard"))cargarPermisosPorRol();},visitas:()=>{renderVis();statVis()},celulas:()=>{renderCel();selLideres()},oracion:renderOra,prestamos:renderPres,auditoria:()=>{renderAudit()}};
  if(act[v])act[v]();
}
function openM(id){document.getElementById(id).classList.add('activo');if(id==='mAnuncio')initEditor();if(id==='mAnunciosG')renderAnuG();if(id==='mCelula')selLideres();if(id==='mPrestamo'||id==='mOracion'){const s={mPrestamo:'preMiem',mOracion:'orMiem'}[id];if(s)selGen(s,miembros)}; if(id==='mVisita'){document.getElementById('visFecha').valueAsDate=new Date()}}
function closeM(id){document.getElementById(id).classList.remove('activo')}

// ===== DASHBOARD =====
function renderDash(){if(_repData&&_repData.length)actualizarAlertas();alertasTemasDash();
  const h=new Date();
  document.getElementById('dashFecha').textContent=h.toLocaleDateString('es-ES',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
  document.getElementById('dMiembros').textContent=miembros.filter(m=>m.estado==='activo').length;
  document.getElementById('dNinos').textContent=ninos.length;
  document.getElementById('dCelulas').textContent=celulas.length;
  const mes=new Date();document.getElementById('dVisitas').textContent=visitas.filter(v=>{const d=new Date(v.fecha+'T00:00:00');return d.getMonth()===mes.getMonth()&&d.getFullYear()===mes.getFullYear()}).length;
  const totMes=finanzas.filter(f=>{const d=new Date(f.fecha);return d.getMonth()===h.getMonth()&&d.getFullYear()===h.getFullYear()&&f.tipo!=='gasto'}).reduce((s,f)=>s+parseFloat(f.monto||0),0);
  document.getElementById('dFinanzas').textContent='$'+totMes.toFixed(0);
  const dates=Object.keys(asistData);let prom=0;
  if(dates.length>0&&miembros.length>0){const tot=dates.reduce((s,d)=>s+Object.values(asistData[d]).filter(v=>v==='presente').length,0);prom=Math.round(tot/(dates.length*miembros.length)*100)}
  document.getElementById('dAsist').textContent=prom+'%';
  ['diezmo','ofrenda','primicia','donacion'].forEach((t,i)=>{const s=finanzas.filter(f=>f.tipo===t).reduce((a,f)=>a+parseFloat(f.monto||0),0);['db_d','db_o','db_pr','db_dn'][i]&&(document.getElementById(['db_d','db_o','db_pr','db_dn'][i]).textContent='$'+s.toFixed(2))});
  const gt=finanzas.filter(f=>f.tipo!=='gasto').reduce((s,f)=>s+parseFloat(f.monto||0),0);document.getElementById('db_t').textContent='$'+gt.toFixed(2);
  renderCumples();renderEvDash();renderOraDash();
}
function renderCumples(){
  const h=new Date(),m=h.getMonth(),d=h.getDate();
  const prox=miembros.filter(mb=>{if(!mb.fechaNac)return false;const fn=new Date(mb.fechaNac+'T00:00:00');const dias=((fn.getMonth()-m)*30+(fn.getDate()-d)+365)%365;return dias>=0&&dias<=30}).sort((a,b)=>{const fa=new Date(a.fechaNac+'T00:00:00'),fb=new Date(b.fechaNac+'T00:00:00');return((fa.getMonth()-m)*30+(fa.getDate()-d)+365)%365-((fb.getMonth()-m)*30+(fb.getDate()-d)+365)%365});
  const c=document.getElementById('dashCumple');
  if(!prox.length){c.innerHTML='<div class="empty"><div class="empty-ico">🎂</div><div class="empty-txt">Sin cumpleaños próximos</div></div>';return}
  c.innerHTML=prox.slice(0,5).map(mb=>{const fn=new Date(mb.fechaNac+'T00:00:00');const ini=mb.nombre.split(' ').map(n=>n[0]).join('').substring(0,2).toUpperCase();const dias=((fn.getMonth()-m)*30+(fn.getDate()-d)+365)%365;return`<div class="cui"><div class="cuav">${ini}</div><div><div class="cun">${mb.nombre}</div><div class="cuf">${fn.toLocaleDateString('es-ES',{day:'numeric',month:'long'})}</div></div><div class="cud" style="color:${dias===0?'var(--ex)':'var(--do)'}">${dias===0?'🎉 HOY':'En '+dias+'d'}</div></div>`}).join('');
}
function renderEvDash(){
  const hoy=new Date().toISOString().split('T')[0];
  const prox=eventos.filter(e=>e.fecha>=hoy).sort((a,b)=>a.fecha.localeCompare(b.fecha)).slice(0,4);
  const c=document.getElementById('dashEv');
  if(!prox.length){c.innerHTML='<div class="empty"><div class="empty-ico">📅</div><div class="empty-txt">Sin eventos próximos</div></div>';return}
  c.innerHTML=prox.map(e=>{const d=new Date(e.fecha+'T00:00:00');return`<div class="evc"><div class="evfb"><div class="evd">${d.getDate()}</div><div class="evm">${d.toLocaleDateString('es-ES',{month:'short'})}</div></div><div><div class="evt">${e.titulo}</div><div class="evds">${e.lugar||''}</div>${e.hora?'<div class="evh">⏰ '+e.hora+'</div>':''}</div></div>`}).join('');
}
function renderOraDash(){
  const a=oraciones.filter(o=>o.estado==='activa'||o.urgencia==='urgente').slice(0,3);
  const c=document.getElementById('dashOra');
  if(!a.length){c.innerHTML='<div class="empty"><div class="empty-ico">🙏</div><div class="empty-txt">Sin peticiones recientes</div></div>';return}
  c.innerHTML=a.map(o=>`<div class="orc"><div class="ort">${o.urgencia==='urgente'?'🔴 ':''}${o.titulo}</div><div class="orx">${o.texto||''}</div><div class="orm">${o.sol||'Anónimo'} · ${fmtF(o.fecha)}</div></div>`).join('');
}
function checkCumples(){const h=new Date();const c=miembros.filter(m=>{if(!m.fechaNac)return false;const fn=new Date(m.fechaNac+'T00:00:00');return fn.getMonth()===h.getMonth()&&fn.getDate()===h.getDate()});if(c.length){document.getElementById('hCumple').style.display='flex';document.getElementById('cumpleTxt').textContent='🎂 ¡Hoy cumple años '+c.map(m=>m.nombre.split(' ')[0]).join(', ')+'!'}}

// ===== CALENDARIO =====
function renderCal(){
  const y=calF.getFullYear(),m=calF.getMonth();
  document.getElementById('calMes').textContent=new Date(y,m).toLocaleDateString('es-ES',{month:'long',year:'numeric'}).replace(/^./,c=>c.toUpperCase());
  const g=document.getElementById('calGrid'),dias=['Dom','Lun','Mar','Mié','Jue','Vie','Sáb'];
  let h=dias.map(d=>`<div class="cdh">${d}</div>`).join('');
  const p1=new Date(y,m,1),ult=new Date(y,m+1,0),hoy=new Date();
  for(let i=0;i<p1.getDay();i++)h+=`<div class="cd om"></div>`;
  for(let d=1;d<=ult.getDate();d++){const fecha=`${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;const esH=d===hoy.getDate()&&m===hoy.getMonth()&&y===hoy.getFullYear();const tiE=eventos.some(e=>e.fecha===fecha);h+=`<div class="cd${esH?' hoy':''}${tiE?' te':''}" onclick="verDia('${fecha}')">${d}</div>`}
  g.innerHTML=h;renderEvList();
}
function navCal(d){calF.setMonth(calF.getMonth()+d);renderCal()}
function verDia(f){document.getElementById('evFecha').value=f;document.getElementById('evId').value='';openM('mEvento')}
function renderEvList(){
  const y=calF.getFullYear(),m=calF.getMonth();
  const evs=eventos.filter(e=>{const d=new Date(e.fecha+'T00:00:00');return d.getFullYear()===y&&d.getMonth()===m}).sort((a,b)=>a.fecha.localeCompare(b.fecha));
  const c=document.getElementById('listaEv');
  if(!evs.length){c.innerHTML='<div class="empty"><div class="empty-ico">📅</div><div class="empty-txt">Sin eventos este mes</div></div>';return}
  c.innerHTML=evs.map((e,i)=>{const d=new Date(e.fecha+'T00:00:00');return`<div class="evc"><div class="evfb"><div class="evd">${d.getDate()}</div><div class="evm">${d.toLocaleDateString('es-ES',{month:'short'})}</div></div><div style="flex:1"><div class="evt">${e.titulo}</div><div class="evds">${e.tipo||''} ${e.lugar?'· '+e.lugar:''}</div>${e.hora?'<div class="evh">⏰ '+e.hora+'</div>':''}</div><button class="btn btn-d btn-xs" onclick="delEv('${e.id}')">🗑️</button></div>`}).join('');
}
async function guardarEv(){const t=document.getElementById('evTit').value.trim(),f=document.getElementById('evFecha').value;if(!t||!f){toast('Complete título y fecha','error');return}const ev={id:document.getElementById('evId').value||'ev_'+Date.now(),titulo:t,fecha:f,hora:document.getElementById('evHora').value,tipo:document.getElementById('evTipo').value,lugar:document.getElementById('evLugar').value,descripcion:document.getElementById('evDesc').value};await dbP('eventos',ev);const idx=eventos.findIndex(e=>e.id===ev.id);if(idx>=0)eventos[idx]=ev;else eventos.push(ev);closeM('mEvento');renderCal();toast('Evento guardado')}
async function delEv(id){if(!confirm('¿Eliminar evento?'))return;await dbD('eventos',id);eventos=eventos.filter(e=>e.id!==id);renderCal();toast('Evento eliminado')}

// ===== MEMBRESÍA =====
async function guardarM(){
  const n=document.getElementById('mNom').value.trim();
  if(!n){toast('El nombre es requerido','error');return}
  const id=document.getElementById('mId').value;
  // Leer temas pendientes del hidden field
  let temas=[];
  try{ temas=JSON.parse(document.getElementById('mTemas').value||'[]'); }catch(e){}
  const m={
    id:id||'miem_'+Date.now(),
    nombre:n,
    telefono:document.getElementById('mTel').value,
    email:document.getElementById('mEmail').value,
    direccion:document.getElementById('mDir').value,
    fechaNac:document.getElementById('mFNac').value,
    fechaIng:document.getElementById('mFIng').value,
    estadoCivil:document.getElementById('mECiv').value,
    ministerio:document.getElementById('mMin').value,
    estado:document.getElementById('mEst').value,
    celula:document.getElementById('mCel').value,
    notas:document.getElementById('mNotas').value,
    cedula:document.getElementById('mCedula').value,
    pasaporte:document.getElementById('mPasaporte').value,
    cedulaVence:document.getElementById('mCedulaVence').value,
    nacionalidad:document.getElementById('mNacionalidad').value,
    foto:document.getElementById('mFoto').value,
    temas:temas,
    historial: (() => { try{ return JSON.parse(document.getElementById('mHistorial').value||'[]'); }catch(e){ return []; } })()
  };
  await dbP('miembros',m);
  const idx=miembros.findIndex(x=>x.id===m.id);
  if(idx>=0)miembros[idx]=m; else miembros.push(m);
  limpiarM(); renderM();
  logAudit(id?'UPDATE':'CREATE',(id?'Actualizar':'Crear')+' miembro: '+n);
  toast(id?'Miembro actualizado':'Miembro guardado');
}
function limpiarM(){
  ['mId','mNom','mTel','mEmail','mDir','mFNac','mFIng','mNotas',
   'mCedula','mPasaporte','mCedulaVence','mNacionalidad','mFoto','mTemas','mHistorial'].forEach(id=>{
    const el=document.getElementById(id); if(el) el.value='';
  });
  document.getElementById('mECiv').value='soltero';
  document.getElementById('mMin').value='ninguno';
  document.getElementById('mEst').value='activo';
  document.getElementById('mCel').value='';
  document.getElementById('editLbl').style.display='none';
  borrarFoto();
  document.getElementById('listaTemasPend').innerHTML='<div style="color:#555;font-size:12px;padding:12px;text-align:center">Guarda el miembro primero, luego agrega temas aquí.</div>';
  document.getElementById('listaHistorial').innerHTML='<div style="color:#555;font-size:12px;padding:8px;text-align:center">No hay acciones registradas.</div>';
  tabMForm('general', document.querySelector('.mftab'));
}
function editM(i){
  const m=miembros[i];
  document.getElementById('mId').value=m.id;
  document.getElementById('mNom').value=m.nombre;
  document.getElementById('mTel').value=m.telefono||'';
  document.getElementById('mEmail').value=m.email||'';
  document.getElementById('mDir').value=m.direccion||'';
  document.getElementById('mFNac').value=m.fechaNac||'';
  document.getElementById('mFIng').value=m.fechaIng||'';
  document.getElementById('mECiv').value=m.estadoCivil||'soltero';
  document.getElementById('mMin').value=m.ministerio||'ninguno';
  document.getElementById('mEst').value=m.estado||'activo';
  document.getElementById('mCel').value=m.celula||'';
  document.getElementById('mNotas').value=m.notas||'';
  // Identidad
  document.getElementById('mCedula').value=m.cedula||'';
  document.getElementById('mPasaporte').value=m.pasaporte||'';
  document.getElementById('mCedulaVence').value=m.cedulaVence||'';
  document.getElementById('mNacionalidad').value=m.nacionalidad||'';
  // Foto
  if(m.foto){ document.getElementById('mFoto').value=m.foto; mostrarFoto(m.foto); }
  else borrarFoto();
  // Temas pendientes
  const temas=m.temas||[];
  document.getElementById('mTemas').value=JSON.stringify(temas);
  renderTemas(temas);
  // Historial
  const hist=m.historial||[];
  document.getElementById('mHistorial').value=JSON.stringify(hist);
  // Set today as default date for historial
  const hf=document.getElementById('histFecha'); if(hf) hf.valueAsDate=new Date();
  renderHistorial(hist);
  document.getElementById('editLbl').style.display='inline';
  document.querySelector('.contenido').scrollTo(0,0);
  tabMForm('general', document.querySelector('.mftab'));
}
async function delM(i){if(!confirm('¿Eliminar miembro?'))return;await dbD('miembros',miembros[i].id);logAudit('DELETE','Eliminar miembro: '+miembros[i].nombre);miembros.splice(i,1);renderM();toast('Miembro eliminado')}
function filtrarM(){const q=document.getElementById('buscarM').value.toLowerCase();document.querySelectorAll('#tbM tr').forEach(r=>r.style.display=r.textContent.toLowerCase().includes(q)?'':'none')}
function actCelSel(){const s=document.getElementById('mCel');s.innerHTML='<option value="">Sin célula</option>';celulas.forEach(c=>{const o=document.createElement('option');o.value=c.id;o.textContent=c.nombre;s.appendChild(o)})}
const EBADGE={activo:'ba',inactivo:'bi',visitante:'bv','visitante-habitual':'bvh','visita-nueva':'bvn'};
const ELABEL={activo:'Activo',inactivo:'Inactivo',visitante:'Visitante','visitante-habitual':'Vis. Habitual','visita-nueva':'Visita Nueva'};
function renderM(){
  const t=document.getElementById('tbM');
  if(!miembros.length){t.innerHTML='<tr><td colspan="6" style="text-align:center;padding:36px;color:#555">No hay miembros registrados</td></tr>';document.getElementById('subMiem').textContent='0 miembros';document.getElementById('cuentaM').textContent='';return}
  t.innerHTML=miembros.map((m,i)=>{
    const temasAbiertos=(m.temas||[]).filter(t=>t.estado!=='resuelto');
    const hayAlta=temasAbiertos.some(t=>t.prioridad==='alta');
    const alertaHtml=temasAbiertos.length>0
      ?`<span class="alerta-cnt" title="${temasAbiertos.map(t=>t.titulo).join(', ')}" style="${hayAlta?'background:rgba(231,76,60,.2);color:#e74c3c':'background:rgba(243,156,18,.15);color:#f39c12'}">${hayAlta?'🔴':'🟡'} ${temasAbiertos.length}</span>`
      :'<span style="color:#444;font-size:10px">—</span>';
    const fotoHtml=m.foto
      ?`<div class="mava"><img src="${m.foto}" alt=""></div>`
      :`<div class="mava">${(m.nombre||'?').substring(0,2).toUpperCase()}</div>`;
    return`<tr>
      <td>${fotoHtml}</td>
      <td><div style="font-weight:700;color:#fff">${m.nombre}</div>${m.cedula?'<div style="font-size:9px;color:#666;font-family:monospace">ID: '+m.cedula+'</div>':''}${m.email?'<div style="font-size:9px;color:#777">'+m.email+'</div>':''}</td>
      <td><span class="badge bvol" style="font-size:9px">${MINS[m.ministerio]||'—'}</span></td>
      <td><span class="badge ${EBADGE[m.estado]||'bi'}">${ELABEL[m.estado]||m.estado}</span></td>
      <td>${alertaHtml}</td>
      <td style="white-space:nowrap">
        <button class="btn btn-i btn-xs" onclick="editM(${i})">✏️</button>
        ${m.telefono?`<button class="btn btn-wa btn-xs" onclick="waM('${m.telefono}','${m.nombre}')">📱</button>`:''}
        <button class="btn btn-d btn-xs" onclick="delM(${i})">🗑️</button>
      </td></tr>`;}).join('');
  const activos=miembros.filter(m=>m.estado==='activo').length;
  document.getElementById('subMiem').textContent=miembros.length+' registrados · '+activos+' activos';document.getElementById('cuentaM').textContent=miembros.length;
}
function waM(tel,nom){if(tel)window.open('https://wa.me/'+tel.replace(/\D/g,'')+'?text=Hola+'+encodeURIComponent(nom),'_blank');else toast('Sin teléfono','error')}
function exportMiembrosCSV(){let c='Nombre,Teléfono,Email,Estado,Ministerio,Célula\n';miembros.forEach(m=>{const cel=celulas.find(x=>x.id===m.celula);c+=`"${m.nombre}","${m.telefono||''}","${m.email||''}","${m.estado}","${MINS[m.ministerio]||''}","${cel?cel.nombre:''}"\n`});dl(c,'miembros.csv','text/csv');toast('CSV exportado')}

// ===== VISITAS =====
async function guardarVis(){const n=document.getElementById('visNom').value.trim();if(!n){toast('El nombre es requerido','error');return}const v={id:document.getElementById('visId').value||'vis_'+Date.now(),nombre:n,telefono:document.getElementById('visTel').value,email:document.getElementById('visEmail').value,fecha:document.getElementById('visFecha').value,llego:document.getElementById('visLleg').value,estado:document.getElementById('visEst').value,notas:document.getElementById('visNotas').value};await dbP('visitas',v);const idx=visitas.findIndex(x=>x.id===v.id);if(idx>=0)visitas[idx]=v;else visitas.push(v);closeM('mVisita');renderVis();statVis();toast('Visita registrada')}
function statVis(){document.getElementById('vTot').textContent=visitas.length;document.getElementById('vHab').textContent=visitas.filter(v=>v.estado==='visitante-habitual').length;document.getElementById('vNuv').textContent=visitas.filter(v=>v.estado==='visita-nueva').length;document.getElementById('vConv').textContent=visitas.filter(v=>v.estado==='convertido').length}
async function delVis(i){if(!confirm('¿Eliminar?'))return;await dbD('visitas',visitas[i].id);visitas.splice(i,1);renderVis();statVis();toast('Eliminado')}
function renderVis(){const t=document.getElementById('tbVis');if(!visitas.length){t.innerHTML='<tr><td colspan="7" style="text-align:center;padding:36px;color:#555">No hay visitas</td></tr>';return}t.innerHTML=visitas.slice().reverse().map((v,i)=>`<tr><td style="font-weight:700;color:#fff">${v.nombre}</td><td>${v.telefono||'-'}</td><td>${fmtF(v.fecha)}</td><td>${v.llego||'-'}</td><td><span class="badge bvn">${v.estado}</span></td><td>${v.notas||'-'}</td><td><button class="btn btn-d btn-xs" onclick="delVis(${visitas.length-1-i})">🗑️</button></td></tr>`).join('')}

// ===== CÉLULAS =====
function selLideres(){['celLid'].forEach(id=>{const s=document.getElementById(id);if(!s)return;s.innerHTML='<option value="">-- Seleccione --</option>';miembros.forEach(m=>{const o=document.createElement('option');o.value=m.id;o.textContent=m.nombre;s.appendChild(o)})})}
async function guardarCel(){const n=document.getElementById('celNom').value.trim(),lid=document.getElementById('celLid').value;if(!n||!lid){toast('Complete nombre y líder','error');return}const lm=miembros.find(m=>m.id===lid);const c={id:document.getElementById('celId').value||'cel_'+Date.now(),nombre:n,liderId:lid,liderNombre:lm?lm.nombre:'',dia:document.getElementById('celDia').value,hora:document.getElementById('celHora').value,lugar:document.getElementById('celLugar').value,descripcion:document.getElementById('celDesc').value};await dbP('celulas',c);const idx=celulas.findIndex(x=>x.id===c.id);if(idx>=0)celulas[idx]=c;else celulas.push(c);closeM('mCelula');renderCel();toast('Célula guardada')}
async function delCel(i){if(!confirm('¿Eliminar célula?'))return;await dbD('celulas',celulas[i].id);celulas.splice(i,1);renderCel();toast('Eliminado')}
function renderCel(){
  const cg=document.getElementById('celGrid'),t=document.getElementById('tbCel');
  if(!celulas.length){cg.innerHTML='<div class="empty" style="grid-column:1/-1"><div class="empty-ico">🏠</div><div class="empty-txt">No hay células</div></div>';t.innerHTML='<tr><td colspan="6" style="text-align:center;padding:36px;color:#555">No hay células</td></tr>';return}
  cg.innerHTML=celulas.map(c=>{const ms=miembros.filter(m=>m.celula===c.id).length;return`<div class="cel-card"><div class="cel-n">🏠 ${c.nombre}</div><div class="cel-l">👤 ${c.liderNombre}</div><div class="cel-st"><div class="cel-sn" style="text-align:left"><div class="cel-sn">${ms}</div><div class="cel-sl">Miembros</div></div><div><div class="cel-sn">${c.dia||'-'}</div><div class="cel-sl">Día</div></div></div></div>`}).join('');
  t.innerHTML=celulas.map((c,i)=>{const ms=miembros.filter(m=>m.celula===c.id).length;return`<tr><td style="font-weight:700;color:#fff">${c.nombre}</td><td>${c.liderNombre}</td><td>${c.dia||'-'} ${c.hora||''}</td><td>${c.lugar||'-'}</td><td><span class="badge ba">${ms} miembros</span></td><td><button class="btn btn-d btn-xs" onclick="delCel(${i})">🗑️</button></td></tr>`}).join('');
}

// ===== NIÑOS =====
async function guardarN(){const n=document.getElementById('nNom').value.trim(),p=document.getElementById('nPadre').value;if(!n||!p){toast('Complete nombre y padre/tutor','error');return}const pa=miembros.find(m=>m.id===p);const ni={id:'nino_'+Date.now(),nombre:n,edad:document.getElementById('nEdad').value,fechaNac:document.getElementById('nFNac').value,grado:document.getElementById('nGrado').value,padreId:p,padreNombre:pa?pa.nombre:'',alergias:document.getElementById('nAler').value,emergencia:document.getElementById('nEmerg').value};await dbP('ninos',ni);ninos.push(ni);limpiarN();renderN();toast('Niño registrado')}
function limpiarN(){['nNom','nEdad','nFNac','nGrado','nPadre','nAler','nEmerg'].forEach(id=>document.getElementById(id).value='')}
function selPadres(){const s=document.getElementById('nPadre');s.innerHTML='<option value="">-- Seleccione --</option>';miembros.forEach(m=>{const o=document.createElement('option');o.value=m.id;o.textContent=m.nombre;s.appendChild(o)})}
async function delN(i){if(!confirm('¿Eliminar?'))return;await dbD('ninos',ninos[i].id);ninos.splice(i,1);renderN();toast('Eliminado')}
function renderN(){const t=document.getElementById('tbNin');if(!ninos.length){t.innerHTML='<tr><td colspan="7" style="text-align:center;padding:36px;color:#555">No hay niños</td></tr>';return}t.innerHTML=ninos.map((n,i)=>`<tr><td style="font-weight:700;color:#fff">${n.nombre}</td><td>${n.edad||'-'}</td><td>${n.grado||'-'}</td><td>${n.padreNombre}</td><td>${n.alergias?'<span style="color:var(--pe)">⚠️ '+n.alergias+'</span>':'-'}</td><td>${n.emergencia||'-'}</td><td><button class="btn btn-d btn-xs" onclick="delN(${i})">🗑️</button></td></tr>`).join('')}

// ===== ORACIÓN =====
async function guardarOra(){const t=document.getElementById('orTit').value.trim();if(!t){toast('El título es requerido','error');return}const mid=document.getElementById('orMiem').value;const mb=miembros.find(m=>m.id===mid);const o={id:document.getElementById('orId').value||'ora_'+Date.now(),titulo:t,texto:document.getElementById('orTxt').value,miembroId:mid,sol:mb?mb.nombre:'Anónimo',urgencia:document.getElementById('orUrg').value,estado:document.getElementById('orEst').value,fecha:new Date().toISOString().split('T')[0]};await dbP('oraciones',o);const idx=oraciones.findIndex(x=>x.id===o.id);if(idx>=0)oraciones[idx]=o;else oraciones.push(o);closeM('mOracion');renderOra();toast('Petición guardada')}
async function togOra(id){const o=oraciones.find(x=>x.id===id);if(!o)return;o.estado=o.estado==='activa'?'respondida':'activa';await dbP('oraciones',o);renderOra();toast('Estado actualizado')}
async function delOra(id){if(!confirm('¿Eliminar?'))return;await dbD('oraciones',id);oraciones=oraciones.filter(o=>o.id!==id);renderOra();toast('Eliminado')}
function filtOra(f,el){filtroOra=f;document.querySelectorAll('.tabs .tab').forEach(t=>t.classList.remove('activo'));el.classList.add('activo');renderOra()}
function renderOra(){let l=oraciones;if(filtroOra!=='todas')l=oraciones.filter(o=>filtroOra==='urgente'?o.urgencia==='urgente':o.estado===filtroOra);const c=document.getElementById('listaOra');if(!l.length){c.innerHTML='<div class="empty"><div class="empty-ico">🙏</div><div class="empty-txt">No hay peticiones</div></div>';return}c.innerHTML=l.map(o=>`<div class="orc"><div style="display:flex;justify-content:space-between;align-items:flex-start"><div><div class="ort">${o.urgencia==='urgente'?'🔴 ':''}${o.titulo} <span class="badge ${o.estado==='respondida'?'ba':'bv'}" style="margin-left:6px">${o.estado==='respondida'?'Respondida':'Activa'}</span></div><div class="orx">${o.texto||''}</div><div class="orm">🙏 ${o.sol} · ${fmtF(o.fecha)}</div></div><div style="display:flex;gap:5px;flex-shrink:0;margin-left:8px"><button class="btn btn-e btn-xs" onclick="togOra('${o.id}')">${o.estado==='activa'?'✅':'🔄'}</button><button class="btn btn-d btn-xs" onclick="delOra('${o.id}')">🗑️</button></div></div></div>`).join('')}
function selGen(id,l){const s=document.getElementById(id);if(!s)return;s.innerHTML='<option value="">-- Seleccione --</option>';l.forEach(m=>{const o=document.createElement('option');o.value=m.id;o.textContent=m.nombre;s.appendChild(o)})}

// ===== ASISTENCIA =====
function cargarAsist(){const f=document.getElementById('aFecha').value;const c=document.getElementById('listaAsist');if(!miembros.length){c.innerHTML='<div class="empty"><div class="empty-ico">👥</div><div class="empty-txt">No hay miembros</div></div>';return}const a=asistData[f]||{};c.innerHTML='';miembros.forEach(m=>{const e=a[m.id]||'pendiente';const d=document.createElement('div');d.className='ac '+e;d.onclick=()=>cambAsist(d,m.id);d.dataset.id=m.id;const ini=m.nombre.split(' ').map(n=>n[0]).join('').substring(0,2).toUpperCase();d.innerHTML=`<div class="ava">${ini}</div><div><div class="an2">${m.nombre}</div><div class="am2">${MINS[m.ministerio]||'Miembro'}</div></div><span class="aest ${e==='presente'?'ep':e==='ausente'?'ea':e==='justificado'?'ej':'en'}">${e}</span>`;c.appendChild(d)});contAsist()}
function cambAsist(el,id){const sts=['pendiente','presente','ausente','justificado'];const cu=sts.find(s=>el.classList.contains(s));const ne=sts[(sts.indexOf(cu)+1)%sts.length];el.className='ac '+ne;const sp=el.querySelector('.aest');sp.className='aest '+(ne==='presente'?'ep':ne==='ausente'?'ea':ne==='justificado'?'ej':'en');sp.textContent=ne;contAsist()}
function contAsist(){document.getElementById('aP').textContent=document.querySelectorAll('.ac.presente').length;document.getElementById('aA').textContent=document.querySelectorAll('.ac.ausente').length;document.getElementById('aJ').textContent=document.querySelectorAll('.ac.justificado').length;document.getElementById('aT').textContent=document.querySelectorAll('.ac').length}
function marcarT(e){document.querySelectorAll('.ac').forEach(el=>{el.className='ac '+e;const sp=el.querySelector('.aest');sp.className='aest '+(e==='presente'?'ep':e==='ausente'?'ea':'ej');sp.textContent=e});contAsist()}
async function guardarAsist(){const f=document.getElementById('aFecha').value;const a={};document.querySelectorAll('.ac').forEach(el=>{a[el.dataset.id]=el.classList.contains('presente')?'presente':el.classList.contains('ausente')?'ausente':el.classList.contains('justificado')?'justificado':'pendiente'});asistData[f]=a;await dbP('asistencia',{fecha:f,datos:a});toast('Asistencia guardada')}
function exportAsistCSV(){const f=document.getElementById('aFecha').value;const a=asistData[f]||{};let c='Fecha,Nombre,Estado\n';miembros.forEach(m=>c+=`${f},"${m.nombre}","${a[m.id]||'pendiente'}"\n`);dl(c,'asistencia_'+f+'.csv','text/csv');toast('CSV exportado')}

// ===== FINANZAS =====
function selTipo(t,btn){tipoFin=t;document.querySelectorAll('.tb').forEach(b=>b.classList.remove('activo'));btn.classList.add('activo');document.getElementById('donBox').style.display=t==='donacion'?'block':'none'}
function cambDon(){document.getElementById('artBox').style.display=document.getElementById('donTipo').value==='articulos'?'block':'none'}
function selFinMiem(){const s=document.getElementById('fMiem');s.innerHTML='<option value="">-- Anónimo --</option>';miembros.forEach(m=>{const o=document.createElement('option');o.value=m.id;o.textContent=m.nombre;s.appendChild(o)})}
async function guardarFin(){const f=document.getElementById('fFecha').value;const m=parseFloat(document.getElementById('fMonto').value)||0;if(!f){toast('Seleccione fecha','error');return}if(m<=0){toast('Monto inválido','error');return}const mid=document.getElementById('fMiem').value;const mb=miembros.find(x=>x.id===mid);const fn={id:'fin_'+Date.now(),fecha:f,tipo:tipoFin,miembroId:mid,miembroNombre:mb?mb.nombre:'Anónimo',monto:m,metodo:document.getElementById('fMet').value,descripcion:document.getElementById('fDesc').value};if(tipoFin==='donacion'){fn.donTipo=document.getElementById('donTipo').value;if(fn.donTipo==='articulos')fn.articulos=document.getElementById('donArt').value}await dbP('finanzas',fn);finanzas.push(fn);limpiarFin();renderFin();resumen();logAudit('CREATE','Registro financiero: $'+m+' tipo '+tipoFin);toast('Registro guardado')}
function limpiarFin(){document.getElementById('fFecha').valueAsDate=new Date();['fMonto','fMiem','fDesc'].forEach(id=>document.getElementById(id).value='');document.getElementById('fMet').value='efectivo';document.getElementById('donBox').style.display='none';selTipo('diezmo',document.querySelector('.tb'))}
function resumen(){const tipos=['diezmo','ofrenda','primicia','donacion'],ids=['fDi','fOf','fPr','fDn'];let t=0;tipos.forEach((tp,i)=>{const s=finanzas.filter(f=>f.tipo===tp).reduce((a,f)=>a+parseFloat(f.monto||0),0);ids[i]&&(document.getElementById(ids[i]).textContent='$'+s.toFixed(2));t+=s});document.getElementById('fTo').textContent='$'+t.toFixed(2)}
function renderFin(){const t=document.getElementById('tbFin');const s=finanzas.slice().sort((a,b)=>new Date(b.fecha)-new Date(a.fecha));if(!s.length){t.innerHTML='<tr><td colspan="7" style="text-align:center;padding:36px;color:#555">No hay registros</td></tr>';return}t.innerHTML=s.map(f=>`<tr><td>${fmtF(f.fecha)}</td><td>${TIPO_LBL[f.tipo]||f.tipo}</td><td>${f.miembroNombre}</td><td style="font-weight:700;color:${f.tipo==='gasto'?'var(--pe)':'var(--ex)'}">$${parseFloat(f.monto).toFixed(2)}</td><td>${f.metodo}</td><td>${f.descripcion||f.articulos||'-'}</td><td><button class="btn btn-d btn-xs" onclick="delFin('${f.id}')">🗑️</button></td></tr>`).join('')}
async function delFin(id){if(!confirm('¿Eliminar?'))return;await dbD('finanzas',id);finanzas=finanzas.filter(f=>f.id!==id);renderFin();resumen();toast('Eliminado')}
function exportFinCSV(){let c='Fecha,Tipo,Miembro,Monto,Método,Descripción\n';finanzas.forEach(f=>c+=`${f.fecha},"${f.tipo}","${f.miembroNombre}",${f.monto},"${f.metodo}","${f.descripcion||''}"\n`);dl(c,'finanzas.csv','text/csv');toast('CSV exportado')}

// ===== PRÉSTAMOS =====
async function guardarPre(){const mid=document.getElementById('preMiem').value;const m=parseFloat(document.getElementById('preMonto').value)||0;if(!mid||m<=0){toast('Complete miembro y monto','error');return}const mb=miembros.find(x=>x.id===mid);const p={id:document.getElementById('preId').value||'pre_'+Date.now(),miembroId:mid,miembroNombre:mb?mb.nombre:'',monto:m,fecha:document.getElementById('preFecha').value,vencimiento:document.getElementById('preVenc').value,motivo:document.getElementById('preMot').value,estado:'activo'};await dbP('prestamos',p);const idx=prestamos.findIndex(x=>x.id===p.id);if(idx>=0)prestamos[idx]=p;else prestamos.push(p);closeM('mPrestamo');renderPres();toast('Préstamo registrado')}
async function pagarPre(id){const p=prestamos.find(x=>x.id===id);if(!p)return;p.estado='pagado';await dbP('prestamos',p);renderPres();toast('Marcado como pagado')}
async function delPre(id){if(!confirm('¿Eliminar?'))return;await dbD('prestamos',id);prestamos=prestamos.filter(p=>p.id!==id);renderPres();toast('Eliminado')}
function renderPres(){const hoy=new Date().toISOString().split('T')[0];document.getElementById('pTot').textContent=prestamos.length;document.getElementById('pAct').textContent=prestamos.filter(p=>p.estado==='activo').length;document.getElementById('pVen').textContent=prestamos.filter(p=>p.estado==='activo'&&p.vencimiento&&p.vencimiento<hoy).length;document.getElementById('pPag').textContent=prestamos.filter(p=>p.estado==='pagado').length;const c=document.getElementById('listaPres');if(!prestamos.length){c.innerHTML='<div class="empty"><div class="empty-ico">💳</div><div class="empty-txt">No hay préstamos</div></div>';return}c.innerHTML=prestamos.map(p=>{const vc=p.estado==='activo'&&p.vencimiento&&p.vencimiento<hoy;return`<div class="prc${vc?' vc':p.estado==='pagado'?' pg':''}"><div style="display:flex;justify-content:space-between;align-items:flex-start"><div><div style="font-weight:700;color:#fff;font-size:13px">${p.miembroNombre}</div><div style="color:#888;font-size:11px;margin-top:3px">${p.motivo||''}</div><div style="margin-top:6px;font-size:11px;color:#aaa">Otorgado: ${fmtF(p.fecha)} ${p.vencimiento?'· Vence: '+fmtF(p.vencimiento):''}</div></div><div style="text-align:right"><div style="font-size:22px;font-weight:700;color:${vc?'var(--pe)':p.estado==='pagado'?'var(--ex)':'var(--do)'}">$${p.monto.toFixed(2)}</div><span class="badge ${p.estado==='pagado'?'ba':vc?'bi':'bv'}" style="margin-top:5px">${p.estado==='pagado'?'Pagado':vc?'Vencido':'Activo'}</span></div></div><div class="bgrp" style="margin-top:10px">${p.estado==='activo'?`<button class="btn btn-e btn-xs" onclick="pagarPre('${p.id}')">✅ Pagado</button>`:''}<button class="btn btn-d btn-xs" onclick="delPre('${p.id}')">🗑️</button></div></div>`}).join('')}

// ===== REPORTES =====

// ================================================================
// REPORTES MEJORADOS — asistencia por categoría
// ================================================================
let _repData = [];      // datos generados del reporte
let _repFiltro = 'siempre'; // filtro activo

// Categorizar miembro según % asistencia
function categorizarAsist(pct, diasUltimaVez){
  if(pct >= 90)                      return 'siempre';
  if(pct >= 70)                      return 'frecuente';
  if(pct >= 40)                      return 'ocasional';
  if(pct >= 10)                      return 'casinunca';
  return 'noasiste';
}

async function genReporte(){
  const fi   = document.getElementById('rFI').value;
  const ff   = document.getElementById('rFF').value;
  const rMin = document.getElementById('rMin')?.value || '';
  const rEst = document.getElementById('rEst')?.value || '';
  if(!fi||!ff){ toast('Seleccione fechas','error'); return; }

  let lista = [...miembros];
  if(rMin) lista = lista.filter(m => m.ministerio === rMin);
  if(rEst) lista = lista.filter(m => m.estado    === rEst);

  const stats = {};
  lista.forEach(m => {
    stats[m.id] = {
      miembro: m, total: 0, presentes: 0,
      ausentes: 0, justificados: 0, pct: 0,
      ultimaFecha: null, diasSinVenir: 999
    };
  });

  Object.keys(asistData).sort().forEach(fecha => {
    if(fecha < fi || fecha > ff) return;
    Object.keys(asistData[fecha]).forEach(mid => {
      if(!stats[mid]) return;
      stats[mid].total++;
      const e = asistData[fecha][mid];
      if(e === 'presente'){
        stats[mid].presentes++;
        stats[mid].ultimaFecha = fecha;
      } else if(e === 'ausente')     stats[mid].ausentes++;
      else if(e === 'justificado')   stats[mid].justificados++;
    });
  });

  const hoy = new Date();
  _repData = Object.values(stats).map(s => {
    s.pct = s.total > 0 ? (s.presentes / s.total * 100) : 0;
    s.diasSinVenir = s.ultimaFecha
      ? Math.floor((hoy - new Date(s.ultimaFecha)) / 86400000)
      : 999;
    s.categoria = categorizarAsist(s.pct, s.diasSinVenir);
    return s;
  });

  // Contadores por categoría
  const cnt = {siempre:0, frecuente:0, ocasional:0, casinunca:0, noasiste:0};
  _repData.forEach(s => cnt[s.categoria] = (cnt[s.categoria]||0) + 1);
  document.getElementById('rSi').textContent  = cnt.siempre    || 0;
  document.getElementById('rFr').textContent  = cnt.frecuente  || 0;
  document.getElementById('rOc').textContent  = cnt.ocasional  || 0;
  document.getElementById('rIn').textContent  = cnt.casinunca  || 0;
  document.getElementById('rNo').textContent  = cnt.noasiste   || 0;

  // Activar primer tab y mostrar
  const tabs = document.querySelectorAll('.rep-tab');
  tabs.forEach(t => t.classList.remove('on'));
  if(tabs[0]) tabs[0].classList.add('on');
  _repFiltro = 'siempre';
  renderListaRep();

  // Actualizar alertas en dashboard
  actualizarAlertas();
  toast('Reporte generado — ' + _repData.length + ' miembros');
  logAudit('EXPORT', 'Generar reporte de asistencia '+fi+' a '+ff);
}

function filtrarReporte(cat, btnEl){
  _repFiltro = cat;
  if(btnEl){
    document.querySelectorAll('.rep-tab').forEach(b => b.classList.remove('on'));
    btnEl.classList.add('on');
  }
  renderListaRep();
}

function renderListaRep(){
  const c = document.getElementById('listaSeg');
  if(!_repData.length){
    c.innerHTML = '<div class="empty"><div class="empty-ico">📊</div><div class="empty-txt">Presiona "Generar Reporte" para ver resultados</div></div>';
    return;
  }

  let lista = _repFiltro === 'todos' ? [..._repData]
    : _repFiltro === 'seguimiento'
        ? _repData.filter(s => s.categoria === 'ocasional' || s.categoria === 'casinunca' || s.categoria === 'noasiste')
        : _repData.filter(s => s.categoria === _repFiltro);

  lista.sort((a,b) => b.pct - a.pct);

  if(!lista.length){
    c.innerHTML = '<div class="empty"><div class="empty-ico">🔍</div><div class="empty-txt">No hay miembros en esta categoría para el período seleccionado</div></div>';
    return;
  }

  const COL  = {siempre:'#27ae60', frecuente:'#2980b9', ocasional:'#f39c12', casinunca:'#e74c3c', noasiste:'#8e44ad'};
  const ICON = {siempre:'✅', frecuente:'📅', ocasional:'🔄', casinunca:'⚠️', noasiste:'❌'};
  const ETIQ = {siempre:'Siempre asiste', frecuente:'Asistencia frecuente', ocasional:'Asistencia ocasional', casinunca:'Casi nunca asiste', noasiste:'No asiste'};
  const EBADGE = {activo:'ba', inactivo:'bi', visita:'bv'};

  c.innerHTML = lista.map(s => {
    const col  = COL[s.categoria] || '#888';
    const icon = ICON[s.categoria] || '•';
    const etiq = ETIQ[s.categoria] || '';
    const ult  = s.ultimaFecha ? ('Última vez: ' + fmtF(s.ultimaFecha) + ' · hace ' + s.diasSinVenir + ' días') : 'Sin registros de asistencia';
    return `<div class="mcard ${s.categoria}">
      <div class="mcard-top">
        <div>
          <div class="mcard-nom">${icon} ${s.miembro.nombre}
            <span class="badge ${EBADGE[s.miembro.estado]||'bi'}" style="margin-left:5px">${s.miembro.estado||'-'}</span>
            <span class="badge bvol" style="margin-left:4px">${MINS[s.miembro.ministerio]||'Sin ministerio'}</span>
          </div>
          <div style="font-size:10px;color:#777;margin-top:3px">${ult}</div>
          <div style="font-size:10px;color:#777">
            <b style="color:#ccc">Presentes:</b> ${s.presentes} &nbsp;
            <b style="color:#ccc">Ausentes:</b> ${s.ausentes} &nbsp;
            <b style="color:#ccc">Justificados:</b> ${s.justificados} &nbsp;
            <b style="color:#ccc">Total sesiones:</b> ${s.total}
          </div>
        </div>
        <div style="text-align:center">
          <div class="mcard-pct" style="color:${col}">${s.pct.toFixed(0)}%</div>
          <div style="font-size:9px;color:${col};text-transform:uppercase;letter-spacing:.5px">${etiq}</div>
        </div>
      </div>
      <div class="pbar"><div class="pfill" style="width:${s.pct}%;background:${col}"></div></div>
      <div style="display:flex;gap:6px;flex-wrap:wrap">
        ${s.miembro.telefono ? `<button class="btn btn-wa btn-xs" onclick="waM('${s.miembro.telefono}','${s.miembro.nombre}')">📱 WhatsApp</button>` : ''}
        <button class="btn btn-i btn-xs" onclick="editM(${miembros.indexOf(s.miembro)});go('membresia')">✏️ Ver perfil</button>
      </div>
    </div>`;
  }).join('');
}

// Alertas de seguimiento — aparecen en dashboard y en barra superior
function actualizarAlertas(){
  const alertas = _repData.filter(s =>
    s.categoria === 'casinunca' || s.categoria === 'noasiste' ||
    (s.categoria === 'ocasional' && s.diasSinVenir > 21)
  ).sort((a,b) => b.diasSinVenir - a.diasSinVenir);

  // Panel de alertas en dashboard
  const cDash = document.getElementById('dashAlertas');
  if(cDash){
    if(!alertas.length){
      cDash.innerHTML = '<div style="color:#555;font-size:12px;padding:8px">Sin alertas de seguimiento activas.</div>';
      return;
    }
    cDash.innerHTML = alertas.slice(0,10).map(s => {
      const esGrave = s.categoria === 'noasiste' || s.diasSinVenir > 45;
      return `<div class="alerta-seg ${esGrave?'':'oc'}" onclick="go('reportes')">
        <div class="alerta-ico">${esGrave ? '🔴' : '🟡'}</div>
        <div class="alerta-info">
          <div class="alerta-nom">${s.miembro.nombre}</div>
          <div class="alerta-det">
            ${s.diasSinVenir < 999 ? 'Última vez hace '+s.diasSinVenir+' días' : 'Sin registro de asistencia'} · 
            ${s.pct.toFixed(0)}% de asistencia
          </div>
        </div>
        <span class="alerta-badge ${esGrave?'badge-peligro':'badge-aviso'}">${esGrave?'URGENTE':'AVISO'}</span>
      </div>`;
    }).join('');
    document.getElementById('dashAlertasCnt').textContent = alertas.length;
  }
}

// ================================================================
// EXPORTAR REPORTE ACTUAL
// ================================================================
function exportarReporteActualPDF(){
  if(!puedeExportar('reportes')){ toast('Sin permiso de exportar','error'); return; }
  if(!_repData.length){ toast('Genera un reporte primero','error'); return; }

  const lista = _repFiltro === 'todos' ? [..._repData]
    : _repFiltro === 'seguimiento'
        ? _repData.filter(s => ['ocasional','casinunca','noasiste'].includes(s.categoria))
        : _repData.filter(s => s.categoria === _repFiltro);

  const ETIQ = {siempre:'Siempre asiste', frecuente:'Frecuente', ocasional:'Ocasional', casinunca:'Casi nunca', noasiste:'No asiste', seguimiento:'Seguimiento', todos:'General'};
  const doc = getPDFBase();
  doc.setFontSize(14); doc.setTextColor(212,175,55); doc.setFont('helvetica','bold');
  doc.text('Reporte de Asistencia — '+ETIQ[_repFiltro], 105, 48, {align:'center'});
  doc.setFontSize(9); doc.setTextColor(100,100,100);
  doc.text('Total: '+lista.length+' miembros', 105, 55, {align:'center'});

  const rows = lista.map(s => [
    s.miembro.nombre,
    MINS[s.miembro.ministerio]||'-',
    s.presentes+'',
    s.ausentes+'',
    s.total+'',
    s.pct.toFixed(0)+'%',
    ETIQ[s.categoria]||'-',
    s.ultimaFecha ? fmtF(s.ultimaFecha) : 'Sin registro'
  ]);

  doc.autoTable({
    startY: 60,
    head: [['Nombre','Ministerio','Presentes','Ausentes','Total','%','Categoría','Última visita']],
    body: rows,
    theme: 'grid',
    headStyles: {fillColor:[212,175,55], textColor:[0,0,0], fontStyle:'bold'},
    alternateRowStyles: {fillColor:[245,245,245]},
    styles: {fontSize:8},
    didParseCell: (d) => {
      if(d.section==='body' && d.column.index===6){
        const v = d.cell.raw;
        if(v==='Siempre asiste') d.cell.styles.textColor = [39,174,96];
        else if(v==='Frecuente')  d.cell.styles.textColor = [41,128,185];
        else if(v==='Ocasional')  d.cell.styles.textColor = [243,156,18];
        else if(v==='Casi nunca'||v==='No asiste') d.cell.styles.textColor = [231,76,60];
      }
    }
  });

  doc.save('Reporte_Asistencia_'+_repFiltro+'_'+new Date().toISOString().split('T')[0]+'.pdf');
  logAudit('EXPORT','PDF Reporte Asistencia: '+_repFiltro+' ('+lista.length+' registros)');
  toast('PDF exportado — '+lista.length+' registros');
}

function exportarReporteActualExcel(){
  if(!puedeExportar('reportes')){ toast('Sin permiso de exportar','error'); return; }
  if(!_repData.length){ toast('Genera un reporte primero','error'); return; }

  const lista = _repFiltro === 'todos' ? [..._repData]
    : _repFiltro === 'seguimiento'
        ? _repData.filter(s => ['ocasional','casinunca','noasiste'].includes(s.categoria))
        : _repData.filter(s => s.categoria === _repFiltro);

  const ETIQ = {siempre:'Siempre asiste', frecuente:'Frecuente', ocasional:'Ocasional', casinunca:'Casi nunca', noasiste:'No asiste'};
  const BOM = '\uFEFF';
  let csv = BOM + 'Nombre,Ministerio,Estado,Tel,Presentes,Ausentes,Justificados,Total Sesiones,Porcentaje,Categoría,Última Visita,Días Sin Venir\n';
  lista.forEach(s => {
    csv += [
      '"'+s.miembro.nombre+'"',
      '"'+(MINS[s.miembro.ministerio]||'')+'"',
      '"'+(s.miembro.estado||'')+'"',
      '"'+(s.miembro.telefono||'')+'"',
      s.presentes, s.ausentes, s.justificados, s.total,
      s.pct.toFixed(1)+'%',
      '"'+(ETIQ[s.categoria]||'')+'"',
      '"'+(s.ultimaFecha?fmtF(s.ultimaFecha):'Sin registro')+'"',
      s.diasSinVenir < 999 ? s.diasSinVenir : 'Sin registro'
    ].join(',') + '\n';
  });
  dl(csv, 'Reporte_'+_repFiltro+'_'+new Date().toISOString().split('T')[0]+'.csv', 'text/csv');
  logAudit('EXPORT','Excel Reporte: '+_repFiltro+' ('+lista.length+' registros)');
  toast('Excel exportado — '+lista.length+' registros');
}

function exportRepCSV(){ exportarReporteActualExcel(); }

// ===== PUBLICIDAD =====
const PLTS_DEF=[{id:'domingo-culto',n:'Domingo de Culto',c:['#cb2d3e','#ef473a']},{id:'discipulado',n:'Discipulado',c:['#0f0f0f','#2c2c2c']},{id:'bible-study',n:'Bible Study',c:['#0f0f0f','#d4af37']},{id:'adoracion',n:'Culto de Adoración',c:['#1e3c72','#667eea']},{id:'evento-dorado',n:'Evento Especial',c:['#d4af37','#f4d03f']},{id:'jovenes',n:'Jóvenes',c:['#f12711','#f5af19']}];
function initPub(){document.getElementById('totAnu').textContent=anuncios.length;const c=document.getElementById('pltContainer');c.innerHTML=PLTS_DEF.map(p=>`<div class="pltc" onclick="selPltAbrir('${p.id}')"><div class="pltpv" style="background:linear-gradient(135deg,${p.c[0]},${p.c[1]})">${p.n}</div><div class="plti"><div class="pltn">${p.n}</div></div></div>`).join('')}
function selPltAbrir(id){document.getElementById('pltBase').value=id;openM('mAnuncio');setTimeout(()=>{cargarPlt();updPrev()},200)}
function initEditor(){const dc=document.getElementById('diasCont');dc.innerHTML=DIAS.map(d=>`<button class="dsb${d.id===diaPub?' activo':''}" onclick="selDia('${d.id}',this)">${d.n}</button>`).join('');const cc=document.getElementById('colorCont');cc.innerHTML=COLORES.map((c,i)=>`<div class="cls${JSON.stringify(colorPub)===JSON.stringify(c)?' activo':''}" style="background:linear-gradient(135deg,${c[0]},${c[1]})" onclick="selCol(${i},this)"></div>`).join('');updPrev()}
function selDia(d,btn){diaPub=d;document.querySelectorAll('.dsb').forEach(b=>b.classList.remove('activo'));btn.classList.add('activo')}
function selCol(i,el){colorPub=COLORES[i];document.querySelectorAll('.cls').forEach(s=>s.classList.remove('activo'));el.classList.add('activo');updPrev()}
function colPers2(){const c=document.getElementById('colPers').value;colorPub=[c,c];updPrev()}
function cargarPlt(){const v=document.getElementById('pltBase').value;const p=PLTS_DEF.find(x=>x.id===v);if(p){colorPub=p.c;document.querySelectorAll('.cls').forEach(s=>s.classList.remove('activo'));updPrev()}}
function cargarImgFondo(e){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{imgFondoD=ev.target.result;updPrev()};r.readAsDataURL(f)}
function cargarLogo(e){const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>{logoD=ev.target.result;updPrev()};r.readAsDataURL(f)}
function updPrev(){const ca=document.getElementById('pvCanvas');if(!ca)return;const ctx=ca.getContext('2d');const w=580,h=435;ca.width=w;ca.height=h;const draw=()=>{ctx.fillStyle='rgba(0,0,0,0.28)';ctx.fillRect(0,0,w,h);ctx.strokeStyle='#d4af37';ctx.lineWidth=7;ctx.strokeRect(3,3,w-6,h-6);if(logoD){const li=new Image();li.onload=()=>{ctx.save();ctx.beginPath();ctx.arc(w/2,55,32,0,Math.PI*2);ctx.clip();ctx.drawImage(li,w/2-32,23,64,64);ctx.restore();drawTxt(ctx,w,h,105)};li.src=logoD}else drawTxt(ctx,w,h,35)};if(imgFondoD){const bi=new Image();bi.onload=()=>{ctx.drawImage(bi,0,0,w,h);draw()};bi.src=imgFondoD}else{const g=ctx.createLinearGradient(0,0,w,h);g.addColorStop(0,colorPub[0]||'#1e3c72');g.addColorStop(1,colorPub[1]||'#2a5298');ctx.fillStyle=g;ctx.fillRect(0,0,w,h);draw()}}
function drawTxt(ctx,w,h,yS){const al=document.getElementById('anAlin').value||'center';const xp=al==='center'?w/2:al==='left'?38:w-38;ctx.textAlign=al;ctx.font='bold 15px Georgia';ctx.fillStyle='#d4af37';ctx.fillText(config.nombreIglesia||'Centro Cristiano Sublime Gracia',xp,yS);const ti=document.getElementById('anTit').value||'Título del Evento';const fn=document.getElementById('anFuente').value||'Georgia';ctx.font='bold 40px '+fn;ctx.fillStyle=document.getElementById('anColT').value||'#fff';ctx.shadowColor='rgba(0,0,0,0.75)';ctx.shadowBlur=11;ctx.fillText(ti,xp,yS+55);ctx.shadowBlur=0;const su=document.getElementById('anSub').value;if(su){ctx.font='bold 22px '+fn;ctx.fillStyle=document.getElementById('anColX').value||'#fff';ctx.fillText(su,xp,yS+90)}ctx.font='bold 18px Georgia';ctx.fillStyle='#d4af37';ctx.fillText(diaPub.toUpperCase(),xp,yS+135);const fe=document.getElementById('anFecha').value,ho=document.getElementById('anHora').value;if(fe||ho){ctx.font='16px Georgia';ctx.fillStyle='#fff';ctx.fillText((fe?fmtF(fe):'')+' '+(ho||''),xp,yS+162)}const hrs=document.getElementById('anHors').value;if(hrs){ctx.font='bold 14px Georgia';ctx.fillStyle='#d4af37';hrs.split(',').forEach((hs,i)=>ctx.fillText(hs.trim(),xp,yS+192+i*20))}const lu=document.getElementById('anLugar').value;if(lu){ctx.font='14px Georgia';ctx.fillStyle='#ccc';ctx.fillText('📍 '+lu,xp,yS+255)}const ve=document.getElementById('anVers').value,re=document.getElementById('anRef').value;if(ve){ctx.font='italic 12px Georgia';ctx.fillStyle='rgba(255,255,255,0.72)';ctx.fillText('"'+ve+'"',xp,h-52);if(re){ctx.font='bold 10px Georgia';ctx.fillStyle='#d4af37';ctx.fillText('— '+re,xp,h-36)}}const co=document.getElementById('anCont').value;if(co){ctx.font='11px Georgia';ctx.fillStyle='rgba(255,255,255,0.55)';ctx.fillText(co,xp,h-16)}}
function expJPG(){const ca=document.getElementById('pvCanvas');if(!ca)return;const l=document.createElement('a');l.download='anuncio_'+Date.now()+'.jpg';l.href=ca.toDataURL('image/jpeg',.9);l.click();toast('JPG exportado')}
function expPNG(){const ca=document.getElementById('pvCanvas');if(!ca)return;const l=document.createElement('a');l.download='anuncio_'+Date.now()+'.png';l.href=ca.toDataURL('image/png');l.click();toast('PNG exportado')}
async function guardarAnu(){const t=document.getElementById('anTit').value.trim();if(!t){toast('Ingrese un título','error');return}const ca=document.getElementById('pvCanvas');const a={id:'anu_'+Date.now(),titulo:t,subtitulo:document.getElementById('anSub').value,fecha:document.getElementById('anFecha').value,hora:document.getElementById('anHora').value,lugar:document.getElementById('anLugar').value,versiculo:document.getElementById('anVers').value,referencia:document.getElementById('anRef').value,contacto:document.getElementById('anCont').value,horarios:document.getElementById('anHors').value,dia:diaPub,colores:colorPub,preview:ca.toDataURL('image/jpeg',.55),creadoPor:usrActual.nombre,fc:new Date().toISOString()};await dbP('anuncios',a);anuncios.push(a);closeM('mAnuncio');initPub();toast('Anuncio guardado')}
function renderAnuG(){const c=document.getElementById('listaAnuG');if(!anuncios.length){c.innerHTML='<div class="empty"><div class="empty-ico">📢</div><div class="empty-txt">No hay anuncios guardados</div></div>';return}c.innerHTML=anuncios.slice().reverse().map((a,i)=>{const ri=anuncios.length-1-i;return`<div style="display:flex;gap:13px;align-items:center;padding:11px;border-bottom:1px solid rgba(255,255,255,.04)"><img src="${a.preview||''}" style="width:75px;height:56px;object-fit:cover;border-radius:7px;border:1px solid rgba(212,175,55,.18)"><div style="flex:1"><div style="font-weight:700;color:#fff;font-size:13px">${a.titulo}</div><div style="font-size:11px;color:#888">${fmtF(a.fecha)} · ${a.creadoPor||''}</div></div><div style="display:flex;gap:5px"><button class="btn btn-e btn-xs" onclick="dlAnu(${ri})">📷</button><button class="btn btn-d btn-xs" onclick="delAnu(${ri})">🗑️</button></div></div>`}).join('')}
function dlAnu(i){const a=anuncios[i];if(!a.preview)return;const l=document.createElement('a');l.href=a.preview;l.download=a.titulo+'.jpg';l.click()}
async function delAnu(i){if(!confirm('¿Eliminar?'))return;await dbD('anuncios',anuncios[i].id);anuncios.splice(i,1);renderAnuG();initPub();toast('Anuncio eliminado')}

// ===== COMUNICACIÓN =====
function envWA(){const m=document.getElementById('comMsg').value;if(!m.trim()){toast('Escriba un mensaje','error');return}window.open('https://wa.me/?text='+encodeURIComponent(m),'_blank')}
function envEmail(){const t=document.getElementById('comTit').value,m=document.getElementById('comMsg').value;if(!m.trim()){toast('Escriba un mensaje','error');return}window.open('mailto:?subject='+encodeURIComponent(t)+'&body='+encodeURIComponent(m),'_blank')}
function limpCom(){['comTit','comMsg'].forEach(id=>document.getElementById(id).value='');document.getElementById('comTipo').value='todos'}
function pltMsg(t){const msgs={bienvenida:{tit:'¡Bienvenido a nuestra familia!',msg:'¡Querido hermano/a! Es un honor tenerte como parte de nuestra familia en el Centro Cristiano Sublime Gracia de Dios. ¡Que Dios te bendiga en este nuevo inicio! 🙏✝️'},culto:{tit:'Recordatorio Culto Dominical',msg:'🔔 Este domingo te esperamos en el culto dominical. ¡Ven y adora con nosotros! El Señor tiene algo especial para ti. ✝️ Centro Cristiano Sublime Gracia'},cumple:{tit:'¡Feliz Cumpleaños!',msg:'🎂 ¡Que este día esté lleno de las bendiciones de Dios! Te deseamos un feliz cumpleaños. ¡Con amor, tu familia en Cristo! ✝️'},oracion:{tit:'Cadena de Oración',msg:'🙏 Hermanos, los invitamos a unirse en oración. "No se preocupen por nada; en cambio, oren por todo." – Filipenses 4:6 ✝️'}};const d=msgs[t];if(d){document.getElementById('comTit').value=d.tit;document.getElementById('comMsg').value=d.msg}}

// ===== ADMINISTRACIÓN =====
/* reemplazado por sistema de permisos granulares */
/* reemplazado por sistema de permisos granulares */
/* reemplazado por sistema de permisos granulares */
/* reemplazado por sistema de permisos granulares */
/* reemplazado por sistema de permisos granulares */
function tabAdm(t,el){['usuarios','backup','config'].forEach(s=>{document.getElementById('adm'+s.charAt(0).toUpperCase()+s.slice(1)).style.display=s===t?'block':'none'});document.querySelectorAll('.tabs .tab').forEach(x=>x.classList.remove('activo'));el.classList.add('activo');if(t==='config'){cargarPoliticaPw();previewPolicy();}}
async function guardarCfg(){const c={clave:'general',nombreIglesia:document.getElementById('cfgNom').value,tel:document.getElementById('cfgTel').value,email:document.getElementById('cfgEmail').value,dir:document.getElementById('cfgDir').value,pastor:document.getElementById('cfgPas').value,horario:document.getElementById('cfgHor').value};await dbP('configuracion',c);config=c;logAudit('CONFIG','Configuración del sistema actualizada');toast('Configuración guardada')}

// ===== BACKUP =====
async function exportDB(){
  const d={v:'2.0',fecha:new Date().toISOString()};
  for(const s of['usuarios','miembros','finanzas','ninos','anuncios','eventos','visitas','celulas','oraciones','prestamos','asistencia','configuracion'])d[s]=await dbA(s);
  dl(JSON.stringify(d,null,2),'backup_sublimegracia_'+new Date().toISOString().split('T')[0]+'.json','application/json');
  logAudit('EXPORT','Exportar base de datos completa');toast('Copia exportada correctamente');
}
function importDB(){document.getElementById('impFile').click()}
async function procImport(e){
  const f=e.target.files[0];if(!f)return;
  if(!confirm('⚠️ Esto reemplazará TODOS los datos. ¿Continuar?')){e.target.value='';return}
  const r=new FileReader();
  r.onload=async ev=>{
    try{
      const d=JSON.parse(ev.target.result);
      _db={};
      for(const s of['usuarios','miembros','finanzas','ninos','anuncios','eventos','visitas','celulas','oraciones','prestamos','asistencia','configuracion']){
        if(d[s]) _db[s]=d[s];
      }
      await _dbSave();
      toast('Importado correctamente. Recargando...');
      setTimeout(()=>location.reload(),1500);
    }catch(err){toast('Error al importar: '+err.message,'error')}
  };
  r.readAsText(f);e.target.value='';
}

async function abrirCarpetaBD(){
  toast('Datos guardados en Firebase Cloud','info');
}

async function cargarRutaBD(){
  // Modo nube — Firebase
  const el = document.getElementById('bdRutaTexto');
  if(el) el.textContent = 'Firebase Cloud - Empresa: ' + (window._empresaId||'N/A');
  const nom = document.getElementById('bdEstadoNombre');
  if(nom) nom.textContent = '☁️ Firebase Cloud — Base de datos activa';
  const ico = document.getElementById('bdEstadoIcono');
  if(ico) ico.textContent = '☁️';
  const sync = document.getElementById('bdSyncEstado');
  if(sync){ sync.textContent = '✅ Sincronizado en tiempo real con Firebase'; sync.style.color='#27ae60'; }
  return;
  // DISABLED: try{
    const r = await fetch('/api/DISABLED');
    const d = await r.json();

    // Actualizar textos de estado
    const el = document.getElementById('bdRutaTexto');
    if(el) el.textContent = d.file;
    document.getElementById('dbRuta') && (document.getElementById('dbRuta').textContent = d.file);

    // Detectar tipo de servicio por la ruta
    const ruta = (d.dir || '').toLowerCase();
    let icono = '💾', nombre = 'Local (Documentos)';
    if(ruta.includes('google drive') || ruta.includes('my drive') || ruta.includes('mi unidad')){
      icono = '🟢'; nombre = 'Google Drive';
    } else if(ruta.includes('onedrive')){ icono = '🔵'; nombre = 'OneDrive'; }
    else if(ruta.includes('mega'))       { icono = '🔴'; nombre = 'MEGA'; }
    else if(ruta.includes('dropbox'))    { icono = '🟦'; nombre = 'Dropbox'; }
    else if(ruta.includes('desktop') || ruta.includes('escritorio')){ icono = '🖥️'; nombre = 'Escritorio'; }

    const nomEl = document.getElementById('bdEstadoNombre');
    const icoEl = document.getElementById('bdEstadoIcono');
    if(nomEl) nomEl.textContent = nombre + ' — Base de datos activa';
    if(icoEl) icoEl.textContent = icono;

    // Precargar input con ruta actual
    const inp = document.getElementById('nuevaRutaBD');
    if(inp && !inp.value) inp.value = d.dir;

    // Renderizar tarjetas de nube detectadas
    if(d.nube && d.nube.length > 0) renderNubeDetectada(d.nube, d.dir);
    else {
      const nc = document.getElementById('nubeDetectada');
      if(nc) nc.innerHTML = '<div style="color:#555;font-size:11px;padding:8px">No se detectaron servicios de nube instalados en esta PC.<br>Instala Google Drive, OneDrive, MEGA o Dropbox y reinicia el sistema.</div>';
    }

    // Verificar estado de sincronización
    verificarSync();
  } catch(e){ console.error('Error cargando ruta:', e); }
}

function renderNubeDetectada(nubes, rutaActual){
  const c = document.getElementById('nubeDetectada');
  if(!c) return;
  c.innerHTML = nubes.map(n => {
    const esActual = n.ruta === rutaActual;
    return `<div style="background:${esActual?'rgba(212,175,55,.1)':'rgba(255,255,255,.04)'};border:${esActual?'2px solid rgba(212,175,55,.5)':'1px solid rgba(255,255,255,.08)'};border-radius:9px;padding:11px;cursor:pointer;transition:all .2s" 
      onclick="seleccionarRutaNube('${n.ruta.replace(/\\/g,'\\\\')}')" 
      onmouseover="this.style.borderColor='rgba(212,175,55,.3)'"
      onmouseout="this.style.borderColor='${esActual?'rgba(212,175,55,.5)':'rgba(255,255,255,.08)'}'">
      <div style="font-size:18px;margin-bottom:4px">${n.icono}</div>
      <div style="font-weight:700;color:${esActual?'#d4af37':'#fff'};font-size:12px">${n.nombre} ${esActual?'✓ (actual)':''}</div>
      <div style="font-size:9px;color:#666;margin-top:3px;font-family:monospace;word-break:break-all">${n.ruta}</div>
    </div>`;
  }).join('');
}

function seleccionarRutaNube(ruta){
  const inp = document.getElementById('nuevaRutaBD');
  if(inp){ inp.value = ruta; inp.focus(); }
  toast('Ruta seleccionada. Presiona "Aplicar nueva ruta" para confirmar.', 'info');
}

async function verificarSync(){
  // En modo nube, siempre sincronizado
  const el = document.getElementById('bdSyncEstado');
  if(el){ el.textContent = '✅ Firebase Cloud — sincronización automática'; el.style.color='#27ae60'; }
  return;
  // DISABLED: try{
    const r = await fetch('/api/DISABLED');
    const d = await r.json();
    const el = document.getElementById('bdSyncEstado');
    if(!el) return;
    if(!d.ok){ el.textContent = '⚠️ Error al verificar archivo'; el.style.color='#e74c3c'; return; }
    if(d.status === 'vacio'){ el.textContent = '🆕 Base de datos nueva (sin datos aún)'; el.style.color='#f39c12'; return; }
    const hace = d.haceSegundos;
    const tam  = (d.tamanio/1024).toFixed(1)+'KB';
    if(hace < 60)       { el.textContent = '✅ Sincronizado hace '+hace+' seg · '+tam; el.style.color='#27ae60'; }
    else if(hace < 3600){ el.textContent = '🔄 Última actualización hace '+Math.floor(hace/60)+' min · '+tam; el.style.color='#2980b9'; }
    else                { el.textContent = '⚠️ Sin cambios desde hace '+Math.floor(hace/3600)+' horas · '+tam; el.style.color='#f39c12'; }
  } catch(e){}
}

async function cambiarRutaBD(){
  toast('En modo nube los datos se guardan automáticamente en Firebase','info');
}

function respLocal(){const d={miembros,finanzas,ninos,eventos,visitas,celulas,oraciones,prestamos};localStorage.setItem('backup_'+new Date().toISOString().split('T')[0],JSON.stringify(d));toast('Respaldo local guardado')}
async function limpiarTodo(){if(!confirm('⚠️ PELIGRO: ¿Eliminar TODOS los datos?')||!confirm('Segunda confirmación: ¿Seguro?'))return;for(const s of['miembros','finanzas','ninos','anuncios','eventos','visitas','celulas','oraciones','prestamos','asistencia']){const all=await dbA(s);for(const it of all)await dbD(s,it.id||it.fecha).catch(()=>{})}toast('Datos eliminados');setTimeout(()=>location.reload(),1500)}

// ===== UTILS =====
function fmtF(f){if(!f)return'-';const p=f.substring(0,10).split('-');return p[2]+'/'+p[1]+'/'+p[0]}
function dl(c,n,t){const b=new Blob([c],{type:t});const l=document.createElement('a');l.href=URL.createObjectURL(b);l.download=n;l.click()}

// ================================================================
// SEGMENTACIÓN DE ROLES
// ================================================================
const PERMISOS = {
  administrador: ['dashboard','calendario','membresia','visitas','celulas','ninos','oracion','asistencia','finanzas','prestamos','reportes','publicidad','comunicacion','auditoria','admin'],
  pastor:        ['dashboard','calendario','membresia','visitas','celulas','ninos','oracion','asistencia','finanzas','prestamos','reportes','publicidad','comunicacion'],
  tesorero:      ['dashboard','finanzas','prestamos','reportes','membresia'],
  secretario:    ['dashboard','calendario','membresia','visitas','asistencia','comunicacion','reportes'],
  lider:         ['dashboard','calendario','celulas','asistencia','oracion','comunicacion'],
  voluntario:    ['dashboard','calendario','oracion']
};

function aplicarRol(rol){
  const permitidos = PERMISOS[rol] || PERMISOS['voluntario'];
  // Ocultar todos los nav items primero
  document.querySelectorAll('.ni[id^="nav-"]').forEach(el=>{
    const modulo = el.id.replace('nav-','');
    el.style.display = permitidos.includes(modulo) ? '' : 'none';
  });
}

function puedeAcceder(modulo){
  if(!usrActual) return false;
  const permitidos = PERMISOS[usrActual.rol] || [];
  return permitidos.includes(modulo);
}

// ================================================================
// AUDITORÍA / LOG DEL SISTEMA
// ================================================================
let auditLog = [];

async function cargarAudit(){
  auditLog = (await dbA('auditoria')) || [];
}

async function logAudit(accion, detalle){
  if(!usrActual) return;
  const entrada = {
    id: 'log_'+Date.now()+'_'+Math.random().toString(36).substr(2,5),
    fecha: new Date().toISOString(),
    usuario: usrActual.nombre,
    usuarioId: usrActual.id,
    rol: usrActual.rol,
    accion,
    detalle: detalle || ''
  };
  auditLog.push(entrada);
  await dbP('auditoria', entrada);
}

async function logAuditFail(usuario, detalle){
  const entrada = {
    id: 'log_'+Date.now()+'_'+Math.random().toString(36).substr(2,5),
    fecha: new Date().toISOString(),
    usuario: usuario || 'desconocido',
    usuarioId: null,
    rol: '-',
    accion: 'FAIL_LOGIN',
    detalle: detalle || 'Contraseña incorrecta'
  };
  auditLog.push(entrada);
  await dbP('auditoria', entrada);
}

function renderAudit(){
  const filtUser = document.getElementById('audFiltroUser')?.value || '';
  const filtAcc  = document.getElementById('audFiltroAcc')?.value  || '';
  const tb = document.getElementById('tbAudit');
  if(!tb) return;

  let logs = [...auditLog].reverse();
  if(filtUser) logs = logs.filter(l => l.usuario === filtUser);
  if(filtAcc)  logs = logs.filter(l => l.accion  === filtAcc);

  const COLOR = {LOGIN:'#27ae60',LOGOUT:'#e74c3c',CREATE:'#2980b9',UPDATE:'#f39c12',DELETE:'#e74c3c',EXPORT:'#8e44ad',IMPORT:'#16a085',CONFIG:'#d4af37',FAIL_LOGIN:'#e74c3c',DEFAULT:'#888'};
  tb.innerHTML = logs.slice(0,200).map(l=>{
    const c = COLOR[l.accion] || COLOR.DEFAULT;
    const fecha = new Date(l.fecha).toLocaleString('es-ES');
    return `<tr>
      <td style="color:#aaa;font-size:11px;white-space:nowrap">${fecha}</td>
      <td style="font-weight:700;color:#fff">${l.usuario}</td>
      <td><span class="badge bvol">${l.rol}</span></td>
      <td><span style="color:${c};font-weight:700;font-size:10px">${l.accion}</span></td>
      <td style="color:#aaa;font-size:11px">${l.detalle}</td>
    </tr>`;
  }).join('') || '<tr><td colspan="5" style="text-align:center;color:#555;padding:20px">No hay registros</td></tr>';

  // Poblar filtro de usuarios
  const sel = document.getElementById('audFiltroUser');
  if(sel && sel.options.length <= 1){
    const users = [...new Set(auditLog.map(l=>l.usuario))];
    users.forEach(u=>{ const o=document.createElement('option'); o.value=u; o.textContent=u; sel.appendChild(o); });
  }
}

async function limpiarAudit(){
  if(!confirm('¿Eliminar todo el registro de auditoría?')) return;
  const all = await dbA('auditoria');
  for(const e of all) await dbD('auditoria', e.id);
  auditLog = [];
  renderAudit();
  toast('Registro de auditoría limpiado');
}

// ================================================================
// POLÍTICA DE CONTRASEÑA CONFIGURABLE
// ================================================================

// Política activa — se carga desde BD al iniciar
let _pwPolicy = {
  minLen:      8,
  maxLen:      32,
  reqUpper:    true,
  reqLower:    true,
  reqNum:      true,
  reqSym:      false,
  noSpaces:    true,
  noRepeat:    false,
  maxIntentos: 5,
  minBloqueo:  5
};

async function cargarPoliticaPw(){
  try{
    const p = await dbG('configuracion','pwpolicy');
    if(p) _pwPolicy = {..._pwPolicy,...p};
  }catch(e){}
  // Aplicar valores a los controles
  const set = (id,val) => { const el=document.getElementById(id); if(el) el.value=val; };
  const setc = (id,val) => { const el=document.getElementById(id); if(el) el.checked=val; };
  const setn = (id,val) => { const el=document.getElementById(id); if(el) el.textContent=val; };
  set('pwMinLen',    _pwPolicy.minLen);      setn('pwMinLenVal',    _pwPolicy.minLen);
  set('pwMaxLen',    _pwPolicy.maxLen);      setn('pwMaxLenVal',    _pwPolicy.maxLen);
  setc('pwReqUpper', _pwPolicy.reqUpper);
  setc('pwReqLower', _pwPolicy.reqLower);
  setc('pwReqNum',   _pwPolicy.reqNum);
  setc('pwReqSym',   _pwPolicy.reqSym);
  setc('pwNoSpaces', _pwPolicy.noSpaces);
  setc('pwNoRepeat', _pwPolicy.noRepeat);
  set('pwMaxIntentos', _pwPolicy.maxIntentos); setn('pwMaxIntentosVal', _pwPolicy.maxIntentos);
  set('pwMinBloqueo',  _pwPolicy.minBloqueo);  setn('pwMinBloqueoVal',  _pwPolicy.minBloqueo);
  previewPolicy();
}

async function guardarPoliticaPw(){
  _pwPolicy = {
    clave:       'pwpolicy',
    minLen:      parseInt(document.getElementById('pwMinLen').value),
    maxLen:      parseInt(document.getElementById('pwMaxLen').value),
    reqUpper:    document.getElementById('pwReqUpper').checked,
    reqLower:    document.getElementById('pwReqLower').checked,
    reqNum:      document.getElementById('pwReqNum').checked,
    reqSym:      document.getElementById('pwReqSym').checked,
    noSpaces:    document.getElementById('pwNoSpaces').checked,
    noRepeat:    document.getElementById('pwNoRepeat').checked,
    maxIntentos: parseInt(document.getElementById('pwMaxIntentos').value),
    minBloqueo:  parseInt(document.getElementById('pwMinBloqueo').value)
  };
  await dbP('configuracion', _pwPolicy);
  logAudit('CONFIG','Política de contraseñas actualizada');
  toast('Política de contraseñas guardada');
  previewPolicy();
}

function previewPolicy(){
  const pol = {
    minLen:   parseInt(document.getElementById('pwMinLen')?.value || _pwPolicy.minLen),
    maxLen:   parseInt(document.getElementById('pwMaxLen')?.value || _pwPolicy.maxLen),
    reqUpper: document.getElementById('pwReqUpper')?.checked ?? _pwPolicy.reqUpper,
    reqLower: document.getElementById('pwReqLower')?.checked ?? _pwPolicy.reqLower,
    reqNum:   document.getElementById('pwReqNum')?.checked   ?? _pwPolicy.reqNum,
    reqSym:   document.getElementById('pwReqSym')?.checked   ?? _pwPolicy.reqSym,
    noSpaces: document.getElementById('pwNoSpaces')?.checked ?? _pwPolicy.noSpaces,
    noRepeat: document.getElementById('pwNoRepeat')?.checked ?? _pwPolicy.noRepeat,
  };
  const reqs = [];
  reqs.push('✅ Entre '+pol.minLen+' y '+pol.maxLen+' caracteres');
  if(pol.reqUpper) reqs.push('✅ Al menos una mayúscula (A-Z)');
  if(pol.reqLower) reqs.push('✅ Al menos una minúscula (a-z)');
  if(pol.reqNum)   reqs.push('✅ Al menos un número (0-9)');
  if(pol.reqSym)   reqs.push('✅ Al menos un símbolo (!@#$%...)');
  if(pol.noSpaces) reqs.push('🚫 Sin espacios');
  if(pol.noRepeat) reqs.push('🚫 Sin 3 caracteres iguales consecutivos');
  const el = document.getElementById('pwPolicyList');
  if(el) el.innerHTML = reqs.join('<br>');
}

function validarPassword(pw){
  const p = _pwPolicy;
  const errores = [];
  if(pw.length < p.minLen)    errores.push('Mínimo '+p.minLen+' caracteres (tienes '+pw.length+')');
  if(pw.length > p.maxLen)    errores.push('Máximo '+p.maxLen+' caracteres');
  if(p.reqUpper && !/[A-Z]/.test(pw))        errores.push('Al menos una letra mayúscula');
  if(p.reqLower && !/[a-z]/.test(pw))        errores.push('Al menos una letra minúscula');
  if(p.reqNum   && !/[0-9]/.test(pw))        errores.push('Al menos un número');
  if(p.reqSym   && !/[^A-Za-z0-9]/.test(pw)) errores.push('Al menos un símbolo (!@#$%...)');
  if(p.noSpaces && /\s/.test(pw))            errores.push('No se permiten espacios');
  if(p.noRepeat && /(.)\1\1/.test(pw))      errores.push('No repitas el mismo carácter 3 veces seguidas');
  return errores;
}

function mostrarIndicadorPw(inputId, indicadorId){
  const pw  = document.getElementById(inputId)?.value || '';
  const ind = document.getElementById(indicadorId);
  if(!ind || !pw) return;
  const errores = validarPassword(pw);
  const total   = [
    _pwPolicy.reqUpper, _pwPolicy.reqLower, _pwPolicy.reqNum,
    _pwPolicy.reqSym, _pwPolicy.noSpaces, true, true
  ].filter(Boolean).length;
  const cumple  = total - errores.length;
  const fuerza  = Math.min(5, Math.round(cumple / total * 5));
  const colores = ['#e74c3c','#e74c3c','#f39c12','#f39c12','#27ae60','#27ae60'];
  const labels  = ['Muy débil','Débil','Regular','Aceptable','Fuerte','Muy fuerte'];
  ind.innerHTML = `
    <div style="display:flex;gap:3px;margin-top:5px">
      ${[1,2,3,4,5].map(i=>`<div style="flex:1;height:4px;border-radius:2px;background:${i<=fuerza?colores[fuerza]:'#333'}"></div>`).join('')}
    </div>
    <div style="font-size:10px;color:${colores[fuerza]};margin-top:3px">${labels[fuerza]}${errores.length?' — '+errores[0]:' ✓ Cumple todos los requisitos'}</div>`;
}

// ================================================================
// GENERACIÓN DE REPORTES EN PDF
// ================================================================
function getPDFBase(){
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF();
  const cfg = config || {};
  // Encabezado
  doc.setFillColor(20,20,20);
  doc.rect(0,0,210,32,'F');
  doc.setTextColor(212,175,55);
  doc.setFontSize(16);
  doc.setFont('helvetica','bold');
  doc.text(cfg.nombreIglesia||'Centro Cristiano Sublime Gracia', 105, 13, {align:'center'});
  doc.setFontSize(9);
  doc.setTextColor(150,150,150);
  doc.text((cfg.dir||'')+'  '+( cfg.tel||''), 105, 20, {align:'center'});
  doc.setDrawColor(212,175,55);
  doc.setLineWidth(0.5);
  doc.line(10,32,200,32);
  doc.setTextColor(80,80,80);
  doc.setFontSize(8);
  doc.text('Generado: '+new Date().toLocaleString('es-ES')+' | Usuario: '+(usrActual?.nombre||''), 10, 38);
  return doc;
}

function exportPDF_Miembros(){
  if(!puedeAcceder('membresia')){ toast('Sin permiso','error'); return; }
  const doc = getPDFBase();
  doc.setFontSize(14); doc.setTextColor(212,175,55); doc.setFont('helvetica','bold');
  doc.text('Reporte de Miembros', 105, 48, {align:'center'});
  const rows = miembros.map(m=>[m.nombre, m.telefono||'-', m.estadoCivil||'-', m.ministerio||'-', m.estado==='activo'?'Activo':'Inactivo']);
  doc.autoTable({ startY:55, head:[['Nombre','Teléfono','Est. Civil','Ministerio','Estado']], body:rows, theme:'grid', headStyles:{fillColor:[212,175,55],textColor:[0,0,0],fontStyle:'bold'}, alternateRowStyles:{fillColor:[245,245,245]}, styles:{fontSize:9} });
  doc.save('Reporte_Miembros_'+new Date().toISOString().split('T')[0]+'.pdf');
  logAudit('EXPORT','PDF Miembros ('+miembros.length+' registros)');
  toast('PDF de miembros generado');
}

function exportPDF_Finanzas(){
  if(!puedeAcceder('finanzas')){ toast('Sin permiso','error'); return; }
  const doc = getPDFBase();
  doc.setFontSize(14); doc.setTextColor(212,175,55); doc.setFont('helvetica','bold');
  doc.text('Reporte Financiero', 105, 48, {align:'center'});
  // Resumen
  const ingresos = finanzas.filter(f=>f.tipo!=='gasto').reduce((a,f)=>a+f.monto,0);
  const gastos   = finanzas.filter(f=>f.tipo==='gasto').reduce((a,f)=>a+f.monto,0);
  doc.setFontSize(11); doc.setTextColor(40,40,40);
  doc.text('Ingresos totales: $'+ingresos.toFixed(2), 15, 56);
  doc.text('Gastos totales:   $'+gastos.toFixed(2),   15, 63);
  doc.text('Balance:          $'+(ingresos-gastos).toFixed(2), 15, 70);
  const rows = finanzas.slice(-100).map(f=>[f.fecha, f.tipo, f.miembroNombre||'-', '$'+f.monto.toFixed(2), f.metodo||'-', f.descripcion||'-']);
  doc.autoTable({ startY:77, head:[['Fecha','Tipo','Miembro','Monto','Método','Descripción']], body:rows, theme:'grid', headStyles:{fillColor:[212,175,55],textColor:[0,0,0],fontStyle:'bold'}, alternateRowStyles:{fillColor:[245,245,245]}, styles:{fontSize:8} });
  doc.save('Reporte_Finanzas_'+new Date().toISOString().split('T')[0]+'.pdf');
  logAudit('EXPORT','PDF Finanzas');
  toast('PDF financiero generado');
}

function exportPDF_Asistencia(){
  if(!puedeAcceder('asistencia')){ toast('Sin permiso','error'); return; }
  const doc = getPDFBase();
  doc.setFontSize(14); doc.setTextColor(212,175,55); doc.setFont('helvetica','bold');
  doc.text('Reporte de Asistencia', 105, 48, {align:'center'});
  const fechas = Object.keys(asistData).sort().slice(-20);
  const rows = miembros.map(m=>{
    const fila = [m.nombre];
    fechas.forEach(f=>{ const est=asistData[f]?.[m.id]||'-'; fila.push(est==='presente'?'P':est==='ausente'?'A':est==='justificado'?'J':'-'); });
    return fila;
  });
  doc.autoTable({ startY:55, head:[['Miembro',...fechas.map(f=>f.slice(5))]], body:rows, theme:'grid', headStyles:{fillColor:[212,175,55],textColor:[0,0,0],fontStyle:'bold'}, styles:{fontSize:7} });
  doc.save('Reporte_Asistencia_'+new Date().toISOString().split('T')[0]+'.pdf');
  logAudit('EXPORT','PDF Asistencia');
  toast('PDF de asistencia generado');
}

function exportPDF_Prestamos(){
  if(!puedeAcceder('prestamos')){ toast('Sin permiso','error'); return; }
  const doc = getPDFBase();
  doc.setFontSize(14); doc.setTextColor(212,175,55); doc.setFont('helvetica','bold');
  doc.text('Reporte de Préstamos', 105, 48, {align:'center'});
  const rows = prestamos.map(p=>[p.miembroNombre, '$'+p.monto.toFixed(2), p.fecha, p.vencimiento||'-', p.motivo||'-', p.estado==='pagado'?'Pagado':'Activo']);
  doc.autoTable({ startY:55, head:[['Miembro','Monto','Fecha','Vencimiento','Motivo','Estado']], body:rows, theme:'grid', headStyles:{fillColor:[212,175,55],textColor:[0,0,0],fontStyle:'bold'}, alternateRowStyles:{fillColor:[245,245,245]}, styles:{fontSize:9} });
  doc.save('Reporte_Prestamos_'+new Date().toISOString().split('T')[0]+'.pdf');
  logAudit('EXPORT','PDF Préstamos');
  toast('PDF de préstamos generado');
}

function exportAuditPDF(){
  const doc = getPDFBase();
  doc.setFontSize(14); doc.setTextColor(212,175,55); doc.setFont('helvetica','bold');
  doc.text('Registro de Auditoría', 105, 48, {align:'center'});
  const rows = [...auditLog].reverse().slice(0,200).map(l=>[
    new Date(l.fecha).toLocaleString('es-ES'), l.usuario, l.rol, l.accion, (l.detalle||'').substring(0,60)
  ]);
  doc.autoTable({ startY:55, head:[['Fecha','Usuario','Rol','Acción','Detalle']], body:rows, theme:'grid', headStyles:{fillColor:[212,175,55],textColor:[0,0,0],fontStyle:'bold'}, styles:{fontSize:7} });
  doc.save('Auditoria_'+new Date().toISOString().split('T')[0]+'.pdf');
  toast('PDF de auditoría generado');
}


// ================================================================
// SISTEMA DE PERMISOS GRANULARES POR USUARIO
// ================================================================

// Definición de todos los módulos con sus acciones posibles
const MODULOS_DEF = [
  {id:'dashboard',   ico:'📊', nombre:'Dashboard',      acciones:['ver']},
  {id:'calendario',  ico:'📅', nombre:'Calendario',     acciones:['ver','crear','editar','eliminar']},
  {id:'membresia',   ico:'👥', nombre:'Miembros',       acciones:['ver','crear','editar','eliminar','exportar']},
  {id:'visitas',     ico:'👁️', nombre:'Visitas',        acciones:['ver','crear','editar','eliminar']},
  {id:'celulas',     ico:'🏠', nombre:'Células',        acciones:['ver','crear','editar','eliminar']},
  {id:'ninos',       ico:'👶', nombre:'Área Infantil',  acciones:['ver','crear','editar','eliminar']},
  {id:'oracion',     ico:'🙏', nombre:'Peticiones',     acciones:['ver','crear','editar','eliminar']},
  {id:'asistencia',  ico:'📋', nombre:'Asistencia',     acciones:['ver','crear','exportar']},
  {id:'finanzas',    ico:'💰', nombre:'Finanzas',       acciones:['ver','crear','eliminar','exportar']},
  {id:'prestamos',   ico:'💳', nombre:'Préstamos',      acciones:['ver','crear','editar','eliminar','exportar']},
  {id:'reportes',    ico:'📈', nombre:'Reportes',       acciones:['ver','exportar']},
  {id:'publicidad',  ico:'📢', nombre:'Publicidad',     acciones:['ver','crear','eliminar']},
  {id:'comunicacion',ico:'📧', nombre:'Comunicación',   acciones:['ver','crear']},
  {id:'auditoria',   ico:'🔍', nombre:'Auditoría',      acciones:['ver','exportar']},
  {id:'admin',       ico:'⚙️', nombre:'Administración', acciones:['ver','crear','editar','eliminar']},
];

// Permisos por defecto según rol
const PERMISOS_ROL = {
  administrador: {
    dashboard:{ver:true}, calendario:{ver:true,crear:true,editar:true,eliminar:true},
    membresia:{ver:true,crear:true,editar:true,eliminar:true,exportar:true},
    visitas:{ver:true,crear:true,editar:true,eliminar:true},
    celulas:{ver:true,crear:true,editar:true,eliminar:true},
    ninos:{ver:true,crear:true,editar:true,eliminar:true},
    oracion:{ver:true,crear:true,editar:true,eliminar:true},
    asistencia:{ver:true,crear:true,exportar:true},
    finanzas:{ver:true,crear:true,eliminar:true,exportar:true},
    prestamos:{ver:true,crear:true,editar:true,eliminar:true,exportar:true},
    reportes:{ver:true,exportar:true}, publicidad:{ver:true,crear:true,eliminar:true},
    comunicacion:{ver:true,crear:true}, auditoria:{ver:true,exportar:true},
    admin:{ver:true,crear:true,editar:true,eliminar:true}
  },
  pastor: {
    dashboard:{ver:true}, calendario:{ver:true,crear:true,editar:true,eliminar:true},
    membresia:{ver:true,crear:true,editar:true,exportar:true},
    visitas:{ver:true,crear:true,editar:true}, celulas:{ver:true,crear:true,editar:true},
    ninos:{ver:true,crear:true,editar:true}, oracion:{ver:true,crear:true,editar:true,eliminar:true},
    asistencia:{ver:true,crear:true,exportar:true},
    finanzas:{ver:true,exportar:true}, prestamos:{ver:true,exportar:true},
    reportes:{ver:true,exportar:true}, publicidad:{ver:true,crear:true,eliminar:true},
    comunicacion:{ver:true,crear:true}
  },
  tesorero: {
    dashboard:{ver:true}, membresia:{ver:true},
    finanzas:{ver:true,crear:true,eliminar:true,exportar:true},
    prestamos:{ver:true,crear:true,editar:true,eliminar:true,exportar:true},
    reportes:{ver:true,exportar:true}
  },
  secretario: {
    dashboard:{ver:true}, calendario:{ver:true,crear:true,editar:true},
    membresia:{ver:true,crear:true,editar:true,exportar:true},
    visitas:{ver:true,crear:true,editar:true},
    asistencia:{ver:true,crear:true,exportar:true},
    comunicacion:{ver:true,crear:true}, reportes:{ver:true,exportar:true}
  },
  lider: {
    dashboard:{ver:true}, calendario:{ver:true},
    celulas:{ver:true,editar:true}, asistencia:{ver:true,crear:true},
    oracion:{ver:true,crear:true}, comunicacion:{ver:true}
  },
  voluntario: {
    dashboard:{ver:true}, calendario:{ver:true}, oracion:{ver:true,crear:true}
  }
};

// Renderizar la grilla de permisos en el formulario
function renderPermisosGrid(permisosActuales){
  const grid = document.getElementById('permisosGrid');
  if(!grid) return;
  grid.innerHTML = MODULOS_DEF.map(mod => {
    const mp = permisosActuales?.[mod.id] || {};
    const tieneAlgo = Object.values(mp).some(v=>v);
    return `<div class="perm-card${tieneAlgo?' activo':''}" id="pcard-${mod.id}">
      <div class="perm-header">
        <span class="perm-title">${mod.ico} ${mod.nombre}</span>
        <label style="display:flex;align-items:center;gap:4px;cursor:pointer;font-size:10px;color:#888">
          <input type="checkbox" ${tieneAlgo?'checked':''} onchange="toggleModuloCompleto('${mod.id}',this.checked)" style="accent-color:#d4af37"> Acceso
        </label>
      </div>
      <div class="perm-sub">
        ${mod.acciones.map(a=>`
          <button class="perm-btn ${a}${mp[a]?' on':''}" 
            onclick="togglePermiso('${mod.id}','${a}',this)"
            title="${a}">${a==='ver'?'👁 Ver':a==='crear'?'➕ Crear':a==='editar'?'✏️ Editar':a==='eliminar'?'🗑 Eliminar':'📤 Exportar'}
          </button>`).join('')}
      </div>
    </div>`;
  }).join('');
}

function togglePermiso(modulo, accion, btn){
  btn.classList.toggle('on');
  // Actualizar card activo
  const card = document.getElementById('pcard-'+modulo);
  if(card){
    const tieneAlgo = card.querySelectorAll('.perm-btn.on').length > 0;
    card.classList.toggle('activo', tieneAlgo);
    const cb = card.querySelector('input[type=checkbox]');
    if(cb) cb.checked = tieneAlgo;
  }
}

function toggleModuloCompleto(modulo, activo){
  const card = document.getElementById('pcard-'+modulo);
  if(!card) return;
  card.querySelectorAll('.perm-btn').forEach(btn=>{
    if(activo) btn.classList.add('on'); else btn.classList.remove('on');
  });
  card.classList.toggle('activo', activo);
}

function marcarTodosPermisos(activo){
  MODULOS_DEF.forEach(mod => toggleModuloCompleto(mod.id, activo));
}

function cargarPermisosPorRol(){
  const rol = document.getElementById('admRol')?.value || 'voluntario';
  const permisos = PERMISOS_ROL[rol] || {};
  renderPermisosGrid(permisos);
}

// Leer permisos actuales del grid como objeto
function leerPermisosDelGrid(){
  const permisos = {};
  MODULOS_DEF.forEach(mod => {
    const card = document.getElementById('pcard-'+mod.id);
    if(!card) return;
    const mp = {};
    mod.acciones.forEach(a => {
      const btn = card.querySelector('.perm-btn.'+a);
      if(btn) mp[a] = btn.classList.contains('on');
    });
    if(Object.values(mp).some(v=>v)) permisos[mod.id] = mp;
  });
  return permisos;
}

// ── APLICAR PERMISOS AL USUARIO LOGUEADO ──────────────
function aplicarRol(rol, permisosCustom){
  // Si tiene permisos personalizados, usar esos; si no, usar los del rol
  const permisos = (permisosCustom && Object.keys(permisosCustom).length > 0)
    ? permisosCustom
    : (PERMISOS_ROL[rol] || PERMISOS_ROL['voluntario']);

  // Guardar en variable global para consultas rápidas
  window._permisosActivos = permisos;

  // Mostrar/ocultar módulos en el nav
  document.querySelectorAll('.ni[id^="nav-"]').forEach(el => {
    const mod = el.id.replace('nav-','');
    el.style.display = (permisos[mod]?.ver) ? '' : 'none';
  });
}

function puedeAcceder(modulo){
  return !!(window._permisosActivos?.[modulo]?.ver);
}
function puedeCrear(modulo){
  return !!(window._permisosActivos?.[modulo]?.crear);
}
function puedeEditar(modulo){
  return !!(window._permisosActivos?.[modulo]?.editar);
}
function puedeEliminar(modulo){
  return !!(window._permisosActivos?.[modulo]?.eliminar);
}
function puedeExportar(modulo){
  return !!(window._permisosActivos?.[modulo]?.exportar);
}

// ── GUARDAR USUARIO CON PERMISOS ──────────────────────
async function guardarUsr(){
  const id = document.getElementById('admId').value;
  const n  = document.getElementById('admNom').value.trim();
  const u  = document.getElementById('admUsr').value.trim();
  const c  = document.getElementById('admPw').value;
  if(!n||!u||!c){toast('Complete todos los campos','error');return}
  if(!id && usuarios.find(x=>x.usuario===u)){toast('El usuario ya existe','error');return}
  if(c && c!=='••••••••'){
    const pwErrors = validarPassword(c);
    if(pwErrors.length>0){toast('Contraseña no cumple políticas: '+pwErrors[0],'error');return}
  }
  const permisos = leerPermisosDelGrid();
  const ud = {
    id: id||'usr_'+Date.now(),
    nombre:n, usuario:u, clave:c,
    rol: document.getElementById('admRol').value,
    activo: document.getElementById('admEst').value==='true',
    permisos: permisos
  };
  await dbP('usuarios',ud);
  const idx = usuarios.findIndex(x=>x.id===ud.id);
  if(idx>=0) usuarios[idx]=ud; else usuarios.push(ud);
  limpiarUsr(); renderUsr(); poblarSelUsr();
  logAudit(id?'UPDATE':'CREATE',(id?'Actualizar':'Crear')+' usuario: '+n+' ('+ud.rol+')');
  toast(id?'Usuario actualizado':'Usuario creado');
}

function limpiarUsr(){
  ['admId','admNom','admUsr','admPw'].forEach(id=>document.getElementById(id).value='');
  document.getElementById('admRol').value='secretario';
  document.getElementById('admEst').value='true';
  cargarPermisosPorRol();
}

function editUsr(i){
  const u = usuarios[i];
  document.getElementById('admId').value   = u.id;
  document.getElementById('admNom').value  = u.nombre;
  document.getElementById('admUsr').value  = u.usuario;
  document.getElementById('admPw').value   = u.clave;
  document.getElementById('admRol').value  = u.rol;
  document.getElementById('admEst').value  = String(u.activo);
  renderPermisosGrid(u.permisos || PERMISOS_ROL[u.rol] || {});
  document.querySelector('.contenido').scrollTo(0,0);
  toast('Editando usuario: '+u.nombre,'info');
}

function renderUsr(){
  const t = document.getElementById('tbUsr');
  const RCLASS = {administrador:'badm',pastor:'bpas',tesorero:'btes',secretario:'bsec',lider:'blid',voluntario:'bvol'};
  t.innerHTML = usuarios.map((u,i) => {
    const modCount = Object.keys(u.permisos||{}).length;
    const custom = u.permisos && Object.keys(u.permisos).length > 0;
    return `<tr>
      <td style="font-weight:700;color:#fff">${u.nombre}</td>
      <td style="color:#888">${u.usuario}</td>
      <td><span class="badge ${RCLASS[u.rol]||'bvol'}">${u.rol}</span></td>
      <td><span class="badge ${u.activo?'ba':'bi'}">${u.activo?'Activo':'Inactivo'}</span></td>
      <td><span style="font-size:10px;color:${custom?'#d4af37':'#666'}">${custom?modCount+' módulos personalizados':'Permisos de rol'}</span></td>
      <td>
        <button class="btn btn-i btn-xs" onclick="editUsr(${i})">✏️</button>
        <button class="btn btn-d btn-xs" onclick="delUsr(${i})">🗑️</button>
      </td>
    </tr>`;
  }).join('');
}

async function delUsr(i){
  if(usuarios[i].id===usrActual.id){toast('No puedes eliminar tu propio usuario','error');return}
  if(!confirm('¿Eliminar usuario '+usuarios[i].nombre+'?'))return;
  logAudit('DELETE','Eliminar usuario: '+usuarios[i].nombre);
  await dbD('usuarios',usuarios[i].id);
  usuarios.splice(i,1); renderUsr(); poblarSelUsr();
  toast('Usuario eliminado');
}


// Refrescar estado de sincronización cada 30 segundos
setInterval(verificarSync, 30000);


// ================================================================
// MIEMBRO — Foto, Cédula, Temas Pendientes
// ================================================================

function tabMForm(tab, btn){
  ['mfGeneral','mfIdentidad','mfTemas'].forEach(id=>{
    const el=document.getElementById(id);
    if(el) el.style.display='none';
  });
  const el=document.getElementById('mf'+tab.charAt(0).toUpperCase()+tab.slice(1));
  if(el) el.style.display='block';
  document.querySelectorAll('.mftab').forEach(b=>b.classList.remove('activo'));
  if(btn) btn.classList.add('activo');
  // Si va a temas y hay ID, renderizar
  if(tab==='temas'){
    try{ const t=JSON.parse(document.getElementById('mTemas').value||'[]'); renderTemas(t); }catch(e){}
  }
  if(tab==='historial'){
    try{ const h=JSON.parse(document.getElementById('mHistorial').value||'[]'); renderHistorial(h); }catch(e){}
    const hf=document.getElementById('histFecha'); if(hf&&!hf.value) hf.valueAsDate=new Date();
  }
}

// ── Foto ──────────────────────────────────────────────────────
function cargarFoto(event){
  const file=event.target.files[0];
  if(!file) return;
  const reader=new FileReader();
  reader.onload=e=>{
    // Comprimir a max 200x200
    const img=new Image();
    img.onload=()=>{
      const canvas=document.createElement('canvas');
      const max=200;
      let w=img.width, h=img.height;
      if(w>h){ if(w>max){h=Math.round(h*max/w);w=max} }
      else    { if(h>max){w=Math.round(w*max/h);h=max} }
      canvas.width=w; canvas.height=h;
      canvas.getContext('2d').drawImage(img,0,0,w,h);
      const dataUrl=canvas.toDataURL('image/jpeg',0.75);
      document.getElementById('mFoto').value=dataUrl;
      mostrarFoto(dataUrl);
    };
    img.src=e.target.result;
  };
  reader.readAsDataURL(file);
}

function mostrarFoto(dataUrl){
  const img=document.getElementById('fotoImg');
  const ph=document.getElementById('fotoPlaceholder');
  if(img){ img.src=dataUrl; img.style.display='block'; }
  if(ph) ph.style.display='none';
}

function borrarFoto(){
  const img=document.getElementById('fotoImg');
  const ph=document.getElementById('fotoPlaceholder');
  const inp=document.getElementById('mFoto');
  if(img){ img.src=''; img.style.display='none'; }
  if(ph) ph.style.display='block';
  if(inp) inp.value='';
  const fi=document.getElementById('fotoFile');
  if(fi) fi.value='';
}

// ── Temas Pendientes ──────────────────────────────────────────
function agregarTema(){
  const tit=document.getElementById('temaTitulo').value.trim();
  if(!tit){ toast('Escribe el título del tema','error'); return; }
  let temas=[];
  try{ temas=JSON.parse(document.getElementById('mTemas').value||'[]'); }catch(e){}
  const tema={
    id:'tema_'+Date.now(),
    titulo:tit,
    detalle:document.getElementById('temaDetalle').value,
    prioridad:document.getElementById('temaPrioridad').value,
    fechaLimite:document.getElementById('temaFechaLimite').value,
    fechaCreacion:new Date().toISOString().split('T')[0],
    estado:'pendiente',
    creadoPor:usrActual?usrActual.nombre:''
  };
  temas.push(tema);
  document.getElementById('mTemas').value=JSON.stringify(temas);
  document.getElementById('temaTitulo').value='';
  document.getElementById('temaDetalle').value='';
  document.getElementById('temaFechaLimite').value='';
  renderTemas(temas);
  toast('Tema agregado');
}

function renderTemas(temas){
  const c=document.getElementById('listaTemasPend');
  if(!c) return;
  if(!temas||!temas.length){
    c.innerHTML='<div style="color:#555;font-size:12px;padding:12px;text-align:center">No hay temas pendientes. Agrega uno arriba.</div>';
    return;
  }
  const PCOL={alta:'#e74c3c',media:'#f39c12',baja:'#27ae60'};
  const PICO={alta:'🔴',media:'🟡',baja:'🟢'};
  c.innerHTML=temas.map((t,i)=>`
    <div class="tema-card ${t.estado==='resuelto'?'resuelto':t.prioridad}">
      <div class="tema-top">
        <div>
          <div class="tema-tit">${PICO[t.prioridad]||'•'} ${t.titulo} ${t.estado==='resuelto'?'<span style="color:#27ae60;font-size:9px">✓ Resuelto</span>':''}</div>
          ${t.detalle?`<div class="tema-det">${t.detalle}</div>`:''}
        </div>
        <div style="display:flex;gap:4px;flex-shrink:0">
          ${t.estado!=='resuelto'?`<button class="btn btn-e btn-xs" onclick="resolverTema(${i})" title="Marcar como resuelto">✓</button>`:''}
          <button class="btn btn-d btn-xs" onclick="eliminarTema(${i})" title="Eliminar">🗑️</button>
        </div>
      </div>
      <div class="tema-meta">
        <span style="font-size:9px;color:#666">Creado: ${fmtF(t.fechaCreacion)}</span>
        ${t.fechaLimite?`<span style="font-size:9px;color:${new Date(t.fechaLimite)<new Date()?'#e74c3c':'#888'}">⏰ Límite: ${fmtF(t.fechaLimite)}</span>`:''}
        ${t.creadoPor?`<span style="font-size:9px;color:#555">Por: ${t.creadoPor}</span>`:''}
      </div>
    </div>`).join('');
}

function resolverTema(i){
  let temas=[];
  try{ temas=JSON.parse(document.getElementById('mTemas').value||'[]'); }catch(e){}
  if(temas[i]){ temas[i].estado='resuelto'; temas[i].fechaResolucion=new Date().toISOString().split('T')[0]; }
  document.getElementById('mTemas').value=JSON.stringify(temas);
  renderTemas(temas);
  // Historial
  const hist=m.historial||[];
  document.getElementById('mHistorial').value=JSON.stringify(hist);
  // Set today as default date for historial
  const hf=document.getElementById('histFecha'); if(hf) hf.valueAsDate=new Date();
  renderHistorial(hist);
  toast('Tema marcado como resuelto');
}

function eliminarTema(i){
  let temas=[];
  try{ temas=JSON.parse(document.getElementById('mTemas').value||'[]'); }catch(e){}
  temas.splice(i,1);
  document.getElementById('mTemas').value=JSON.stringify(temas);
  renderTemas(temas);
  // Historial
  const hist=m.historial||[];
  document.getElementById('mHistorial').value=JSON.stringify(hist);
  // Set today as default date for historial
  const hf=document.getElementById('histFecha'); if(hf) hf.valueAsDate=new Date();
  renderHistorial(hist);
}

// Alertas de temas en Dashboard
function alertasTemasDash(){
  const urgentes=[];
  const hoy=new Date();
  miembros.forEach(m=>{
    (m.temas||[]).filter(t=>t.estado!=='resuelto').forEach(t=>{
      const esVencido=t.fechaLimite && new Date(t.fechaLimite)<hoy;
      if(t.prioridad==='alta'||esVencido) urgentes.push({miembro:m,tema:t,vencido:esVencido});
    });
  });
  const el=document.getElementById('dashTemasPend');
  const cnt=document.getElementById('dashTemasCnt');
  if(!el) return;
  if(cnt) cnt.textContent=urgentes.length;
  if(!urgentes.length){ el.innerHTML='<div style="color:#555;font-size:11px;padding:6px">Sin temas urgentes pendientes.</div>'; return; }
  el.innerHTML=urgentes.slice(0,8).map(u=>`
    <div class="alerta-seg ${u.vencido?'':'oc'}" onclick="editM(${miembros.indexOf(u.miembro)});go('membresia');setTimeout(()=>tabMForm('temas',document.querySelectorAll('.mftab')[2]),400)">
      <div class="alerta-ico">${u.vencido?'🔴':'🟡'}</div>
      <div class="alerta-info">
        <div class="alerta-nom">${u.miembro.nombre}</div>
        <div class="alerta-det">📌 ${u.tema.titulo}${u.vencido?' · <span style=color:#e74c3c>VENCIDO</span>':''}</div>
      </div>
      <span class="alerta-badge ${u.vencido?'badge-peligro':'badge-aviso'}">${u.vencido?'VENCIDO':'URGENTE'}</span>
    </div>`).join('');
}


// ================================================================
// HISTORIAL DE ACCIONES POR MIEMBRO
// ================================================================
const HIST_TIPOS = {
  visita:       {ico:'🏠', color:'#2980b9',  label:'Visita domiciliaria'},
  llamada:      {ico:'📞', color:'#16a085',  label:'Llamada telefónica'},
  consejeria:   {ico:'🤝', color:'#8e44ad',  label:'Consejería'},
  oracion:      {ico:'🙏', color:'#d4af37',  label:'Oración personal'},
  bautismo:     {ico:'💧', color:'#2980b9',  label:'Bautismo'},
  membresia:    {ico:'📜', color:'#27ae60',  label:'Membresía'},
  disciplina:   {ico:'⚠️', color:'#e74c3c',  label:'Disciplina'},
  restauracion: {ico:'✅', color:'#27ae60',  label:'Restauración'},
  capacitacion: {ico:'📚', color:'#f39c12',  label:'Capacitación'},
  ministerio:   {ico:'🎤', color:'#9b59b6',  label:'Cambio de ministerio'},
  otro:         {ico:'📝', color:'#7f8c8d',  label:'Otro'},
};

function agregarHistorial(){
  const tipo    = document.getElementById('histTipo').value;
  const detalle = document.getElementById('histDetalle').value.trim();
  const fecha   = document.getElementById('histFecha').value;
  if(!detalle){ toast('Describe la acción realizada','error'); return; }

  let hist = [];
  try{ hist = JSON.parse(document.getElementById('mHistorial').value||'[]'); }catch(e){}

  hist.unshift({
    id:          'hist_'+Date.now(),
    tipo,
    detalle,
    fecha:       fecha || new Date().toISOString().split('T')[0],
    horaReg:     new Date().toLocaleTimeString('es-ES',{hour:'2-digit',minute:'2-digit'}),
    fechaReg:    new Date().toISOString(),
    registradoPor: usrActual ? usrActual.nombre : 'Sistema',
    rolRegistrador: usrActual ? usrActual.rol : ''
  });

  document.getElementById('mHistorial').value = JSON.stringify(hist);
  document.getElementById('histDetalle').value = '';
  document.getElementById('histFecha').value   = '';
  renderHistorial(hist);
  toast('Acción registrada en el historial');
}

function renderHistorial(hist){
  const c = document.getElementById('listaHistorial');
  if(!c) return;
  if(!hist || !hist.length){
    c.innerHTML = '<div style="color:#555;font-size:12px;padding:8px;text-align:center">No hay acciones registradas para este miembro.</div>';
    return;
  }

  // Agrupar por año-mes para mostrar separadores
  let mesActual = '';
  c.innerHTML = hist.map((h,i) => {
    const t      = HIST_TIPOS[h.tipo] || HIST_TIPOS.otro;
    const fReg   = new Date(h.fechaReg || h.fecha+'T00:00:00');
    const mes    = fReg.toLocaleDateString('es-ES',{month:'long',year:'numeric'});
    const sep    = mes !== mesActual ? `<div style="font-size:9px;color:#444;text-transform:uppercase;letter-spacing:1px;padding:10px 0 4px;font-weight:700;border-top:1px solid rgba(255,255,255,.04);margin-top:4px">${mes}</div>` : '';
    mesActual    = mes;

    return sep + `<div class="hist-item">
      <div class="hist-dot" style="background:${t.color}"></div>
      <div class="hist-body">
        <div class="hist-accion">${t.ico} ${t.label}</div>
        <div class="hist-det">${h.detalle}</div>
        <div class="hist-meta">
          <span>📅 ${fmtF(h.fecha)}</span>
          <span>🕐 Registrado: ${fmtF(h.fechaReg?.split('T')[0]||h.fecha)} ${h.horaReg||''}</span>
          ${h.registradoPor ? `<span>👤 Por: ${h.registradoPor}${h.rolRegistrador?' ('+h.rolRegistrador+')':''}</span>` : ''}
        </div>
      </div>
      <button class="btn btn-d btn-xs" onclick="eliminarHistorial(${i})" title="Eliminar">🗑️</button>
    </div>`;
  }).join('');
}

function eliminarHistorial(i){
  if(!confirm('¿Eliminar esta entrada del historial?')) return;
  let hist = [];
  try{ hist = JSON.parse(document.getElementById('mHistorial').value||'[]'); }catch(e){}
  hist.splice(i,1);
  document.getElementById('mHistorial').value = JSON.stringify(hist);
  renderHistorial(hist);
}

</script>


</body>
</html>
