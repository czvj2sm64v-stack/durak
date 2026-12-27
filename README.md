<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0f5132">
<title>ДУРАК</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
:root{
  --felt:#14663f; --felt-d:#0d4a2c; --felt-l:#1a7d4d;
  --gold:#e8c46a; --gold-d:#c9a34a;
  --ink:#1c2b23; --card:#fdfcf7;
  --r:18px; --sh:0 6px 20px rgba(0,0,0,.28);
  --tab-h:62px;
  --safe-b:env(safe-area-inset-bottom,0px);
}
html,body{height:100%}
body{
  font:16px/1.4 -apple-system,"SF Pro Text",system-ui,sans-serif;
  background:radial-gradient(120% 90% at 50% 0%,var(--felt-l),var(--felt) 45%,var(--felt-d));
  color:#fff; overflow:hidden;
  -webkit-font-smoothing:antialiased;
}
#app{height:100%;display:flex;flex-direction:column;position:relative}
.screen{flex:1;display:none;flex-direction:column;overflow:hidden;
  animation:scr .28s cubic-bezier(.2,.8,.2,1)}
.screen.on{display:flex}
@keyframes scr{from{opacity:0;transform:translateY(10px) scale(.99)}to{opacity:1;transform:none}}
.scroll{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;
  padding:16px 16px calc(var(--tab-h) + var(--safe-b) + 18px)}

/* ---------- HOME ---------- */
.home-top{display:flex;align-items:center;gap:12px;padding:14px 16px 6px}
.avatar{width:46px;height:46px;border-radius:50%;
  background:linear-gradient(140deg,var(--gold),var(--gold-d));
  display:grid;place-items:center;font-weight:800;font-size:18px;color:#3a2d10;
  border:2px solid rgba(255,255,255,.35);flex:none}
.avatar img{width:100%;height:100%;border-radius:50%;object-fit:cover}
.nick{font-weight:700;font-size:17px}
.sub{font-size:13px;opacity:.7}
.icon-btn{margin-left:auto;width:42px;height:42px;border-radius:13px;border:0;
  background:rgba(255,255,255,.13);color:#fff;font-size:19px}
.icon-btn:active{transform:scale(.94)}
.brand{text-align:center;padding:16px 0 22px}
.brand h1{font-size:clamp(40px,15vw,62px);letter-spacing:.14em;font-weight:900;
  text-shadow:0 3px 0 rgba(0,0,0,.25),0 10px 30px rgba(0,0,0,.3)}