# Save the medical consultation site as index.html and zip it for the user
html = """<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>استشارة طبية فورية | Dr. Faten Shebl</title>
  <meta name="description" content="موقع استشارة طبية فورية — اكتب سؤالك الطبي فورًا برسالة واتساب أو احجز مكالمة صوت/فيديو. ألوان أبيض ولبني، عربي RTL." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#ffffff; --surface:#ffffff; --tint:#f0f9ff; --border:#e5e7eb;
      --muted:#475569; --brand:#0ea5e9; --brand-2:#38bdf8; --txt:#0f172a; --accent:#0284c7;
      --shadow:0 10px 28px rgba(2,6,23,.08)
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;background:var(--bg);color:var(--txt);font-family:'Cairo', system-ui, sans-serif}
    a{color:inherit;text-decoration:none}
    img{max-width:100%;display:block;border-radius:14px}
    .container{width:min(1100px,94%);margin-inline:auto}
    header{position:sticky;top:0;background:rgba(255,255,255,.8);backdrop-filter:blur(10px);z-index:50;border-bottom:1px solid var(--border)}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:.8rem 0}
    .logo{display:flex;align-items:center;gap:.6rem;font-weight:800;color:var(--accent)}
    .logo .dot{width:10px;height:10px;background:linear-gradient(135deg,var(--brand),var(--brand-2));border-radius:50%}
    .nav ul{display:flex;gap:1rem;list-style:none;margin:0;padding:0}
    .btn{display:inline-block;padding:.9rem 1.2rem;border-radius:14px;background:linear-gradient(135deg,var(--brand),var(--brand-2));
      color:#fff;font-weight:800;box-shadow:var(--shadow);transition:transform .12s ease,filter .12s ease}
    .btn:hover{transform:translateY(-1px);filter:brightness(1.05)}
    .btn.outline{background:transparent;border:2px solid var(--brand);color:var(--accent)}
    .hero{padding:3.6rem 0 2.2rem}
    .hero .wrap{display:grid;grid-template-columns:1.1fr .9fr;gap:2rem;align-items:center;background:var(--surface);
      border:1px solid var(--border);border-radius:24px;box-shadow:var(--shadow);padding:2rem}
    .badge{display:inline-flex;align-items:center;gap:.5rem;background:#e0f2fe;border:1px solid #bae6fd;color:#1e3a8a;padding:.35rem .7rem;border-radius:999px;font-size:.9rem}
    .hero h1{margin:.6rem 0 1rem;font-size:clamp(1.8rem,3.3vw,2.6rem);line-height:1.2}
    .hero p{color:var(--muted);margin:0 0 1.25rem}
    .hero .cta{display:flex;gap:.7rem;flex-wrap:wrap}
    .hero-image{aspect-ratio:1/1;border-radius:24px;border:1px solid var(--border);overflow:hidden;background:linear-gradient(180deg,#e0f2fe,#ffffff)}
    .hero-image svg{width:100%;height:100%}
    .section{padding:2.6rem 0}
    .grid{display:grid;gap:1rem}
    .grid.cards{grid-template-columns:repeat(3,1fr)}
    .card{background:var(--tint);border:1px solid var(--border);border-radius:18px;padding:1.25rem;box-shadow:var(--shadow)}
    .card h3{margin:.1rem 0 .5rem;color:var(--accent)}
    .muted{color:var(--muted)}
    .split{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
    .cta-strip{background:linear-gradient(135deg,#eff6ff,#f0f9ff);border:1px solid var(--border);border-radius:16px;padding:1rem 1.25rem;display:flex;justify-content:space-between;align-items:center;gap:1rem}
    .faq details{background:#f8fafc;border:1px solid var(--border);border-radius:14px;margin-bottom:.7rem;padding:1rem}
    .faq summary{cursor:pointer;font-weight:700;color:var(--accent)}
    footer{padding:2rem 0;color:var(--muted);border-top:1px solid var(--border)}
    @media (max-width: 900px){ .hero .wrap{grid-template-columns:1fr} .grid.cards{grid-template-columns:1fr} .split{grid-template-columns:1fr} }
  </style>
</head>
<body>
  <header>
    <div class="container nav" aria-label="التنقل الرئيسي">
      <a href="#home" class="logo" aria-label="Dr. Faten Shebl">
        <span class="dot" aria-hidden="true"></span>
        <span>Dr. Faten Shebl</span>
      </a>
      <nav>
        <ul>
          <li><a href="#how">طريقة الاستخدام</a></li>
          <li><a href="#consult">استشارة فورية</a></li>
          <li><a href="#faq">الأسئلة</a></li>
          <li><a href="#contact">تواصل</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main id="home" class="hero">
    <div class="container">
      <div class="wrap">
        <div>
          <span class="badge">فوري • عربي • أونلاين</span>
          <h1>استشارة طبية فورية — اكتب سؤالك الآن</h1>
          <p class="muted">اكتب شكواك الطبية بسرعة، واحصل على استشارة أولية وإرشادات عامة عبر واتساب أو مكالمة (صوت/فيديو). الخدمة لا تغني عن زيارة الطوارئ عند الحالات العاجلة.</p>
          <div class="cta">
            <a class="btn" href="#consult">✍️ ابدأ الاستشارة الآن</a>
            <a class="btn outline" href="#how">📋 كيف يعمل؟</a>
          </div>
        </div>
        <div class="hero-image" aria-hidden="true">
          <svg viewBox="0 0 800 800" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Abstract medical waves">
            <defs><linearGradient id="b1" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#e0f2fe"/><stop offset="100%" stop-color="#93c5fd"/></linearGradient></defs>
            <rect width="800" height="800" fill="url(#b1)"/>
            <path d="M0 520 C 150 460, 300 600, 450 540 C 600 480, 700 560, 800 520 L 800 800 L 0 800 Z" fill="#bfdbfe"/>
            <path d="M0 600 C 160 560, 320 660, 480 620 C 640 580, 720 640, 800 620 L 800 800 L 0 800 Z" fill="#dbeafe"/>
            <path d="M0 680 C 180 660, 340 740, 520 710 C 700 680, 760 740, 800 740 L 800 800 L 0 800 Z" fill="#ffffff"/>
            <path d="M80 420 L160 420 L190 360 L220 480 L250 420 L340 420 L370 370 L400 470 L430 420 L520 420 L550 390 L580 450 L610 420 L720 420" stroke="#0284c7" stroke-width="6" fill="none" stroke-linecap="round"/>
          </svg>
        </div>
      </div>
    </div>
  </main>

  <section id="how" class="section">
    <div class="container split">
      <div class="card">
        <h3>كيف أبدأ؟</h3>
        <ol class="muted" style="line-height:1.9">
          <li>اكتب بياناتك السريعة وشكواك في النموذج بالأسفل.</li>
          <li>اختَر وسيلة التواصل (واتساب نص/صوت — مكالمة فيديو).</li>
          <li>ارسل الاستشارة فورًا عبر واتساب، وسيتم الرد بأقرب وقت ممكن.</li>
        </ol>
      </div>
      <div class="card">
        <h3>تنبيه مهم</h3>
        <p class="muted">هذه الاستشارة أولية/تثقيفية ولا تُعتبر تشخيصًا نهائيًا أو وصفًا دوائيًا بديلاً عن الكشف السريري. في الحالات العاجلة (نزيف، ألم صدر شديد، فقدان وعي…)، توجّه إلى أقرب طوارئ فورًا.</p>
      </div>
    </div>
  </section>

  <section id="consult" class="section">
    <div class="container">
      <div class="card">
        <h3>ابدأ الاستشارة الآن</h3>
        <p class="muted">املأ الحقول التالية ليتم تجهيز رسالة واتساب تلقائيًا:</p>
        <form id="form" aria-label="نموذج استشارة طبية" style="display:grid;gap:.7rem">
          <label>الاسم الكامل
            <input required name="name" placeholder="الاسم" style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)" />
          </label>
          <label>العمر
            <input required name="age" type="number" min="0" max="120" placeholder="مثال: 34" style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)" />
          </label>
          <label>الجنس
            <select name="sex" style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)">
              <option>أنثى</option>
              <option>ذكر</option>
            </select>
          </label>
          <label>الشكوى الرئيسية
            <input required name="cc" placeholder="ألم صدري خفيف... صداع... سعال مستمر..." style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)" />
          </label>
          <label>منذ متى بدأت الأعراض؟
            <input required name="duration" placeholder="مثال: يومين / أسبوع" style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)" />
          </label>
          <label>تفاصيل إضافية
            <textarea name="notes" rows="3" placeholder="أعراض مصاحبة، أمراض مزمنة، أدوية حالية، حساسية لأدوية..." style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)"></textarea>
          </label>
          <label>طريقة التواصل المفضلة
            <select name="mode" style="width:100%;padding:.8rem;border-radius:12px;border:1px solid var(--border);background:#fff;color:var(--txt)">
              <option>واتساب نص</option>
              <option>واتساب صوت</option>
              <option>مكالمة فيديو</option>
            </select>
          </label>
          <div style="display:flex;gap:.6rem;flex-wrap:wrap;align-items:center">
            <button class="btn" type="submit">إرسال عبر واتساب الآن</button>
            <a class="btn outline" href="tel:+201090021690">اتصال مباشر</a>
          </div>
          <small class="muted">بالضغط على الإرسال سيتم فتح واتساب برسالة مُجهزة ببياناتك لإرسالها مباشرة.</small>
        </form>
      </div>
    </div>
  </section>

  <section id="faq" class="section faq">
    <div class="container">
      <h3>الأسئلة الشائعة</h3>
      <details>
        <summary>هل هذه الخدمة بديل للطوارئ؟</summary>
        <p class="muted">لا. في الحالات العاجلة أو الأعراض المقلقة، توجّه فورًا للطوارئ.</p>
      </details>
      <details>
        <summary>كيف يتم الرد؟</summary>
        <p class="muted">يتم الرد عبر وسيلة التواصل التي تختارها (واتساب/مكالمة)، حسب الأسبقية والتوافر.</p>
      </details>
      <details>
        <summary>هل تحتفظون ببياناتي؟</summary>
        <p class="muted">نحافظ على خصوصيتك ونستخدم بياناتك فقط للتواصل بخصوص الاستشارة. يمكن طلب حذف البيانات لاحقًا.</p>
      </details>
    </div>
  </section>

  <section id="contact" class="section">
    <div class="container">
      <div class="cta-strip">
        <div>
          <strong>وسائل التواصل</strong>
          <div class="muted">اختَر الطريقة المناسبة لك.</div>
        </div>
        <div style="display:flex;gap:.6rem;flex-wrap:wrap">
          <a class="btn" href="https://wa.me/201090021690" target="_blank" rel="noopener">واتساب مباشر</a>
          <a class="btn outline" href="tel:+201090021690">اتصال</a>
        </div>
      </div>
    </div>
  </section>

  <footer class="container">
    <div style="display:flex;justify-content:space-between;gap:1rem;align-items:center;flex-wrap:wrap">
      <div>© <span id="year"></span> Dr. Faten Shebl — جميع الحقوق محفوظة</div>
      <div class="muted">موقع بسيط وخفيف — أبيض ولبني — جاهز للرفع على Netlify/GitHub Pages</div>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    const form = document.getElementById('form');
    form.addEventListener('submit', (e)=>{
      e.preventDefault();
      const data = new FormData(form);
      const name = data.get('name')?.trim();
      const age = data.get('age')?.trim();
      const sex = data.get('sex');
      const cc = data.get('cc')?.trim();
      const duration = data.get('duration')?.trim();
      const notes = data.get('notes')?.trim() || '-';
      const mode = data.get('mode');
      const msg = `استشارة طبية فورية:%0Aالاسم: ${encodeURIComponent(name)}%0Aالعمر: ${encodeURIComponent(age)}%0Aالجنس: ${encodeURIComponent(sex)}%0Aالشكوى: ${encodeURIComponent(cc)}%0Aالمدة: ${encodeURIComponent(duration)}%0Aتفاصيل: ${encodeURIComponent(notes)}%0Aطريقة التواصل: ${encodeURIComponent(mode)}`;
      const url = `https://wa.me/201090021690?text=${msg}`;
      window.open(url,'_blank');
    });
  </script>
</body>
</html>
"""
# Write HTML
with open("/mnt/data/index_med_consult.html", "w", encoding="utf-8") as f:
    f.write(html)

# Zip it
import zipfile
zip_path = "/mnt/data/medical_consult_site.zip"
with zipfile.ZipFile(zip_path, "w") as z:
    z.write("/mnt/data/index_med_consult.html", arcname="index.html")

zip_path
