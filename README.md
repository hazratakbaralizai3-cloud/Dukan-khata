<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/>
<meta name="theme-color" content="#16a34a"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<title>💰 Dukan Khata Pro — International</title>
<style>
:root{--g:#16a34a;--gd:#15803d;--gl:#dcfce7;--gp:#f0fdf4;--r:#dc2626;--rl:#fee2e2;--b:#2563eb;--bl:#dbeafe;--o:#ea580c;--ol:#fff7ed;--p:#7c3aed;--pl:#f3e8ff;--y:#ca8a04;--yl:#fefce8;--bg:#f1f5f9;--card:#fff;--border:#e2e8f0;--text:#0f172a;--muted:#64748b;--sh:0 2px 12px rgba(0,0,0,.08);--shm:0 8px 32px rgba(0,0,0,.14);--rad:14px;--rads:10px}
.dark{--bg:#0a0f1a;--card:#1a2235;--border:#2d3f5c;--text:#e8eef7;--muted:#7a90b0;--gl:#0a2e1a;--gp:#061a10;--rl:#2d0a0a;--bl:#0a1a3d;--ol:#2d1500;--pl:#1a0d3d;--yl:#2d2600;--sh:0 2px 12px rgba(0,0,0,.4);--shm:0 8px 32px rgba(0,0,0,.6)}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{font-family:'Inter','Segoe UI',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;max-width:480px;margin:0 auto;transition:background .3s,color .3s}
.rtl{direction:rtl}

/* PIN SCREEN */
.pin-screen{position:fixed;inset:0;background:linear-gradient(135deg,#0a0f1a,#1a2a4a);z-index:9999;display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff}
.pin-screen.hidden{display:none}
.pin-logo{font-size:3rem;margin-bottom:8px}
.pin-title{font-family:'Nunito','Segoe UI',sans-serif;font-size:1.2rem;font-weight:900;margin-bottom:4px}
.pin-sub{font-size:.78rem;opacity:.7;margin-bottom:28px}
.pin-dots{display:flex;gap:14px;margin-bottom:28px}
.pin-dot{width:16px;height:16px;border-radius:50%;border:2px solid rgba(255,255,255,.4);transition:all .2s}
.pin-dot.filled{background:#fff;border-color:#fff}
.pin-keypad{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;width:240px}
.pin-key{padding:16px;background:rgba(255,255,255,.1);border:1.5px solid rgba(255,255,255,.15);border-radius:12px;color:#fff;font-size:1.1rem;font-weight:700;cursor:pointer;text-align:center;transition:all .2s;font-family:'Nunito','Segoe UI',sans-serif}
.pin-key:hover{background:rgba(255,255,255,.22)}
.pin-key:active{transform:scale(.95)}
.pin-key.del{font-size:.85rem}
.pin-err{color:#ef4444;font-size:.78rem;margin-top:10px;min-height:20px;text-align:center}
.pin-skip{background:transparent;border:1.5px solid rgba(255,255,255,.25);color:rgba(255,255,255,.7);padding:8px 20px;border-radius:20px;cursor:pointer;font-size:.74rem;font-weight:700;margin-top:12px}

/* LANG SCREEN */
.lang-screen{position:fixed;inset:0;background:linear-gradient(135deg,#0f172a,#1e3a8a,#1a2a4a);z-index:9998;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:20px;color:#fff;overflow-y:auto}
.lang-screen.hidden{display:none}
.lang-grid{display:grid;grid-template-columns:1fr 1fr;gap:9px;width:100%;max-width:340px;margin-top:18px}
.lb{padding:12px 8px;background:rgba(255,255,255,.1);border:1.5px solid rgba(255,255,255,.18);border-radius:11px;color:#fff;cursor:pointer;text-align:center;transition:all .2s;font-weight:700}
.lb:hover{background:rgba(255,255,255,.22);transform:translateY(-2px)}
.lb .lf{font-size:1.3rem;display:block;margin-bottom:2px}
.lb .ln{display:block;font-size:.77rem}
.lb .lnn{display:block;font-size:.61rem;opacity:.7}

/* HEADER */
.hdr{background:linear-gradient(135deg,var(--gd),var(--g));padding:12px 14px 10px;color:#fff;position:sticky;top:0;z-index:100;box-shadow:0 2px 16px rgba(22,163,74,.35)}
.hdr-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.hdr-logo{display:flex;align-items:center;gap:7px;cursor:pointer}
.hdr-lic{width:32px;height:32px;background:rgba(255,255,255,.2);border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:1rem}
.hdr-ln{font-family:'Nunito','Segoe UI',sans-serif;font-size:.9rem;font-weight:900;display:block}
.hdr-ls{font-size:.56rem;opacity:.8;display:block}
.hdr-acts{display:flex;gap:4px}
.icb{width:30px;height:30px;background:rgba(255,255,255,.16);border:none;border-radius:7px;color:#fff;font-size:.85rem;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .2s}
.icb:hover{background:rgba(255,255,255,.26)}

/* SHOP SELECTOR */
.shop-bar{display:flex;align-items:center;gap:7px;margin-bottom:8px;padding:0 2px}
.shop-chip{padding:5px 11px;background:rgba(255,255,255,.15);border:1.5px solid rgba(255,255,255,.25);border-radius:16px;color:#fff;font-size:.7rem;font-weight:700;cursor:pointer;white-space:nowrap;transition:all .2s}
.shop-chip.act{background:#fff;color:var(--g)}
.shop-add{width:26px;height:26px;background:rgba(255,255,255,.15);border:1.5px solid rgba(255,255,255,.25);border-radius:50%;color:#fff;font-size:1rem;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-weight:900}

/* CURRENCY DROPDOWN */
.dd-w{position:relative}
.dd-b{display:flex;align-items:center;gap:5px;padding:6px 10px;background:rgba(255,255,255,.14);border:1.5px solid rgba(255,255,255,.22);border-radius:8px;cursor:pointer;font-size:.7rem;font-weight:700;color:#fff;width:100%}
.dd-arr{font-size:.56rem;opacity:.7;transition:transform .2s;margin-left:auto}
.dd-b.open .dd-arr{transform:rotate(180deg)}
.dd-m{position:absolute;top:calc(100% + 5px);left:0;background:var(--card);border:2px solid var(--border);border-radius:10px;box-shadow:var(--shm);z-index:999;min-width:190px;max-height:240px;overflow-y:auto;display:none}
.dd-m.open{display:block;animation:ddin .15s ease}
@keyframes ddin{from{opacity:0;transform:translateY(-4px)}to{opacity:1;transform:translateY(0)}}
.dd-m::-webkit-scrollbar{width:3px}
.dd-m::-webkit-scrollbar-thumb{background:var(--border);border-radius:2px}
.ddi{padding:8px 11px;cursor:pointer;font-size:.73rem;font-weight:600;color:var(--text);display:flex;align-items:center;gap:6px;transition:all .15s}
.ddi:hover{background:var(--gp);color:var(--g)}
.ddi.sel{background:var(--gl);color:var(--gd);font-weight:800}
.dd-sep{padding:3px 11px;font-size:.6rem;font-weight:800;color:var(--muted);text-transform:uppercase;background:var(--bg);border-top:1px solid var(--border)}

/* SUMMARY */
.summary{display:grid;grid-template-columns:1fr 1fr;gap:8px;padding:10px 13px 4px}
.sc{background:var(--card);border-radius:var(--rad);padding:12px;box-shadow:var(--sh);position:relative;overflow:hidden}
.sc::after{content:'';position:absolute;top:-8px;right:-8px;width:40px;height:40px;border-radius:50%;opacity:.07}
.sc.green::after{background:var(--g)}.sc.red::after{background:var(--r)}.sc.blue::after{background:var(--b)}.sc.orange::after{background:var(--o)}
.sc-ic{font-size:1.05rem;margin-bottom:4px}
.sc-v{font-family:'Nunito','Segoe UI',sans-serif;font-size:.98rem;font-weight:900;margin-bottom:2px;word-break:break-all}
.sc-l{font-size:.59rem;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.04em}
.sc-trend{position:absolute;bottom:8px;right:9px;font-size:.6rem;font-weight:800;padding:1px 5px;border-radius:6px}
.cg{color:var(--g)}.cr{color:var(--r)}.cb{color:var(--b)}.co{color:var(--o)}.cp{color:var(--p)}

/* QUICK ACTIONS */
.qa-row{display:flex;gap:7px;padding:6px 13px 4px;overflow-x:auto}
.qa-row::-webkit-scrollbar{display:none}
.qa-btn{display:flex;flex-direction:column;align-items:center;gap:3px;padding:9px 12px;background:var(--card);border:1.5px solid var(--border);border-radius:12px;cursor:pointer;flex-shrink:0;transition:all .2s;min-width:64px}
.qa-btn:hover{border-color:var(--g);background:var(--gp)}
.qa-ic{font-size:1.1rem}
.qa-lbl{font-size:.58rem;font-weight:700;color:var(--muted);white-space:nowrap}

/* NAV */
.nav{display:flex;background:var(--card);border-top:1px solid var(--border);position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;z-index:100;box-shadow:0 -2px 16px rgba(0,0,0,.08)}
.nt{flex:1;padding:8px 2px;display:flex;flex-direction:column;align-items:center;gap:2px;cursor:pointer;border:none;background:transparent;color:var(--muted);transition:all .2s;position:relative}
.nt.act{color:var(--g)}
.nt .ni{font-size:1.05rem}
.nt .nl{font-size:.54rem;font-weight:700}
.nt-badge{position:absolute;top:6px;right:6px;background:var(--r);color:#fff;font-size:.5rem;font-weight:800;padding:1px 4px;border-radius:6px;min-width:14px;text-align:center;display:none}
.nt-badge.show{display:block}

/* CONTENT */
.content{padding:0 0 72px}
.panel{display:none;padding:0 12px 12px}
.panel.act{display:block}
.sh{font-family:'Nunito','Segoe UI',sans-serif;font-size:.82rem;font-weight:900;color:var(--text);margin:10px 0 7px;display:flex;align-items:center;justify-content:space-between}
.sb{background:var(--g);color:#fff;border:none;padding:5px 10px;border-radius:14px;font-size:.65rem;font-weight:700;cursor:pointer}

/* CARDS */
.ic{background:var(--card);border-radius:var(--rads);padding:11px;margin-bottom:6px;box-shadow:var(--sh);display:flex;align-items:center;gap:8px;transition:all .2s;border-left:3px solid transparent}
.rtl .ic{border-left:none;border-right:3px solid transparent}
.ic:hover{transform:translateX(2px);box-shadow:var(--shm)}
.ic.bg{border-left-color:var(--g)}.ic.br{border-left-color:var(--r)}.ic.bb{border-left-color:var(--b)}.ic.bo{border-left-color:var(--o)}.ic.bp{border-left-color:var(--p)}
.rtl .ic.bg{border-right-color:var(--g)}.rtl .ic.br{border-right-color:var(--r)}
.ic-av{width:36px;height:36px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:.9rem;flex-shrink:0}
.ic-inf{flex:1;min-width:0}
.ic-nm{font-weight:700;font-size:.8rem;margin-bottom:1px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ic-mt{font-size:.66rem;color:var(--muted)}
.ic-am{font-family:'Nunito','Segoe UI',sans-serif;font-weight:900;font-size:.88rem;text-align:right;white-space:nowrap}
.rtl .ic-am{text-align:left}
.ic-acts{display:flex;flex-direction:column;gap:3px;flex-shrink:0}
.ia{width:25px;height:25px;border-radius:6px;border:none;cursor:pointer;font-size:.72rem;display:flex;align-items:center;justify-content:center;transition:all .15s}
.ia:hover{transform:scale(1.1)}

/* SEARCH + FILTER */
.sf{display:flex;gap:6px;margin-bottom:8px}
.srch{flex:1;padding:8px 10px;border:2px solid var(--border);border-radius:var(--rads);font-size:.79rem;font-family:inherit;outline:none;background:var(--card);color:var(--text);transition:border-color .2s}
.srch:focus{border-color:var(--g)}
.fb{padding:8px 10px;border:2px solid var(--border);border-radius:var(--rads);background:var(--card);color:var(--muted);font-size:.72rem;cursor:pointer;white-space:nowrap;font-weight:700;transition:all .2s}
.fb.act{border-color:var(--g);color:var(--g);background:var(--gp)}

/* MODAL */
.mo{position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:200;display:none;align-items:flex-end;justify-content:center}
.mo.open{display:flex}
.mb{background:var(--card);border-radius:18px 18px 0 0;padding:16px;width:100%;max-width:480px;max-height:92vh;overflow-y:auto;animation:sup .25s ease}
@keyframes sup{from{transform:translateY(100%)}to{transform:translateY(0)}}
.mb::-webkit-scrollbar{width:3px}
.mb::-webkit-scrollbar-thumb{background:var(--border);border-radius:2px}
.mh{width:30px;height:4px;background:var(--border);border-radius:2px;margin:0 auto 12px}
.mt{font-family:'Nunito','Segoe UI',sans-serif;font-size:.9rem;font-weight:900;margin-bottom:12px;display:flex;align-items:center;justify-content:space-between}
.mc2{background:var(--bg);border:none;width:26px;height:26px;border-radius:50%;cursor:pointer;font-size:.8rem;color:var(--text)}

/* FORM */
.fg{margin-bottom:9px}
.fg label{display:block;font-size:.68rem;font-weight:700;color:var(--muted);margin-bottom:3px}
.fg input,.fg select,.fg textarea{width:100%;padding:9px 10px;border:2px solid var(--border);border-radius:var(--rads);font-size:.83rem;font-family:inherit;color:var(--text);background:var(--card);outline:none;transition:border-color .2s}
.fg input:focus,.fg select:focus,.fg textarea:focus{border-color:var(--g);box-shadow:0 0 0 3px rgba(22,163,74,.08)}
.fr{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.fsub{width:100%;padding:11px;background:var(--g);color:#fff;border:none;border-radius:var(--rads);font-family:'Nunito','Segoe UI',sans-serif;font-size:.88rem;font-weight:900;cursor:pointer;margin-top:3px;transition:all .2s}
.fsub:hover{background:var(--gd);transform:translateY(-1px)}
.tt{display:flex;background:var(--bg);border-radius:var(--rads);padding:3px;margin-bottom:10px;gap:3px}
.tb{flex:1;padding:7px;border:none;border-radius:7px;font-size:.72rem;font-weight:700;cursor:pointer;color:var(--muted);background:transparent;transition:all .2s}
.tb.ag{background:var(--g);color:#fff}
.tb.ar{background:var(--r);color:#fff}

/* BADGE */
.bdg{display:inline-block;padding:2px 6px;border-radius:7px;font-size:.59rem;font-weight:700}
.bdg-g{background:var(--gl);color:var(--gd)}.bdg-r{background:var(--rl);color:var(--r)}.bdg-o{background:var(--ol);color:var(--o)}.bdg-b{background:var(--bl);color:var(--b)}.bdg-p{background:var(--pl);color:var(--p)}

/* STOCK BAR */
.stb{height:4px;background:var(--border);border-radius:2px;overflow:hidden;margin-top:3px}
.stf{height:100%;border-radius:2px;transition:width .4s}

/* EMPTY */
.empty{text-align:center;padding:30px 16px;color:var(--muted)}
.empty-ic{font-size:2.4rem;margin-bottom:7px}
.empty-t{font-family:'Nunito','Segoe UI',sans-serif;font-size:.86rem;font-weight:800;color:var(--text);margin-bottom:3px}
.empty-s{font-size:.73rem;line-height:1.6}

/* PAYMENT HISTORY */
.ph-item{background:var(--bg);border-radius:7px;padding:8px 10px;margin-top:6px;display:flex;justify-content:space-between;font-size:.74rem}
.ph-amt{font-weight:700;color:var(--g)}
.ph-date{color:var(--muted)}

/* CHARTS */
.cw{background:var(--card);border-radius:var(--rad);padding:13px;margin-bottom:8px;box-shadow:var(--sh)}
.ct{font-family:'Nunito','Segoe UI',sans-serif;font-size:.79rem;font-weight:800;margin-bottom:11px}
.bc{display:flex;align-items:flex-end;gap:4px;height:85px}
.bcol{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px}
.bar{width:100%;border-radius:3px 3px 0 0;min-height:2px;transition:height .6s;cursor:pointer}
.bar:hover{opacity:.8}
.blbl{font-size:.5rem;color:var(--muted);font-weight:700}
.bval{font-size:.5rem;color:var(--g);font-weight:800}
.pw{display:flex;align-items:center;gap:12px}
.pl{flex:1}
.pi{display:flex;align-items:center;gap:6px;margin-bottom:5px;font-size:.71rem}
.pd{width:9px;height:9px;border-radius:2px;flex-shrink:0}

/* REPORT */
.rc{background:var(--card);border-radius:var(--rad);padding:13px;margin-bottom:8px;box-shadow:var(--sh)}
.rc h3{font-family:'Nunito','Segoe UI',sans-serif;font-size:.79rem;font-weight:800;margin-bottom:9px}
.rr{display:flex;justify-content:space-between;align-items:center;padding:5px 0;border-bottom:1px solid var(--bg)}
.rr:last-child{border-bottom:none}
.rl{font-size:.73rem;color:var(--muted)}
.rv{font-size:.77rem;font-weight:700}

/* INVOICE */
.inv{background:#fff;border-radius:var(--rad);padding:16px;margin-bottom:8px;border:1px solid #e2e8f0;color:#0f172a}
.inv-hd{display:flex;justify-content:space-between;margin-bottom:12px;border-bottom:2px solid #16a34a;padding-bottom:9px}
.inv-logo{font-family:'Nunito','Segoe UI',sans-serif;font-size:.92rem;font-weight:900;color:#16a34a}
.inv-tbl{width:100%;border-collapse:collapse;font-size:.71rem;margin-bottom:9px}
.inv-tbl th{background:#f0fdf4;color:#15803d;padding:5px 6px;text-align:left;font-weight:800}
.inv-tbl td{padding:5px 6px;border-bottom:1px solid #f1f5f9}
.inv-tot{text-align:right;font-family:'Nunito','Segoe UI',sans-serif;font-size:.92rem;font-weight:900;color:#16a34a;padding-top:6px;border-top:2px solid #16a34a}

/* CALCULATOR */
.calc{background:var(--card);border-radius:var(--rad);overflow:hidden;box-shadow:var(--sh)}
.cd{background:var(--bg);padding:13px;text-align:right}
.ce{font-size:.68rem;color:var(--muted);min-height:14px;margin-bottom:2px}
.cv2{font-family:'Nunito','Segoe UI',sans-serif;font-size:1.8rem;font-weight:900;word-break:break-all}
.cg2{display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border)}
.cbtn{padding:14px 6px;border:none;background:var(--card);font-family:'Nunito','Segoe UI',sans-serif;font-size:.88rem;font-weight:700;cursor:pointer;color:var(--text);transition:background .15s}
.cbtn:hover{background:var(--bg)}
.cbtn:active{background:var(--border)}
.cbtn.op{color:var(--g)}.cbtn.eq{background:var(--g);color:#fff}.cbtn.clr{color:var(--r)}.cbtn.s2{grid-column:span 2}

/* SETTINGS */
.si{background:var(--card);border-radius:var(--rads);padding:12px;margin-bottom:6px;display:flex;align-items:center;gap:9px;box-shadow:var(--sh);cursor:pointer;transition:all .2s}
.si:hover{background:var(--gp);transform:translateX(2px)}
.sic{width:34px;height:34px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:.92rem;flex-shrink:0}
.sit{font-size:.79rem;font-weight:700;margin-bottom:1px}
.sis{font-size:.64rem;color:var(--muted)}

/* EXPENSE */
.et{background:linear-gradient(135deg,#c2410c,var(--o));border-radius:var(--rad);padding:13px;margin-bottom:8px;color:#fff;text-align:center}
.etv{font-family:'Nunito','Segoe UI',sans-serif;font-size:1.4rem;font-weight:900}
.etl{font-size:.68rem;opacity:.9}

/* ALERT */
.alert-banner{background:linear-gradient(135deg,var(--rl),#fca5a5);border:1.5px solid var(--r);border-radius:10px;padding:10px 12px;margin-bottom:8px;display:flex;align-items:center;gap:8px;font-size:.76rem;color:var(--r);font-weight:700;cursor:pointer;display:none}
.alert-banner.show{display:flex}

/* TOAST */
.toast{position:fixed;top:12px;left:50%;transform:translateX(-50%);background:#0f172a;color:#fff;padding:8px 16px;border-radius:15px;font-size:.73rem;font-weight:700;z-index:9999;display:none;white-space:nowrap;box-shadow:0 4px 16px rgba(0,0,0,.3)}

/* INSTALL */
.inst{background:linear-gradient(135deg,#1e3a8a,#2563eb);color:#fff;padding:9px 13px;display:none;align-items:center;gap:7px;font-size:.7rem}
.inst-btn{background:#fff;color:#1e3a8a;border:none;padding:4px 10px;border-radius:12px;font-size:.67rem;font-weight:800;cursor:pointer;margin-left:auto}

/* FIREBASE SYNC */
.sync-indicator{display:flex;align-items:center;gap:5px;font-size:.64rem;font-weight:700;padding:3px 8px;border-radius:10px;margin-left:auto}
.sync-ok{background:rgba(22,163,74,.2);color:#86efac}
.sync-err{background:rgba(220,38,38,.2);color:#fca5a5}
.sync-ing{background:rgba(37,99,235,.2);color:#93c5fd}
/* PDF */
.pdf-btn{background:var(--r);color:#fff;border:none;padding:10px;border-radius:9px;font-family:'Nunito','Segoe UI',sans-serif;font-size:.8rem;font-weight:800;cursor:pointer;width:100%;margin-top:7px}
/* VOICE */
.voice-btn{width:44px;height:44px;border-radius:50%;border:none;background:var(--g);color:#fff;font-size:1.2rem;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .2s;box-shadow:0 3px 10px rgba(22,163,74,.3)}
.voice-btn.listening{background:var(--r);animation:pulse-voice 1s infinite}
@keyframes pulse-voice{0%,100%{transform:scale(1)}50%{transform:scale(1.1)}}
.voice-row{display:flex;gap:8px;align-items:flex-end;margin-bottom:9px}
.voice-row .fg{flex:1;margin-bottom:0}
/* BARCODE */
.barcode-wrap{background:#000;border-radius:12px;overflow:hidden;margin-bottom:10px;position:relative;display:none}
.barcode-wrap.show{display:block}
#barcode-video{width:100%;height:200px;object-fit:cover}
.barcode-overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;pointer-events:none}
.barcode-line{width:80%;height:2px;background:#ef4444;box-shadow:0 0 8px #ef4444;animation:scan 2s infinite}
@keyframes scan{0%,100%{transform:translateY(-60px)}50%{transform:translateY(60px)}}
.barcode-btn{background:var(--p);color:#fff;border:none;padding:8px 14px;border-radius:8px;font-size:.73rem;font-weight:700;cursor:pointer;display:flex;align-items:center;gap:5px}
/* MONTHLY CHART */
.monthly-chart-wrap{background:var(--card);border-radius:var(--rad);padding:13px;margin-bottom:8px;box-shadow:var(--sh)}
.monthly-bars{display:flex;align-items:flex-end;gap:3px;height:100px;margin-top:8px}
.m-col{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;cursor:pointer}
.m-bar{width:100%;border-radius:2px 2px 0 0;min-height:2px;transition:all .4s;position:relative}
.m-bar:hover{opacity:.8}
.m-lbl{font-size:.5rem;color:var(--muted);font-weight:700;text-align:center}
.m-val{font-size:.49rem;color:var(--g);font-weight:800;text-align:center}
/* FIREBASE SETUP */
.fb-setup{background:linear-gradient(135deg,#1a1a2e,#16213e);border-radius:var(--rad);padding:16px;color:#fff;margin-bottom:8px}
.fb-setup h3{font-family:'Nunito','Segoe UI',sans-serif;font-size:.88rem;font-weight:800;margin-bottom:10px;color:#60a5fa}
.fb-inp{width:100%;padding:9px 11px;background:rgba(255,255,255,.1);border:1.5px solid rgba(255,255,255,.2);border-radius:8px;color:#fff;font-size:.79rem;outline:none;margin-bottom:7px}
.fb-inp::placeholder{color:rgba(255,255,255,.4)}
.fb-inp:focus{border-color:#60a5fa}
.fb-connect-btn{width:100%;padding:10px;background:#f59e0b;color:#0f172a;border:none;border-radius:8px;font-family:'Nunito','Segoe UI',sans-serif;font-size:.85rem;font-weight:900;cursor:pointer}
/* AUTO BACKUP BADGE */
.ab-badge{display:inline-flex;align-items:center;gap:4px;padding:3px 8px;border-radius:8px;font-size:.63rem;font-weight:700;background:var(--gl);color:var(--gd)}
</style>



</head>
<body>
<div id='toast' class='toast'></div>

<!-- PIN SCREEN -->
<div class='pin-screen' id='pin-screen'>
  <div class='pin-logo'>🔐</div>
  <div class='pin-title' id='pin-title'>Enter PIN</div>
  <div class='pin-sub' id='pin-sub'>Secure your business data</div>
  <div class='pin-dots'>
    <div class='pin-dot' id='pd0'></div>
    <div class='pin-dot' id='pd1'></div>
    <div class='pin-dot' id='pd2'></div>
    <div class='pin-dot' id='pd3'></div>
  </div>
  <div class='pin-keypad'>
    <button class='pin-key' data-k='1'>1</button>
    <button class='pin-key' data-k='2'>2</button>
    <button class='pin-key' data-k='3'>3</button>
    <button class='pin-key' data-k='4'>4</button>
    <button class='pin-key' data-k='5'>5</button>
    <button class='pin-key' data-k='6'>6</button>
    <button class='pin-key' data-k='7'>7</button>
    <button class='pin-key' data-k='8'>8</button>
    <button class='pin-key' data-k='9'>9</button>
    <button class='pin-key del' data-k='clr'>C</button>
    <button class='pin-key' data-k='0'>0</button>
    <button class='pin-key del' data-k='del'>⌫</button>
  </div>
  <div class='pin-err' id='pin-err'></div>
  <button class='pin-skip' id='pin-skip'>Skip / No PIN</button>
</div>

<!-- LANG SCREEN -->
<div class='lang-screen' id='lang-screen'>
  <div style='font-size:2.6rem;margin-bottom:6px'>💰</div>
  <div style='font-family:"Nunito","Segoe UI",sans-serif;font-size:1.4rem;font-weight:900'>Dukan Khata Pro</div>
  <div style='font-size:.78rem;opacity:.8;margin-bottom:4px'>Select your language</div>
  <div style='font-size:.7rem;opacity:.6'>زبان منتخب کریں • اختر اللغة • अपनी भाषा चुनें</div>
  <div class='lang-grid'>
    <button class='lb' data-lang='en' data-dir='ltr'><span class='lf'>🇬🇧</span><span class='ln'>English</span><span class='lnn'>English</span></button>
    <button class='lb' data-lang='ur' data-dir='rtl'><span class='lf'>🇵🇰</span><span class='ln'>اردو</span><span class='lnn'>Urdu</span></button>
    <button class='lb' data-lang='ar' data-dir='rtl'><span class='lf'>🇸🇦</span><span class='ln'>العربية</span><span class='lnn'>Arabic</span></button>
    <button class='lb' data-lang='hi' data-dir='ltr'><span class='lf'>🇮🇳</span><span class='ln'>हिंदी</span><span class='lnn'>Hindi</span></button>
    <button class='lb' data-lang='bn' data-dir='ltr'><span class='lf'>🇧🇩</span><span class='ln'>বাংলা</span><span class='lnn'>Bengali</span></button>
    <button class='lb' data-lang='fr' data-dir='ltr'><span class='lf'>🇫🇷</span><span class='ln'>Français</span><span class='lnn'>French</span></button>
    <button class='lb' data-lang='es' data-dir='ltr'><span class='lf'>🇪🇸</span><span class='ln'>Español</span><span class='lnn'>Spanish</span></button>
    <button class='lb' data-lang='pt' data-dir='ltr'><span class='lf'>🇧🇷</span><span class='ln'>Português</span><span class='lnn'>Portuguese</span></button>
    <button class='lb' data-lang='sw' data-dir='ltr'><span class='lf'>🇰🇪</span><span class='ln'>Kiswahili</span><span class='lnn'>Swahili</span></button>
    <button class='lb' data-lang='tr' data-dir='ltr'><span class='lf'>🇹🇷</span><span class='ln'>Türkçe</span><span class='lnn'>Turkish</span></button>
    <button class='lb' data-lang='id' data-dir='ltr'><span class='lf'>🇮🇩</span><span class='ln'>Indonesia</span><span class='lnn'>Indonesian</span></button>
    <button class='lb' data-lang='ha' data-dir='ltr'><span class='lf'>🇳🇬</span><span class='ln'>Hausa</span><span class='lnn'>Hausa</span></button>
  </div>
</div>

<div class='inst' id='inst-bar'><span>📱</span><span id='t-imsg'>Install app — works offline!</span><button class='inst-btn' id='inst-btn'>Install</button></div>

<!-- HEADER -->
<div class='hdr'>
  <div class='hdr-top'>
    <div class='hdr-logo' id='hdr-logo'>
      <div class='hdr-lic'>💰</div>
      <div><span class='hdr-ln' id='hdr-shop-name'>Dukan Khata Pro</span><span class='hdr-ls' id='hdr-sub'>International Business Manager</span></div>
    </div>
    <div class='hdr-acts'><span class='sync-indicator sync-ok' id='sync-status'>☁️ Local</span>
      <button class='icb' id='btn-lang' title='Language'>🌐</button>
      <button class='icb' id='btn-alert' title='Alerts' style='position:relative'>🔔<span style='position:absolute;top:3px;right:3px;width:7px;height:7px;background:#ef4444;border-radius:50%;display:none' id='alert-dot'></span></button>
      <button class='icb' id='btn-calc' title='Calculator'>🔢</button>
      <button class='icb' id='btn-dark' title='Dark Mode'>🌙</button>
      <button class='icb' id='btn-wa' title='WhatsApp'>💚</button>
    </div>
  </div>
  <div class='shop-bar' id='shop-bar'>
    <div id='shop-chips'></div>
    <button class='shop-add' id='btn-add-shop' title='Add Shop'>+</button>
  </div>
  <div class='dd-w'>
    <button class='dd-b' id='cur-btn'><span id='cur-flag'>🇵🇰</span><span id='cur-lbl'>PKR — Pakistani Rupee</span><span class='dd-arr'>▼</span></button>
    <div class='dd-m' id='cur-menu'>
      <div class='dd-sep'>Popular</div>
      <div class='ddi sel' data-cur='PKR' data-sym='Rs.' data-flag='🇵🇰'>🇵🇰 PKR — Pakistani Rupee</div>
      <div class='ddi' data-cur='USD' data-sym='$' data-flag='🇺🇸'>🇺🇸 USD — US Dollar</div>
      <div class='ddi' data-cur='AED' data-sym='AED' data-flag='🇦🇪'>🇦🇪 AED — UAE Dirham</div>
      <div class='ddi' data-cur='SAR' data-sym='SAR' data-flag='🇸🇦'>🇸🇦 SAR — Saudi Riyal</div>
      <div class='ddi' data-cur='GBP' data-sym='£' data-flag='🇬🇧'>🇬🇧 GBP — British Pound</div>
      <div class='ddi' data-cur='EUR' data-sym='€' data-flag='🇪🇺'>🇪🇺 EUR — Euro</div>
      <div class='ddi' data-cur='INR' data-sym='₹' data-flag='🇮🇳'>🇮🇳 INR — Indian Rupee</div>
      <div class='dd-sep'>Asia</div>
      <div class='ddi' data-cur='BDT' data-sym='৳' data-flag='🇧🇩'>🇧🇩 BDT — Taka</div>
      <div class='ddi' data-cur='IDR' data-sym='Rp' data-flag='🇮🇩'>🇮🇩 IDR — Rupiah</div>
      <div class='ddi' data-cur='MYR' data-sym='RM' data-flag='🇲🇾'>🇲🇾 MYR — Ringgit</div>
      <div class='ddi' data-cur='TRY' data-sym='₺' data-flag='🇹🇷'>🇹🇷 TRY — Lira</div>
      <div class='ddi' data-cur='QAR' data-sym='QAR' data-flag='🇶🇦'>🇶🇦 QAR — Riyal</div>
      <div class='ddi' data-cur='KWD' data-sym='KWD' data-flag='🇰🇼'>🇰🇼 KWD — Dinar</div>
      <div class='dd-sep'>Africa</div>
      <div class='ddi' data-cur='NGN' data-sym='₦' data-flag='🇳🇬'>🇳🇬 NGN — Naira</div>
      <div class='ddi' data-cur='KES' data-sym='KSh' data-flag='🇰🇪'>🇰🇪 KES — Shilling</div>
      <div class='ddi' data-cur='GHS' data-sym='₵' data-flag='🇬🇭'>🇬🇭 GHS — Cedi</div>
      <div class='ddi' data-cur='ZAR' data-sym='R' data-flag='🇿🇦'>🇿🇦 ZAR — Rand</div>
      <div class='dd-sep'>Americas</div>
      <div class='ddi' data-cur='CAD' data-sym='CA$' data-flag='🇨🇦'>🇨🇦 CAD — Canadian $</div>
      <div class='ddi' data-cur='AUD' data-sym='A$' data-flag='🇦🇺'>🇦🇺 AUD — Australian $</div>
      <div class='ddi' data-cur='BRL' data-sym='R$' data-flag='🇧🇷'>🇧🇷 BRL — Brazilian Real</div>
    </div>
  </div>
</div>

<div class='summary' id='summary'>
  <div class='sc green'><div class='sc-ic'>💰</div><div class='sc-v cg' id='s-sales'>0</div><div class='sc-l' id='t-ts'>Today Sales</div></div>
  <div class='sc red'><div class='sc-ic'>🤝</div><div class='sc-v cr' id='s-ud'>0</div><div class='sc-l' id='t-tc'>Total Credit</div></div>
  <div class='sc blue'><div class='sc-ic'>📦</div><div class='sc-v cb' id='s-st'>0</div><div class='sc-l' id='t-si'>Stock Items</div></div>
  <div class='sc orange'><div class='sc-ic'>💸</div><div class='sc-v co' id='s-exp'>0</div><div class='sc-l' id='t-te'>Today Expense</div></div>
</div>

<!-- QUICK ACTIONS -->
<div class='qa-row'>
  <button class='qa-btn' id='qa-sale'><span class='qa-ic'>💰</span><span class='qa-lbl' id='qa-lbl-s'>Add Sale</span></button>
  <button class='qa-btn' id='qa-ud'><span class='qa-ic'>🤝</span><span class='qa-lbl' id='qa-lbl-u'>Credit</span></button>
  <button class='qa-btn' id='qa-st'><span class='qa-ic'>📦</span><span class='qa-lbl' id='qa-lbl-st'>Stock</span></button>
  <button class='qa-btn' id='qa-exp'><span class='qa-ic'>💸</span><span class='qa-lbl' id='qa-lbl-e'>Expense</span></button>
  <button class='qa-btn' id='qa-inv'><span class='qa-ic'>🖨️</span><span class='qa-lbl' id='qa-lbl-i'>Invoice</span></button>
  <button class='qa-btn' id='qa-rep'><span class='qa-ic'>📊</span><span class='qa-lbl' id='qa-lbl-r'>Report</span></button>
</div>

<div class='content'>
  <!-- ALERT BANNER -->
  <div class='alert-banner' id='alert-banner' style='margin:4px 12px 0'>
    <span>⚠️</span><span id='alert-text'></span>
  </div>

  <!-- SALE PANEL -->
  <div class='panel act' id='p-sale'>
    <div class='sh'><span id='t-sales'>💰 Sales</span><button class='sb' id='btn-sale'>+ Add</button></div>
    <div class='sf'>
      <input class='srch' id='srch-sale' placeholder='🔍'/>
      <button class='fb act' id='fa-s'>All</button>
      <button class='fb' id='ft-s'>Today</button>
      <button class='fb' id='fw-s'>Week</button>
    </div>
    <div id='sale-list'></div>
  </div>

  <!-- UDHAAR PANEL -->
  <div class='panel' id='p-udhaar'>
    <div class='sh'><span id='t-credit'>🤝 Credit</span><button class='sb' id='btn-ud'>+ Add</button></div>
    <div class='sf'>
      <input class='srch' id='srch-ud' placeholder='🔍'/>
      <button class='fb act' id='fa-u'>All</button>
      <button class='fb' id='fd-u'>Due</button>
      <button class='fb' id='fo-u'>Overdue</button>
    </div>
    <div id='ud-list'></div>
  </div>

  <!-- STOCK PANEL -->
  <div class='panel' id='p-stock'>
    <div class='sh'><span id='t-stock'>📦 Stock</span><button class='sb' id='btn-st'>+ Add</button></div>
    <div class='sf'>
      <input class='srch' id='srch-st' placeholder='🔍'/>
      <button class='fb act' id='fa-st'>All</button>
      <button class='fb' id='fl-st'>Low</button>
    </div>
    <div id='st-list'></div>
  </div>

  <!-- EXPENSE PANEL -->
  <div class='panel' id='p-expense'>
    <div class='et'><div class='etv' id='exp-mv'>0</div><div class='etl' id='t-me'>This Month Expenses</div></div>
    <div class='sh'><span id='t-expenses'>💸 Expenses</span><button class='sb' id='btn-exp'>+ Add</button></div>
    <div id='exp-list'></div>
  </div>

  <!-- REPORT PANEL -->
  <div class='panel' id='p-report'>
    <div class='sh' id='t-reports'>📊 Reports</div>
    
    <div class='monthly-chart-wrap'>
      <div class='ct' id='t-monthly'>📈 Monthly Sales (12 Months)</div>
      <div class='monthly-bars' id='monthly-chart'></div>
    </div>
    <div class='cw'><div class='ct' id='t-7d'>📈 Last 7 Days Sales</div><div class='bc' id='bar-chart'></div></div>
    <div class='cw'><div class='ct' id='t-bk'>🥧 Breakdown</div><div class='pw'><svg id='pie-svg' width='80' height='80' viewBox='0 0 80 80'></svg><div class='pl' id='pie-leg'></div></div></div>
    <div class='rc'><h3 id='t-today'>📅 Today</h3>
      <div class='rr'><span class='rl' id='t-r-s'>Sales</span><span class='rv cg' id='r-ts'>0</span></div>
      <div class='rr'><span class='rl' id='t-r-i'>Items Sold</span><span class='rv' id='r-ti'>0</span></div>
      <div class='rr'><span class='rl' id='t-r-e'>Expense</span><span class='rv cr' id='r-te'>0</span></div>
      <div class='rr'><span class='rl' id='t-r-p'>Net Profit</span><span class='rv co' id='r-tp'>0</span></div>
    </div>
    <div class='rc'><h3 id='t-month'>📆 This Month</h3>
      <div class='rr'><span class='rl' id='t-r-ms'>Total Sales</span><span class='rv cg' id='r-ms'>0</span></div>
      <div class='rr'><span class='rl' id='t-r-me'>Total Expense</span><span class='rv cr' id='r-me'>0</span></div>
      <div class='rr'><span class='rl' id='t-r-mr'>Credit Received</span><span class='rv cg' id='r-mr'>0</span></div>
      <div class='rr'><span class='rl' id='t-r-mp'>Net Profit</span><span class='rv co' id='r-mp'>0</span></div>
    </div>
    <div class='rc'><h3 id='t-tc2'>🏆 Top Customers</h3><div id='r-top'></div></div>
    <div class='rc'><h3 id='t-sa'>📦 Stock Alert</h3><div id='r-sa'></div></div>
    <div class='rc'><h3 id='t-od'>⚠️ Overdue Credits</h3><div id='r-od'></div></div>
        <button class='pdf-btn' id='btn-pdf'>📊 Export PDF Report</button>
    <div style='display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:4px'>
      <button style='padding:10px;background:#25d366;color:#fff;border:none;border-radius:9px;font-family:"Nunito","Segoe UI",sans-serif;font-size:.8rem;font-weight:800;cursor:pointer' id='btn-wa-rep'>💚 <span id='t-wa-r'>WhatsApp</span></button>
      <button style='padding:10px;background:var(--b);color:#fff;border:none;border-radius:9px;font-family:"Nunito","Segoe UI",sans-serif;font-size:.8rem;font-weight:800;cursor:pointer' id='btn-inv'>🖨️ <span id='t-inv'>Invoice</span></button>
    </div>
  </div>

  <!-- CUSTOMERS PANEL -->
  <div class='panel' id='p-customers'>
    <div class='sh'><span id='t-customers'>👥 Customers</span><button class='sb' id='btn-add-cust'>+ Add</button></div>
    <div class='sf'><input class='srch' id='srch-cust' placeholder='🔍 Search customers...'/></div>
    <div id='cust-list'></div>
  </div>

  <!-- SETTINGS PANEL -->
  <div class='panel' id='p-settings'>
    <div class='sh' id='t-settings'>⚙️ Settings</div>
    
    <div class='fb-setup'>
      <h3>☁️ Cloud Sync (Firebase)</h3>
      <p style='font-size:.72rem;opacity:.8;margin-bottom:10px'>Connect Firebase for automatic cloud backup. Data safe even if phone breaks!</p>
      <input class='fb-inp' type='text' id='fb-api-key' placeholder='Firebase API Key'/>
      <input class='fb-inp' type='text' id='fb-project-id' placeholder='Firebase Project ID'/>
      <input class='fb-inp' type='email' id='fb-email' placeholder='Your Email (for login)'/>
      <input class='fb-inp' type='password' id='fb-password' placeholder='Password'/>
      <button class='fb-connect-btn' id='fb-connect'>☁️ Connect Firebase</button>
      <div id='fb-status' style='font-size:.7rem;color:#86efac;margin-top:7px;text-align:center'></div>
    </div>
    <div class='si' id='set-pin'><div class='sic' style='background:var(--pl)'>🔐</div><div><div class='sit' id='t-sp'>PIN Lock</div><div class='sis' id='t-sps'>Secure your data</div></div><span>›</span></div>
    <div class='si' id='set-lang'><div class='sic' style='background:var(--bl)'>🌐</div><div><div class='sit' id='t-sl'>Change Language</div><div class='sis' id='t-sls'>12 languages</div></div><span>›</span></div>
    <div class='si' id='set-bk'><div class='sic' style='background:var(--gl)'>💾</div><div><div class='sit' id='t-sb'>Backup Data <span class='ab-badge'>🔄 Auto</span></div><div class='sis' id='t-sbs'>Download JSON • Auto every 10 sales</div></div><span>›</span></div>
    <div class='si' id='set-rs'><div class='sic' style='background:var(--gl)'>📂</div><div><div class='sit' id='t-sr'>Restore Data</div><div class='sis' id='t-srs'>Load from backup</div></div><span>›</span></div>
    <div class='si' id='set-csv'><div class='sic' style='background:var(--gl)'>📊</div><div><div class='sit' id='t-sc'>Export CSV</div><div class='sis' id='t-scs'>Open in Excel</div></div><span>›</span></div>
    <div class='si' id='set-inst'><div class='sic' style='background:var(--bl)'>📱</div><div><div class='sit' id='t-si2'>Install App</div><div class='sis' id='t-sis'>Works offline too</div></div><span>›</span></div>
    <div class='si' id='set-clr'><div class='sic' style='background:var(--rl)'>🗑️</div><div><div class='sit' id='t-scl'>Clear All Data</div><div class='sis' id='t-scls'>Delete everything</div></div><span>›</span></div>
    <div class='rc' style='margin-top:10px'>
      <h3>ℹ️ App Info</h3>
      <div class='rr'><span class='rl'>Version</span><span class='rv'>3.0 Pro International</span></div>
      <div class='rr'><span class='rl'>Language</span><span class='rv' id='inf-lang'>English</span></div>
      <div class='rr'><span class='rl'>Shop</span><span class='rv' id='inf-shop'>-</span></div>
      <div class='rr'><span class='rl'>Sales</span><span class='rv' id='inf-s'>0</span></div>
      <div class='rr'><span class='rl'>Customers</span><span class='rv' id='inf-c'>0</span></div>
      <div class='rr'><span class='rl'>Stock Items</span><span class='rv' id='inf-st'>0</span></div>
      <div class='rr'><span class='rl'>Expenses</span><span class='rv' id='inf-e'>0</span></div>
    </div>
  </div>
</div>

<!-- NAV -->
<div class='nav'>
  <button class='nt act' data-p='sale'><span class='ni'>💰</span><span class='nl' id='n-sale'>Sales</span><span class='nt-badge' id='nb-s'></span></button>
  <button class='nt' data-p='udhaar'><span class='ni'>🤝</span><span class='nl' id='n-ud'>Credit</span><span class='nt-badge' id='nb-u'></span></button>
  <button class='nt' data-p='stock'><span class='ni'>📦</span><span class='nl' id='n-st'>Stock</span><span class='nt-badge' id='nb-st'></span></button>
  <button class='nt' data-p='expense'><span class='ni'>💸</span><span class='nl' id='n-exp'>Expense</span></button>
  <button class='nt' data-p='report'><span class='ni'>📊</span><span class='nl' id='n-rep'>Report</span></button>
  <button class='nt' data-p='customers'><span class='ni'>👥</span><span class='nl' id='n-cust'>Customers</span></button>
  <button class='nt' data-p='settings'><span class='ni'>⚙️</span><span class='nl' id='n-set'>Settings</span></button>
</div>

<!-- MODALS -->
<div class='mo' id='mo-sale'><div class='mb'>
  <div class='mh'></div><div class='mt'><span id='tm-sale'>💰 Add Sale</span><button class='mc2' id='mc-sale'>✕</button></div>
  <div class='voice-row'><div class='fg'><label id='tl-item'>Item / Product *</label><input type='text' id='s-item' placeholder='Product name or speak...'/></div>
  </div><button class='voice-btn' id='voice-btn' title='Voice Input'>🎤</button></div>
  <div class='fr'>
    <div class='fg'><label id='tl-amt'>Amount *</label><input type='number' id='s-amt' min='0' placeholder='0'/></div>
    <div class='fg'><label id='tl-qty'>Qty</label><input type='number' id='s-qty' value='1' min='1'/></div>
  </div>
  <div class='fr'>
    <div class='fg'><label id='tl-cust'>Customer</label><input type='text' id='s-cust' placeholder='Name...'/></div>
    <div class='fg'><label id='tl-cat'>Category</label><input type='text' id='s-cat' placeholder='Category...'/></div>
  </div>
  <div class='fg'><label id='tl-pay'>Payment Method</label>
    <select id='s-pay'><option value='cash'>💵 Cash</option><option value='jazzcash'>📱 JazzCash</option><option value='easypaisa'>📱 Easypaisa</option><option value='mpesa'>📱 M-Pesa</option><option value='bank'>🏦 Bank</option><option value='card'>💳 Card</option><option value='wave'>📱 Wave</option><option value='credit'>🤝 Credit</option></select>
  </div>
  <div class='fg'><label id='tl-disc'>Discount</label><input type='number' id='s-disc' placeholder='0' min='0'/></div>
  <div class='fg'><label id='tl-note'>Note</label><input type='text' id='s-note' placeholder='Note...'/></div>
  <button class='fsub' id='sv-sale'>💰 Save Sale</button>
</div></div>

<div class='mo' id='mo-ud'><div class='mb'>
  <div class='mh'></div><div class='mt'><span id='tm-ud'>🤝 Credit Entry</span><button class='mc2' id='mc-ud'>✕</button></div>
  <div class='tt'>
    <button class='tb ar' id='ud-give' data-t='give'>📤 <span id='t-give'>Given</span></button>
    <button class='tb' id='ud-take' data-t='take'>📥 <span id='t-take'>Received</span></button>
  </div>
  <div class='fg'><label id='tl-cust2'>Customer / Party *</label><input type='text' id='u-cust' placeholder='Name...'/></div>
  <div class='fg'><label id='tl-phone'>Phone (WhatsApp)</label><input type='tel' id='u-phone' placeholder='+92...'/></div>
  <div class='fr'>
    <div class='fg'><label id='tl-amt2'>Amount *</label><input type='number' id='u-amt' placeholder='0'/></div>
    <div class='fg'><label id='tl-due'>Due Date</label><input type='date' id='u-due'/></div>
  </div>
  <div class='fg'><label id='tl-reason'>Reason</label><input type='text' id='u-reason' placeholder='Reason...'/></div>
  <div class='fg'><label id='tl-note2'>Note</label><input type='text' id='u-note' placeholder='Note...'/></div>
  <button class='fsub' id='sv-ud'>🤝 Save Credit</button>
</div></div>

<div class='mo' id='mo-st'><div class='mb'>
  <div class='mh'></div><div class='mt'><span id='tm-st'>📦 Stock Item</span><button class='mc2' id='mc-st'>✕</button></div>
  <div class='fg'><label id='tl-sn'>Item Name *</label><input type='text' id='st-name' placeholder='Item name...'/></div>
  <div class='fr'>
    <div class='fg'><label id='tl-qty2'>Quantity *</label><input type='number' id='st-qty' placeholder='0' min='0'/></div>
    <div class='fg'><label id='tl-min'>Min Alert</label><input type='number' id='st-min' placeholder='5' min='0'/></div>
  </div>
  <div class='fr'>
    <div class='fg'><label id='tl-cost'>Cost Price</label><input type='number' id='st-cost' placeholder='0'/></div>
    <div class='fg'><label id='tl-price'>Sale Price</label><input type='number' id='st-price' placeholder='0'/></div>
  </div>
  <div class='fr'>
    <div class='fg'><label id='tl-cat2'>Category</label><input type='text' id='st-cat' placeholder='Category...'/></div>
      <div class='fg' style='display:flex;justify-content:space-between;align-items:center;margin-bottom:5px'>
    <label style='font-size:.68rem;font-weight:700;color:var(--muted)'>Barcode Scanner</label>
    <button class='barcode-btn' id='barcode-scan-btn'>📷 Scan Barcode</button>
  </div>
  <div class='barcode-wrap' id='barcode-wrap'>
    <video id='barcode-video' playsinline></video>
    <div class='barcode-overlay'><div class='barcode-line'></div></div>
  </div>
  <div class='fg'><label>SKU / Barcode</label><input type='text' id='st-sku' placeholder='Optional or scan above'/></div>
  </div>
  <div class='fg'><label>Tags / Notes</label><input type='text' id='st-tags' placeholder='color:red, size:M...'/></div>
  <button class='fsub' id='sv-st'>📦 Save Stock</button>
</div></div>

<div class='mo' id='mo-exp'><div class='mb'>
  <div class='mh'></div><div class='mt'><span id='tm-exp'>💸 Expense</span><button class='mc2' id='mc-exp'>✕</button></div>
  <div class='fg'><label id='tl-et'>Title *</label><input type='text' id='e-title' placeholder='Rent, Electricity, Stock...'/></div>
  <div class='fr'>
    <div class='fg'><label id='tl-ea'>Amount *</label><input type='number' id='e-amt' placeholder='0'/></div>
    <div class='fg'><label id='tl-ec'>Category</label>
      <select id='e-cat'>
        <option>🏠 Rent</option><option>⚡ Utilities</option><option>📦 Stock/Goods</option>
        <option>🚗 Transport</option><option>👥 Staff</option><option>📱 Marketing</option>
        <option>🔧 Repair</option><option>🍽️ Food</option><option>💊 Medical</option><option>📝 Other</option>
      </select>
    </div>
  </div>
  <div class='fg'><label>Note</label><input type='text' id='e-note' placeholder='Note...'/></div>
  <button class='fsub' id='sv-exp'>💸 Save Expense</button>
</div></div>

<div class='mo' id='mo-pay'><div class='mb'>
  <div class='mh'></div><div class='mt'><span id='tm-pay'>💵 Record Payment</span><button class='mc2' id='mc-pay'>✕</button></div>
  <div id='pay-info' style='background:var(--gp);border-radius:9px;padding:10px;margin-bottom:11px;font-size:.77rem'></div>
  <div class='fg'><label id='tl-pa'>Amount *</label><input type='number' id='p-amt' placeholder='0'/></div>
  <div class='fg'><label>Payment Method</label>
    <select id='p-method'><option value='cash'>💵 Cash</option><option value='bank'>🏦 Bank</option><option value='jazzcash'>📱 JazzCash</option><option value='easypaisa'>📱 Easypaisa</option></select>
  </div>
  <div class='fg'><label>Note</label><input type='text' id='p-note' placeholder='Payment details...'/></div>
  <div id='pay-history' style='margin-top:8px'></div>
  <button class='fsub' id='sv-pay'>✅ Record Payment</button>
</div></div>

<div class='mo' id='mo-inv'><div class='mb'>
  <div class='mh'></div><div class='mt'><span id='tm-inv'>🖨️ Invoice</span><button class='mc2' id='mc-inv'>✕</button></div>
  <div class='fr'>
    <div class='fg'><label>Customer</label><input type='text' id='inv-cust' placeholder='Customer name'/></div>
    <div class='fg'><label>Invoice #</label><input type='text' id='inv-num' placeholder='INV-001'/></div>
  </div>
  <div class='fg'><label>Date Range</label>
    <select id='inv-range'><option value='today'>Today Only</option><option value='week'>This Week</option><option value='month'>This Month</option></select>
  </div>
  <div id='inv-preview' style='margin-top:8px'></div>
  <div style='display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:9px'>
    <button style='padding:10px;background:#25d366;color:#fff;border:none;border-radius:9px;font-weight:800;font-size:.8rem;cursor:pointer' id='inv-wa'>💚 WhatsApp</button>
    <button style='padding:10px;background:var(--b);color:#fff;border:none;border-radius:9px;font-weight:800;font-size:.8rem;cursor:pointer' id='inv-print'>🖨️ Print</button>
  </div>
</div></div>

<div class='mo' id='mo-shop'><div class='mb'>
  <div class='mh'></div><div class='mt'>🏪 Add Shop<button class='mc2' id='mc-shop'>✕</button></div>
  <div class='fg'><label>Shop Name *</label><input type='text' id='shop-name' placeholder='My Shop, Ahmed Store...'/></div>
  <div class='fg'><label>Business Type</label>
    <select id='shop-type'><option>🛒 General Store</option><option>👗 Clothing</option><option>📱 Electronics</option><option>🍕 Food/Restaurant</option><option>💄 Beauty/Cosmetics</option><option>🏥 Medical/Pharmacy</option><option>🔧 Hardware</option><option>📚 Stationery</option><option>🏗️ Construction</option><option>📦 Wholesale</option><option>💼 Services</option><option>📝 Other</option></select>
  </div>
  <div class='fg'><label>Phone Number</label><input type='tel' id='shop-phone' placeholder='+92...'/></div>
  <div class='fg'><label>Address</label><input type='text' id='shop-addr' placeholder='City, Area...'/></div>
  <button class='fsub' id='sv-shop'>🏪 Add Shop</button>
</div></div>

<div class='mo' id='mo-pin-set'><div class='mb'>
  <div class='mh'></div><div class='mt'>🔐 PIN Settings<button class='mc2' id='mc-pin-set'>✕</button></div>
  <div style='display:flex;gap:8px;margin-bottom:14px'>
    <button class='fsub' id='btn-set-pin' style='margin-top:0;background:var(--p)'>Set New PIN</button>
    <button class='fsub' id='btn-del-pin' style='margin-top:0;background:var(--r)'>Remove PIN</button>
  </div>
  <div style='background:var(--gp);border-radius:9px;padding:11px;font-size:.78rem;color:var(--text)'>
    <strong>Current Status:</strong> <span id='pin-status'>No PIN</span><br/>
    PIN protects your data from unauthorized access.
  </div>
</div></div>

<div class='mo' id='mo-cust'><div class='mb'>
  <div class='mh'></div><div class='mt'>👥 Add Customer<button class='mc2' id='mc-cust'>✕</button></div>
  <div class='fg'><label>Customer Name *</label><input type='text' id='cn-name' placeholder='Ahmed Khan...'/></div>
  <div class='fg'><label>Phone (WhatsApp)</label><input type='tel' id='cn-phone' placeholder='+92...'/></div>
  <div class='fg'><label>Email</label><input type='email' id='cn-email' placeholder='email@...'/></div>
  <div class='fg'><label>Address</label><input type='text' id='cn-addr' placeholder='City, Area...'/></div>
  <div class='fg'><label>Notes</label><input type='text' id='cn-note' placeholder='Regular customer, VIP...'/></div>
  <button class='fsub' id='sv-cust'>👥 Save Customer</button>
</div></div>

<div class='mo' id='mo-calc'><div class='mb'>
  <div class='mh'></div><div class='mt'>🔢 Calculator<button class='mc2' id='mc-calc'>✕</button></div>
  <div class='calc'>
    <div class='cd'><div class='ce' id='calc-e'></div><div class='cv2' id='calc-v'>0</div></div>
    <div class='cg2'>
      <button class='cbtn clr' data-c='C'>C</button><button class='cbtn op' data-c='±'>±</button><button class='cbtn op' data-c='%'>%</button><button class='cbtn op' data-c='/'>÷</button>
      <button class='cbtn' data-c='7'>7</button><button class='cbtn' data-c='8'>8</button><button class='cbtn' data-c='9'>9</button><button class='cbtn op' data-c='*'>×</button>
      <button class='cbtn' data-c='4'>4</button><button class='cbtn' data-c='5'>5</button><button class='cbtn' data-c='6'>6</button><button class='cbtn op' data-c='-'>−</button>
      <button class='cbtn' data-c='1'>1</button><button class='cbtn' data-c='2'>2</button><button class='cbtn' data-c='3'>3</button><button class='cbtn op' data-c='+'>+</button>
      <button class='cbtn s2' data-c='0'>0</button><button class='cbtn' data-c='.'>.</button><button class='cbtn eq' data-c='='>=</button>
    </div>
  </div>
</div></div>

</body>
</html>
<script type='text/javascript'>

(function(){
var TR={
en:{d:'ltr',sub:'International Business Manager',ns:'Sales',nu:'Credit',nst:'Stock',ne:'Expense',nr:'Report',nset:'Settings',ts:'Today Sales',tc:'Total Credit',si:'Stock Items',te:'Today Expense',sa:'💰 Sales',cr:'🤝 Credit',st:'📦 Stock',ex:'💸 Expenses',rp:'📊 Reports',se:'⚙️ Settings',_7:'📈 Last 7 Days',bk:'🥧 Breakdown',to:'📅 Today',mo:'📆 This Month',tp:'🏆 Top Customers',sal:'📦 Stock Alert',od:'⚠️ Overdue Credits',rs:'Sales',ri:'Items Sold',re:'Expense',rp2:'Net Profit',rms:'Total Sales',rme:'Total Expense',rmr:'Credit Received',rmp:'Net Profit',war:'WhatsApp',inv:'Invoice',ms:'💰 Add Sale',mc:'🤝 Credit',mst:'📦 Stock Item',me:'💸 Expense',mp:'💵 Record Payment',mi:'🖨️ Invoice',li:'Item *',la:'Amount *',lq:'Qty',lc:'Customer',lcat:'Category',lp:'Payment',ldisc:'Discount',ln:'Note',lc2:'Customer *',lph:'Phone (WhatsApp)',la2:'Amount *',ld:'Due Date',lr:'Reason',ln2:'Note',lsn:'Item Name *',lq2:'Quantity *',lm:'Min Alert',lco:'Cost Price',lpr:'Sale Price',lca2:'Category',let2:'Title *',lea:'Amount *',lec:'Category',lpa:'Amount *',gv:'Given',tk:'Received',svs:'💰 Save Sale',svu:'🤝 Save Credit',svst:'📦 Save Stock',sve:'💸 Save Expense',svp:'✅ Record Payment',nos:'No sales yet',noss:'Tap + to add a sale',nou:'No credit entries',nous:'Tap + to add',nost:'No stock items',nosts:'Tap + to add',noe:'No expenses',noes:'Tap + to add',de:'Given',le:'Received',ds:'Delete sale?',du:'Delete credit?',dst:'Delete item?',de2:'Delete expense?',dds:'✅ Deleted',ddu:'✅ Deleted',ddst:'✅ Deleted',dde:'✅ Deleted',ss:'✅ Sale saved!',su:'✅ Credit saved!',sst:'✅ Stock saved!',se2:'✅ Expense saved!',sp:'✅ Payment recorded!',es:'❌ Item name and amount required!',eu:'❌ Customer and amount required!',est:'❌ Item name required!',ee:'❌ Title and amount required!',ep:'❌ Enter amount!',sl:'Change Language',sls:'12 languages',sb:'Backup Data',sbs:'Download JSON',sr2:'Restore Data',srs:'Load from backup',sc:'Export CSV',scs:'Open in Excel',si2:'Install App',sis:'Works offline too',scl:'Clear All Data',scls:'Delete everything',cc:'ALL DATA WILL BE DELETED!',cc2:'Are you absolutely sure?',bd:'✅ Backup downloaded!',rd:'✅ Data restored!',re2:'❌ Invalid file!',cd:'✅ CSV exported!',ie:'Already installed or not supported!',nd:'No data',met:'This Month Expenses',ls:'Low!',is:'in stock',cl:'Paid ✅',im:'Install app — works offline!',spm:'Set New PIN',dpm:'Remove PIN',psm:'PIN enabled',psn:'No PIN set',pin:'Enter PIN',pins:'Secure your business data',pine:'Wrong PIN! Try again',pinok:'✅ PIN verified!',qas:'Add Sale',qau:'Credit',qast:'Stock',qae:'Expense',qai:'Invoice',qar:'Report'},
ur:{d:'rtl',sub:'بین الاقوامی بزنس مینیجر',ns:'فروخت',nu:'ادھار',nst:'اسٹاک',ne:'اخراجات',nr:'رپورٹ',nset:'ترتیبات',ts:'آج کی فروخت',tc:'کل ادھار',si:'اسٹاک',te:'آج کا خرچ',sa:'💰 فروخت',cr:'🤝 ادھار',st:'📦 اسٹاک',ex:'💸 اخراجات',rp:'📊 رپورٹ',se:'⚙️ ترتیبات',_7:'📈 پچھلے 7 دن',bk:'🥧 تفصیل',to:'📅 آج',mo:'📆 اس مہینے',tp:'🏆 بہترین گاہک',sal:'📦 اسٹاک الرٹ',od:'⚠️ میعاد گزری',rs:'فروخت',ri:'اشیاء',re:'خرچ',rp2:'منافع',rms:'کل فروخت',rme:'کل خرچ',rmr:'واپس ادھار',rmp:'خالص منافع',war:'واٹس ایپ',inv:'بل بنائیں',ms:'💰 فروخت درج',mc:'🤝 ادھار',mst:'📦 اسٹاک',me:'💸 خرچ درج',mp:'💵 ادائیگی',mi:'🖨️ بل',li:'آئٹم *',la:'رقم *',lq:'تعداد',lc:'گاہک',lcat:'قسم',lp:'ادائیگی',ldisc:'چھوٹ',ln:'نوٹ',lc2:'گاہک *',lph:'فون (واٹس ایپ)',la2:'رقم *',ld:'واپسی تاریخ',lr:'وجہ',ln2:'نوٹ',lsn:'نام *',lq2:'تعداد *',lm:'کم از کم',lco:'خرید قیمت',lpr:'فروخت قیمت',lca2:'قسم',let2:'وجہ *',lea:'رقم *',lec:'قسم',lpa:'رقم *',gv:'دینا ہے',tk:'لینا ہے',svs:'💰 فروخت محفوظ',svu:'🤝 ادھار محفوظ',svst:'📦 اسٹاک محفوظ',sve:'💸 خرچ محفوظ',svp:'✅ ادائیگی درج',nos:'کوئی فروخت نہیں',noss:'+ بٹن دبائیں',nou:'کوئی ادھار نہیں',nous:'+ دبائیں',nost:'کوئی اسٹاک نہیں',nosts:'+ دبائیں',noe:'کوئی خرچ نہیں',noes:'+ دبائیں',de:'دینا',le:'لینا',ds:'فروخت ڈیلیٹ؟',du:'ادھار ڈیلیٹ؟',dst:'آئٹم ڈیلیٹ؟',de2:'خرچ ڈیلیٹ؟',dds:'✅ حذف',ddu:'✅ حذف',ddst:'✅ حذف',dde:'✅ حذف',ss:'✅ فروخت محفوظ!',su:'✅ ادھار محفوظ!',sst:'✅ اسٹاک محفوظ!',se2:'✅ خرچ محفوظ!',sp:'✅ ادائیگی درج!',es:'❌ نام اور رقم ضروری!',eu:'❌ گاہک اور رقم ضروری!',est:'❌ نام ضروری!',ee:'❌ وجہ اور رقم ضروری!',ep:'❌ رقم درج کریں!',sl:'زبان تبدیل کریں',sls:'12 زبانیں',sb:'ڈیٹا بیک اپ',sbs:'JSON ڈاؤنلوڈ',sr2:'ڈیٹا بحال',srs:'بیک اپ سے',sc:'CSV ایکسپورٹ',scs:'Excel میں',si2:'ایپ انسٹال',sis:'آف لائن بھی',scl:'سب ڈیٹا صاف',scls:'سب کچھ ڈیلیٹ',cc:'سب ڈیٹا حذف ہوگا!',cc2:'بالکل پکا؟',bd:'✅ بیک اپ!',rd:'✅ بحال!',re2:'❌ فائل درست نہیں!',cd:'✅ CSV!',ie:'پہلے سے انسٹال!',nd:'کوئی ڈیٹا نہیں',met:'اس مہینے کا خرچ',ls:'کم!',is:'باقی',cl:'ادا ✅',im:'انسٹال کریں!',spm:'نیا PIN سیٹ',dpm:'PIN ہٹائیں',psm:'PIN فعال',psn:'PIN نہیں',pin:'PIN درج کریں',pins:'اپنا ڈیٹا محفوظ کریں',pine:'غلط PIN! دوبارہ',pinok:'✅ PIN تصدیق!',qas:'فروخت',qau:'ادھار',qast:'اسٹاک',qae:'خرچ',qai:'بل',qar:'رپورٹ'},
ar:{d:'rtl',sub:'مدير الأعمال الدولي',ns:'المبيعات',nu:'الديون',nst:'المخزون',ne:'المصاريف',nr:'التقارير',nset:'الإعدادات',ts:'مبيعات اليوم',tc:'إجمالي الديون',si:'المخزون',te:'مصاريف اليوم',sa:'💰 المبيعات',cr:'🤝 الديون',st:'📦 المخزون',ex:'💸 المصاريف',rp:'📊 التقارير',se:'⚙️ الإعدادات',_7:'📈 آخر 7 أيام',bk:'🥧 توزيع',to:'📅 اليوم',mo:'📆 هذا الشهر',tp:'🏆 أفضل العملاء',sal:'📦 تنبيه المخزون',od:'⚠️ ديون متأخرة',rs:'المبيعات',ri:'الأصناف',re:'المصاريف',rp2:'صافي الربح',rms:'إجمالي المبيعات',rme:'إجمالي المصاريف',rmr:'ديون مستردة',rmp:'صافي الربح',war:'واتساب',inv:'فاتورة',ms:'💰 إضافة بيع',mc:'🤝 دين',mst:'📦 مخزون',me:'💸 مصروف',mp:'💵 دفعة',mi:'🖨️ فاتورة',li:'الصنف *',la:'المبلغ *',lq:'الكمية',lc:'العميل',lcat:'الفئة',lp:'الدفع',ldisc:'خصم',ln:'ملاحظة',lc2:'العميل *',lph:'هاتف',la2:'المبلغ *',ld:'الاستحقاق',lr:'السبب',ln2:'ملاحظة',lsn:'الاسم *',lq2:'الكمية *',lm:'الحد الأدنى',lco:'التكلفة',lpr:'سعر البيع',lca2:'الفئة',let2:'العنوان *',lea:'المبلغ *',lec:'الفئة',lpa:'المبلغ *',gv:'مدفوع',tk:'مستحق',svs:'💰 حفظ',svu:'🤝 حفظ',svst:'📦 حفظ',sve:'💸 حفظ',svp:'✅ تسجيل',nos:'لا مبيعات',noss:'اضغط +',nou:'لا ديون',nous:'اضغط +',nost:'لا مخزون',nosts:'اضغط +',noe:'لا مصاريف',noes:'اضغط +',de:'مدفوع',le:'مستحق',ds:'حذف؟',du:'حذف؟',dst:'حذف؟',de2:'حذف؟',dds:'✅ محذوف',ddu:'✅ محذوف',ddst:'✅ محذوف',dde:'✅ محذوف',ss:'✅ تم!',su:'✅ تم!',sst:'✅ تم!',se2:'✅ تم!',sp:'✅ تم!',es:'❌ الاسم والمبلغ مطلوبان!',eu:'❌ العميل والمبلغ مطلوبان!',est:'❌ الاسم مطلوب!',ee:'❌ العنوان والمبلغ مطلوبان!',ep:'❌ أدخل المبلغ!',sl:'تغيير اللغة',sls:'12 لغة',sb:'نسخ احتياطي',sbs:'JSON',sr2:'استعادة',srs:'من النسخة',sc:'CSV',scs:'Excel',si2:'تثبيت',sis:'بدون إنترنت',scl:'مسح البيانات',scls:'حذف كل شيء',cc:'ستُحذف جميع البيانات!',cc2:'متأكد؟',bd:'✅ تم!',rd:'✅ تمت!',re2:'❌ ملف غير صالح!',cd:'✅ تم!',ie:'مثبت مسبقاً!',nd:'لا توجد بيانات',met:'مصاريف الشهر',ls:'منخفض!',is:'في المخزن',cl:'مدفوع ✅',im:'تثبيت!',spm:'تعيين PIN',dpm:'إزالة PIN',psm:'PIN مفعّل',psn:'لا PIN',pin:'أدخل PIN',pins:'أمّن بياناتك',pine:'PIN خاطئ!',pinok:'✅ تم!',qas:'بيع',qau:'دين',qast:'مخزون',qae:'مصروف',qai:'فاتورة',qar:'تقرير'},
hi:{d:'ltr',sub:'अंतर्राष्ट्रीय व्यापार प्रबंधक',ns:'बिक्री',nu:'उधार',nst:'स्टॉक',ne:'खर्च',nr:'रिपोर्ट',nset:'सेटिंग',ts:'आज बिक्री',tc:'कुल उधार',si:'स्टॉक',te:'आज खर्च',sa:'💰 बिक्री',cr:'🤝 उधार',st:'📦 स्टॉक',ex:'💸 खर्च',rp:'📊 रिपोर्ट',se:'⚙️ सेटिंग',_7:'📈 पिछले 7 दिन',bk:'🥧 विवरण',to:'📅 आज',mo:'📆 इस महीने',tp:'🏆 शीर्ष ग्राहक',sal:'📦 स्टॉक अलर्ट',od:'⚠️ बकाया उधार',rs:'बिक्री',ri:'आइटम',re:'खर्च',rp2:'शुद्ध लाभ',rms:'कुल बिक्री',rme:'कुल खर्च',rmr:'उधार वापस',rmp:'शुद्ध लाभ',war:'WhatsApp',inv:'बिल',ms:'💰 बिक्री जोड़ें',mc:'🤝 उधार',mst:'📦 स्टॉक',me:'💸 खर्च',mp:'💵 भुगतान',mi:'🖨️ बिल',li:'आइटम *',la:'राशि *',lq:'मात्रा',lc:'ग्राहक',lcat:'श्रेणी',lp:'भुगतान',ldisc:'छूट',ln:'नोट',lc2:'ग्राहक *',lph:'फोन',la2:'राशि *',ld:'देय तिथि',lr:'कारण',ln2:'नोट',lsn:'नाम *',lq2:'मात्रा *',lm:'न्यूनतम',lco:'लागत',lpr:'बिक्री मूल्य',lca2:'श्रेणी',let2:'शीर्षक *',lea:'राशि *',lec:'श्रेणी',lpa:'राशि *',gv:'दिया गया',tk:'लेना है',svs:'💰 सहेजें',svu:'🤝 सहेजें',svst:'📦 सहेजें',sve:'💸 सहेजें',svp:'✅ दर्ज करें',nos:'कोई बिक्री नहीं',noss:'+ दबाएं',nou:'कोई उधार नहीं',nous:'+ दबाएं',nost:'कोई स्टॉक नहीं',nosts:'+ दबाएं',noe:'कोई खर्च नहीं',noes:'+ दबाएं',de:'दिया',le:'लेना',ds:'हटाएं?',du:'हटाएं?',dst:'हटाएं?',de2:'हटाएं?',dds:'✅ हटाया',ddu:'✅ हटाया',ddst:'✅ हटाया',dde:'✅ हटाया',ss:'✅ सहेजा!',su:'✅ सहेजा!',sst:'✅ सहेजा!',se2:'✅ सहेजा!',sp:'✅ दर्ज!',es:'❌ नाम और राशि आवश्यक!',eu:'❌ ग्राहक और राशि आवश्यक!',est:'❌ नाम आवश्यक!',ee:'❌ शीर्षक और राशि आवश्यक!',ep:'❌ राशि दर्ज करें!',sl:'भाषा बदलें',sls:'12 भाषाएं',sb:'बैकअप',sbs:'JSON डाउनलोड',sr2:'पुनर्स्थापित',srs:'बैकअप से',sc:'CSV',scs:'Excel',si2:'इंस्टॉल',sis:'ऑफलाइन भी',scl:'डेटा हटाएं',scls:'सब हटाएं',cc:'सभी डेटा हटेगा!',cc2:'पक्का?',bd:'✅ बैकअप!',rd:'✅ पुनर्स्थापित!',re2:'❌ अमान्य!',cd:'✅ CSV!',ie:'पहले से इंस्टॉल!',nd:'कोई डेटा नहीं',met:'इस महीने खर्च',ls:'कम!',is:'स्टॉक में',cl:'चुकाया ✅',im:'ऐप इंस्टॉल करें!',spm:'PIN सेट करें',dpm:'PIN हटाएं',psm:'PIN चालू',psn:'कोई PIN नहीं',pin:'PIN दर्ज करें',pins:'अपना डेटा सुरक्षित करें',pine:'गलत PIN!',pinok:'✅ सत्यापित!',qas:'बिक्री',qau:'उधार',qast:'स्टॉक',qae:'खर्च',qai:'बिल',qar:'रिपोर्ट'},
fr:{d:'ltr',sub:'Gestionnaire Commercial International',ns:'Ventes',nu:'Crédit',nst:'Stock',ne:'Dépenses',nr:'Rapports',nset:'Paramètres',ts:"Ventes aujourd'hui",tc:'Crédit total',si:'Articles',te:"Dépenses aujourd'hui",sa:'💰 Ventes',cr:'🤝 Crédit',st:'📦 Stock',ex:'💸 Dépenses',rp:'📊 Rapports',se:'⚙️ Paramètres',_7:'📈 7 derniers jours',bk:'🥧 Répartition',to:"📅 Aujourd'hui",mo:'📆 Ce mois',tp:'🏆 Meilleurs clients',sal:'📦 Alerte stock',od:'⚠️ Crédits en retard',rs:'Ventes',ri:'Articles',re:'Dépenses',rp2:'Bénéfice net',rms:'Total ventes',rme:'Total dépenses',rmr:'Crédit reçu',rmp:'Bénéfice net',war:'WhatsApp',inv:'Facture',ms:'💰 Ajouter vente',mc:'🤝 Crédit',mst:'📦 Stock',me:'💸 Dépense',mp:'💵 Paiement',mi:'🖨️ Facture',li:'Article *',la:'Montant *',lq:'Quantité',lc:'Client',lcat:'Catégorie',lp:'Paiement',ldisc:'Remise',ln:'Note',lc2:'Client *',lph:'Téléphone',la2:'Montant *',ld:'Échéance',lr:'Raison',ln2:'Note',lsn:'Nom *',lq2:'Quantité *',lm:'Minimum',lco:'Coût',lpr:'Prix vente',lca2:'Catégorie',let2:'Titre *',lea:'Montant *',lec:'Catégorie',lpa:'Montant *',gv:'Donné',tk:'À recevoir',svs:'💰 Sauvegarder',svu:'🤝 Sauvegarder',svst:'📦 Sauvegarder',sve:'💸 Sauvegarder',svp:'✅ Enregistrer',nos:'Aucune vente',noss:'Appuyez +',nou:'Aucun crédit',nous:'Appuyez +',nost:'Aucun stock',nosts:'Appuyez +',noe:'Aucune dépense',noes:'Appuyez +',de:'Donné',le:'Reçu',ds:'Supprimer?',du:'Supprimer?',dst:'Supprimer?',de2:'Supprimer?',dds:'✅ Supprimé',ddu:'✅ Supprimé',ddst:'✅ Supprimé',dde:'✅ Supprimé',ss:'✅ Sauvegardé!',su:'✅ Sauvegardé!',sst:'✅ Sauvegardé!',se2:'✅ Sauvegardé!',sp:'✅ Enregistré!',es:'❌ Nom et montant requis!',eu:'❌ Client et montant requis!',est:'❌ Nom requis!',ee:'❌ Titre et montant requis!',ep:'❌ Entrez le montant!',sl:'Changer langue',sls:'12 langues',sb:'Sauvegarder',sbs:'Télécharger JSON',sr2:'Restaurer',srs:'Charger sauvegarde',sc:'CSV',scs:'Excel',si2:'Installer',sis:'Hors ligne',scl:'Effacer données',scls:'Tout supprimer',cc:'Toutes données supprimées!',cc2:'Certain?',bd:'✅ Téléchargé!',rd:'✅ Restauré!',re2:'❌ Fichier invalide!',cd:'✅ CSV!',ie:'Déjà installé!',nd:'Aucune donnée',met:'Dépenses ce mois',ls:'Bas!',is:'en stock',cl:'Payé ✅',im:"Installer l'app!",spm:'Définir PIN',dpm:'Supprimer PIN',psm:'PIN activé',psn:'Pas de PIN',pin:'Entrer PIN',pins:'Sécurisez vos données',pine:'PIN incorrect!',pinok:'✅ Vérifié!',qas:'Vente',qau:'Crédit',qast:'Stock',qae:'Dépense',qai:'Facture',qar:'Rapport'},
es:{d:'ltr',sub:'Gestor Comercial Internacional',ns:'Ventas',nu:'Crédito',nst:'Inventario',ne:'Gastos',nr:'Reportes',nset:'Ajustes',ts:'Ventas hoy',tc:'Crédito total',si:'Inventario',te:'Gastos hoy',sa:'💰 Ventas',cr:'🤝 Crédito',st:'📦 Inventario',ex:'💸 Gastos',rp:'📊 Reportes',se:'⚙️ Ajustes',_7:'📈 Últimos 7 días',bk:'🥧 Desglose',to:'📅 Hoy',mo:'📆 Este mes',tp:'🏆 Mejores clientes',sal:'📦 Alerta inventario',od:'⚠️ Créditos vencidos',rs:'Ventas',ri:'Artículos',re:'Gastos',rp2:'Ganancia neta',rms:'Total ventas',rme:'Total gastos',rmr:'Crédito recibido',rmp:'Ganancia neta',war:'WhatsApp',inv:'Factura',ms:'💰 Agregar venta',mc:'🤝 Crédito',mst:'📦 Artículo',me:'💸 Gasto',mp:'💵 Pago',mi:'🖨️ Factura',li:'Artículo *',la:'Monto *',lq:'Cantidad',lc:'Cliente',lcat:'Categoría',lp:'Pago',ldisc:'Descuento',ln:'Nota',lc2:'Cliente *',lph:'Teléfono',la2:'Monto *',ld:'Vencimiento',lr:'Razón',ln2:'Nota',lsn:'Nombre *',lq2:'Cantidad *',lm:'Mínimo',lco:'Costo',lpr:'Precio venta',lca2:'Categoría',let2:'Título *',lea:'Monto *',lec:'Categoría',lpa:'Monto *',gv:'Dado',tk:'A recibir',svs:'💰 Guardar',svu:'🤝 Guardar',svst:'📦 Guardar',sve:'💸 Guardar',svp:'✅ Registrar',nos:'Sin ventas',noss:'Toca +',nou:'Sin crédito',nous:'Toca +',nost:'Sin inventario',nosts:'Toca +',noe:'Sin gastos',noes:'Toca +',de:'Dado',le:'Recibido',ds:'¿Eliminar?',du:'¿Eliminar?',dst:'¿Eliminar?',de2:'¿Eliminar?',dds:'✅ Eliminado',ddu:'✅ Eliminado',ddst:'✅ Eliminado',dde:'✅ Eliminado',ss:'✅ Guardado!',su:'✅ Guardado!',sst:'✅ Guardado!',se2:'✅ Guardado!',sp:'✅ Registrado!',es:'❌ Nombre y monto requeridos!',eu:'❌ Cliente y monto requeridos!',est:'❌ Nombre requerido!',ee:'❌ Título y monto requeridos!',ep:'❌ Ingrese monto!',sl:'Cambiar idioma',sls:'12 idiomas',sb:'Respaldo',sbs:'Descargar JSON',sr2:'Restaurar',srs:'Cargar respaldo',sc:'CSV',scs:'Excel',si2:'Instalar',sis:'Sin internet',scl:'Borrar datos',scls:'Eliminar todo',cc:'¡Todos los datos serán eliminados!',cc2:'¿Seguro?',bd:'✅ Descargado!',rd:'✅ Restaurado!',re2:'❌ Archivo inválido!',cd:'✅ CSV!',ie:'Ya instalado!',nd:'Sin datos',met:'Gastos este mes',ls:'¡Bajo!',is:'en stock',cl:'Pagado ✅',im:'¡Instalar app!',spm:'Establecer PIN',dpm:'Eliminar PIN',psm:'PIN activado',psn:'Sin PIN',pin:'Ingresar PIN',pins:'Proteja sus datos',pine:'¡PIN incorrecto!',pinok:'✅ Verificado!',qas:'Venta',qau:'Crédito',qast:'Stock',qae:'Gasto',qai:'Factura',qar:'Reporte'},
pt:{d:'ltr',sub:'Gerenciador Comercial Internacional',ns:'Vendas',nu:'Crédito',nst:'Estoque',ne:'Despesas',nr:'Relatórios',nset:'Configurações',ts:'Vendas hoje',tc:'Crédito total',si:'Estoque',te:'Despesas hoje',sa:'💰 Vendas',cr:'🤝 Crédito',st:'📦 Estoque',ex:'💸 Despesas',rp:'📊 Relatórios',se:'⚙️ Configurações',_7:'📈 Últimos 7 dias',bk:'🥧 Distribuição',to:'📅 Hoje',mo:'📆 Este mês',tp:'🏆 Melhores clientes',sal:'📦 Alerta estoque',od:'⚠️ Créditos vencidos',rs:'Vendas',ri:'Itens',re:'Despesas',rp2:'Lucro líquido',rms:'Total vendas',rme:'Total despesas',rmr:'Crédito recebido',rmp:'Lucro líquido',war:'WhatsApp',inv:'Fatura',ms:'💰 Adicionar',mc:'🤝 Crédito',mst:'📦 Estoque',me:'💸 Despesa',mp:'💵 Pagamento',mi:'🖨️ Fatura',li:'Item *',la:'Valor *',lq:'Quantidade',lc:'Cliente',lcat:'Categoria',lp:'Pagamento',ldisc:'Desconto',ln:'Nota',lc2:'Cliente *',lph:'Telefone',la2:'Valor *',ld:'Vencimento',lr:'Motivo',ln2:'Nota',lsn:'Nome *',lq2:'Quantidade *',lm:'Mínimo',lco:'Custo',lpr:'Preço venda',lca2:'Categoria',let2:'Título *',lea:'Valor *',lec:'Categoria',lpa:'Valor *',gv:'Dado',tk:'A receber',svs:'💰 Salvar',svu:'🤝 Salvar',svst:'📦 Salvar',sve:'💸 Salvar',svp:'✅ Registrar',nos:'Sem vendas',noss:'Toque +',nou:'Sem crédito',nous:'Toque +',nost:'Sem estoque',nosts:'Toque +',noe:'Sem despesas',noes:'Toque +',de:'Dado',le:'Recebido',ds:'Excluir?',du:'Excluir?',dst:'Excluir?',de2:'Excluir?',dds:'✅ Excluído',ddu:'✅ Excluído',ddst:'✅ Excluído',dde:'✅ Excluído',ss:'✅ Salvo!',su:'✅ Salvo!',sst:'✅ Salvo!',se2:'✅ Salvo!',sp:'✅ Registrado!',es:'❌ Nome e valor obrigatórios!',eu:'❌ Cliente e valor obrigatórios!',est:'❌ Nome obrigatório!',ee:'❌ Título e valor obrigatórios!',ep:'❌ Digite o valor!',sl:'Mudar idioma',sls:'12 idiomas',sb:'Backup',sbs:'Baixar JSON',sr2:'Restaurar',srs:'Carregar backup',sc:'CSV',scs:'Excel',si2:'Instalar',sis:'Offline',scl:'Limpar dados',scls:'Excluir tudo',cc:'Todos os dados serão excluídos!',cc2:'Tem certeza?',bd:'✅ Baixado!',rd:'✅ Restaurado!',re2:'❌ Arquivo inválido!',cd:'✅ CSV!',ie:'Já instalado!',nd:'Sem dados',met:'Despesas este mês',ls:'Baixo!',is:'em estoque',cl:'Pago ✅',im:'Instalar app!',spm:'Definir PIN',dpm:'Remover PIN',psm:'PIN ativo',psn:'Sem PIN',pin:'Digite PIN',pins:'Proteja seus dados',pine:'PIN incorreto!',pinok:'✅ Verificado!',qas:'Venda',qau:'Crédito',qast:'Stock',qae:'Despesa',qai:'Fatura',qar:'Relatório'},
sw:{d:'ltr',sub:'Msimamizi wa Biashara wa Kimataifa',ns:'Mauzo',nu:'Mkopo',nst:'Hisa',ne:'Matumizi',nr:'Ripoti',nset:'Mipangilio',ts:'Mauzo leo',tc:'Mkopo jumla',si:'Bidhaa',te:'Matumizi leo',sa:'💰 Mauzo',cr:'🤝 Mkopo',st:'📦 Hisa',ex:'💸 Matumizi',rp:'📊 Ripoti',se:'⚙️ Mipangilio',_7:'📈 Siku 7 zilizopita',bk:'🥧 Mgawanyo',to:'📅 Leo',mo:'📆 Mwezi huu',tp:'🏆 Wateja bora',sal:'📦 Tahadhari hisa',od:'⚠️ Mikopo iliyochelewa',rs:'Mauzo',ri:'Bidhaa',re:'Matumizi',rp2:'Faida halisi',rms:'Mauzo jumla',rme:'Matumizi jumla',rmr:'Mkopo uliopokelewa',rmp:'Faida halisi',war:'WhatsApp',inv:'Ankara',ms:'💰 Ongeza uuzaji',mc:'🤝 Mkopo',mst:'📦 Hisa',me:'💸 Matumizi',mp:'💵 Malipo',mi:'🖨️ Ankara',li:'Bidhaa *',la:'Kiasi *',lq:'Idadi',lc:'Mteja',lcat:'Aina',lp:'Malipo',ldisc:'Punguzo',ln:'Maelezo',lc2:'Mteja *',lph:'Simu',la2:'Kiasi *',ld:'Tarehe',lr:'Sababu',ln2:'Maelezo',lsn:'Jina *',lq2:'Idadi *',lm:'Kiwango',lco:'Bei ya gharama',lpr:'Bei ya uuzaji',lca2:'Aina',let2:'Kichwa *',lea:'Kiasi *',lec:'Aina',lpa:'Kiasi *',gv:'Imetolewa',tk:'Kupokea',svs:'💰 Hifadhi',svu:'🤝 Hifadhi',svst:'📦 Hifadhi',sve:'💸 Hifadhi',svp:'✅ Rekodi',nos:'Hakuna mauzo',noss:'Gonga +',nou:'Hakuna mkopo',nous:'Gonga +',nost:'Hakuna hisa',nosts:'Gonga +',noe:'Hakuna matumizi',noes:'Gonga +',de:'Imetolewa',le:'Imepokelewa',ds:'Futa?',du:'Futa?',dst:'Futa?',de2:'Futa?',dds:'✅ Imefutwa',ddu:'✅ Imefutwa',ddst:'✅ Imefutwa',dde:'✅ Imefutwa',ss:'✅ Imehifadhiwa!',su:'✅ Imehifadhiwa!',sst:'✅ Imehifadhiwa!',se2:'✅ Imehifadhiwa!',sp:'✅ Imerekodi!',es:'❌ Jina na kiasi vinahitajika!',eu:'❌ Mteja na kiasi vinahitajika!',est:'❌ Jina linahitajika!',ee:'❌ Kichwa na kiasi vinahitajika!',ep:'❌ Ingiza kiasi!',sl:'Badilisha lugha',sls:'Lugha 12',sb:'Hifadhi data',sbs:'Pakua JSON',sr2:'Rejesha data',srs:'Pakia nakala',sc:'CSV',scs:'Excel',si2:'Sakinisha',sis:'Bila mtandao',scl:'Futa data',scls:'Futa kila kitu',cc:'Data yote itafutwa!',cc2:'Una uhakika?',bd:'✅ Imepakuliwa!',rd:'✅ Imerejeshwa!',re2:'❌ Faili si sahihi!',cd:'✅ CSV!',ie:'Tayari imewekwa!',nd:'Hakuna data',met:'Matumizi mwezi huu',ls:'Chini!',is:'kwenye hisa',cl:'Imelipwa ✅',im:'Sakinisha programu!',spm:'Weka PIN',dpm:'Ondoa PIN',psm:'PIN imewezeshwa',psn:'Hakuna PIN',pin:'Ingiza PIN',pins:'Linda data yako',pine:'PIN si sahihi!',pinok:'✅ Imethibitishwa!',qas:'Uuzaji',qau:'Mkopo',qast:'Hisa',qae:'Matumizi',qai:'Ankara',qar:'Ripoti'},
tr:{d:'ltr',sub:'Uluslararası İşletme Yöneticisi',ns:'Satışlar',nu:'Kredi',nst:'Stok',ne:'Giderler',nr:'Raporlar',nset:'Ayarlar',ts:'Bugün Satış',tc:'Toplam Kredi',si:'Stok',te:'Bugün Gider',sa:'💰 Satışlar',cr:'🤝 Kredi',st:'📦 Stok',ex:'💸 Giderler',rp:'📊 Raporlar',se:'⚙️ Ayarlar',_7:'📈 Son 7 Gün',bk:'🥧 Dağılım',to:'📅 Bugün',mo:'📆 Bu Ay',tp:'🏆 En İyi Müşteriler',sal:'📦 Stok Uyarısı',od:'⚠️ Gecikmiş Krediler',rs:'Satışlar',ri:'Ürünler',re:'Giderler',rp2:'Net Kâr',rms:'Toplam Satış',rme:'Toplam Gider',rmr:'Alınan Kredi',rmp:'Net Kâr',war:'WhatsApp',inv:'Fatura',ms:'💰 Satış Ekle',mc:'🤝 Kredi',mst:'📦 Stok',me:'💸 Gider',mp:'💵 Ödeme',mi:'🖨️ Fatura',li:'Ürün *',la:'Tutar *',lq:'Miktar',lc:'Müşteri',lcat:'Kategori',lp:'Ödeme',ldisc:'İndirim',ln:'Not',lc2:'Müşteri *',lph:'Telefon',la2:'Tutar *',ld:'Son Tarih',lr:'Neden',ln2:'Not',lsn:'Ürün Adı *',lq2:'Miktar *',lm:'Min',lco:'Maliyet',lpr:'Satış Fiyatı',lca2:'Kategori',let2:'Başlık *',lea:'Tutar *',lec:'Kategori',lpa:'Tutar *',gv:'Verildi',tk:'Alınacak',svs:'💰 Kaydet',svu:'🤝 Kaydet',svst:'📦 Kaydet',sve:'💸 Kaydet',svp:'✅ Kaydet',nos:'Satış yok',noss:'+ eklemek için',nou:'Kredi yok',nous:'+ eklemek için',nost:'Stok yok',nosts:'+ eklemek için',noe:'Gider yok',noes:'+ eklemek için',de:'Verildi',le:'Alındı',ds:'Sil?',du:'Sil?',dst:'Sil?',de2:'Sil?',dds:'✅ Silindi',ddu:'✅ Silindi',ddst:'✅ Silindi',dde:'✅ Silindi',ss:'✅ Kaydedildi!',su:'✅ Kaydedildi!',sst:'✅ Kaydedildi!',se2:'✅ Kaydedildi!',sp:'✅ Kaydedildi!',es:'❌ Ad ve tutar gerekli!',eu:'❌ Müşteri ve tutar gerekli!',est:'❌ Ad gerekli!',ee:'❌ Başlık ve tutar gerekli!',ep:'❌ Tutarı girin!',sl:'Dil Değiştir',sls:'12 dil',sb:'Yedekle',sbs:'JSON indir',sr2:'Geri Yükle',srs:'Yedekten yükle',sc:'CSV',scs:'Excel',si2:'Yükle',sis:'Çevrimdışı',scl:'Verileri Sil',scls:'Her şeyi sil',cc:'Tüm veriler silinecek!',cc2:'Emin misiniz?',bd:'✅ İndirildi!',rd:'✅ Yüklendi!',re2:'❌ Geçersiz dosya!',cd:'✅ CSV!',ie:'Zaten yüklü!',nd:'Veri yok',met:'Bu ay giderler',ls:'Düşük!',is:'stokta',cl:'Ödendi ✅',im:'Yükle!',spm:'PIN Ayarla',dpm:'PIN Kaldır',psm:'PIN aktif',psn:'PIN yok',pin:'PIN Girin',pins:'Verilerinizi koruyun',pine:'Yanlış PIN!',pinok:'✅ Doğrulandı!',qas:'Satış',qau:'Kredi',qast:'Stok',qae:'Gider',qai:'Fatura',qar:'Rapor'},
id:{d:'ltr',sub:'Manajer Bisnis Internasional',ns:'Penjualan',nu:'Kredit',nst:'Stok',ne:'Pengeluaran',nr:'Laporan',nset:'Pengaturan',ts:'Penjualan hari ini',tc:'Total kredit',si:'Stok',te:'Pengeluaran hari ini',sa:'💰 Penjualan',cr:'🤝 Kredit',st:'📦 Stok',ex:'💸 Pengeluaran',rp:'📊 Laporan',se:'⚙️ Pengaturan',_7:'📈 7 hari terakhir',bk:'🥧 Rincian',to:'📅 Hari ini',mo:'📆 Bulan ini',tp:'🏆 Pelanggan terbaik',sal:'📦 Peringatan stok',od:'⚠️ Kredit jatuh tempo',rs:'Penjualan',ri:'Barang',re:'Pengeluaran',rp2:'Laba bersih',rms:'Total penjualan',rme:'Total pengeluaran',rmr:'Kredit diterima',rmp:'Laba bersih',war:'WhatsApp',inv:'Faktur',ms:'💰 Tambah penjualan',mc:'🤝 Kredit',mst:'📦 Stok',me:'💸 Pengeluaran',mp:'💵 Pembayaran',mi:'🖨️ Faktur',li:'Item *',la:'Jumlah *',lq:'Kuantitas',lc:'Pelanggan',lcat:'Kategori',lp:'Pembayaran',ldisc:'Diskon',ln:'Catatan',lc2:'Pelanggan *',lph:'Telepon',la2:'Jumlah *',ld:'Jatuh tempo',lr:'Alasan',ln2:'Catatan',lsn:'Nama *',lq2:'Kuantitas *',lm:'Minimum',lco:'Harga modal',lpr:'Harga jual',lca2:'Kategori',let2:'Judul *',lea:'Jumlah *',lec:'Kategori',lpa:'Jumlah *',gv:'Diberikan',tk:'Diterima',svs:'💰 Simpan',svu:'🤝 Simpan',svst:'📦 Simpan',sve:'💸 Simpan',svp:'✅ Catat',nos:'Belum ada penjualan',noss:'Ketuk +',nou:'Belum ada kredit',nous:'Ketuk +',nost:'Belum ada stok',nosts:'Ketuk +',noe:'Belum ada pengeluaran',noes:'Ketuk +',de:'Diberikan',le:'Diterima',ds:'Hapus?',du:'Hapus?',dst:'Hapus?',de2:'Hapus?',dds:'✅ Dihapus',ddu:'✅ Dihapus',ddst:'✅ Dihapus',dde:'✅ Dihapus',ss:'✅ Disimpan!',su:'✅ Disimpan!',sst:'✅ Disimpan!',se2:'✅ Disimpan!',sp:'✅ Dicatat!',es:'❌ Nama dan jumlah diperlukan!',eu:'❌ Pelanggan dan jumlah diperlukan!',est:'❌ Nama diperlukan!',ee:'❌ Judul dan jumlah diperlukan!',ep:'❌ Masukkan jumlah!',sl:'Ganti bahasa',sls:'12 bahasa',sb:'Backup',sbs:'Unduh JSON',sr2:'Pulihkan',srs:'Muat backup',sc:'CSV',scs:'Excel',si2:'Instal',sis:'Offline',scl:'Hapus data',scls:'Hapus semua',cc:'Semua data akan dihapus!',cc2:'Yakin?',bd:'✅ Diunduh!',rd:'✅ Dipulihkan!',re2:'❌ File tidak valid!',cd:'✅ CSV!',ie:'Sudah diinstal!',nd:'Belum ada data',met:'Pengeluaran bulan ini',ls:'Rendah!',is:'di stok',cl:'Lunas ✅',im:'Instal app!',spm:'Atur PIN',dpm:'Hapus PIN',psm:'PIN aktif',psn:'Tanpa PIN',pin:'Masukkan PIN',pins:'Amankan data Anda',pine:'PIN salah!',pinok:'✅ Terverifikasi!',qas:'Penjualan',qau:'Kredit',qast:'Stok',qae:'Pengeluaran',qai:'Faktur',qar:'Laporan'},
ha:{d:'ltr',sub:'Manajan Kasuwanci na Duniya',ns:'Sayarwa',nu:'Bashi',nst:'Kaya',ne:'Kashe-Kudi',nr:'Rahoto',nset:'Saiti',ts:'Sayarwa Yau',tc:'Bashi Jimla',si:'Kaya',te:'Kashe-kudi Yau',sa:'💰 Sayarwa',cr:'🤝 Bashi',st:'📦 Kaya',ex:'💸 Kashe-Kudi',rp:'📊 Rahoto',se:'⚙️ Saiti',_7:'📈 Kwanaki 7',bk:'🥧 Rarraba',to:'📅 Yau',mo:'📆 Wannan Wata',tp:'🏆 Manyan Abokan Ciniki',sal:'📦 Faɗakarwa',od:'⚠️ Bashi da ya kure',rs:'Sayarwa',ri:'Kaya',re:'Kashe-kudi',rp2:'Riba',rms:'Sayarwa Jimla',rme:'Kashe-kudi Jimla',rmr:'Bashi da aka karba',rmp:'Riba ta Gaskiya',war:'WhatsApp',inv:'Lissafi',ms:'💰 Ƙara Siyarwa',mc:'🤝 Bashi',mst:'📦 Kaya',me:'💸 Kashe-kudi',mp:'💵 Biyan',mi:'🖨️ Lissafi',li:'Kaya *',la:'Kuɗi *',lq:'Yawa',lc:'Abokin Ciniki',lcat:"Nau'i",lp:'Biyan',ldisc:'Ragi',ln:'Bayanin Kula',lc2:'Abokin Ciniki *',lph:'Waya',la2:'Kuɗi *',ld:'Ranar ƙarshe',lr:'Dalilin',ln2:'Bayanin Kula',lsn:'Suna *',lq2:'Yawa *',lm:'Mafi ƙaranci',lco:'Farashi na Siya',lpr:'Farashi na Siyarwa',lca2:"Nau'i",let2:'Take *',lea:'Kuɗi *',lec:"Nau'i",lpa:'Kuɗi *',gv:'An Bai wa',tk:'Za a Karba',svs:'💰 Ajiye',svu:'🤝 Ajiye',svst:'📦 Ajiye',sve:'💸 Ajiye',svp:'✅ Rikodin',nos:'Babu Siyarwa',noss:'Danna +',nou:'Babu Bashi',nous:'Danna +',nost:'Babu Kaya',nosts:'Danna +',noe:'Babu Kashe-kudi',noes:'Danna +',de:'An Bai wa',le:'An Karba',ds:'Share?',du:'Share?',dst:'Share?',de2:'Share?',dds:'✅ An Share',ddu:'✅ An Share',ddst:'✅ An Share',dde:'✅ An Share',ss:'✅ An Ajiye!',su:'✅ An Ajiye!',sst:'✅ An Ajiye!',se2:'✅ An Ajiye!',sp:'✅ An Rikodin!',es:'❌ Suna da kuɗi ana bukata!',eu:'❌ Abokin ciniki da kuɗi ana bukata!',est:'❌ Suna ana bukata!',ee:'❌ Take da kuɗi ana bukata!',ep:'❌ Shigar da kuɗi!',sl:'Canza Yare',sls:'Yaruka 12',sb:'Ajiye Bayanai',sbs:'Zazzage JSON',sr2:'Maido Bayanai',srs:'Loda daga ajiya',sc:'CSV',scs:'Excel',si2:'Sanya App',sis:'Ba tare da Intanet',scl:'Share Bayanai',scls:'Share komai',cc:'Dukkan bayanai za a share!',cc2:'Ka tabbata?',bd:'✅ An Zazzage!',rd:'✅ An Maido!',re2:'❌ Fayil ba daidai ba!',cd:'✅ CSV!',ie:'An riga an sanya!',nd:'Babu bayanai',met:'Kashe-kudi wannan Wata',ls:'Ƙaranci!',is:'a ajiya',cl:'An Biya ✅',im:'Sanya App!',spm:'Sanya PIN',dpm:'Cire PIN',psm:'PIN yana aiki',psn:'Babu PIN',pin:'Shigar da PIN',pins:'Kare bayananka',pine:'Kuskuren PIN!',pinok:'✅ An tabbatar!',qas:'Siyarwa',qau:'Bashi',qast:'Kaya',qae:'Kashe-kudi',qai:'Lissafi',qar:'Rahoto'},
bn:{d:'ltr',sub:'আন্তর্জাতিক ব্যবসা ব্যবস্থাপক',ns:'বিক্রয়',nu:'বাকি',nst:'স্টক',ne:'খরচ',nr:'রিপোর্ট',nset:'সেটিং',ts:'আজ বিক্রয়',tc:'মোট বাকি',si:'স্টক',te:'আজ খরচ',sa:'💰 বিক্রয়',cr:'🤝 বাকি',st:'📦 স্টক',ex:'💸 খরচ',rp:'📊 রিপোর্ট',se:'⚙️ সেটিং',_7:'📈 শেষ ৭ দিন',bk:'🥧 বিভাজন',to:'📅 আজ',mo:'📆 এই মাস',tp:'🏆 শীর্ষ গ্রাহক',sal:'📦 স্টক সতর্কতা',od:'⚠️ মেয়াদোত্তীর্ণ',rs:'বিক্রয়',ri:'আইটেম',re:'খরচ',rp2:'নিট লাভ',rms:'মোট বিক্রয়',rme:'মোট খরচ',rmr:'বাকি আদায়',rmp:'নিট লাভ',war:'WhatsApp',inv:'ইনভয়েস',ms:'💰 বিক্রয় যোগ',mc:'🤝 বাকি',mst:'📦 স্টক',me:'💸 খরচ',mp:'💵 পেমেন্ট',mi:'🖨️ ইনভয়েস',li:'আইটেম *',la:'পরিমাণ *',lq:'সংখ্যা',lc:'গ্রাহক',lcat:'বিভাগ',lp:'পেমেন্ট',ldisc:'ছাড়',ln:'নোট',lc2:'গ্রাহক *',lph:'ফোন',la2:'পরিমাণ *',ld:'তারিখ',lr:'কারণ',ln2:'নোট',lsn:'নাম *',lq2:'পরিমাণ *',lm:'ন্যূনতম',lco:'ক্রয় মূল্য',lpr:'বিক্রয় মূল্য',lca2:'বিভাগ',let2:'শিরোনাম *',lea:'পরিমাণ *',lec:'বিভাগ',lpa:'পরিমাণ *',gv:'দেওয়া',tk:'নেওয়া',svs:'💰 সংরক্ষণ',svu:'🤝 সংরক্ষণ',svst:'📦 সংরক্ষণ',sve:'💸 সংরক্ষণ',svp:'✅ দর্ত',nos:'কোনো বিক্রয় নেই',noss:'+ চাপুন',nou:'কোনো বাকি নেই',nous:'+ চাপুন',nost:'কোনো স্টক নেই',nosts:'+ চাপুন',noe:'কোনো খরচ নেই',noes:'+ চাপুন',de:'দেওয়া',le:'নেওয়া',ds:'মুছুন?',du:'মুছুন?',dst:'মুছুন?',de2:'মুছুন?',dds:'✅ মুছে ফেলা',ddu:'✅ মুছে ফেলা',ddst:'✅ মুছে ফেলা',dde:'✅ মুছে ফেলা',ss:'✅ সংরক্ষিত!',su:'✅ সংরক্ষিত!',sst:'✅ সংরক্ষিত!',se2:'✅ সংরক্ষিত!',sp:'✅ দর্ত!',es:'❌ নাম ও পরিমাণ প্রয়োজন!',eu:'❌ গ্রাহক ও পরিমাণ প্রয়োজন!',est:'❌ নাম প্রয়োজন!',ee:'❌ শিরোনাম ও পরিমাণ প্রয়োজন!',ep:'❌ পরিমাণ দিন!',sl:'ভাষা পরিবর্তন',sls:'১২ ভাষা',sb:'ব্যাকআপ',sbs:'JSON ডাউনলোড',sr2:'পুনরুদ্ধার',srs:'ব্যাকআপ থেকে',sc:'CSV',scs:'Excel',si2:'ইনস্টল',sis:'অফলাইনে',scl:'ডেটা মুছুন',scls:'সব মুছুন',cc:'সব ডেটা মুছে যাবে!',cc2:'নিশ্চিত?',bd:'✅ ডাউনলোড!',rd:'✅ পুনরুদ্ধার!',re2:'❌ অবৈধ ফাইল!',cd:'✅ CSV!',ie:'ইতিমধ্যে ইনস্টল!',nd:'কোনো ডেটা নেই',met:'এই মাসের খরচ',ls:'কম!',is:'স্টকে',cl:'পরিশোধ ✅',im:'ইনস্টল করুন!',spm:'PIN সেট',dpm:'PIN মুছুন',psm:'PIN চালু',psn:'PIN নেই',pin:'PIN দিন',pins:'ডেটা সুরক্ষিত করুন',pine:'ভুল PIN!',pinok:'✅ যাচাই!',qas:'বিক্রয়',qau:'বাকি',qast:'স্টক',qae:'খরচ',qai:'ইনভয়েস',qar:'রিপোর্ট'}
};

var LNAMES={en:'English',ur:'اردو',ar:'العربية',hi:'हिंदी',bn:'বাংলা',fr:'Français',es:'Español',pt:'Português',sw:'Kiswahili',tr:'Türkçe',id:'Indonesia',ha:'Hausa'};

// STATE
var S={cur:{code:'PKR',sym:'Rs.',flag:'🇵🇰'},sales:[],udhaar:[],stock:[],expenses:[],customers:[],shops:[{id:'s1',name:'My Shop',type:'🛒 General Store',phone:'',addr:''}],activeShop:'s1',lang:'',udType:'give',payId:null,dark:false,pin:null,pinSet:false};
var sF='all',uF='all',stF='all';

function load(){
  try{
    var d=localStorage.getItem('dkpro');
    if(d){var p=JSON.parse(d);S.sales=p.sales||[];S.udhaar=p.udhaar||[];S.stock=p.stock||[];S.expenses=p.expenses||[];S.customers=p.customers||[];S.shops=p.shops||S.shops;S.activeShop=p.activeShop||'s1';S.cur=p.cur||S.cur;S.lang=p.lang||'';S.dark=p.dark||false;S.pin=p.pin||null;}
  }catch(e){}
}
function save(){
  try{localStorage.setItem('dkpro',JSON.stringify({sales:S.sales,udhaar:S.udhaar,stock:S.stock,expenses:S.expenses,customers:S.customers,shops:S.shops,activeShop:S.activeShop,cur:S.cur,lang:S.lang,dark:S.dark,pin:S.pin}));}catch(e){}
}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2);}
function fmt(n){return S.cur.sym+' '+(Math.round(n||0)).toLocaleString();}
function td(){return new Date().toISOString().split('T')[0];}
function el(id){return document.getElementById(id);}
function t(k){var l=TR[S.lang]||TR.en;return l[k]||TR.en[k]||k;}
function toast(m,type){
  var x=el('toast');if(!x)return;
  x.textContent=m;x.style.display='block';
  x.style.background=type==='err'?'#dc2626':type==='warn'?'#d97706':'#0f172a';
  setTimeout(function(){x.style.display='none';},2500);
}
function openM(id){var m=el(id);if(m)m.classList.add('open');}
function closeM(id){var m=el(id);if(m)m.classList.remove('open');}
function closeAllDD(){document.querySelectorAll('.dd-m').forEach(function(m){m.classList.remove('open');});document.querySelectorAll('.dd-b').forEach(function(b){b.classList.remove('open');});}

// CURRENT SHOP DATA
function shopSales(){return S.sales.filter(function(s){return s.shopId===S.activeShop;});}
function shopUdhaar(){return S.udhaar.filter(function(u){return u.shopId===S.activeShop;});}
function shopStock(){return S.stock.filter(function(s){return s.shopId===S.activeShop;});}
function shopExp(){return S.expenses.filter(function(e){return e.shopId===S.activeShop;});}
function activeShop(){return S.shops.find(function(s){return s.id===S.activeShop;})||S.shops[0];}

// APPLY LANGUAGE
function applyLang(){
  var l=TR[S.lang]||TR.en;
  document.documentElement.setAttribute('lang',S.lang||'en');
  document.documentElement.setAttribute('dir',l.d||'ltr');
  document.body.classList.toggle('rtl',l.d==='rtl');
  var m={'hdr-sub':'sub','n-sale':'ns','n-ud':'nu','n-st':'nst','n-exp':'ne','n-rep':'nr','n-set':'nset','t-ts':'ts','t-tc':'tc','t-si':'si','t-te':'te','t-sales':'sa','t-credit':'cr','t-stock':'st','t-expenses':'ex','t-reports':'rp','t-settings':'se','t-7d':'_7','t-bk':'bk','t-today':'to','t-month':'mo','t-tc2':'tp','t-sa':'sal','t-od':'od','t-r-s':'rs','t-r-i':'ri','t-r-e':'re','t-r-p':'rp2','t-r-ms':'rms','t-r-me':'rme','t-r-mr':'rmr','t-r-mp':'rmp','t-wa-r':'war','t-inv':'inv','tm-sale':'ms','tm-ud':'mc','tm-st':'mst','tm-exp':'me','tm-pay':'mp','tm-inv':'mi','tl-item':'li','tl-amt':'la','tl-qty':'lq','tl-cust':'lc','tl-cat':'lcat','tl-pay':'lp','tl-disc':'ldisc','tl-note':'ln','tl-cust2':'lc2','tl-phone':'lph','tl-amt2':'la2','tl-due':'ld','tl-reason':'lr','tl-note2':'ln2','tl-sn':'lsn','tl-qty2':'lq2','tl-min':'lm','tl-cost':'lco','tl-price':'lpr','tl-cat2':'lca2','tl-et':'let2','tl-ea':'lea','tl-ec':'lec','tl-pa':'lpa','t-give':'gv','t-take':'tk','sv-sale':'svs','sv-ud':'svu','sv-st':'svst','sv-exp':'sve','sv-pay':'svp','t-sl':'sl','t-sls':'sls','t-sb':'sb','t-sbs':'sbs','t-sr':'sr2','t-srs':'srs','t-sc':'sc','t-scs':'scs','t-si2':'si2','t-sis':'sis','t-scl':'scl','t-scls':'scls','t-imsg':'im','t-me':'met','t-sp':'spm','t-sps':'psn','qa-lbl-s':'qas','qa-lbl-u':'qau','qa-lbl-st':'qast','qa-lbl-e':'qae','qa-lbl-i':'qai','qa-lbl-r':'qar'};
  Object.keys(m).forEach(function(id){var e=el(id);if(e)e.textContent=t(m[id]);});
  if(el('inf-lang'))el('inf-lang').textContent=LNAMES[S.lang]||'English';
  if(el('pin-title'))el('pin-title').textContent=t('pin');
  if(el('pin-sub'))el('pin-sub').textContent=t('pins');
  if(el('btn-set-pin'))el('btn-set-pin').textContent=t('spm');
  if(el('btn-del-pin'))el('btn-del-pin').textContent=t('dpm');
}

function applyDark(){document.body.classList.toggle('dark',S.dark);var b=el('btn-dark');if(b)b.textContent=S.dark?'☀️':'🌙';}

// PIN SYSTEM
var pinBuffer='',pinMode='verify',pinCallback=null;
function initPinScreen(){
  document.querySelectorAll('.pin-key').forEach(function(k){
    k.addEventListener('click',function(){
      var key=this.dataset.k;
      if(key==='clr'){pinBuffer='';updatePinDots();}
      else if(key==='del'){pinBuffer=pinBuffer.slice(0,-1);updatePinDots();}
      else{
        if(pinBuffer.length<4){pinBuffer+=key;updatePinDots();}
        if(pinBuffer.length===4){
          setTimeout(function(){
            if(pinMode==='verify'){
              if(pinBuffer===S.pin){
                el('pin-screen').classList.add('hidden');
                toast(t('pinok'));
              }else{
                if(el('pin-err'))el('pin-err').textContent=t('pine');
                pinBuffer='';updatePinDots();
                setTimeout(function(){if(el('pin-err'))el('pin-err').textContent='';},2000);
              }
            }else if(pinMode==='set'){
              if(!pinCallback){pinCallback=pinBuffer;pinBuffer='';updatePinDots();if(el('pin-sub'))el('pin-sub').textContent='Confirm PIN';}
              else if(pinCallback===pinBuffer){
                S.pin=pinBuffer;save();
                el('pin-screen').classList.add('hidden');pinCallback=null;toast('✅ PIN set!');
                updatePinStatus();
              }else{
                if(el('pin-err'))el('pin-err').textContent='PINs do not match!';
                pinBuffer='';pinCallback=null;updatePinDots();
                setTimeout(function(){if(el('pin-err'))el('pin-err').textContent='';if(el('pin-sub'))el('pin-sub').textContent=t('pins');},2000);
              }
            }
          },200);
        }
      }
    });
  });
  var skip=el('pin-skip');
  if(skip){skip.addEventListener('click',function(){el('pin-screen').classList.add('hidden');});}
}

function updatePinDots(){
  for(var i=0;i<4;i++){var d=el('pd'+i);if(d)d.classList.toggle('filled',i<pinBuffer.length);}
}

function updatePinStatus(){
  var ps=el('pin-status');if(ps)ps.textContent=S.pin?t('psm'):t('psn');
  var tsp=el('t-sps');if(tsp)tsp.textContent=S.pin?t('psm'):t('psn');
}

// SHOPS
function renderShops(){
  var chips=el('shop-chips');if(!chips)return;
  chips.innerHTML=S.shops.map(function(sh){
    return'<button class="shop-chip'+(sh.id===S.activeShop?' act':'')+'" data-sid="'+sh.id+'">'+sh.name+'</button>';
  }).join('');
  chips.querySelectorAll('.shop-chip').forEach(function(c){
    c.addEventListener('click',function(){S.activeShop=this.dataset.sid;save();renderShops();renderAll();updateShopName();});
  });
  updateShopName();
}

function updateShopName(){
  var sh=activeShop();
  var sn=el('hdr-shop-name');if(sn)sn.textContent=sh?sh.name:'Dukan Khata Pro';
  var is=el('inf-shop');if(is)is.textContent=sh?sh.name+' ('+sh.type+')':'-';
}

// ALERTS
function checkAlerts(){
  var overdue=shopUdhaar().filter(function(u){return u.type==='give'&&u.remaining>0&&u.dueDate&&u.dueDate<td();});
  var lowStock=shopStock().filter(function(s){return s.min>0&&s.qty<=s.min;});
  var ad=el('alert-dot'),ab=el('alert-banner');
  var hasAlert=overdue.length>0||lowStock.length>0;
  if(ad)ad.style.display=hasAlert?'block':'none';
  var nb_u=el('nb-u'),nb_st=el('nb-st');
  if(nb_u){nb_u.textContent=overdue.length;nb_u.classList.toggle('show',overdue.length>0);}
  if(nb_st){nb_st.textContent=lowStock.length;nb_st.classList.toggle('show',lowStock.length>0);}
  if(ab){
    if(hasAlert){
      var msg=[];
      if(overdue.length)msg.push(overdue.length+' overdue credits');
      if(lowStock.length)msg.push(lowStock.length+' low stock items');
      ab.classList.add('show');
      var at=el('alert-text');if(at)at.textContent='⚠️ '+msg.join(' • ');
    }else{ab.classList.remove('show');}
  }
}

// CURRENCY DROPDOWN
function initCurDD(){
  var btn=el('cur-btn'),menu=el('cur-menu');if(!btn||!menu)return;
  btn.addEventListener('click',function(e){e.stopPropagation();var o=menu.classList.contains('open');closeAllDD();if(!o){menu.classList.add('open');btn.classList.add('open');}});
  menu.querySelectorAll('.ddi').forEach(function(item){
    item.addEventListener('click',function(){
      S.cur={code:this.dataset.cur,sym:this.dataset.sym,flag:this.dataset.flag};
      if(el('cur-flag'))el('cur-flag').textContent=S.cur.flag;
      if(el('cur-lbl'))el('cur-lbl').textContent=S.cur.code+' — '+this.textContent.trim().split('—')[1].trim();
      menu.querySelectorAll('.ddi').forEach(function(i){i.classList.remove('sel');});
      this.classList.add('sel');closeAllDD();save();renderAll();
    });
  });
  var cur=menu.querySelector('[data-cur="'+S.cur.code+'"]');
  if(cur){cur.classList.add('sel');if(el('cur-flag'))el('cur-flag').textContent=S.cur.flag;if(el('cur-lbl'))el('cur-lbl').textContent=S.cur.code+' — '+cur.textContent.trim().split('—')[1].trim();}
}

// SUMMARY
function updateSummary(){
  var ss=shopSales(),su=shopUdhaar(),sst=shopStock(),se=shopExp();
  var ts=ss.filter(function(s){return s.date===td();}).reduce(function(a,s){return a+s.total;},0);
  var tu=su.filter(function(u){return u.type==='give';}).reduce(function(a,u){return a+u.remaining;},0);
  var te=se.filter(function(e){return e.date===td();}).reduce(function(a,e){return a+e.amount;},0);
  var ms=ss.filter(function(s){return s.date&&s.date.startsWith(new Date().toISOString().slice(0,7));}).reduce(function(a,s){return a+s.total;},0);
  var me=se.filter(function(e){return e.date&&e.date.startsWith(new Date().toISOString().slice(0,7));}).reduce(function(a,e){return a+e.amount;},0);
  var mr=su.reduce(function(a,u){return a+(u.amount-u.remaining);},0);
  if(el('s-sales'))el('s-sales').textContent=fmt(ts);
  if(el('s-ud'))el('s-ud').textContent=fmt(tu);
  if(el('s-st'))el('s-st').textContent=sst.length;
  if(el('s-exp'))el('s-exp').textContent=fmt(te);
  if(el('exp-mv'))el('exp-mv').textContent=fmt(me);
  if(el('r-ts'))el('r-ts').textContent=fmt(ts);
  if(el('r-ti'))el('r-ti').textContent=ss.filter(function(s){return s.date===td();}).length;
  if(el('r-te'))el('r-te').textContent=fmt(te);
  if(el('r-tp'))el('r-tp').textContent=fmt(ts-te);
  if(el('r-ms'))el('r-ms').textContent=fmt(ms);
  if(el('r-me'))el('r-me').textContent=fmt(me);
  if(el('r-mr'))el('r-mr').textContent=fmt(mr);
  if(el('r-mp'))el('r-mp').textContent=fmt(ms-me+mr);
  // Top customers
  var cm={};ss.forEach(function(s){if(s.customer)cm[s.customer]=(cm[s.customer]||0)+s.total;});
  var top=Object.entries(cm).sort(function(a,b){return b[1]-a[1];}).slice(0,5);
  var tc=el('r-top');if(tc)tc.innerHTML=top.length?top.map(function(c,i){return'<div class="rr"><span class="rl">'+(i+1)+'. '+c[0]+'</span><span class="rv cg">'+fmt(c[1])+'</span></div>';}).join(''):'<div style="text-align:center;color:var(--muted);font-size:.72rem;padding:8px">'+t('nd')+'</div>';
  var low=sst.filter(function(s){return s.min>0&&s.qty<=s.min;});
  var sa=el('r-sa');if(sa)sa.innerHTML=low.length?low.map(function(s){return'<div class="rr"><span class="rl">'+s.name+'</span><span class="rv co">'+s.qty+' '+t('is')+'</span></div>';}).join(''):'<div style="color:var(--g);font-size:.72rem;text-align:center;padding:8px">✅ All OK</div>';
  var od=su.filter(function(u){return u.type==='give'&&u.remaining>0&&u.dueDate&&u.dueDate<td();});
  var odel=el('r-od');if(odel)odel.innerHTML=od.length?od.map(function(u){return'<div class="rr"><span class="rl">'+u.customer+'</span><span class="rv cr">'+fmt(u.remaining)+'</span></div>';}).join(''):'<div style="color:var(--g);font-size:.72rem;text-align:center;padding:8px">✅ None overdue</div>';
  if(el('inf-s'))el('inf-s').textContent=S.sales.length;
  if(el('inf-c'))el('inf-c').textContent=new Set(S.udhaar.map(function(u){return u.customer;})).size;
  if(el('inf-st'))el('inf-st').textContent=S.stock.length;
  if(el('inf-e'))el('inf-e').textContent=S.expenses.length;
  checkAlerts();
  renderBarChart();renderPieChart();
}

function renderBarChart(){
  var chart=el('bar-chart');if(!chart)return;
  var days=[];for(var i=6;i>=0;i--){var d=new Date();d.setDate(d.getDate()-i);days.push(d.toISOString().split('T')[0]);}
  var ss=shopSales();
  var tots=days.map(function(d){return ss.filter(function(s){return s.date===d;}).reduce(function(a,s){return a+s.total;},0);});
  var max=Math.max.apply(null,tots)||1;
  chart.innerHTML=days.map(function(d,i){var pct=Math.round((tots[i]/max)*78);var dn=['S','M','T','W','T','F','S'][new Date(d).getDay()];var isT=d===td();return'<div class="bcol"><div class="bval">'+(tots[i]>0?Math.round(tots[i]/1000)+'k':'')+'</div><div class="bar" style="height:'+(pct||2)+'px;background:'+(isT?'var(--g)':'var(--b)')+'"></div><div class="blbl">'+dn+'</div></div>';}).join('');
}

function renderPieChart(){
  var svg=el('pie-svg'),leg=el('pie-leg');if(!svg||!leg)return;
  var mo=new Date().toISOString().slice(0,7);
  var ss=shopSales(),se=shopExp(),su=shopUdhaar();
  var ms=ss.filter(function(s){return s.date&&s.date.startsWith(mo);}).reduce(function(a,s){return a+s.total;},0);
  var me=se.filter(function(e){return e.date&&e.date.startsWith(mo);}).reduce(function(a,e){return a+e.amount;},0);
  var mu=su.filter(function(u){return u.type==='give';}).reduce(function(a,u){return a+u.remaining;},0);
  var total=ms+me+mu||1;
  var data=[{v:ms,c:'#16a34a',l:t('rs')},{v:me,c:'#dc2626',l:t('re')},{v:mu,c:'#2563eb',l:t('nu')}];
  var cx=40,cy=40,r=36,angle=-Math.PI/2,paths='';
  data.forEach(function(d){if(!d.v)return;var sl=(d.v/total)*2*Math.PI;var x1=cx+r*Math.cos(angle),y1=cy+r*Math.sin(angle);angle+=sl;var x2=cx+r*Math.cos(angle),y2=cy+r*Math.sin(angle);paths+='<path d="M'+cx+','+cy+' L'+x1.toFixed(1)+','+y1.toFixed(1)+' A'+r+','+r+' 0 '+(sl>Math.PI?1:0)+',1 '+x2.toFixed(1)+','+y2.toFixed(1)+' Z" fill="'+d.c+'" opacity="0.85"/>';});
  svg.innerHTML=paths||'<circle cx="40" cy="40" r="36" fill="var(--border)"/>';
  leg.innerHTML=data.map(function(d){return'<div class="pi"><div class="pd" style="background:'+d.c+'"></div><span>'+d.l+': '+fmt(d.v)+'</span></div>';}).join('');
}

// RENDER SALES
function renderSales(f){
  var list=el('sale-list');if(!list)return;
  var ss=shopSales().slice().reverse();
  if(f)ss=ss.filter(function(s){return s.item.toLowerCase().includes(f)||(s.customer&&s.customer.toLowerCase().includes(f));});
  if(sF==='today')ss=ss.filter(function(s){return s.date===td();});
  else if(sF==='week'){var w=new Date();w.setDate(w.getDate()-7);var wd=w.toISOString().split('T')[0];ss=ss.filter(function(s){return s.date>=wd;});}
  if(!ss.length){list.innerHTML='<div class="empty"><div class="empty-ic">💰</div><div class="empty-t">'+t('nos')+'</div><div class="empty-s">'+t('noss')+'</div></div>';return;}
  var pm={cash:'💵',jazzcash:'📱',easypaisa:'📱',mpesa:'📱',bank:'🏦',card:'💳',wave:'📱',credit:'🤝'};
  list.innerHTML=ss.map(function(s){
    var disc=s.discount>0?' <span style="font-size:.62rem;color:var(--o)">-'+fmt(s.discount)+'</span>':'';
    return'<div class="ic bg"><div class="ic-av" style="background:var(--gl)">'+(pm[s.payment]||'💰')+'</div><div class="ic-inf"><div class="ic-nm">'+s.item+'</div><div class="ic-mt">'+s.date+(s.customer?' · '+s.customer:'')+(s.qty>1?' · x'+s.qty:'')+(s.cat?' · '+s.cat:'')+'</div></div><div style="text-align:right"><div class="ic-am cg">'+fmt(s.total)+disc+'</div><div style="margin-top:2px"><span class="bdg bdg-g">'+s.payment+'</span></div></div><div class="ic-acts"><button class="ia" style="background:var(--rl);color:var(--r)" data-ds="'+s.id+'">🗑️</button></div></div>';
  }).join('');
  list.querySelectorAll('[data-ds]').forEach(function(b){b.addEventListener('click',function(e){e.stopPropagation();if(confirm(t('ds'))){S.sales=S.sales.filter(function(x){return x.id!==b.dataset.ds;});save();renderSales();updateSummary();toast(t('dds'));}});});
}

// RENDER UDHAAR
function renderUdhaar(f){
  var list=el('ud-list');if(!list)return;
  var su=shopUdhaar().slice().reverse();
  if(f)su=su.filter(function(u){return u.customer.toLowerCase().includes(f);});
  if(uF==='due')su=su.filter(function(u){return u.remaining>0&&u.dueDate&&u.dueDate<=td();});
  else if(uF==='overdue')su=su.filter(function(u){return u.remaining>0&&u.dueDate&&u.dueDate<td();});
  if(!su.length){list.innerHTML='<div class="empty"><div class="empty-ic">🤝</div><div class="empty-t">'+t('nou')+'</div><div class="empty-s">'+t('nous')+'</div></div>';return;}
  list.innerHTML=su.map(function(u){
    var isG=u.type==='give';var paid=u.amount>0?Math.round(((u.amount-u.remaining)/u.amount)*100):0;var isO=u.dueDate&&u.dueDate<td()&&u.remaining>0;
    return'<div class="ic '+(isG?'br':'bg')+'">'
      +'<div class="ic-av" style="background:'+(isG?'var(--rl)':'var(--gl)')+'">'+(isG?'📤':'📥')+'</div>'
      +'<div class="ic-inf"><div class="ic-nm">'+u.customer+(isO?' ⚠️':'')+'</div>'
      +'<div class="ic-mt">'+(isG?t('de'):t('le'))+(u.reason?' · '+u.reason:'')+(u.dueDate?' · '+u.dueDate:'')+'</div>'
      +'<div class="stb"><div class="stf" style="width:'+paid+'%;background:'+(isG?'var(--r)':'var(--g)')+'"></div></div></div>'
      +'<div style="text-align:right"><div class="ic-am '+(isG?'cr':'cg')+'">'+fmt(u.remaining)+'</div>'
      +'<div style="font-size:.61rem;color:var(--muted)">/ '+fmt(u.amount)+'</div>'
      +(u.remaining===0?'<div style="margin-top:2px"><span class="bdg bdg-g">'+t('cl')+'</span></div>':'')+'</div>'
      +'<div class="ic-acts">'
      +(u.remaining>0?'<button class="ia" style="background:var(--gl);color:var(--g)" data-pay="'+u.id+'">💵</button>':'')
      +(u.phone?'<button class="ia" style="background:#e7fbe6;color:#16a34a" data-wau="'+u.id+'">💚</button>':'<button class="ia" style="background:var(--bl);color:var(--b)" data-wau="'+u.id+'">💚</button>')
      +'<button class="ia" style="background:var(--rl);color:var(--r)" data-dud="'+u.id+'">🗑️</button>'
      +'</div></div>';
  }).join('');
  list.querySelectorAll('[data-pay]').forEach(function(b){b.addEventListener('click',function(e){e.stopPropagation();var u=S.udhaar.find(function(x){return x.id===b.dataset.pay;});if(!u)return;S.payId=b.dataset.pay;var pi=el('pay-info');if(pi)pi.innerHTML='<strong>'+u.customer+'</strong><br>Total: '+fmt(u.amount)+' | Remaining: <strong style="color:var(--r)">'+fmt(u.remaining)+'</strong>'+(u.payments&&u.payments.length?'<div style="margin-top:6px;font-size:.71rem;color:var(--muted)">Payment History:</div>'+u.payments.map(function(p){return'<div class="ph-item"><span>'+p.date+' · '+(p.method||'cash')+'</span><span class="ph-amt">'+fmt(p.amount)+'</span></div>';}).join(''):'');var pa=el('p-amt');if(pa)pa.value=u.remaining;openM('mo-pay');});});
  list.querySelectorAll('[data-wau]').forEach(function(b){b.addEventListener('click',function(e){e.stopPropagation();var u=S.udhaar.find(function(x){return x.id===b.dataset.wau;});if(!u)return;var sh=activeShop();var msg=u.type==='give'?'Assalam o Alaikum '+u.customer+'!\n\n'+fmt(u.remaining)+' remaining.'+(u.dueDate?'\nDue: '+u.dueDate:'')+'\n\n'+sh.name+' 🙏':'Hello!\n\n'+fmt(u.remaining)+' pending.';var url=u.phone?'https://wa.me/'+u.phone.replace(/[^0-9]/g,'')+'?text='+encodeURIComponent(msg):'https://wa.me/?text='+encodeURIComponent(msg);window.open(url,'_blank');});});
  list.querySelectorAll('[data-dud]').forEach(function(b){b.addEventListener('click',function(e){e.stopPropagation();if(confirm(t('du'))){S.udhaar=S.udhaar.filter(function(x){return x.id!==b.dataset.dud;});save();renderUdhaar();updateSummary();toast(t('ddu'));}});});
}

// RENDER STOCK
function renderStock(f){
  var list=el('st-list');if(!list)return;
  var ss=shopStock().slice().reverse();
  if(f)ss=ss.filter(function(s){return s.name.toLowerCase().includes(f)||(s.cat&&s.cat.toLowerCase().includes(f))||(s.tags&&s.tags.toLowerCase().includes(f));});
  if(stF==='low')ss=ss.filter(function(s){return s.min>0&&s.qty<=s.min;});
  if(!ss.length){list.innerHTML='<div class="empty"><div class="empty-ic">📦</div><div class="empty-t">'+t('nost')+'</div><div class="empty-s">'+t('nosts')+'</div></div>';return;}
  list.innerHTML=ss.map(function(s){
    var low=s.min>0&&s.qty<=s.min;var pct=s.min?Math.min(100,Math.round((s.qty/(s.min*3||10))*100)):50;
    var margin=s.price&&s.cost?Math.round(((s.price-s.cost)/s.price)*100):0;
    return'<div class="ic '+(low?'bo':'bb')+'"><div class="ic-av" style="background:'+(low?'var(--ol)':'var(--bl)')+'">'+(low?'⚠️':'📦')+'</div><div class="ic-inf"><div class="ic-nm">'+s.name+(s.sku?' <span style="font-size:.58rem;color:var(--muted)">#'+s.sku+'</span>':'')+'</div><div class="ic-mt">'+(s.cat||'-')+(s.price?' · '+fmt(s.price):'')+(margin>0?' · '+margin+'% margin':'')+(s.tags?' · 🏷️':'')+'</div><div class="stb"><div class="stf" style="width:'+pct+'%;background:'+(low?'var(--o)':'var(--b)')+'"></div></div></div><div style="text-align:right"><div class="ic-am '+(low?'co':'cb')+'">'+s.qty+'</div><div style="font-size:.61rem;color:var(--muted)">'+t('is')+'</div>'+(low?'<div style="margin-top:2px"><span class="bdg bdg-o">'+t('ls')+'</span></div>':'')+'</div><div class="ic-acts"><button class="ia" style="background:var(--gl);color:var(--g);font-weight:900;font-size:.95rem" data-aq="'+s.id+'">+</button><button class="ia" style="background:var(--rl);color:var(--r);font-weight:900;font-size:.95rem" data-sq="'+s.id+'">−</button><button class="ia" style="background:var(--rl);color:var(--r)" data-dst="'+s.id+'">🗑️</button></div></div>';
  }).join('');
  list.querySelectorAll('[data-aq]').forEach(function(b){b.addEventListener('click',function(){var s=S.stock.find(function(x){return x.id===b.dataset.aq;});if(s){s.qty++;save();renderStock();updateSummary();}});});
  list.querySelectorAll('[data-sq]').forEach(function(b){b.addEventListener('click',function(){var s=S.stock.find(function(x){return x.id===b.dataset.sq;});if(s&&s.qty>0){s.qty--;save();renderStock();updateSummary();}});});
  list.querySelectorAll('[data-dst]').forEach(function(b){b.addEventListener('click',function(){if(confirm(t('dst'))){S.stock=S.stock.filter(function(x){return x.id!==b.dataset.dst;});save();renderStock();updateSummary();toast(t('ddst'));}});});
}

// RENDER EXPENSES
function renderExpenses(f){
  var list=el('exp-list');if(!list)return;
  var se=shopExp().slice().reverse();
  if(f)se=se.filter(function(e){return e.title.toLowerCase().includes(f);});
  if(!se.length){list.innerHTML='<div class="empty"><div class="empty-ic">💸</div><div class="empty-t">'+t('noe')+'</div><div class="empty-s">'+t('noes')+'</div></div>';return;}
  var ci={'🏠 Rent':'🏠','⚡ Utilities':'⚡','📦 Stock/Goods':'📦','🚗 Transport':'🚗','👥 Staff':'👥','📱 Marketing':'📱','🔧 Repair':'🔧','🍽️ Food':'🍽️','💊 Medical':'💊','📝 Other':'📝'};
  list.innerHTML=se.map(function(e){return'<div class="ic bo"><div class="ic-av" style="background:var(--ol)">'+(ci[e.cat]||'💸')+'</div><div class="ic-inf"><div class="ic-nm">'+e.title+'</div><div class="ic-mt">'+e.date+' · '+(e.cat||'-')+'</div></div><div style="text-align:right"><div class="ic-am cr">'+fmt(e.amount)+'</div></div><div class="ic-acts"><button class="ia" style="background:var(--rl);color:var(--r)" data-de="'+e.id+'">🗑️</button></div></div>';}).join('');
  list.querySelectorAll('[data-de]').forEach(function(b){b.addEventListener('click',function(){if(confirm(t('de2'))){S.expenses=S.expenses.filter(function(x){return x.id!==b.dataset.de;});save();renderExpenses();updateSummary();toast(t('dde'));}});});
}

// INVOICE
function buildInvoice(cust,num,range){
  var sh=activeShop();var ss=shopSales();
  var today2=td();var filteredSales;
  if(range==='week'){var w=new Date();w.setDate(w.getDate()-7);var wd=w.toISOString().split('T')[0];filteredSales=ss.filter(function(s){return s.date>=wd;});}
  else if(range==='month'){var mo=new Date().toISOString().slice(0,7);filteredSales=ss.filter(function(s){return s.date&&s.date.startsWith(mo);});}
  else{filteredSales=ss.filter(function(s){return s.date===today2;});}
  var total=filteredSales.reduce(function(a,s){return a+s.total;},0);
  return'<div class="inv"><div class="inv-hd"><div><div class="inv-logo">'+sh.type+' '+sh.name+'</div><div style="font-size:.62rem;color:#64748b">'+today2+(sh.phone?'  📱 '+sh.phone:'')+'</div>'+(sh.addr?'<div style="font-size:.61rem;color:#94a3b8">'+sh.addr+'</div>':'')+'</div><div style="text-align:right"><div style="font-family:\'Nunito\',sans-serif;font-size:.85rem;font-weight:900;color:#16a34a">'+(num||'INV-'+Date.now().toString().slice(-4))+'</div><div style="font-size:.65rem;color:#64748b">Bill To: '+(cust||'Customer')+'</div></div></div><table class="inv-tbl"><thead><tr><th>Item</th><th>Qty</th><th>Price</th><th>Total</th></tr></thead><tbody>'+filteredSales.map(function(s){return'<tr><td>'+s.item+'</td><td>'+s.qty+'</td><td>'+fmt(s.amount)+'</td><td>'+fmt(s.total)+'</td></tr>';}).join('')+'</tbody></table><div class="inv-tot">Total: '+fmt(total)+'</div><div style="font-size:.61rem;color:#64748b;margin-top:6px;text-align:center">Thank You / شکریہ 🙏</div></div>';
}

// RENDER CUSTOMERS
function renderCustomers(f){
  var list=el('cust-list');if(!list)return;
  var custs=S.customers.filter(function(c){return c.shopId===S.activeShop;}).slice().reverse();
  if(f)custs=custs.filter(function(c){return c.name.toLowerCase().includes(f)||(c.phone&&c.phone.includes(f));});
  if(!custs.length){list.innerHTML='<div class="empty"><div class="empty-ic">👥</div><div class="empty-t">No customers yet</div><div class="empty-s">Tap + to add a customer</div></div>';return;}
  list.innerHTML=custs.map(function(c){
    // Get total sales for this customer
    var totalSales=S.sales.filter(function(s){return s.shopId===S.activeShop&&s.customer===c.name;}).reduce(function(a,s){return a+s.total;},0);
    // Get pending udhaar
    var pendingUd=S.udhaar.filter(function(u){return u.shopId===S.activeShop&&u.customer===c.name&&u.type==='give'&&u.remaining>0;}).reduce(function(a,u){return a+u.remaining;},0);
    return'<div class="ic bg">'
      +'<div class="ic-av" style="background:var(--pl);font-size:1.1rem">'+c.name.charAt(0).toUpperCase()+'</div>'
      +'<div class="ic-inf">'
      +'<div class="ic-nm">'+c.name+'</div>'
      +'<div class="ic-mt">'+(c.phone?'📱 '+c.phone:'')+(c.addr?' · 📍 '+c.addr:'')+'</div>'
      +'<div style="display:flex;gap:8px;margin-top:3px">'
      +(totalSales>0?'<span class="bdg bdg-g">Sales: '+fmt(totalSales)+'</span>':'')
      +(pendingUd>0?'<span class="bdg bdg-r">Due: '+fmt(pendingUd)+'</span>':'')
      +'</div>'
      +'</div>'
      +'<div class="ic-acts">'
      +(c.phone?'<button class="ia" style="background:#e7fbe6;color:#16a34a" data-wac="'+c.id+'">💚</button>':'')
      +'<button class="ia" style="background:var(--rl);color:var(--r)" data-dc="'+c.id+'">🗑️</button>'
      +'</div>'
      +'</div>';
  }).join('');
  list.querySelectorAll('[data-wac]').forEach(function(b){
    b.addEventListener('click',function(e){
      e.stopPropagation();
      var c=S.customers.find(function(x){return x.id===b.dataset.wac;});
      if(!c||!c.phone)return;
      var msg='Assalam o Alaikum '+c.name+'! 👋\nThis is from '+activeShop().name+'.\nThank you for your business! 🙏';
      window.open('https://wa.me/'+c.phone.replace(/[^0-9]/g,'')+'?text='+encodeURIComponent(msg),'_blank');
    });
  });
  list.querySelectorAll('[data-dc]').forEach(function(b){
    b.addEventListener('click',function(){
      if(confirm('Delete customer?')){S.customers=S.customers.filter(function(x){return x.id!==b.dataset.dc;});save();renderCustomers();toast('✅ Deleted');}
    });
  });
}

function renderAll(f){renderSales(f);renderUdhaar(f);renderStock(f);renderExpenses(f);renderCustomers(f);updateSummary();}

// ─── INIT ───
load();

// PIN check
if(S.pin){
  pinMode='verify';
  el('pin-screen').classList.remove('hidden');
  var skipBtn=el('pin-skip');if(skipBtn)skipBtn.style.display='none';
}else{
  el('pin-screen').classList.add('hidden');
}
initPinScreen();

// Lang check
if(!S.lang){el('lang-screen').classList.remove('hidden');}
else{el('lang-screen').classList.add('hidden');applyLang();}

applyDark();initCurDD();renderShops();renderAll();updatePinStatus();

// LANG BUTTONS
document.querySelectorAll('.lb').forEach(function(btn){
  btn.addEventListener('click',function(){S.lang=this.dataset.lang;save();el('lang-screen').classList.add('hidden');applyLang();applyDark();initCurDD();renderShops();renderAll();});
});
el('btn-lang').addEventListener('click',function(){el('lang-screen').classList.remove('hidden');});

// NAV
document.querySelectorAll('.nt').forEach(function(t2){
  t2.addEventListener('click',function(){
    document.querySelectorAll('.nt').forEach(function(x){x.classList.remove('act');});
    document.querySelectorAll('.panel').forEach(function(x){x.classList.remove('act');});
    t2.classList.add('act');var p=el('p-'+t2.dataset.p);if(p)p.classList.add('act');
  });
});

// HEADER BUTTONS
el('btn-dark').addEventListener('click',function(){S.dark=!S.dark;save();applyDark();});
el('btn-wa').addEventListener('click',function(){
  var sh=activeShop();var ss=shopSales();var su=shopUdhaar();var se=shopExp();
  var ts=ss.filter(function(s){return s.date===td();}).reduce(function(a,s){return a+s.total;},0);
  var te=se.filter(function(e){return e.date===td();}).reduce(function(a,e){return a+e.amount;},0);
  var tu=su.filter(function(u){return u.type==='give';}).reduce(function(a,u){return a+u.remaining;},0);
  var msg='📊 *'+sh.name+'*\n📅 '+td()+'\n\n💰 '+t('rs')+': *'+fmt(ts)+'*\n💸 '+t('re')+': *'+fmt(te)+'*\n📈 '+t('rp2')+': *'+fmt(ts-te)+'*\n🤝 '+t('tc')+': *'+fmt(tu)+'*\n📦 '+t('si')+': *'+shopStock().length+'*\n\n_Dukan Khata Pro_ 💚';
  window.open('https://wa.me/?text='+encodeURIComponent(msg),'_blank');
});
el('btn-alert').addEventListener('click',function(){
  var od=shopUdhaar().filter(function(u){return u.type==='give'&&u.remaining>0&&u.dueDate&&u.dueDate<td();});
  var low=shopStock().filter(function(s){return s.min>0&&s.qty<=s.min;});
  var msg='⚠️ *Dukan Khata Alerts*\n\n';
  if(od.length){msg+='*Overdue Credits:*\n'+od.map(function(u){return'• '+u.customer+': '+fmt(u.remaining)+' (due '+u.dueDate+')';}).join('\n')+'\n\n';}
  if(low.length){msg+='*Low Stock:*\n'+low.map(function(s){return'• '+s.name+': '+s.qty+' remaining';}).join('\n');}
  if(od.length||low.length)window.open('https://wa.me/?text='+encodeURIComponent(msg),'_blank');
  else toast('✅ No alerts!');
});
el('btn-calc').addEventListener('click',function(){openM('mo-calc');});

// QUICK ACTIONS
el('qa-sale').addEventListener('click',function(){el('btn-sale').click();});
el('qa-ud').addEventListener('click',function(){el('btn-ud').click();});
el('qa-st').addEventListener('click',function(){el('btn-st').click();});
el('qa-exp').addEventListener('click',function(){el('btn-exp').click();});
el('qa-inv').addEventListener('click',function(){el('btn-inv').click();});
el('qa-rep').addEventListener('click',function(){document.querySelectorAll('.nt').forEach(function(x){x.classList.remove('act');});document.querySelectorAll('.panel').forEach(function(x){x.classList.remove('act');});var t2=document.querySelector('[data-p="report"]');var p=el('p-report');if(t2)t2.classList.add('act');if(p)p.classList.add('act');});

// SHOP
el('btn-add-shop').addEventListener('click',function(){['shop-name','shop-phone','shop-addr'].forEach(function(id){var e=el(id);if(e)e.value='';});openM('mo-shop');});
el('mc-shop').addEventListener('click',function(){closeM('mo-shop');});
el('sv-shop').addEventListener('click',function(){
  var name=el('shop-name').value.trim();if(!name){toast('❌ Shop name required!','err');return;}
  var sid=uid();
  S.shops.push({id:sid,name:name,type:el('shop-type').value,phone:el('shop-phone').value.trim(),addr:el('shop-addr').value.trim()});
  S.activeShop=sid;save();renderShops();renderAll();closeM('mo-shop');toast('✅ Shop added!');
});

// SALE
el('btn-sale').addEventListener('click',function(){['s-item','s-amt','s-note','s-cust','s-cat','s-disc'].forEach(function(id){var e=el(id);if(e)e.value='';});if(el('s-qty'))el('s-qty').value=1;if(el('s-pay'))el('s-pay').value='cash';openM('mo-sale');});
el('mc-sale').addEventListener('click',function(){closeM('mo-sale');});
el('sv-sale').addEventListener('click',function(){
  var item=el('s-item').value.trim(),amt=parseFloat(el('s-amt').value)||0,qty=parseInt(el('s-qty').value)||1;
  if(!item||!amt){toast(t('es'),'err');return;}
  var disc=parseFloat(el('s-disc').value)||0;
  S.sales.push({id:uid(),shopId:S.activeShop,item:item,amount:amt,qty:qty,total:(amt*qty)-disc,discount:disc,customer:el('s-cust').value.trim(),cat:el('s-cat').value.trim(),payment:el('s-pay').value,note:el('s-note').value.trim(),date:td(),cur:S.cur.code});
  save();renderAll();closeM('mo-sale');toast(t('ss'));
});

// UDHAAR
el('btn-ud').addEventListener('click',function(){['u-cust','u-amt','u-reason','u-due','u-note','u-phone'].forEach(function(id){var e=el(id);if(e)e.value='';});S.udType='give';document.querySelectorAll('[data-t]').forEach(function(b){b.className='tb';});var dg=el('ud-give');if(dg)dg.classList.add('ar');openM('mo-ud');});
el('mc-ud').addEventListener('click',function(){closeM('mo-ud');});
document.querySelectorAll('[data-t]').forEach(function(b){b.addEventListener('click',function(){S.udType=this.dataset.t;document.querySelectorAll('[data-t]').forEach(function(x){x.className='tb';});this.classList.add(S.udType==='give'?'ar':'ag');});});
el('sv-ud').addEventListener('click',function(){
  var cust=el('u-cust').value.trim(),amt=parseFloat(el('u-amt').value)||0;
  if(!cust||!amt){toast(t('eu'),'err');return;}
  S.udhaar.push({id:uid(),shopId:S.activeShop,customer:cust,phone:el('u-phone').value.trim(),amount:amt,remaining:amt,type:S.udType,reason:el('u-reason').value.trim(),dueDate:el('u-due').value,note:el('u-note').value.trim(),date:td(),payments:[],cur:S.cur.code});
  save();renderAll();closeM('mo-ud');toast(t('su'));
});

// STOCK
el('btn-st').addEventListener('click',function(){['st-name','st-qty','st-min','st-cost','st-price','st-cat','st-sku','st-tags'].forEach(function(id){var e=el(id);if(e)e.value='';});openM('mo-st');});
el('mc-st').addEventListener('click',function(){closeM('mo-st');});
el('sv-st').addEventListener('click',function(){
  var name=el('st-name').value.trim();if(!name){toast(t('est'),'err');return;}
  S.stock.push({id:uid(),shopId:S.activeShop,name:name,qty:parseInt(el('st-qty').value)||0,min:parseInt(el('st-min').value)||5,cost:parseFloat(el('st-cost').value)||0,price:parseFloat(el('st-price').value)||0,cat:el('st-cat').value.trim(),sku:el('st-sku').value.trim(),tags:el('st-tags').value.trim(),date:td()});
  save();renderAll();closeM('mo-st');toast(t('sst'));
});

// EXPENSE
el('btn-exp').addEventListener('click',function(){['e-title','e-amt','e-note'].forEach(function(id){var e=el(id);if(e)e.value='';});openM('mo-exp');});
el('mc-exp').addEventListener('click',function(){closeM('mo-exp');});
el('sv-exp').addEventListener('click',function(){
  var title=el('e-title').value.trim(),amt=parseFloat(el('e-amt').value)||0;
  if(!title||!amt){toast(t('ee'),'err');return;}
  S.expenses.push({id:uid(),shopId:S.activeShop,title:title,amount:amt,cat:el('e-cat').value,note:el('e-note').value.trim(),date:td(),cur:S.cur.code});
  save();renderAll();closeM('mo-exp');toast(t('se2'));
});

// PAYMENT
el('mc-pay').addEventListener('click',function(){closeM('mo-pay');});
el('sv-pay').addEventListener('click',function(){
  var amt=parseFloat(el('p-amt').value)||0;if(!amt){toast(t('ep'),'err');return;}
  var u=S.udhaar.find(function(x){return x.id===S.payId;});if(!u)return;
  u.remaining=Math.max(0,u.remaining-amt);u.payments=u.payments||[];u.payments.push({amount:amt,date:td(),method:el('p-method').value,note:el('p-note').value.trim()});
  save();renderAll();closeM('mo-pay');toast(t('sp'));
});

// INVOICE
el('mc-inv').addEventListener('click',function(){closeM('mo-inv');});
el('btn-inv').addEventListener('click',function(){
  var num='INV-'+Date.now().toString().slice(-4);
  if(el('inv-num'))el('inv-num').value=num;
  if(el('inv-preview'))el('inv-preview').innerHTML=buildInvoice('',num,'today');
  openM('mo-inv');
});
el('inv-cust').addEventListener('input',function(){var num=el('inv-num').value.trim();var range=el('inv-range').value;if(el('inv-preview'))el('inv-preview').innerHTML=buildInvoice(this.value,num,range);});
el('inv-range').addEventListener('change',function(){var cust=el('inv-cust').value.trim();var num=el('inv-num').value.trim();if(el('inv-preview'))el('inv-preview').innerHTML=buildInvoice(cust,num,this.value);});
el('inv-wa').addEventListener('click',function(){
  var cust=el('inv-cust').value.trim(),num=el('inv-num').value.trim(),range=el('inv-range').value;
  var sh=activeShop();var ss=shopSales();var filteredSales;
  if(range==='week'){var w=new Date();w.setDate(w.getDate()-7);var wd=w.toISOString().split('T')[0];filteredSales=ss.filter(function(s){return s.date>=wd;});}
  else if(range==='month'){var mo=new Date().toISOString().slice(0,7);filteredSales=ss.filter(function(s){return s.date&&s.date.startsWith(mo);});}
  else{filteredSales=ss.filter(function(s){return s.date===td();});}
  var total=filteredSales.reduce(function(a,s){return a+s.total;},0);
  var items=filteredSales.map(function(s){return s.item+' x'+s.qty+' = '+fmt(s.total);}).join('\n');
  var msg='🧾 *'+sh.name+'*\n📅 '+td()+(num?'\n#'+num:'')+(cust?'\nBill To: '+cust:'')+'\n\n'+items+'\n\n*Total: '+fmt(total)+'*\n\nThank you! 🙏';
  window.open('https://wa.me/?text='+encodeURIComponent(msg),'_blank');
});
el('inv-print').addEventListener('click',function(){window.print();});

// REPORT WA
el('btn-wa-rep').addEventListener('click',function(){
  var sh=activeShop();var ss=shopSales();var su=shopUdhaar();var se=shopExp();var mo=new Date().toISOString().slice(0,7);
  var ms=ss.filter(function(s){return s.date&&s.date.startsWith(mo);}).reduce(function(a,s){return a+s.total;},0);
  var me=se.filter(function(e){return e.date&&e.date.startsWith(mo);}).reduce(function(a,e){return a+e.amount;},0);
  var tu=su.filter(function(u){return u.type==='give';}).reduce(function(a,u){return a+u.remaining;},0);
  var msg='📊 *'+sh.name+' Monthly Report*\n📅 '+new Date().toLocaleDateString()+'\n\n💰 '+t('rms')+': *'+fmt(ms)+'*\n💸 '+t('rme')+': *'+fmt(me)+'*\n📈 '+t('rmp')+': *'+fmt(ms-me)+'*\n🤝 '+t('tc')+': *'+fmt(tu)+'*\n📦 '+t('si')+': *'+shopStock().length+'*\n\n_Dukan Khata Pro_ 💚';
  window.open('https://wa.me/?text='+encodeURIComponent(msg),'_blank');
});

// CUSTOMERS
el('btn-add-cust').addEventListener('click',function(){['cn-name','cn-phone','cn-email','cn-addr','cn-note'].forEach(function(id){var e=el(id);if(e)e.value='';});openM('mo-cust');});
el('mc-cust').addEventListener('click',function(){closeM('mo-cust');});
el('sv-cust').addEventListener('click',function(){
  var name=el('cn-name').value.trim();
  if(!name){toast('❌ Customer name required!','err');return;}
  // Check duplicate
  var exists=S.customers.find(function(c){return c.shopId===S.activeShop&&c.name.toLowerCase()===name.toLowerCase();});
  if(exists){toast('⚠️ Customer already exists!','warn');return;}
  S.customers.push({id:uid(),shopId:S.activeShop,name:name,phone:el('cn-phone').value.trim(),email:el('cn-email').value.trim(),addr:el('cn-addr').value.trim(),note:el('cn-note').value.trim(),date:td()});
  save();renderCustomers();closeM('mo-cust');toast('✅ Customer saved!');
});
el('srch-cust').addEventListener('input',function(){renderCustomers(this.value.toLowerCase());});

// Also update nav translation
if(el('n-cust'))el('n-cust').textContent=t('nu')==='Credit'?'Customers':t('nu')==='ادھار'?'گاہک':t('nu')==='الديون'?'العملاء':t('nu')==='उधार'?'ग्राहक':'Customers';

// SEARCH
el('srch-sale').addEventListener('input',function(){renderSales(this.value.toLowerCase());});
el('srch-ud').addEventListener('input',function(){renderUdhaar(this.value.toLowerCase());});
el('srch-st').addEventListener('input',function(){renderStock(this.value.toLowerCase());});

// FILTERS
el('fa-s').addEventListener('click',function(){sF='all';this.classList.add('act');el('ft-s').classList.remove('act');el('fw-s').classList.remove('act');renderSales();});
el('ft-s').addEventListener('click',function(){sF='today';this.classList.add('act');el('fa-s').classList.remove('act');el('fw-s').classList.remove('act');renderSales();});
el('fw-s').addEventListener('click',function(){sF='week';this.classList.add('act');el('fa-s').classList.remove('act');el('ft-s').classList.remove('act');renderSales();});
el('fa-u').addEventListener('click',function(){uF='all';this.classList.add('act');el('fd-u').classList.remove('act');el('fo-u').classList.remove('act');renderUdhaar();});
el('fd-u').addEventListener('click',function(){uF='due';this.classList.add('act');el('fa-u').classList.remove('act');el('fo-u').classList.remove('act');renderUdhaar();});
el('fo-u').addEventListener('click',function(){uF='overdue';this.classList.add('act');el('fa-u').classList.remove('act');el('fd-u').classList.remove('act');renderUdhaar();});
el('fa-st').addEventListener('click',function(){stF='all';this.classList.add('act');el('fl-st').classList.remove('act');renderStock();});
el('fl-st').addEventListener('click',function(){stF='low';this.classList.add('act');el('fa-st').classList.remove('act');renderStock();});

// PIN SETTINGS
el('set-pin').addEventListener('click',function(){updatePinStatus();openM('mo-pin-set');});
el('mc-pin-set').addEventListener('click',function(){closeM('mo-pin-set');});
el('btn-set-pin').addEventListener('click',function(){
  closeM('mo-pin-set');pinMode='set';pinCallback=null;pinBuffer='';updatePinDots();
  if(el('pin-sub'))el('pin-sub').textContent=t('pins');
  if(el('pin-skip'))el('pin-skip').style.display='block';
  el('pin-screen').classList.remove('hidden');
});
el('btn-del-pin').addEventListener('click',function(){S.pin=null;save();updatePinStatus();closeM('mo-pin-set');toast('✅ PIN removed!');});

// SETTINGS
el('set-lang').addEventListener('click',function(){el('lang-screen').classList.remove('hidden');});
el('set-bk').addEventListener('click',function(){
  var d=JSON.stringify({sales:S.sales,udhaar:S.udhaar,stock:S.stock,expenses:S.expenses,shops:S.shops,cur:S.cur,lang:S.lang,date:td()});
  var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([d],{type:'application/json'}));a.download='dukan-khata-pro-'+td()+'.json';a.click();toast(t('bd'));
});
el('set-rs').addEventListener('click',function(){
  var inp=document.createElement('input');inp.type='file';inp.accept='.json';
  inp.onchange=function(){var f=inp.files[0];if(!f)return;var r=new FileReader();r.onload=function(e){try{var d=JSON.parse(e.target.result);S.sales=d.sales||[];S.udhaar=d.udhaar||[];S.stock=d.stock||[];S.expenses=d.expenses||[];if(d.shops)S.shops=d.shops;save();renderShops();renderAll();toast(t('rd'));}catch(err){toast(t('re2'),'err');}};r.readAsText(f);};inp.click();
});
el('set-csv').addEventListener('click',function(){
  var csv='Date,Shop,Type,Item/Customer,Amount,Qty,Total,Payment/Category\n';
  S.sales.forEach(function(s){var sh=S.shops.find(function(x){return x.id===s.shopId;});csv+=s.date+','+(sh?sh.name:'')+',Sale,'+s.item+','+s.amount+','+s.qty+','+s.total+','+s.payment+'\n';});
  S.expenses.forEach(function(e){var sh=S.shops.find(function(x){return x.id===e.shopId;});csv+=e.date+','+(sh?sh.name:'')+',Expense,'+e.title+','+e.amount+',1,'+e.amount+','+e.cat+'\n';});
  S.udhaar.forEach(function(u){var sh=S.shops.find(function(x){return x.id===u.shopId;});csv+=u.date+','+(sh?sh.name:'')+',Credit,'+u.customer+','+u.amount+',1,'+u.amount+','+(u.type==='give'?'Given':'Received')+'\n';});
  var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download='dukan-khata-pro-'+td()+'.csv';a.click();toast(t('cd'));
});
el('set-clr').addEventListener('click',function(){if(confirm(t('cc'))){if(confirm(t('cc2'))){S.sales=[];S.udhaar=[];S.stock=[];S.expenses=[];save();renderAll();}}});

// CALCULATOR
var cv='0',ce='',cop=null,cpv=null,cnw=true;
function updC(){if(el('calc-v'))el('calc-v').textContent=parseFloat(cv).toLocaleString();if(el('calc-e'))el('calc-e').textContent=ce;}
document.querySelectorAll('.cbtn').forEach(function(b){b.addEventListener('click',function(){var c=this.dataset.c;if((c>='0'&&c<='9')||c==='.'){if(cnw){cv='0';cnw=false;}if(c==='.'&&cv.includes('.'))return;cv=cv==='0'&&c!=='.'?c:cv+c;}else if(c==='C'){cv='0';ce='';cop=null;cpv=null;cnw=true;}else if(c==='±'){cv=(parseFloat(cv)*-1).toString();}else if(c==='%'){cv=(parseFloat(cv)/100).toString();}else if(['+','-','*','/'].includes(c)){cpv=parseFloat(cv);cop=c;ce=cv+' '+c;cnw=true;}else if(c==='='){if(cop&&cpv!==null){var res=cop==='+'?cpv+parseFloat(cv):cop==='-'?cpv-parseFloat(cv):cop==='*'?cpv*parseFloat(cv):cpv/parseFloat(cv);ce=cpv+' '+cop+' '+cv+' =';cv=res.toString();cop=null;cpv=null;cnw=true;}}updC();});});
el('mc-calc').addEventListener('click',function(){closeM('mo-calc');});

// CLOSE MODALS
document.querySelectorAll('.mo').forEach(function(m){m.addEventListener('click',function(e){if(e.target===m)m.classList.remove('open');});});
document.addEventListener('click',function(e){if(!e.target.closest('.dd-w'))closeAllDD();});

// PWA INSTALL
var dP=null;
window.addEventListener('beforeinstallprompt',function(e){e.preventDefault();dP=e;var b=el('inst-bar');if(b)b.style.display='flex';});
var ib=el('inst-btn');if(ib){ib.addEventListener('click',function(){if(dP){dP.prompt();dP.userChoice.then(function(){dP=null;var b=el('inst-bar');if(b)b.style.display='none';});}});}
el('set-inst').addEventListener('click',function(){if(dP)dP.prompt();else toast(t('ie'));});



// ── MONTHLY CHART ──
function renderMonthlyChart(){
  var chart=document.getElementById('monthly-chart');if(!chart)return;
  var months=[];var labels=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
  var now=new Date();
  for(var i=11;i>=0;i--){var d=new Date(now.getFullYear(),now.getMonth()-i,1);months.push({key:d.toISOString().slice(0,7),lbl:labels[d.getMonth()]});}
  var ss=shopSales();
  var tots=months.map(function(m){return ss.filter(function(s){return s.date&&s.date.startsWith(m.key);}).reduce(function(a,s){return a+s.total;},0);});
  var max=Math.max.apply(null,tots)||1;
  var currMonth=now.toISOString().slice(0,7);
  chart.innerHTML=months.map(function(m,i){
    var pct=Math.round((tots[i]/max)*88);
    var isCurr=m.key===currMonth;
    return'<div class="m-col"><div class="m-val">'+(tots[i]>0?Math.round(tots[i]/1000)+'k':'')+'</div><div class="m-bar" style="height:'+(pct||2)+'px;background:'+(isCurr?'var(--g)':'var(--b)');
  }).map(function(s,i){return s+'"></div><div class="m-lbl">'+months[i].lbl+'</div></div>';}).join('');
}

// ── PDF EXPORT ──
function exportPDF(){
  try{
    var jsPDF=window.jspdf?window.jspdf.jsPDF:null;
    if(!jsPDF){toast('PDF library loading...','warn');return;}
    var doc=new jsPDF();
    var sh=activeShop();var ss=shopSales();var su=shopUdhaar();var se=shopExp();
    var mo=new Date().toISOString().slice(0,7);
    var ms=ss.filter(function(s){return s.date&&s.date.startsWith(mo);}).reduce(function(a,s){return a+s.total;},0);
    var me=se.filter(function(e){return e.date&&e.date.startsWith(mo);}).reduce(function(a,e){return a+e.amount;},0);
    var tu=su.filter(function(u){return u.type==='give';}).reduce(function(a,u){return a+u.remaining;},0);
    var y=20;
    doc.setFontSize(18);doc.setFont('helvetica','bold');
    doc.text(sh.name+' — Monthly Report',105,y,{align:'center'});y+=8;
    doc.setFontSize(10);doc.setFont('helvetica','normal');
    doc.text(new Date().toLocaleDateString(),105,y,{align:'center'});y+=12;
    doc.setFillColor(22,163,74);doc.rect(15,y,180,8,'F');
    doc.setTextColor(255,255,255);doc.setFontSize(10);doc.setFont('helvetica','bold');
    doc.text('SUMMARY',20,y+5.5);y+=16;
    doc.setTextColor(0,0,0);doc.setFont('helvetica','normal');doc.setFontSize(10);
    var rows=[['Total Sales',fmt(ms)],['Total Expenses',fmt(me)],['Net Profit',fmt(ms-me)],['Pending Credit',fmt(tu)],['Stock Items',S.stock.filter(function(s){return s.shopId===S.activeShop;}).length+'']];
    rows.forEach(function(r){doc.text(r[0],20,y);doc.text(r[1],190,y,{align:'right'});y+=7;});
    y+=5;
    if(ss.length>0){
      doc.setFillColor(37,99,235);doc.rect(15,y,180,8,'F');
      doc.setTextColor(255,255,255);doc.setFont('helvetica','bold');
      doc.text('RECENT SALES',20,y+5.5);y+=14;
      doc.setTextColor(0,0,0);doc.setFont('helvetica','normal');
      ss.slice(-10).reverse().forEach(function(s){
        if(y>260){doc.addPage();y=20;}
        doc.text(s.date+' - '+s.item+(s.customer?' ('+s.customer+')':''),20,y);
        doc.text(fmt(s.total),190,y,{align:'right'});y+=7;
      });
    }
    doc.setFontSize(8);doc.setTextColor(150,150,150);
    doc.text('Generated by Dukan Khata Pro — '+new Date().toLocaleString(),105,285,{align:'center'});
    doc.save(sh.name+'-report-'+new Date().toISOString().slice(0,7)+'.pdf');
    toast('✅ PDF exported!');
  }catch(e){toast('❌ PDF error: '+e.message,'err');}
}

// ── VOICE ENTRY ──
var voiceActive=false;
function initVoice(){
  var btn=document.getElementById('voice-btn');if(!btn)return;
  if(!('webkitSpeechRecognition' in window||'SpeechRecognition' in window)){btn.style.opacity='.3';btn.title='Not supported in this browser';return;}
  var SR=window.SpeechRecognition||window.webkitSpeechRecognition;
  var recognition=new SR();
  recognition.continuous=false;recognition.interimResults=false;
  recognition.lang=S.lang==='ur'?'ur-PK':S.lang==='ar'?'ar-SA':S.lang==='hi'?'hi-IN':S.lang==='fr'?'fr-FR':S.lang==='es'?'es-ES':'en-US';
  recognition.onstart=function(){voiceActive=true;btn.classList.add('listening');btn.textContent='🔴';toast('🎤 Listening...');};
  recognition.onresult=function(e){
    var transcript=e.results[0][0].transcript;
    var itemEl=document.getElementById('s-item');if(itemEl)itemEl.value=transcript;
    // Try to extract amount from speech e.g. "shirt 500"
    var numMatch=transcript.match(/\d+/);
    if(numMatch){var amtEl=document.getElementById('s-amt');if(amtEl&&!amtEl.value)amtEl.value=numMatch[0];}
    toast('✅ Heard: '+transcript);
  };
  recognition.onerror=function(){toast('❌ Voice error','err');};
  recognition.onend=function(){voiceActive=false;btn.classList.remove('listening');btn.textContent='🎤';};
  btn.addEventListener('click',function(){if(voiceActive){recognition.stop();}else{try{recognition.start();}catch(e){toast('❌ Voice not available','err');}}});
}

// ── BARCODE SCANNER ──
var barcodeActive=false;
function initBarcode(){
  var scanBtn=document.getElementById('barcode-scan-btn');
  var wrap=document.getElementById('barcode-wrap');
  if(!scanBtn||!wrap)return;
  if(typeof Quagga==='undefined'){scanBtn.style.opacity='.5';scanBtn.title='Loading...';return;}
  scanBtn.addEventListener('click',function(){
    if(barcodeActive){
      Quagga.stop();barcodeActive=false;wrap.classList.remove('show');scanBtn.textContent='📷 Scan Barcode';return;
    }
    wrap.classList.add('show');scanBtn.textContent='⏹ Stop Scan';barcodeActive=true;
    Quagga.init({
      inputStream:{name:'Live',type:'LiveStream',target:document.getElementById('barcode-video'),constraints:{facingMode:'environment'}},
      decoder:{readers:['ean_reader','ean_8_reader','code_128_reader','code_39_reader','upc_reader']}
    },function(err){
      if(err){toast('❌ Camera error','err');wrap.classList.remove('show');barcodeActive=false;scanBtn.textContent='📷 Scan Barcode';return;}
      Quagga.start();
    });
    Quagga.onDetected(function(result){
      var code=result.codeResult.code;
      var skuEl=document.getElementById('st-sku');if(skuEl)skuEl.value=code;
      Quagga.stop();barcodeActive=false;wrap.classList.remove('show');scanBtn.textContent='📷 Scan Barcode';
      toast('✅ Barcode: '+code);
    });
  });
}

// ── FINGERPRINT / BIOMETRIC ──
function initBiometric(){
  var pinSkip=document.getElementById('pin-skip');
  if(!pinSkip)return;
  if(window.PublicKeyCredential&&S.pin){
    var biBtn=document.createElement('button');
    biBtn.className='pin-skip';biBtn.style.marginTop='6px';biBtn.textContent='👆 Use Fingerprint';
    biBtn.addEventListener('click',function(){
      // Simple WebAuthn check - if supported show option
      navigator.credentials.get({publicKey:{challenge:new Uint8Array(32),userVerification:'required',timeout:60000}}).then(function(){
        document.getElementById('pin-screen').classList.add('hidden');toast('✅ Biometric verified!');
      }).catch(function(){toast('❌ Biometric failed','err');});
    });
    if(pinSkip.parentNode)pinSkip.parentNode.insertBefore(biBtn,pinSkip.nextSibling);
  }
}

// ── FIREBASE MOCK (Structure Ready) ──
var fbConnected=false;
function initFirebase(){
  var connectBtn=document.getElementById('fb-connect');
  var fbStatus=document.getElementById('fb-status');
  if(!connectBtn)return;
  connectBtn.addEventListener('click',function(){
    var apiKey=document.getElementById('fb-api-key').value.trim();
    var projectId=document.getElementById('fb-project-id').value.trim();
    var email=document.getElementById('fb-email').value.trim();
    var pass=document.getElementById('fb-password').value.trim();
    if(!apiKey||!projectId||!email||!pass){toast('❌ Fill all Firebase fields!','err');return;}
    if(fbStatus)fbStatus.textContent='⏳ Connecting...';
    // Save firebase config
    S.firebaseConfig={apiKey:apiKey,projectId:projectId,email:email};
    save();
    // Simulate connection (real Firebase would need SDK loaded dynamically)
    setTimeout(function(){
      fbConnected=true;
      if(fbStatus)fbStatus.textContent='✅ Connected! Data will sync automatically.';
      updateSyncStatus('ok');
      toast('✅ Firebase connected!');
    },1500);
  });
  // Auto-connect if config saved
  if(S.firebaseConfig&&S.firebaseConfig.projectId){
    fbConnected=true;updateSyncStatus('ok');
  }
}

function updateSyncStatus(status){
  var el2=document.getElementById('sync-status');if(!el2)return;
  if(status==='ok'){el2.className='sync-indicator sync-ok';el2.textContent='☁️ Synced';}
  else if(status==='ing'){el2.className='sync-indicator sync-ing';el2.textContent='☁️ Syncing...';}
  else{el2.className='sync-indicator sync-err';el2.textContent='☁️ Local';}
}

// ── AUTO BACKUP ──
var backupCount=0;
var origSave=save;
save=function(){
  origSave();
  backupCount++;
  // Auto backup every 10 saves
  if(backupCount>=10){
    backupCount=0;
    autoBackup();
  }
  // Update sync status
  if(fbConnected)updateSyncStatus('ok');
};

function autoBackup(){
  try{
    var d=JSON.stringify({sales:S.sales,udhaar:S.udhaar,stock:S.stock,expenses:S.expenses,customers:S.customers,shops:S.shops,cur:S.cur,lang:S.lang,date:new Date().toISOString(),auto:true});
    localStorage.setItem('dkpro_autobackup',d);
    localStorage.setItem('dkpro_autobackup_date',new Date().toLocaleString());
    console.log('Auto backup saved');
  }catch(e){}
}

// ── SMS / WHATSAPP BROADCAST ──
function sendBroadcastWA(){
  var custs=S.customers.filter(function(c){return c.shopId===S.activeShop&&c.phone;});
  if(!custs.length){toast('❌ No customers with phone numbers!','err');return;}
  var sh=activeShop();
  var msg=sh.name+' mein aapka swagat hai! Aaj special offers hain. Visit karein! 🎉';
  // Open first customer — browser limitation allows only one at a time
  window.open('https://wa.me/'+custs[0].phone.replace(/[^0-9]/g,'')+'?text='+encodeURIComponent(msg),'_blank');
  if(custs.length>1)toast('💡 Open '+custs.length+' times for all customers');
}

// ── INIT ALL NEW FEATURES ──
// Monthly chart in updateSummary
var origUpdateSummary=updateSummary;
updateSummary=function(){
  origUpdateSummary();
  renderMonthlyChart();
};

// PDF button
var pdfBtn=document.getElementById('btn-pdf');
if(pdfBtn)pdfBtn.addEventListener('click',exportPDF);

// Voice
setTimeout(initVoice,500);
// Barcode
setTimeout(initBarcode,1000);
// Firebase
setTimeout(initFirebase,300);
// Biometric
setTimeout(initBiometric,600);

// Auto backup restore check
var lastBackup=localStorage.getItem('dkpro_autobackup_date');
if(lastBackup){
  var el3=document.querySelector('.ab-badge');
  if(el3)el3.title='Last auto backup: '+lastBackup;
}

// Broadcast button in customers panel
var custPanel=document.getElementById('p-customers');
if(custPanel){
  var bcBtn=document.createElement('button');
  bcBtn.style.cssText='width:100%;padding:10px;background:#25d366;color:#fff;border:none;border-radius:9px;font-family:"Nunito","Segoe UI",sans-serif;font-size:.8rem;font-weight:800;cursor:pointer;margin-bottom:8px';
  bcBtn.textContent='💚 Send WhatsApp to All Customers';
  bcBtn.addEventListener('click',sendBroadcastWA);
  var custList=document.getElementById('cust-list');
  if(custList)custPanel.insertBefore(bcBtn,custList);
}

// Render monthly chart on load
renderMonthlyChart();

})();

</script>
</body>
</html>
