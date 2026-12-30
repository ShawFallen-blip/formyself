
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>2027 年度管理工具</title>
<style>
:root{
  --ink:#2B333B; --teal:#2F6F6B; --amber:#C08A3E; --rose:#A8585F;
  --grey:#6B7681; --line:#E2E6EA; --bg:#F6F7F8; --card:#FFFFFF;
  --sage:#7C9A76;
}
*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{
  font-family:-apple-system,BlinkMacSystemFont,"Noto Sans CJK SC","PingFang SC","Microsoft YaHei",sans-serif;
  background:var(--bg); color:var(--ink); font-size:14px; line-height:1.6;
  -webkit-font-smoothing:antialiased;
}
header{
  background:var(--card); border-bottom:1px solid var(--line);
  position:sticky; top:0; z-index:20;
}
.hwrap{max-width:1060px;margin:0 auto;padding:14px 22px 0}
.htop{display:flex;align-items:baseline;justify-content:space-between;gap:16px;flex-wrap:wrap}
h1{font-size:16px;margin:0;font-weight:600;letter-spacing:.02em}
h1 span{color:var(--grey);font-weight:400;font-size:13px;margin-left:10px}
.dnav{display:flex;align-items:center;gap:8px;font-size:13px;color:var(--grey)}
.dnav input[type=date]{
  font:inherit;padding:5px 8px;border:1px solid var(--line);border-radius:6px;
  background:#fff;color:var(--ink);
}
.iconbtn{
  border:1px solid var(--line);background:#fff;border-radius:6px;width:28px;height:28px;
  cursor:pointer;color:var(--grey);font-size:13px;line-height:1;padding:0;
}
.iconbtn:hover{border-color:#C7CDD3;color:var(--ink)}
.tabs{display:flex;gap:2px;margin-top:12px;overflow-x:auto}
.tab{
  border:0;background:none;font:inherit;padding:9px 14px;cursor:pointer;color:var(--grey);
  border-bottom:2px solid transparent;white-space:nowrap;font-size:13.5px;
}
.tab:hover{color:var(--ink)}
.tab.on{color:var(--teal);border-bottom-color:var(--teal);font-weight:600}
main{max-width:1060px;margin:0 auto;padding:20px 22px 70px}
.view{display:none}
.view.on{display:block}
.card{
  background:var(--card);border:1px solid var(--line);border-radius:10px;
  padding:18px 20px;margin-bottom:14px;
}
.card h2{font-size:13px;margin:0 0 14px;color:var(--grey);font-weight:600;letter-spacing:.04em}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px 18px}
.grid.two{grid-template-columns:repeat(2,1fr)}
.f{display:flex;flex-direction:column;gap:6px}
.f label{font-size:12px;color:var(--grey)}
.f input[type=number]::-webkit-inner-spin-button,.f input[type=number]::-webkit-outer-spin-button,
.txrow input::-webkit-inner-spin-button{-webkit-appearance:none;margin:0}
.f input[type=number],.f input[type=text],.f textarea,.f select{
  font:inherit;padding:8px 10px;border:1px solid var(--line);border-radius:7px;
  background:#fff;color:var(--ink);width:100%;
}
.f input:focus,.f textarea:focus{outline:none;border-color:var(--teal);box-shadow:0 0 0 3px rgba(47,111,107,.10)}
.f textarea{resize:vertical;min-height:64px}
.seg{display:flex;gap:0;border:1px solid var(--line);border-radius:7px;overflow:hidden}
.seg button{
  flex:1;border:0;background:#fff;font:inherit;font-size:13px;padding:8px 4px;
  cursor:pointer;color:var(--grey);border-right:1px solid var(--line);
}
.seg button:last-child{border-right:0}
.seg button.on{background:var(--teal);color:#fff;font-weight:600}
.seg.warm button.on{background:var(--amber)}
.seg.cool button.on{background:var(--sage)}
.spend{display:grid;grid-template-columns:repeat(3,1fr);gap:12px 18px}
.toggle{
  display:flex;align-items:center;gap:10px;padding:8px 10px;border:1px solid var(--line);
  border-radius:7px;cursor:pointer;font-size:13px;user-select:none;background:#fff;
}
.toggle .dot{width:16px;height:16px;border-radius:4px;border:1.5px solid #C7CDD3;flex:0 0 auto}
.toggle.on{border-color:var(--teal);background:rgba(47,111,107,.05)}
.toggle.on .dot{background:var(--teal);border-color:var(--teal);position:relative}
.toggle.on .dot::after{
  content:"";position:absolute;left:4.5px;top:1.5px;width:4px;height:8px;
  border:2px solid #fff;border-top:0;border-left:0;transform:rotate(40deg);
}
.kpis{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:14px}
.kpi{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:14px 16px}
.kpi .k{font-size:12px;color:var(--grey);margin-bottom:6px}
.kpi .v{font-size:22px;font-weight:600;letter-spacing:-.01em}
.kpi .s{font-size:11.5px;color:var(--grey);margin-top:3px}
.kpi .v small{font-size:12px;font-weight:400;color:var(--grey);margin-left:4px}
.bar{height:6px;border-radius:3px;background:#EDF0F2;overflow:hidden;margin-top:9px}
.bar > i{display:block;height:100%;background:var(--teal);border-radius:3px}
.bar > i.warn{background:var(--amber)}
.bar > i.over{background:var(--rose)}
.banner{
  border-left:3px solid var(--amber);background:#FBF6EC;padding:10px 14px;border-radius:0 8px 8px 0;
  font-size:13px;margin-bottom:14px;display:none;
}
.banner.on{display:block}
table.list{width:100%;border-collapse:collapse;font-size:13px}
table.list th{
  text-align:left;font-weight:600;color:var(--grey);font-size:12px;
  padding:8px 10px;border-bottom:1px solid var(--line);
}
table.list td{padding:8px 10px;border-bottom:1px solid #F0F2F4}
table.list tr:last-child td{border-bottom:0}
.mono{font-variant-numeric:tabular-nums}
.ms{display:flex;align-items:flex-start;gap:12px;padding:11px 0;border-bottom:1px solid #F0F2F4}
.ms:last-child{border-bottom:0}
.ms .box{
  width:18px;height:18px;border-radius:5px;border:1.6px solid #C7CDD3;flex:0 0 auto;
  margin-top:2px;cursor:pointer;position:relative;
}
.ms.done .box{background:var(--teal);border-color:var(--teal)}
.ms.done .box::after{
  content:"";position:absolute;left:5px;top:1.5px;width:5px;height:9px;
  border:2px solid #fff;border-top:0;border-left:0;transform:rotate(40deg);
}
.ms .t{flex:1}
.ms .t .n{font-size:13.5px}
.ms.done .t .n{color:var(--grey);text-decoration:line-through}
.ms .t .d{font-size:11.5px;color:var(--grey);margin-top:2px}
.tag{font-size:11px;padding:1px 7px;border-radius:20px;border:1px solid var(--line);color:var(--grey);margin-left:6px}
.tag.main{border-color:rgba(47,111,107,.35);color:var(--teal)}
.tag.sub{border-color:rgba(192,138,62,.4);color:var(--amber)}
.btn{
  font:inherit;font-size:13px;padding:8px 15px;border-radius:7px;border:1px solid var(--line);
  background:#fff;cursor:pointer;color:var(--ink);
}
.btn:hover{border-color:#C7CDD3}
.btn.primary{background:var(--teal);border-color:var(--teal);color:#fff}
.btn.primary:hover{background:#2A625E}
.btn.danger{color:var(--rose);border-color:rgba(168,88,95,.35)}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.hint{font-size:12px;color:var(--grey);line-height:1.7}
.q{margin-bottom:16px}
.q .lb{font-size:13px;margin-bottom:7px}
.q textarea{width:100%;font:inherit;padding:9px 11px;border:1px solid var(--line);border-radius:7px;min-height:58px;resize:vertical}
.q textarea:focus{outline:none;border-color:var(--teal)}
.heat{display:grid;grid-template-rows:repeat(7,11px);grid-auto-flow:column;grid-auto-columns:11px;justify-content:start;gap:3px;overflow-x:auto;padding-bottom:4px}
.heat i{width:11px;height:11px;border-radius:2px;background:#EDF0F2;display:block}
.heat i.d1{background:rgba(47,111,107,.28)}
.heat i.d2{background:rgba(47,111,107,.62)}
.heat i.d3{background:var(--teal)}
.legend{display:flex;gap:6px;align-items:center;font-size:11px;color:var(--grey);margin-top:8px}
.legend i{width:11px;height:11px;border-radius:2px;display:block}
.qbar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}
.qcard{flex:1;min-width:220px;border:1px solid var(--line);border-radius:9px;padding:14px 16px}
.qcard .qh{display:flex;justify-content:space-between;font-size:12.5px;color:var(--grey);margin-bottom:8px}
.qcard .qh b{color:var(--ink);font-weight:600;font-size:13px}
.crow{margin:9px 0}
.crow .cl{display:flex;justify-content:space-between;font-size:12px;margin-bottom:3px}
.crow .cl span:last-child{color:var(--grey);font-variant-numeric:tabular-nums}
.status{font-size:12px;color:var(--grey)}
.status b{color:var(--teal);font-weight:600}
.status.err b{color:var(--rose)}
footer{
  position:fixed;bottom:0;left:0;right:0;background:rgba(255,255,255,.94);
  border-top:1px solid var(--line);backdrop-filter:blur(6px);
}
.fwrap{max-width:1060px;margin:0 auto;padding:10px 22px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
#saved{font-size:12px;color:var(--grey);opacity:0;transition:opacity .25s}
#saved.on{opacity:1}
.txform{display:flex;flex-direction:column;gap:10px}
.txrow{display:grid;grid-template-columns:130px 1fr auto;gap:10px}
.txrow input{
  font:inherit;padding:9px 11px;border:1px solid var(--line);border-radius:7px;
  background:#fff;color:var(--ink);width:100%;
}
.txrow input:focus{outline:none;border-color:var(--teal);box-shadow:0 0 0 3px rgba(47,111,107,.10)}
#txCat button{font-size:12.5px;padding:8px 2px}
.txlist{margin-top:14px;border-top:1px solid #F0F2F4}
.txitem{display:flex;align-items:center;gap:10px;padding:9px 2px;border-bottom:1px solid #F0F2F4;font-size:13px}
.txitem .c{flex:0 0 88px;color:var(--teal);font-size:12px}
.txitem .n{flex:1;color:var(--grey);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.txitem .a{font-variant-numeric:tabular-nums;font-weight:600}
.txitem .x{border:0;background:none;color:#C3C9CF;cursor:pointer;font-size:16px;line-height:1;padding:0 3px}
.txitem .x:hover{color:var(--rose)}
.txsum{display:flex;justify-content:space-between;font-size:12.5px;color:var(--grey);padding:10px 2px 0}
@media (max-width:620px){
  .txrow{grid-template-columns:1fr}
  .txitem .c{flex:0 0 64px}
}
@media (max-width:820px){
  .grid,.spend,.kpis{grid-template-columns:repeat(2,1fr)}
  main{padding:16px 14px 80px}
  .hwrap{padding:12px 14px 0}
  .fwrap{padding:10px 14px}
}
@media (max-width:520px){
  .grid,.spend,.kpis,.grid.two{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
  <div class="hwrap">
    <div class="htop">
      <h1>年度管理工具 <span>2027</span></h1>
      <div class="dnav">
        <button class="iconbtn" id="dprev" title="前一天">‹</button>
        <input type="date" id="date" value="2027-01-01" min="2026-12-01" max="2028-01-31">
        <button class="iconbtn" id="dnext" title="后一天">›</button>
        <button class="btn" id="dtoday" style="padding:5px 11px">今天</button>
      </div>
    </div>
    <nav class="tabs" id="tabs">
      <button class="tab on" data-v="today">今日</button>
      <button class="tab" data-v="dash">仪表盘</button>
      <button class="tab" data-v="ms">里程碑</button>
      <button class="tab" data-v="budget">预算</button>
      <button class="tab" data-v="review">复盘</button>
      <button class="tab" data-v="archive">档案</button>
    </nav>
  </div>
</header>

<main>
  <!-- 今日 -->
  <section class="view on" id="v-today">
    <div class="banner" id="tierBanner"></div>
    <div class="card">
      <h2>每日记录 · <span id="dlab" class="mono"></span></h2>
      <div class="grid">
        <div class="f">
          <label>睡眠分（0—100）</label>
          <input type="number" id="f-sleep" min="0" max="100" step="1" placeholder="如 85">
        </div>
        <div class="f">
          <label>体重（kg）</label>
          <input type="number" id="f-weight" step="0.1" placeholder="如 87.4">
        </div>
        <div class="f">
          <label>腰围（cm）</label>
          <input type="number" id="f-waist" step="0.1" placeholder="每周一次即可">
        </div>
        <div class="f">
          <label>沉浸娱乐时长（小时）</label>
          <input type="number" id="f-rp" step="0.5" min="0" max="24" placeholder="如 6">
        </div>
        <div class="f">
          <label>写作字数</label>
          <input type="number" id="f-novel" step="100" min="0" placeholder="今天写了多少字">
        </div>
        <div class="f">
          <label>自己做饭（餐）</label>
          <div class="seg" id="seg-cook">
            <button data-v="0">0</button><button data-v="1">1</button>
            <button data-v="2">2</button><button data-v="3">3</button>
          </div>
        </div>
      </div>

      <div class="grid" style="margin-top:16px">
        <div class="f">
          <label>今日锚点</label>
          <div class="toggle" id="tg-anchor"><span class="dot"></span><span>碰过了</span></div>
        </div>
        <div class="f">
          <label>力量训练</label>
          <div class="toggle" id="tg-strength"><span class="dot"></span><span>做了</span></div>
        </div>
        <div class="f">
          <label>论文进度</label>
          <div class="seg cool" id="seg-thesis">
            <button data-v="0">无</button><button data-v="1">接触</button>
            <button data-v="2">推进</button><button data-v="3">显著</button>
          </div>
        </div>
      </div>

      <div class="grid" style="margin-top:16px">
        <div class="f">
          <label>状态档位</label>
          <div class="seg" id="seg-tier">
            <button data-v="1">顺境</button><button data-v="2">常态</button><button data-v="3">低谷</button>
          </div>
        </div>
        <div class="f" style="grid-column:span 2">
          <label>备注（不参与统计）</label>
          <input type="text" id="f-note" placeholder="一句话，写事实不写评价">
        </div>
      </div>
    </div>

    <div class="card">
      <h2>支出记账</h2>
      <div class="txform">
        <div class="seg" id="txCat">
          <button data-c="food">餐饮</button>
          <button data-c="collect">收藏品</button>
          <button data-c="life">服饰日用</button>
          <button data-c="api">API 订阅</button>
          <button data-c="learn">学习健康</button>
          <button data-c="misc">机动</button>
        </div>
        <div class="txrow">
          <input type="number" id="txAmt" step="1" min="0" placeholder="金额 元">
          <input type="text" id="txNote" placeholder="备注：买了什么、在哪（可留空）">
          <button class="btn primary" id="txAdd">记一笔</button>
        </div>
      </div>
      <div id="txToday"></div>
      <p class="hint" style="margin:12px 0 0">一天记多少笔都行，按实际发生记。单笔超过 3000 元时，先记下来，隔一夜再决定。</p>
    </div>
  </section>

  <!-- 仪表盘 -->
  <section class="view" id="v-dash">
    <div class="kpis" id="kpis"></div>
    <div class="card">
      <h2>体重与目标</h2>
      <div id="chartWeight"></div>
    </div>
    <div class="card">
      <h2>近 14 日娱乐时长</h2>
      <div id="chartRp"></div>
    </div>
    <div class="card">
      <h2>2027 年锚点热力图</h2>
      <div id="heat"></div>
      <div class="legend">
        <span>少</span>
        <i style="background:#EDF0F2"></i><i class="d1" style="background:rgba(47,111,107,.28)"></i>
        <i style="background:rgba(47,111,107,.62)"></i><i style="background:#2F6F6B"></i>
        <span>多</span>
        <span style="margin-left:auto" id="heatSum"></span>
      </div>
    </div>
    <div class="card">
      <h2>本周</h2>
      <div id="weekBox"></div>
    </div>
  </section>

  <!-- 里程碑 -->
  <section class="view" id="v-ms">
    <div class="card">
      <h2>主线</h2>
      <div id="msMain"></div>
    </div>
    <div class="card">
      <h2>支线</h2>
      <div id="msSub"></div>
    </div>
    <p class="hint">里程碑只有两种状态：做到、没做到。没有百分比，也没有落后评价。</p>
  </section>

  <!-- 预算 -->
  <section class="view" id="v-budget">
    <div class="card">
      <h2>年度总览</h2>
      <div id="budgetYear"></div>
    </div>
    <div class="qbar" id="qcards"></div>
    <p class="hint">按季度额度记账，不设月度上限。某个月超支没关系，季度不超即可。</p>
  </section>

  <!-- 复盘 -->
  <section class="view" id="v-review">
    <div class="card">
      <h2>本周复盘 · <span id="wlab" class="mono"></span></h2>
      <div class="q">
        <div class="lb">1. 这周推进了什么？（写事实，不写评价）</div>
        <textarea id="w-a" placeholder="例：终稿第三章改完，跑了两组数据"></textarea>
      </div>
      <div class="q">
        <div class="lb">2. 卡在哪？（具体到动作，不写“状态不好”）</div>
        <textarea id="w-b" placeholder="例：不知道第二篇该用哪块数据"></textarea>
      </div>
      <div class="q">
        <div class="lb">3. 下周只做哪一件？</div>
        <textarea id="w-c" placeholder="只写一件"></textarea>
      </div>
      <div class="f" style="max-width:320px">
        <label>本周档位</label>
        <div class="seg" id="seg-wtier">
          <button data-v="1">顺境</button><button data-v="2">常态</button><button data-v="3">低谷</button>
        </div>
      </div>
    </div>
    <div class="card">
      <h2>本月复盘 · <span id="mlab" class="mono"></span></h2>
      <div class="q">
        <div class="lb">这个月最值得留下的一条观察</div>
        <textarea id="m-note" placeholder="例：开始做饭的那两周，体重掉得明显，情绪也稳"></textarea>
      </div>
      <div id="mStats" class="hint"></div>
    </div>
  </section>

  <!-- 档案 -->
  <section class="view" id="v-archive">
    <div class="card">
      <h2>数据管理</h2>
      <div class="row">
        <button class="btn primary" id="expCsv">导出每日记录 CSV</button>
        <button class="btn" id="expTx">导出支出明细 CSV</button>
        <button class="btn" id="expJson">导出 JSON 备份</button>
        <button class="btn" id="impBtn">导入 JSON</button>
        <input type="file" id="impFile" accept=".json,application/json" style="display:none">
        <button class="btn danger" id="clearBtn">清空全部数据</button>
      </div>
      <p class="status" id="storageStatus" style="margin-top:14px"></p>
      <p class="hint" style="margin-top:10px">数据保存在这台设备的浏览器里，不上传任何服务器。换设备或清理浏览器前，请先导出 JSON 备份。</p>
    </div>
    <div class="card">
      <h2>最近记录</h2>
      <div style="overflow-x:auto"><table class="list" id="arTable"></table></div>
    </div>
  </section>
</main>

<footer>
  <div class="fwrap">
    <div class="status" id="footStatus"></div>
    <div class="row">
      <span id="saved">已保存</span>
    </div>
  </div>
</footer>

<script>
(function(){
"use strict";

/* ---------- 基础工具 ---------- */
var KEY="annual2027.v1";
var $=function(s,r){return (r||document).querySelector(s);};
var $$=function(s,r){return Array.prototype.slice.call((r||document).querySelectorAll(s));};

function pad(n){return n<10?"0"+n:""+n;}
function dstr(d){return d.getFullYear()+"-"+pad(d.getMonth()+1)+"-"+pad(d.getDate());}
function parseD(s){var p=s.split("-");return new Date(+p[0],+p[1]-1,+p[2]);}
function addDays(s,n){var d=parseD(s);d.setDate(d.getDate()+n);return dstr(d);}
function num(v){return (v===""||v===null||v===undefined)?null:Number(v);}

function isoWeek(d){
  var t=new Date(d.getTime());
  t.setHours(0,0,0,0);
  t.setDate(t.getDate()+3-((t.getDay()+6)%7));
  var w1=new Date(t.getFullYear(),0,4);
  var wn=1+Math.round(((t-w1)/86400000-3+((w1.getDay()+6)%7))/7);
  return {y:t.getFullYear(),n:wn};
}
function weekKey(s){var w=isoWeek(parseD(s));return w.y+"-W"+(w.n<10?"0"+w.n:""+w.n);}

/* ---------- 状态 ---------- */
var MEM=null, USE_LS=true;
try{ localStorage.setItem("__t","1"); localStorage.removeItem("__t"); }catch(e){ USE_LS=false; }

var DEF={
  v:1, entries:{}, tx:[], milestones:{}, weekly:{}, monthly:{},
  settings:{
    startWeight:88, targetWeight:78,
    novelTotal:15, novelDoneStart:4,
    budget:{food:17000,collect:35000,life:14000,api:2400,learn:6000,misc:10600}
  }
};
function clone(o){return JSON.parse(JSON.stringify(o));}

var S=load();

function load(){
  if(!USE_LS){
    if(MEM) return MEM;
    MEM=clone(DEF); return MEM;
  }
  try{
    var raw=localStorage.getItem(KEY);
    if(!raw) return clone(DEF);
    var o=JSON.parse(raw);
    var s=clone(DEF);
    s.entries=o.entries||{}; s.milestones=o.milestones||{};
    s.weekly=o.weekly||{}; s.monthly=o.monthly||{};
    s.tx=Array.isArray(o.tx)?o.tx:[];
    /* 旧版本：把每日的六个小计拆成流水 */
    var migrated=false;
    Object.keys(s.entries).forEach(function(k){
      var e=s.entries[k];
      if(e&&e.sp){
        Object.keys(e.sp).forEach(function(c){
          if(e.sp[c]) s.tx.push({id:"m"+k+c,d:k,c:c,a:+e.sp[c],n:"旧记录",ts:0});
        });
        delete e.sp; migrated=true;
      }
    });
    if(migrated){ try{ localStorage.setItem(KEY,JSON.stringify(s)); }catch(e2){} }
    if(o.settings) s.settings=Object.assign(s.settings,o.settings);
    if(o.settings&&o.settings.budget) s.settings.budget=Object.assign(DEF.settings.budget,o.settings.budget);
    return s;
  }catch(e){ return clone(DEF); }
}
var saveT=null;
function save(){
  if(USE_LS){
    try{ localStorage.setItem(KEY,JSON.stringify(S)); }
    catch(e){ USE_LS=false; MEM=S; }
  }else{ MEM=S; }
  var el=$("#saved"); el.classList.add("on");
  clearTimeout(saveT); saveT=setTimeout(function(){el.classList.remove("on");},900);
  updateFoot();
}
function updateFoot(){
  var days=0;
  var set={};
  Object.keys(S.entries).forEach(function(k){set[k]=1;});
  S.tx.forEach(function(x){set[x.d]=1;});
  days=Object.keys(set).length;
  var f=$("#footStatus"); if(!f) return;
  f.textContent = USE_LS ? ("本地存储 · "+days+" 天记录 · "+S.tx.length+" 笔支出") : "未启用本地存储";
}
function hasData(k){
  var e=getE(k);
  return (e&&!isEmpty(e))||txFor(k).length>0;
}
function allDays(){
  var set={};
  Object.keys(S.entries).forEach(function(k){if(hasData(k))set[k]=1;});
  S.tx.forEach(function(x){set[x.d]=1;});
  return Object.keys(set).sort();
}

/* ---------- 条目 ---------- */
var BLANK={sleep:null,weight:null,waist:null,rp:null,novel:null,cook:0,anchor:false,
  strength:false,thesis:0,tier:2,note:""};

function entry(date){
  if(!S.entries[date]) S.entries[date]=clone(BLANK);
  return S.entries[date];
}
function getE(date){ return S.entries[date]||null; }
function isEmpty(e){
  if(!e) return true;
  return e.sleep===null&&e.weight===null&&e.waist===null&&e.rp===null&&e.novel===null
    &&!e.anchor&&!e.strength&&!e.cook&&!e.thesis&&!e.note;
}

/* ---------- 当前日期 ---------- */
var CUR=dstr(new Date());

/* ---------- 今日表单 ---------- */
var segs={};

function setSeg(id,val){
  var box=$("#"+id); if(!box) return;
  $$("button",box).forEach(function(b){ b.classList.toggle("on", String(b.dataset.v)===String(val)); });
}
function segVal(id){
  var b=$("#"+id+" button.on"); return b?b.dataset.v:null;
}

function fillForm(d){
  var e=getE(d);
  $("#dlab").textContent=d;
  $("#date").value=d;
  $("#f-sleep").value = e&&e.sleep!=null?e.sleep:"";
  $("#f-weight").value= e&&e.weight!=null?e.weight:"";
  $("#f-waist").value = e&&e.waist!=null?e.waist:"";
  $("#f-rp").value    = e&&e.rp!=null?e.rp:"";
  $("#f-novel").value = e&&e.novel!=null?e.novel:"";
  setSeg("seg-cook", e?e.cook:0);
  setSeg("seg-thesis", e?e.thesis:0);
  setSeg("seg-tier", e?e.tier:2);
  $("#tg-anchor").classList.toggle("on", !!(e&&e.anchor));
  $("#tg-strength").classList.toggle("on", !!(e&&e.strength));
  $("#f-note").value = e?e.note:"";
  renderTx();
  tierBanner(d);
}

function readForm(){
  var d=CUR;
  var e=entry(d);
  e.sleep = num($("#f-sleep").value);
  e.weight= num($("#f-weight").value);
  e.waist = num($("#f-waist").value);
  e.rp    = num($("#f-rp").value);
  e.novel = num($("#f-novel").value);
  e.cook  = +segVal("seg-cook");
  e.thesis= +segVal("seg-thesis")||0;
  e.tier  = +segVal("seg-tier")||2;
  e.anchor= $("#tg-anchor").classList.contains("on");
  e.strength=$("#tg-strength").classList.contains("on");
  e.note  = $("#f-note").value;
  return e;
}

function onChange(){
  readForm();
  save();
  if(active==="dash") renderDash();
  if(active==="budget") renderBudget();
  if(active==="archive") renderArchive();
}

["f-sleep","f-weight","f-waist","f-rp","f-novel","f-note"].forEach(function(id){
  var el=$("#"+id); if(el) el.addEventListener("input",onChange);
});

[["tg-anchor"],["tg-strength"]].forEach(function(a){
  var el=$("#"+a[0]);
  el.addEventListener("click",function(){ el.classList.toggle("on"); onChange(); });
});

["seg-cook","seg-thesis","seg-tier"].forEach(function(id){
  var box=$("#"+id);
  box.addEventListener("click",function(ev){
    var b=ev.target.closest("button"); if(!b) return;
    $$("button",box).forEach(function(x){x.classList.remove("on");});
    b.classList.add("on"); onChange();
  });
});

/* ---------- 支出流水 ---------- */
var CATNAME={food:"餐饮",collect:"收藏品",life:"服饰日用",api:"API 订阅",learn:"学习健康",misc:"机动"};
var curCat="food";

function uid(){return Math.random().toString(36).slice(2,8)+Date.now().toString(36).slice(-4);}
function txFor(d){return S.tx.filter(function(x){return x.d===d;});}
function txSum(d){return txFor(d).reduce(function(a,x){return a+(+x.a||0);},0);}
function dayCat(d,c){var t=0;S.tx.forEach(function(x){if(x.d===d&&x.c===c)t+=(+x.a||0);});return t;}

function renderTx(){
  $$("#txCat button").forEach(function(b){b.classList.toggle("on",b.dataset.c===curCat);});
  var list=txFor(CUR).slice().sort(function(a,b){return (b.ts||0)-(a.ts||0);});
  var box=$("#txToday");
  if(!list.length){
    box.innerHTML='<p class="hint" style="margin-top:12px">'+CUR+' 还没有记账。</p>';
    return;
  }
  var h='<div class="txlist">';
  list.forEach(function(x){
    h+='<div class="txitem"><span class="c">'+(CATNAME[x.c]||x.c)+'</span>'+
       '<span class="n">'+esc(x.n||"")+'</span>'+
       '<span class="a">¥'+(+x.a).toLocaleString()+'</span>'+
       '<button class="x" data-id="'+x.id+'" title="删除这一笔">×</button></div>';
  });
  var mk=CUR.slice(0,7), mc=0, ma=0;
  S.tx.forEach(function(x){
    if(String(x.d).slice(0,7)===mk){ mc++; ma+=(+x.a||0); }
  });
  h+='</div><div class="txsum"><span>当日 '+list.length+' 笔 · ¥'+txSum(CUR).toLocaleString()+
     '</span><span>本月 '+mc+' 笔 · ¥'+ma.toLocaleString()+'</span></div>';
  box.innerHTML=h;
  $$("#txToday .x").forEach(function(b){
    b.addEventListener("click",function(){
      var id=b.dataset.id;
      S.tx=S.tx.filter(function(x){return x.id!==id;});
      save(); renderTx();
      if(active==="budget") renderBudget();
      if(active==="archive") renderArchive();
    });
  });
}

function addTx(){
  var a=num($("#txAmt").value);
  if(a===null||a<=0){ $("#txAmt").focus(); return; }
  S.tx.push({id:uid(),d:CUR,c:curCat,a:a,n:$("#txNote").value.trim(),ts:Date.now()});
  save();
  $("#txAmt").value=""; $("#txNote").value="";
  $("#txAmt").focus();
  renderTx();
  if(active==="budget") renderBudget();
  if(active==="archive") renderArchive();
}

$("#txCat").addEventListener("click",function(ev){
  var b=ev.target.closest("button"); if(!b) return;
  curCat=b.dataset.c; renderTx();
});
$("#txAdd").addEventListener("click",addTx);
["txAmt","txNote"].forEach(function(id){
  $("#"+id).addEventListener("keydown",function(ev){
    if(ev.key==="Enter"){ ev.preventDefault(); addTx(); }
  });
});

/* ---------- 低档检测 ---------- */
function lastAnchorGap(d){
  var n=0, s=d;
  for(var i=0;i<30;i++){
    var e=getE(s);
    if(e&&e.anchor) return n;
    n++; s=addDays(s,-1);
  }
  return 30;
}
function tierBanner(d){
  var b=$("#tierBanner");
  if(!Object.keys(S.entries).length){ b.classList.remove("on"); return; }
  var gap=lastAnchorGap(d);
  if(gap>=3){
    b.classList.add("on");
    b.innerHTML="<b>已经 "+gap+" 天没碰锚点了。</b>按规则自动降到低谷档：只保锚点和记录，其余全部挂起。不需要补课，也不需要自责。";
  }else{ b.classList.remove("on"); }
}

/* ---------- 日期导航 ---------- */
$("#date").addEventListener("change",function(){ CUR=this.value; fillForm(CUR); });
$("#dprev").addEventListener("click",function(){ CUR=addDays(CUR,-1); fillForm(CUR); });
$("#dnext").addEventListener("click",function(){ CUR=addDays(CUR,1); fillForm(CUR); });
$("#dtoday").addEventListener("click",function(){ CUR=dstr(new Date()); fillForm(CUR); });

/* ---------- Tab 切换 ---------- */
var active="today";
$("#tabs").addEventListener("click",function(ev){
  var b=ev.target.closest(".tab"); if(!b) return;
  active=b.dataset.v;
  $$(".tab").forEach(function(t){t.classList.toggle("on",t===b);});
  $$(".view").forEach(function(v){v.classList.toggle("on",v.id==="v-"+active);});
  render();
});

function render(){
  if(active==="today") fillForm(CUR);
  if(active==="dash") renderDash();
  if(active==="ms") renderMs();
  if(active==="budget") renderBudget();
  if(active==="review") renderReview();
  if(active==="archive") renderArchive();
}

/* ---------- 仪表盘 ---------- */
function entriesInRange(from,to){
  var out=[], s=from;
  while(s<=to){ var e=getE(s); if(e&&!isEmpty(e)) out.push({d:s,e:e}); s=addDays(s,1); }
  return out;
}
function fmt(v,d){ if(v==null||isNaN(v)) return "—"; return (d!=null?Number(v).toFixed(d):v); }

function renderDash(){
  var d=CUR, wk7=addDays(d,-6);
  var week=entriesInRange(wk7,d);
  var anchors=week.filter(function(x){return x.e.anchor;}).length;
  var month=d.slice(0,7);
  var rpSum=0, spendSum=0, w=null, wd=null, novel=0;
  Object.keys(S.entries).forEach(function(k){
    var e=S.entries[k]; if(!e) return;
    if(k.slice(0,7)===month){
      if(e.rp) rpSum+=e.rp;
      var s=0; Object.keys(e.sp||{}).forEach(function(c){ if(e.sp[c]) s+=e.sp[c]; });
      spendSum+=s;
      if(e.novel) novel+=e.novel;
    }
    if(e.weight!=null&&k<=d){ if(!wd||k>wd){ wd=k; w=e.weight; } }
  });

  var streak=0, cur=d;
  while(hasData(cur)){ streak++; cur=addDays(cur,-1); }

  var kp=[
    {k:"连续记录",v:streak,u:"天",s:"截至 "+d},
    {k:"本周锚点",v:anchors+" / 7",s:"完成率 "+Math.round(anchors/7*100)+"%"},
    {k:"本月娱乐",v:fmt(rpSum,1),u:"小时",s:"折算约 "+fmt(rpSum*700/10000,1)+" 万字"},
    {k:"当前体重",v:w!=null?fmt(w,1):"—",u:w!=null?"kg":"",s:w!=null?("距目标 "+fmt(w-S.settings.targetWeight,1)+" kg"):"尚未记录"}
  ];
  $("#kpis").innerHTML=kp.map(function(x){
    return '<div class="kpi"><div class="k">'+x.k+'</div><div class="v">'+x.v+
      (x.u?'<small>'+x.u+'</small>':'')+'</div><div class="s">'+x.s+'</div></div>';
  }).join("");

  drawWeight(d);
  drawRp(d);
  drawHeat();

  // 本周三件事
  var wkey=weekKey(d);
  var wr=S.weekly[wkey]||{};
  var cnt=0;
  var e7=entriesInRange(wk7,d);
  var thesisDays=e7.filter(function(x){return x.e.thesis>=1;}).length;
  var strDays=e7.filter(function(x){return x.e.strength;}).length;
  var novelW=e7.reduce(function(a,x){return a+((x.e.novel)||0);},0);
  if(thesisDays>0)cnt++; if(strDays>0)cnt++; if(novelW>0)cnt++;
  $("#weekBox").innerHTML=
    '<table class="list"><tbody>'+
    row("学业推进", thesisDays+" 天有接触", thesisDays>0)+
    row("力量训练", strDays+" 次", strDays>0)+
    row("小说", novelW+" 字", novelW>0)+
    '</tbody></table>'+
    '<p class="hint" style="margin-top:12px">本周完成 '+cnt+' / 3 项。达标线是 2 项。'+(wr.c?('<br>下周只做：<b>'+esc(wr.c)+'</b>'):"")+'</p>';
}
function row(a,b,ok){
  return '<tr><td style="width:110px;color:var(--grey)">'+a+'</td><td>'+b+
    '</td><td style="text-align:right;color:'+(ok?"var(--teal)":"#C0C6CC")+'">'+(ok?"●":"○")+'</td></tr>';
}
function esc(s){
  return String(s==null?"":s).replace(/[&<>"']/g,function(c){
    return {"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c];
  });
}

function drawWeight(d){
  var from=addDays(d,-89);
  var pts=[];
  for(var s=from;s<=d;s=addDays(s,1)){
    var e=getE(s); if(e&&e.weight!=null) pts.push({d:s,v:e.weight});
  }
  var box=$("#chartWeight");
  if(pts.length<2){
    box.innerHTML='<p class="hint">记录两天以上才会出现曲线。'+
      (pts.length===1?'当前 '+pts[0].v+' kg。':'')+'</p>'; return;
  }
  var W=860,H=200,PL=44,PR=16,PT=14,PB=26;
  var min=Math.min.apply(null,pts.map(function(p){return p.v;}));
  var max=Math.max.apply(null,pts.map(function(p){return p.v;}));
  var tgt=S.settings.targetWeight;
  min=Math.min(min,tgt-2); max=Math.max(max,tgt+2);
  var pad2=(max-min)*0.12||1; min-=pad2; max+=pad2;
  var X=function(i){return PL+(W-PL-PR)*(i/(pts.length-1));};
  var Y=function(v){return PT+(H-PT-PB)*(1-(v-min)/(max-min));};
  var path=pts.map(function(p,i){return (i?"L":"M")+X(i).toFixed(1)+","+Y(p.v).toFixed(1);}).join(" ");
  var area=path+" L"+X(pts.length-1).toFixed(1)+","+(H-PB)+" L"+PL+","+(H-PB)+" Z";
  var gridY=[], gy, stepY=Math.max(1,Math.ceil((max-min)/6));
  for(gy=Math.ceil(min/stepY)*stepY;gy<=max;gy+=stepY){ gridY.push({v:gy,y:Y(gy)}); }
  var last=pts[pts.length-1];
  var svg='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;height:auto">';
  svg+='<defs><linearGradient id="gw" x1="0" y1="0" x2="0" y2="1">'+
       '<stop offset="0" stop-color="#2F6F6B" stop-opacity=".16"/>'+
       '<stop offset="1" stop-color="#2F6F6B" stop-opacity="0"/></linearGradient></defs>';
  gridY.forEach(function(g){
    svg+='<line x1="'+PL+'" y1="'+g.y+' " x2="'+(W-PR)+'" y2="'+g.y+'" stroke="#EDF0F2" stroke-width="1"/>';
    svg+='<text x="'+(PL-8)+'" y="'+(g.y+4)+'" font-size="11" fill="#8A939B" text-anchor="end">'+g.v+'</text>';
  });
  svg+='<line x1="'+PL+'" y1="'+Y(tgt)+'" x2="'+(W-PR)+'" y2="'+Y(tgt)+'" stroke="#C08A3E" stroke-width="1.2" stroke-dasharray="5 3"/>';
  svg+='<text x="'+(W-PR)+'" y="'+(Y(tgt)-6)+'" font-size="11" fill="#C08A3E" text-anchor="end">目标 '+tgt+' kg</text>';
  svg+='<path d="'+area+'" fill="url(#gw)"/>';
  svg+='<path d="'+path+'" fill="none" stroke="#2F6F6B" stroke-width="2" stroke-linejoin="round"/>';
  /* 七日移动平均 */
  svg+='<circle cx="'+X(pts.length-1)+'" cy="'+Y(last.v)+'" r="3.6" fill="#fff" stroke="#2F6F6B" stroke-width="2"/>';
  svg+='<text x="'+(X(pts.length-1)-6)+'" y="'+(Y(last.v)-9)+'" font-size="11.5" fill="#2B333B" text-anchor="end">'+last.v+'</text>';
  svg+='<text x="'+PL+'" y="'+(H-8)+'" font-size="11" fill="#8A939B">'+pts[0].d.slice(5)+'</text>';
  svg+='<text x="'+(W-PR)+'" y="'+(H-8)+'" font-size="11" fill="#8A939B" text-anchor="end">'+last.d.slice(5)+'</text>';
  svg+='</svg>';
  box.innerHTML=svg;
}

function drawRp(d){
  var N=14,from=addDays(d,-(N-1)),vals=[];
  for(var s=from;s<=d;s=addDays(s,1)){
    var e=getE(s); vals.push({d:s,v:e&&e.rp!=null?e.rp:0,has:!!(e&&e.rp!=null)});
  }
  var W=860,H=140,PL=30,PR=10,PT=10,PB=22;
  var max=Math.max.apply(null,vals.map(function(x){return x.v;}).concat([8]));
  var bw=(W-PL-PR)/N*0.62;
  var svg='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;height:auto">';
  [0,max/2,max].forEach(function(g){
    var y=PT+(H-PT-PB)*(1-g/max);
    svg+='<line x1="'+PL+'" y1="'+y+'" x2="'+(W-PR)+'" y2="'+y+'" stroke="#EDF0F2"/>';
    svg+='<text x="'+(PL-6)+'" y="'+(y+4)+'" font-size="10.5" fill="#8A939B" text-anchor="end">'+Math.round(g)+'</text>';
  });
  vals.forEach(function(x,i){
    var cx=PL+(W-PL-PR)*(i+0.5)/N;
    var h=(H-PT-PB)*(x.v/max);
    var y=H-PB-h;
    var col=x.v>4?"#C08A3E":"#2F6F6B";
    if(!x.has) col="#E6EAED";
    svg+='<rect x="'+(cx-bw/2)+'" y="'+y+'" width="'+bw+'" height="'+Math.max(h,1.5)+'" rx="2" fill="'+col+(x.has?"":"")+'" opacity="'+(x.has?1:0.55)+'"/>';
    if(i%2===0) svg+='<text x="'+cx+'" y="'+(H-6)+'" font-size="10" fill="#8A939B" text-anchor="middle">'+x.d.slice(8)+'</text>';
  });
  svg+='</svg>';
  $("#chartRp").innerHTML=svg+'<p class="hint" style="margin-top:8px">按每天 3 小时计，14 天合计 '+fmt(vals.reduce(function(a,x){return a+x.v;},0),1)+' 小时。</p>';
}

function drawHeat(){
  var y=2027, start=new Date(y,0,1), end=new Date(y,11,31);
  var first=start, offset=(first.getDay()+6)%7; // 周一为一周起点
  var cells=[], s=dstr(start), guard=0;
  for(var i=0;i<offset;i++) cells.push(null);
  while(s<=dstr(end)&&guard<400){
    var e=getE(s);
    var cls="";
    if(e&&!isEmpty(e)){
      var n=(e.anchor?1:0)+(e.thesis>=1?1:0)+(e.cook>0?1:0)+(e.strength?1:0);
      cls=n>=3?"d3":(n===2?"d2":(n===1?"d1":"d1"));
      if(n===0) cls="d1";
    }
    cells.push({d:s,cls:cls});
    s=addDays(s,1); guard++;
  }
  var total=cells.filter(function(c){return c&&c.cls;}).length;
  var anchors=Object.keys(S.entries).filter(function(k){return k.slice(0,4)==="2027"&&S.entries[k].anchor;}).length;
  var html='<div class="heat">';
  cells.forEach(function(c){
    html+= c? '<i class="'+c.cls+'" title="'+c.d+'"></i>' : '<i style="background:transparent"></i>';
  });
  html+='</div>';
  $("#heat").innerHTML=html;
  $("#heatSum").textContent="已记录 "+total+" 天 · 锚点 "+anchors+" 天";
}

/* ---------- 里程碑 ---------- */
var MS=[
  {id:"M1",n:"硕士论文初稿交付",d:"2027-01-10",k:"main"},
  {id:"M2",n:"论文数据切分方案定稿",d:"2027-02-28",k:"main"},
  {id:"M3",n:"终稿第一轮修改完成",d:"2027-03-31",k:"main"},
  {id:"M4",n:"终稿提交与答辩",d:"2027-05-18",k:"main"},
  {id:"M5",n:"论文一投出",d:"2027-07-31",k:"main"},
  {id:"M6",n:"博士入学",d:"2027-09-01",k:"main"},
  {id:"M7",n:"论文二初稿完成",d:"2027-12-31",k:"main"},
  {id:"A1",n:"体重降到 78 kg",d:"2027-12-31",k:"sub"},
  {id:"B1",n:"同人写到第 15 章完结",d:"2027-12-31",k:"sub"}
];
function renderMs(){
  var today=dstr(new Date());
  function line(m){
    var st=S.milestones[m.id]||{};
    var left=Math.round((parseD(m.d)-parseD(today))/86400000);
    var lt=st.done?"已完成":(left<0?"已过期 "+(0-left)+" 天":left+" 天后");
    return '<div class="ms '+(st.done?"done":"")+'" data-id="'+m.id+'">'+
      '<div class="box"></div><div class="t"><div class="n">'+m.n+
      '</div><div class="d">'+m.d+' · '+lt+'</div></div></div>';
  }
  $("#msMain").innerHTML=MS.filter(function(m){return m.k==="main";}).map(line).join("");
  $("#msSub").innerHTML=MS.filter(function(m){return m.k==="sub";}).map(line).join("");
  $$(".ms").forEach(function(el){
    el.addEventListener("click",function(){
      var id=el.dataset.id;
      var cur=S.milestones[id]||{};
      S.milestones[id]={done:!cur.done,date:!cur.done?dstr(new Date()):null};
      save(); renderMs();
    });
  });
}

/* ---------- 预算 ---------- */
var CATS=[
  {k:"collect",n:"收藏品",v:35000,warn:true},
  {k:"food",n:"餐饮",v:17000},
  {k:"life",n:"服饰·日用·娱乐",v:14000},
  {k:"misc",n:"机动",v:10600},
  {k:"learn",n:"学习与健康",v:6000},
  {k:"api",n:"API 与订阅",v:2400}
];
function spent(year,months,cat){
  var t=0;
  S.tx.forEach(function(x){
    var d=String(x.d||"");
    if(d.slice(0,4)!==String(year)) return;
    if(months.indexOf(+d.slice(5,7))<0) return;
    if(x.c===cat) t+=(+x.a||0);
  });
  return t;
}
function bar(pct,warn){
  var cls=pct>100?"over":(warn&&pct>80?"warn":"");
  return '<div class="bar"><i class="'+cls+'" style="width:'+Math.min(pct,100)+'%"></i></div>';
}
function renderBudget(){
  var yr=2027;
  var totalBud=CATS.reduce(function(a,c){return a+c.v;},0);
  var totalSpent=CATS.reduce(function(a,c){return a+spent(yr,[1,2,3,4,5,6,7,8,9,10,11,12],c.k);},0);
  var yp=Math.round(totalSpent/totalBud*100);
  var html='<div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px">'+
    '<span>全年已用 <b class="mono">¥'+totalSpent.toLocaleString()+'</b></span>'+
    '<span style="color:var(--grey)">额度 ¥'+totalBud.toLocaleString()+' · '+yp+'%</span></div>'+bar(yp);
  html+='<div style="margin-top:16px">';
  CATS.forEach(function(c){
    var sp=spent(yr,[1,2,3,4,5,6,7,8,9,10,11,12],c.k);
    var p=Math.round(sp/c.v*100);
    html+='<div class="crow"><div class="cl"><span>'+c.n+'</span><span>¥'+sp.toLocaleString()+
      ' / '+c.v.toLocaleString()+'</span></div>'+bar(p,c.warn)+'</div>';
  });
  html+='</div>';
  if(spent(yr,[1,2,3,4,5,6,7,8,9,10,11,12],"collect")>35000){
    html+='<p class="hint" style="margin-top:12px;color:var(--rose)">收藏品已超年度额度。按规则从上季度扣减，不追责。</p>';
  }
  $("#budgetYear").innerHTML=html;

  var qs=[[1,2,3],[4,5,6],[7,8,9],[10,11,12]];
  $("#qcards").innerHTML=qs.map(function(q,i){
    var bud=Math.round(totalBud/4), sp=0;
    CATS.forEach(function(c){ sp+=spent(yr,q,c.k); });
    var p=bud?Math.round(sp/bud*100):0;
    var cl=spent(yr,q,"collect"), cBud=Math.round(35000/4);
    return '<div class="qcard"><div class="qh"><b>Q'+(i+1)+'</b><span>'+p+'%</span></div>'+
      '<div style="font-size:18px;font-weight:600" class="mono">¥'+sp.toLocaleString()+'</div>'+
      '<div style="font-size:11.5px;color:var(--grey);margin-bottom:8px">额度 ¥'+bud.toLocaleString()+'</div>'+
      bar(p)+
      '<div style="font-size:11.5px;color:var(--grey);margin-top:10px">收藏品 ¥'+cl.toLocaleString()+
      ' / '+cBud.toLocaleString()+'</div>'+bar(Math.round(cl/cBud*100),true)+
      '</div>';
  }).join("");
}

/* ---------- 复盘 ---------- */
function renderReview(){
  var d=CUR, wk=weekKey(d);
  $("#wlab").textContent=wk;
  $("#mlab").textContent=d.slice(0,7);
  var w=S.weekly[wk]||{};
  $("#w-a").value=w.a||""; $("#w-b").value=w.b||""; $("#w-c").value=w.c||"";
  setSeg("seg-wtier", w.tier||2);
  $("#m-note").value=(S.monthly[d.slice(0,7)]||{}).note||"";

  var es=Object.keys(S.entries).filter(function(k){return k.slice(0,7)===d.slice(0,7);})
    .map(function(k){return S.entries[k];});
  var rp=es.reduce(function(a,e){return a+(e.rp||0);},0);
  var anc=es.filter(function(e){return e.anchor;}).length;
  var nv=es.reduce(function(a,e){return a+(e.novel||0);},0);
  var ws=es.map(function(e){return e.weight;}).filter(function(v){return v!=null;});
  var w0=ws.length?ws[0]:null, w1=ws.length?ws[ws.length-1]:null;
  $("#mStats").innerHTML="本月记录 "+es.length+" 天 · 锚点 "+anc+" 天 · 娱乐 "+fmt(rp,1)+
    " 小时 · 写作 "+nv+" 字"+(w0!=null&&w1!=null?(" · 体重 "+w0+" → "+w1+" kg"):"");
}
["w-a","w-b","w-c"].forEach(function(id){
  $("#"+id).addEventListener("input",function(){
    var wk=weekKey(CUR);
    S.weekly[wk]=S.weekly[wk]||{};
    S.weekly[wk][id==="w-a"?"a":(id==="w-b"?"b":"c")]=this.value;
    save();
  });
});
$("#m-note").addEventListener("input",function(){
  var m=CUR.slice(0,7);
  S.monthly[m]=S.monthly[m]||{};
  S.monthly[m].note=this.value; save();
});
$("#seg-wtier").addEventListener("click",function(ev){
  var b=ev.target.closest("button"); if(!b) return;
  $$("button",this).forEach(function(x){x.classList.remove("on");});
  b.classList.add("on");
  var wk=weekKey(CUR); S.weekly[wk]=S.weekly[wk]||{};
  S.weekly[wk].tier=+b.dataset.v; save();
});

/* ---------- 档案 ---------- */
function renderArchive(){
  var keys=allDays().reverse().slice(0,30);
  var h='<thead><tr><th>日期</th><th>锚点</th><th>体重</th><th>娱乐</th><th>写作</th><th>支出</th><th>备注</th></tr></thead><tbody>';
  if(!keys.length){ h+='<tr><td colspan="7" style="color:var(--grey)">还没有记录。</td></tr>'; }
  keys.forEach(function(k){
    var e=S.entries[k]||{};
    var sp=txSum(k);
    var n=txFor(k).length;
    h+='<tr><td class="mono">'+k+'</td><td>'+(e.anchor?"●":"○")+'</td><td class="mono">'+
      (e.weight!=null?e.weight:"—")+'</td><td class="mono">'+(e.rp!=null?e.rp:"—")+
      '</td><td class="mono">'+(e.novel||"—")+'</td><td class="mono">'+
      (sp?("¥"+sp.toLocaleString()+(n>1?'<span style="color:var(--grey);font-size:11px"> ('+n+'笔)</span>':"")):"")+
      '</td><td>'+esc(e.note||"")+'</td></tr>';
  });
  h+='</tbody>';
  $("#arTable").innerHTML=h;

  var st=$("#storageStatus"), fs=$("#footStatus");
  var dset={}; Object.keys(S.entries).forEach(function(k){dset[k]=1;});
  S.tx.forEach(function(x){dset[x.d]=1;});
  var n=Object.keys(dset).length;
  if(USE_LS){
    st.className="status"; st.innerHTML="存储正常 · <b>"+n+"</b> 天记录、<b>"+S.tx.length+"</b> 笔支出，保存在本机浏览器。";
    updateFoot();
  }else{
    st.className="status err"; st.innerHTML="<b>本浏览器禁用了本地存储。</b>当前数据只存在于这个页面里，关闭后会丢失。请用「导出 JSON 备份」保存。";
    fs.innerHTML="未启用本地存储";
  }
}

/* ---------- 导出 ---------- */
function download(name,text,mime){
  var blob=new Blob([text],{type:mime||"text/plain;charset=utf-8"});
  var a=document.createElement("a");
  a.href=URL.createObjectURL(blob); a.download=name;
  document.body.appendChild(a); a.click();
  setTimeout(function(){URL.revokeObjectURL(a.href);a.remove();},400);
}
$("#expCsv").addEventListener("click",function(){
  var cols=["date","sleep","anchor","cook","strength","weight","waist","entertainment",
    "novel_words","thesis","spend_collect","spend_food","spend_life","spend_api",
    "spend_learn","spend_misc","tier","note"];
  var lines=[cols.join(",")];
  allDays().forEach(function(k){
    var e=S.entries[k]||{};
    var v=[k,e.sleep==null?"":e.sleep,e.anchor?1:0,e.cook||0,e.strength?1:0,
      e.weight==null?"":e.weight,e.waist==null?"":e.waist,e.rp==null?"":e.rp,
      e.novel==null?"":e.novel,e.thesis||0,
      dayCat(k,"collect"),dayCat(k,"food"),dayCat(k,"life"),dayCat(k,"api"),
      dayCat(k,"learn"),dayCat(k,"misc"),
      e.tier||2,"\""+String(e.note||"").replace(/"/g,'""')+"\""];
    lines.push(v.join(","));
  });
  download("年度记录_"+dstr(new Date())+".csv","﻿"+lines.join("\r\n"),"text/csv;charset=utf-8");
});
$("#expTx").addEventListener("click",function(){
  var lines=["date,category,amount,note"];
  S.tx.slice().sort(function(a,b){
    if(a.d!==b.d) return a.d<b.d?-1:1;
    return (a.ts||0)-(b.ts||0);
  }).forEach(function(x){
    lines.push([x.d,CATNAME[x.c]||x.c,(+x.a||0),
      "\""+String(x.n||"").replace(/"/g,'""')+"\""].join(","));
  });
  download("支出明细_"+dstr(new Date())+".csv","﻿"+lines.join("\r\n"),"text/csv;charset=utf-8");
});
$("#expJson").addEventListener("click",function(){
  download("年度备份_"+dstr(new Date())+".json",JSON.stringify(S,null,2),"application/json");
});
$("#impBtn").addEventListener("click",function(){ $("#impFile").click(); });
$("#impFile").addEventListener("change",function(){
  var f=this.files[0]; if(!f) return;
  var r=new FileReader();
  r.onload=function(){
    try{
      var o=JSON.parse(r.result);
      if(!o||!o.entries) throw new Error("格式不对");
      if(!confirm("导入会覆盖当前全部数据，确定吗？")) return;
      S.entries=o.entries||{};
      S.milestones=o.milestones||{};
      S.weekly=o.weekly||{}; S.monthly=o.monthly||{};
      if(o.settings) S.settings=Object.assign(S.settings,o.settings);
      save(); render(); alert("已导入 "+Object.keys(S.entries).length+" 条记录。");
    }catch(err){ alert("导入失败："+err.message); }
  };
  r.readAsText(f); this.value="";
});
$("#clearBtn").addEventListener("click",function(){
  if(!confirm("将清空所有记录、里程碑与复盘，无法撤销。建议先导出备份。\n确定继续吗？")) return;
  S=clone(DEF); save(); render();
});

/* ---------- 启动 ---------- */
$("#date").value=CUR;
fillForm(CUR);
renderArchive();
})();
</script>
</body>
</html>
