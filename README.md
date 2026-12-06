# ARIA-AI
ARIA AI - Personal Intelligent Assistant

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARIA AI | آریا</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080e19;color:#eee;font-family:Tahoma,Arial,sans-serif}
header{padding:20px;text-align:center;color:#e3bd70;border-bottom:1px solid #34445c}
main{max-width:750px;margin:30px auto;padding:15px}
.panel{background:#121e30;border:1px solid #34445c;border-radius:18px;padding:20px}
.avatar{margin:20px auto;width:110px;height:110px;border:3px solid #d7b56d;border-radius:50%;display:grid;place-items:center;font-size:48px;background:#1c3048}
h1{text-align:center;color:#e3bd70}
p{text-align:center;color:#aab6c8;line-height:2}
.modes{display:flex;gap:8px;margin:20px 0}
button{padding:12px;border:1px solid #b18c4b;border-radius:10px;background:#263a53;color:white;font-size:14px;cursor:pointer}
.modes button{flex:1}
button.active{background:#c6a15b;color:#111}
#messages{height:300px;overflow:auto;background:#091321;padding:12px;border-radius:12px}
.msg{padding:12px;margin:10px 0;border-radius:12px;line-height:1.8;white-space:pre-wrap}
.bot{background:#1b3049}
.user{background:#72572e;text-align:right}
form{display:flex;gap:8px;margin-top:12px}
input{flex:1;min-width:0;padding:13px;border-radius:10px;border:1px solid #34445c;background:#091321;color:white;font-size:15px}
.notice{font-size:12px;color:#d8c18e;line-height:2;margin-top:15px}
</style>
</head>
<body>
<header><strong>ARIA AI | مرکز فرماندهی</strong></header>
<main>
<section class="panel">
<div class="avatar">🤖</div>
<h1>سلام، من آریا هستم</h1>
<p>دستیار شخصی تو برای گفتگو، تحقیق، تحلیل، برنامه‌نویسی و مدیریت پروژه.</p>
<div class="modes">
<button class="active" onclick="setMode(this,'عادی')">عادی</button>
<button onclick="setMode(this,'حرفه‌ای')">حرفه‌ای</button>
<button onclick="setMode(this,'فرماندهی')">فرماندهی</button>
</div>
<div id="modeText" class="notice">حالت فعلی: عادی</div>
<div id="messages">
<div class="msg bot">سلام! من آریا هستم. چطور می‌توانم کمکت کنم؟</div>
</div>
<form id="chat">
<input id="input" placeholder="پیامت را بنویس..." autocomplete="off">
<button type="submit">ارسال</button>
</form>
<div class="notice">این نسخه اولیه است. برای فعال شدن هوش مصنوعی واقعی باید اتصال امن به سرویس هوش مصنوعی راه‌اندازی شود.</div>
</section>
</main>
<script>
let mode='عادی';
function setMode(btn,m){
mode=m;
document.querySelectorAll('.modes button').forEach(b=>b.classList.remove('active'));
btn.classList.add('active');
document.getElementById('modeText').textContent='حالت فعلی: '+m;
}
document.getElementById('chat').addEventListener('submit',function(e){
e.preventDefault();
let input=document.getElementById('input');
let q=input.value.trim();
if(!q)return;
let messages=document.getElementById('messages');
let u=document.createElement('div');
u.className='msg user';u.textContent=q;messages.appendChild(u);
let a=document.createElement('div');
a.className='msg bot';
a.textContent='پیامت دریافت شد! این نسخه نمایشی آریاست. برای پاسخ هوشمند واقعی باید API متصل شود.';
messages.appendChild(a);
input.value='';
messages.scrollTop=messages.scrollHeight;
});
</script>
</body>
</html>
