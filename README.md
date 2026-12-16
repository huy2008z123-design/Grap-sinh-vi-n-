# Grap-sinh-vi-n-
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#00a859">
<meta name="description" content="Grab Sinh Viên - Đặt xe, đặt đồ ăn và quản lý ưu đãi dành cho sinh viên.">
<title>Grab Sinh Viên | Đi học, đi chơi, ăn ngon</title>
<style>
:root{--green:#00a859;--green2:#008f4c;--ink:#17231d;--muted:#718078;--bg:#f4f7f5;--line:#e7eee9;--white:#fff;--orange:#ffb84d;--shadow:0 12px 34px rgba(22,55,38,.08)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}button,input,select{font:inherit}button{cursor:pointer}.app{max-width:1180px;margin:auto;padding:0 22px 48px}.topbar{height:76px;display:flex;align-items:center;justify-content:space-between;gap:18px}.brand{display:flex;align-items:center;gap:10px;font-weight:900;font-size:21px;letter-spacing:-.7px}.brandmark{width:39px;height:39px;border-radius:13px;background:var(--green);color:#fff;display:grid;place-items:center;font-weight:950;font-size:22px;box-shadow:0 7px 16px #00a85938}.brand span em{font-style:normal;color:var(--green)}.top-actions{display:flex;align-items:center;gap:10px}.pill{border:1px solid var(--line);background:#fff;border-radius:99px;padding:9px 14px;font-weight:700}.avatar{width:38px;height:38px;border-radius:50%;background:#dff5e8;color:var(--green2);display:grid;place-items:center;font-weight:900}
.hero{background:linear-gradient(115deg,#003f2a,#008c4d 66%,#00b96b);color:#fff;border-radius:27px;padding:34px 38px;display:grid;grid-template-columns:1.3fr .7fr;align-items:center;overflow:hidden;position:relative;box-shadow:var(--shadow)}.hero:after{content:"";position:absolute;width:310px;height:310px;border:1px solid #ffffff26;border-radius:50%;right:5%;top:-150px;box-shadow:0 0 0 38px #ffffff0d,0 0 0 78px #ffffff0a}.eyebrow{text-transform:uppercase;letter-spacing:1.8px;font-size:11px;font-weight:900;color:#b6f4d1}.hero h1{font-size:clamp(29px,4vw,46px);line-height:1.08;letter-spacing:-1.8px;margin:10px 0 12px;max-width:570px}.hero p{color:#d7f4e4;margin:0 0 20px;max-width:500px}.hero-cta{display:flex;gap:10px;flex-wrap:wrap}.btn{border:0;border-radius:13px;padding:12px 17px;font-weight:850;transition:.18s;display:inline-flex;align-items:center;justify-content:center;gap:8px}.btn:hover{transform:translateY(-1px)}.btn-white{background:#fff;color:#087a45}.btn-glass{background:#ffffff1c;color:#fff;border:1px solid #ffffff4a}.hero-art{position:relative;z-index:1;display:grid;place-items:center;min-height:170px}.hero-circle{width:190px;height:190px;border-radius:50%;background:#ffffff18;border:1px solid #ffffff3b;display:grid;place-items:center;font-size:92px;transform:rotate(-8deg)}
.quick-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin:18px 0 24px}.stat{background:#fff;border:1px solid var(--line);border-radius:17px;padding:15px 17px;display:flex;align-items:center;gap:12px}.stat-icon{width:40px;height:40px;border-radius:13px;background:#e9f8ef;display:grid;place-items:center;font-size:20px}.stat strong{display:block;font-size:16px}.stat small{color:var(--muted)}
.layout{display:grid;grid-template-columns:minmax(0,1fr) 310px;gap:22px;align-items:start}.main-card,.side-card{background:#fff;border:1px solid var(--line);border-radius:21px;padding:22px;box-shadow:var(--shadow)}.section-head{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:17px}.section-head h2{font-size:21px;letter-spacing:-.5px;margin:0}.section-head p{margin:3px 0 0;color:var(--muted);font-size:13px}.tabs{display:flex;gap:7px;background:#f0f5f2;padding:5px;border-radius:14px;margin-bottom:20px}.tab{flex:1;border:0;background:transparent;border-radius:10px;padding:10px 8px;font-weight:800;color:#6c7a72}.tab.active{background:#fff;color:var(--green2);box-shadow:0 3px 10px #173b2710}.field{display:grid;gap:7px;margin-bottom:13px}.field label{font-size:12px;font-weight:850;color:#526158}.field input,.field select{width:100%;border:1px solid #dfe9e2;border-radius:12px;padding:12px 13px;outline:none;background:#fff;color:var(--ink)}.field input:focus,.field select:focus{border-color:var(--green);box-shadow:0 0 0 3px #00a85916}.two{display:grid;grid-template-columns:1fr 1fr;gap:12px}.full{width:100%}.primary{background:var(--green);color:#fff}.primary:hover{background:var(--green2)}.soft{background:#eaf8ef;color:#087a45}.muted{color:var(--muted)}.food-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}.food{border:1px solid var(--line);border-radius:16px;padding:11px;display:grid;grid-template-columns:76px 1fr;gap:12px;align-items:center}.food-emoji{height:76px;border-radius:13px;background:#fff3e4;display:grid;place-items:center;font-size:36px}.food:nth-child(2) .food-emoji{background:#fff0e9}.food:nth-child(3) .food-emoji{background:#eef7ff}.food:nth-child(4) .food-emoji{background:#f2efff}.food h3{margin:0 0 3px;font-size:14px}.food p{margin:0;color:var(--muted);font-size:12px}.price{font-weight:900;color:#087a45;margin-top:5px}.qty{display:flex;align-items:center;gap:9px;margin-top:7px}.qty button{width:26px;height:26px;border:1px solid #dce9e0;background:#f5faf6;border-radius:8px;font-weight:900;color:#087a45}.qty b{min-width:13px;text-align:center;font-size:13px}
.side-card{position:sticky;top:14px}.side-card h3{margin:0 0 14px;font-size:17px}.wallet{background:linear-gradient(135deg,#006c3d,#00a859);border-radius:17px;padding:18px;color:#fff;margin-bottom:17px}.wallet small{color:#c9f4dc}.wallet strong{display:block;font-size:27px;letter-spacing:-.7px;margin:6px 0 12px}.wallet-bottom{display:flex;justify-content:space-between;font-size:12px;color:#d6f5e3}.side-link{display:flex;align-items:center;justify-content:space-between;padding:12px 0;border-bottom:1px solid var(--line);font-weight:750}.side-link:last-child{border:0}.side-link span:last-child{color:var(--muted)}.notice{margin-top:17px;background:#fff8e9;border:1px solid #f6e5bd;color:#805b17;border-radius:14px;padding:13px;font-size:12px}
.panel{display:none}.panel.active{display:block}.history-item{padding:13px 0;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;gap:10px}.history-item:last-child{border:0}.status{font-size:11px;border-radius:99px;padding:4px 8px;background:#eaf8ef;color:#087a45;font-weight:850;white-space:nowrap}.empty{text-align:center;padding:30px 10px;color:var(--muted)}.empty div{font-size:38px;margin-bottom:8px}.verify-box{background:#f4fbf6;border:1px dashed #9bd9b4;border-radius:16px;padding:18px}.verify-box h3{margin:0 0 5px}.verify-box p{color:var(--muted);font-size:13px;margin:0 0 14px}.toast{position:fixed;left:50%;bottom:22px;transform:translate(-50%,20px);opacity:0;pointer-events:none;background:#173b2a;color:#fff;padding:12px 18px;border-radius:12px;box-shadow:var(--shadow);transition:.25s;z-index:10}.toast.show{opacity:1;transform:translate(-50%,0)}footer{text-align:center;color:var(--muted);font-size:12px;padding:30px 0 0}
@media(max-width:850px){.layout{grid-template-columns:1fr}.side-card{position:static}.hero{grid-template-columns:1fr}.hero-art{display:none}}
@media(max-width:560px){.app{padding:0 13px 30px}.topbar{height:65px}.brand{font-size:18px}.top-actions .pill{display:none}.hero{padding:25px 21px;border-radius:21px}.quick-stats{gap:8px}.stat{padding:11px 9px;gap:7px}.stat-icon{width:32px;height:32px;font-size:16px}.stat strong{font-size:13px}.stat small{font-size:10px}.main-card,.side-card{padding:16px;border-radius:17px}.tabs{gap:3px}.tab{font-size:12px;padding:10px 4px}.food-grid{grid-template-columns:1fr}.two{grid-template-columns:1fr}.section-head h2{font-size:19px}}
</style>
</head>
<body>
<div class="app">
<header class="topbar">
  <div class="brand"><div class="brandmark">G</div><span>grab <em>sinh viên</em></span></div>
  <div class="top-actions"><div class="pill">🎓 Ưu đãi sinh viên</div><div class="avatar">SV</div></div>
</header>
<section class="hero">
  <div><div class="eyebrow">Dành riêng cho hội sinh viên</div><h1>Đi học đúng giờ.<br>Ăn ngon đúng ý.</h1><p>Đặt xe, gọi món và theo dõi chi tiêu trong một nơi — tiện lợi, rõ ràng và tiết kiệm.</p><div class="hero-cta"><button class="btn btn-white" onclick="switchTab('ride')">🚗 Đặt xe ngay</button><button class="btn btn-glass" onclick="switchTab('food')">🍜 Khám phá món ngon</button></div></div>
  <div class="hero-art"><div class="hero-circle">🛵</div></div>
</section>
<div class="quick-stats">
  <div class="stat"><div class="stat-icon">🎓</div><div><strong>Giá sinh viên</strong><small>Ưu đãi mô phỏng</small></div></div>
  <div class="stat"><div class="stat-icon">⚡</div><div><strong>Đặt nhanh</strong><small>Thao tác đơn giản</small></div></div>
  <div class="stat"><div class="stat-icon">💚</div><div><strong>Dễ quản lý</strong><small>Theo dõi đơn hàng</small></div></div>
</div>
<div class="layout">
<main class="main-card">
  <div class="section-head"><div><h2>Dịch vụ của bạn</h2><p>Chọn dịch vụ bạn cần hôm nay</p></div><span class="status">● Đang hoạt động</span></div>
  <div class="tabs">
    <button class="tab active" data-tab="ride" onclick="switchTab('ride')">🚗 Đặt xe</button>
    <button class="tab" data-tab="food" onclick="switchTab('food')">🍜 Đồ ăn</button>
    <button class="tab" data-tab="verify" onclick="switchTab('verify')">🎓 Sinh viên</button>
    <button class="tab" data-tab="history" onclick="switchTab('history')">📋 Lịch sử</button>
  </div>
  <section class="panel active" id="ride">
    <div class="section-head"><div><h2>Đặt chuyến xe</h2><p>Nhập điểm đi và điểm đến của bạn</p></div></div>
    <div class="field"><label>ĐIỂM ĐÓN</label><input id="pickup" placeholder="Ví dụ: Ký túc xá / Nhà trọ"></div>
    <div class="field"><label>ĐIỂM ĐẾN</label><input id="destination" placeholder="Ví dụ: Trường Đại học"></div>
    <div class="two"><div class="field"><label>LOẠI XE</label><select id="rideType"><option>Xe máy</option><option>Ô tô 4 chỗ</option><option>Ô tô 7 chỗ</option></select></div><div class="field"><label>ƯỚC TÍNH QUÃNG ĐƯỜNG</label><select id="distance"><option value="2">Dưới 3 km</option><option value="5">3–5 km</option><option value="8">5–10 km</option><option value="12">Trên 10 km</option></select></div></div>
    <div class="wallet-bottom" style="color:#718078;margin:2px 0 12px"><span>Giá tham khảo</span><strong id="ridePrice" style="color:#087a45;font-size:18px">12.000đ</strong></div>
    <button class="btn primary full" onclick="bookRide()">Tìm chuyến xe →</button>
    <p class="muted" style="font-size:11px;margin:10px 0 0">Giá và chuyến xe chỉ mang tính minh họa, chưa kết nối tài xế thật.</p>
  </section>
  <section class="panel" id="food">
    <div class="section-head"><div><h2>Ăn gì hôm nay?</h2><p>Chọn món yêu thích và điều chỉnh số lượng</p></div></div>
    <div class="food-grid" id="foodGrid"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;padding:17px 0 12px;margin-top:8px;border-top:1px solid var(--line)"><div><b>Tổng giỏ hàng</b><div class="muted" style="font-size:12px" id="cartCount">0 món</div></div><strong id="cartTotal" style="font-size:21px;color:#087a45">0đ</strong></div>
    <button class="btn primary full" onclick="checkoutFood()">Đặt món ngay →</button>
    <p class="muted" style="font-size:11px;margin:10px 0 0">Danh sách món ăn và đặt hàng đang ở chế độ minh họa.</p>
  </section>
  <section class="panel" id="verify">
    <div class="section-head"><div><h2>Xác minh sinh viên</h2><p>Kích hoạt trạng thái tài khoản sinh viên</p></div></div>
    <div class="verify-box"><h3>🎓 Tài khoản sinh viên</h3><p>Điền thông tin cơ bản để gửi yêu cầu xác minh thử nghiệm.</p>
      <div class="field"><label>HỌ VÀ TÊN</label><input id="studentName" placeholder="Nhập họ và tên"></div>
      <div class="field"><label>MÃ SINH VIÊN</label><input id="studentCode" placeholder="Nhập mã sinh viên"></div>
      <div class="field"><label>TRƯỜNG ĐANG THEO HỌC</label><input id="school" placeholder="Tên trường / cơ sở đào tạo"></div>
      <button class="btn primary full" onclick="verifyStudent()">Gửi yêu cầu xác minh</button>
    </div>
    <p class="muted" style="font-size:11px;margin-top:12px">Bản demo không thu thập hay xác thực giấy tờ thật. Không nhập thông tin nhạy cảm.</p>
  </section>
  <section class="panel" id="history">
    <div class="section-head"><div><h2>Lịch sử hoạt động</h2><p>Các đơn hàng được tạo trên thiết bị này</p></div><button class="btn soft" style="padding:8px 11px;font-size:12px" onclick="clearHistory()">Xóa lịch sử</button></div>
    <div id="historyList"><div class="empty"><div>🧾</div>Chưa có hoạt động nào.<br>Đơn hàng của bạn sẽ xuất hiện tại đây.</div></div>
  </section>
</main>
<aside>
  <div class="side-card">
    <h3>Ví sinh viên</h3>
    <div class="wallet"><small>SỐ DƯ DEMO</small><strong id="balance">200.000đ</strong><div class="wallet-bottom"><span>Ví thử nghiệm</span><span>● An toàn</span></div></div>
    <button class="btn soft full" onclick="topUp()">＋ Nạp thử 50.000đ</button>
    <div style="height:19px"></div><h3>Truy cập nhanh</h3>
    <div class="side-link" onclick="switchTab('ride')" style="cursor:pointer"><span>🚗 Đặt xe</span><span>›</span></div>
    <div class="side-link" onclick="switchTab('food')" style="cursor:pointer"><span>🍱 Đặt đồ ăn</span><span>›</span></div>
    <div class="side-link" onclick="switchTab('verify')" style="cursor:pointer"><span>🎓 Xác minh sinh viên</span><span>›</span></div>
    <div class="side-link" onclick="switchTab('history')" style="cursor:pointer"><span>📋 Lịch sử đơn</span><span>›</span></div>
    <div class="notice">💡 <b>Lưu ý:</b> Đây là website trình diễn giao diện. Ví và đơn hàng được lưu trên trình duyệt, không phải giao dịch thật.</div>
  </div>
</aside>
</div>
<footer>© 2026 Grab Sinh Viên · Giao diện dự án minh họa, không thuộc Grab Holdings.</footer>
</div>
<div class="toast" id="toast" role="status" aria-live="polite"></div>
<script>
const foods=[
 {id:1,name:"Cơm gà sốt",desc:"Phần ăn đầy đủ, dễ chọn",price:30000,emoji:"🍗"},
 {id:2,name:"Mì trộn đặc biệt",desc:"Đậm vị, ăn nhanh gọn",price:25000,emoji:"🍜"},
 {id:3,name:"Bánh mì trứng",desc:"Bữa sáng tiết kiệm",price:18000,emoji:"🥖"},
 {id:4,name:"Trà đào",desc:"Giải khát ngày nóng",price:20000,emoji:"🍹"}
];
let cart={},balance=200000,history=JSON.parse(localStorage.getItem("gsv_history")||"[]");
const money=n=>new Intl.NumberFormat("vi-VN").format(n)+"đ";
function toast(msg){const t=document.getElementById("toast");t.textContent=msg;t.classList.add("show");setTimeout(()=>t.classList.remove("show"),2400)}
function switchTab(id){document.querySelectorAll(".panel").forEach(p=>p.classList.toggle("active",p.id===id));document.querySelectorAll(".tab").forEach(b=>b.classList.toggle("active",b.dataset.tab===id));if(id==="history")renderHistory();document.querySelector(".main-card").scrollIntoView({behavior:"smooth",block:"start"})}
function renderFoods(){document.getElementById("foodGrid").innerHTML=foods.map(f=>`<article class="food"><div class="food-emoji">${f.emoji}</div><div><h3>${f.name}</h3><p>${f.desc}</p><div class="price">${money(f.price)}</div><div class="qty"><button aria-label="Giảm ${f.name}" onclick="changeQty(${f.id},-1)">−</button><b>${cart[f.id]||0}</b><button aria-label="Tăng ${f.name}" onclick="changeQty(${f.id},1)">+</button></div></div></article>`).join("");updateCart()}
function changeQty(id,delta){cart[id]=Math.max(0,(cart[id]||0)+delta);renderFoods()}
function updateCart(){let count=0,total=0;foods.forEach(f=>{count+=cart[f.id]||0;total+=(cart[f.id]||0)*f.price});document.getElementById("cartCount").textContent=count+" món";document.getElementById("cartTotal").textContent=money(total)}
function addHistory(type,detail,amount){history.unshift({id:Date.now(),type,detail,amount,time:new Date().toLocaleString("vi-VN"),status:"Đã ghi nhận (demo)"});localStorage.setItem("gsv_history",JSON.stringify(history));renderHistory()}
function bookRide(){let a=document.getElementById("pickup").value.trim(),b=document.getElementById("destination").value.trim();if(!a||!b){toast("Bạn hãy nhập điểm đón và điểm đến nhé.");return}let km=+document.getElementById("distance").value,price=km<=2?12000:km<=5?18000:km<=8?28000:40000;if(balance<price){toast("Số dư ví demo không đủ. Hãy nạp thêm.");return}balance-=price;document.getElementById("balance").textContent=money(balance);let type=document.getElementById("rideType").value;addHistory("🚗 Đặt xe",`${type}: ${a} → ${b}`,price);toast("Đã tạo yêu cầu chuyến xe demo và trừ ví.")}
function checkoutFood(){let count=0,total=0,names=[];foods.forEach(f=>{let q=cart[f.id]||0;if(q){count+=q;total+=q*f.price;names.push(`${f.name} x${q}`)}});if(!count){toast("Bạn chưa chọn món ăn nào.");return}if(balance<total){toast("Số dư ví demo không đủ. Hãy nạp thêm.");return}balance-=total;document.getElementById("balance").textContent=money(balance);addHistory("🍜 Đặt đồ ăn",names.join(", "),total);cart={};renderFoods();toast("Đặt món demo thành công và đã trừ ví.")}
function verifyStudent(){let n=document.getElementById("studentName").value.trim(),c=document.getElementById("studentCode").value.trim(),s=document.getElementById("school").value.trim();if(!n||!c||!s){toast("Vui lòng điền đủ 3 mục.");return}addHistory("🎓 Xác minh sinh viên",`Yêu cầu xác minh của ${n} · ${s}`,0);toast("Đã ghi nhận yêu cầu demo.")}
function renderHistory(){let el=document.getElementById("historyList");if(!history.length){el.innerHTML='<div class="empty"><div>🧾</div>Chưa có hoạt động nào.<br>Đơn hàng của bạn sẽ xuất hiện tại đây.</div>';return}el.innerHTML=history.map(x=>`<div class="history-item"><div><b>${x.type}</b><div class="muted" style="font-size:12px">${x.detail}</div><div class="muted" style="font-size:11px">${x.time}</div></div><div style="text-align:right"><b>${x.amount?money(x.amount):"—"}</b><div class="status">${x.status}</div></div></div>`).join("")}
function topUp(){balance+=50000;document.getElementById("balance").textContent=money(balance);toast("Đã cộng 50.000đ vào ví demo.")}
function clearHistory(){if(!history.length)return;history=[];localStorage.removeItem("gsv_history");renderHistory();toast("Đã xóa lịch sử trên thiết bị này.")}
document.getElementById("distance").addEventListener("change",e=>{let k=+e.target.value;document.getElementById("ridePrice").textContent=money(k<=2?12000:k<=5?18000:k<=8?28000:40000)});
renderFoods();renderHistory();
</script>
</body>
</html>