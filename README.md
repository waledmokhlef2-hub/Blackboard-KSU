# Blackboard-KSU
Blackboard KSU
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blackboard Learn - جامعة الملك سعود</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap');

* { margin: 0; padding: 0; box-sizing: border-box; }

:root {
  --blue:        #1a4f8a;
  --blue-dark:   #0f3460;
  --blue-mid:    #2563b0;
  --blue-light:  #3a7bd5;
  --blue-pale:   #e8f0fb;
  --blue-border: #c5d8f5;
  --white:       #ffffff;
  --bg:          #f0f4f9;
  --border:      #dde6f0;
  --text:        #1a1a2e;
  --text-mid:    #4a5568;
  --text-light:  #8898aa;
  --radius:      5px;
  --shadow:      0 1px 4px rgba(26,79,138,0.10);
}

body {
  font-family: 'Cairo', sans-serif;
  background: var(--bg);
  color: var(--text);
  font-size: 14px;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* ─── TOP BAR ─── */
.topbar {
  background: var(--blue-dark);
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  position: sticky;
  top: 0;
  z-index: 200;
  box-shadow: 0 2px 8px rgba(0,0,0,0.25);
}
.topbar-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}
.brand-logo {
  width: 34px;
  height: 34px;
  background: var(--white);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.brand-logo svg { display: block; }
.brand-text {
  color: var(--white);
  font-weight: 700;
  font-size: 15px;
  line-height: 1.2;
}
.brand-text small {
  display: block;
  font-weight: 400;
  font-size: 10px;
  opacity: 0.7;
  direction: ltr;
  text-align: right;
}
.topbar-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
.tb-btn {
  background: rgba(255,255,255,0.12);
  border: none;
  color: var(--white);
  height: 32px;
  padding: 0 12px;
  border-radius: 4px;
  cursor: pointer;
  font-family: 'Cairo', sans-serif;
  font-size: 12px;
  font-weight: 600;
  transition: background .15s;
  display: flex;
  align-items: center;
  gap: 6px;
}
.tb-btn:hover { background: rgba(255,255,255,0.22); }
.tb-btn svg { flex-shrink: 0; }
.user-chip {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(255,255,255,0.12);
  border-radius: 20px;
  padding: 3px 12px 3px 6px;
  color: var(--white);
  cursor: pointer;
  border: none;
  font-family: 'Cairo', sans-serif;
  font-size: 13px;
  font-weight: 600;
  transition: background .15s;
}
.user-chip:hover { background: rgba(255,255,255,0.22); }
.user-avatar {
  width: 26px;
  height: 26px;
  background: var(--blue-light);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
  font-weight: 800;
  color: var(--white);
}

/* ─── SECONDARY NAV ─── */
.subnav {
  background: var(--blue);
  display: flex;
  padding: 0 24px;
  gap: 0;
  border-bottom: 1px solid rgba(255,255,255,0.1);
}
.subnav-link {
  color: rgba(255,255,255,0.75);
  text-decoration: none;
  font-size: 13px;
  font-weight: 600;
  padding: 0 16px;
  height: 40px;
  display: flex;
  align-items: center;
  border-bottom: 3px solid transparent;
  transition: all .15s;
  cursor: pointer;
  background: none;
  border-top: none;
  border-left: none;
  border-right: none;
  font-family: 'Cairo', sans-serif;
  white-space: nowrap;
}
.subnav-link:hover { color: var(--white); background: rgba(255,255,255,0.08); }
.subnav-link.active { color: var(--white); border-bottom-color: #7eb8f7; font-weight: 700; }

/* ─── LAYOUT ─── */
.wrap {
  display: flex;
  flex: 1;
  min-height: 0;
}

/* ─── SIDEBAR ─── */
.sidebar {
  width: 220px;
  background: var(--white);
  border-left: 1px solid var(--border);
  flex-shrink: 0;
  overflow-y: auto;
}
.sb-section { border-bottom: 1px solid var(--border); }
.sb-heading {
  padding: 10px 14px 6px;
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--text-light);
}
.sb-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 9px 14px;
  font-size: 13px;
  color: var(--text-mid);
  cursor: pointer;
  border: none;
  background: none;
  width: 100%;
  text-align: right;
  font-family: 'Cairo', sans-serif;
  font-weight: 500;
  transition: background .12s, color .12s;
  border-right: 3px solid transparent;
}
.sb-item:hover { background: var(--blue-pale); color: var(--blue); }
.sb-item.active { background: var(--blue-pale); color: var(--blue); font-weight: 700; border-right-color: var(--blue); }
.sb-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--blue-light);
  flex-shrink: 0;
}
.sb-badge {
  margin-right: auto;
  background: var(--blue);
  color: var(--white);
  font-size: 10px;
  border-radius: 10px;
  padding: 1px 7px;
  font-weight: 700;
}

/* ─── MAIN ─── */
.main {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
}

/* ─── PAGE ─── */
.page { display: none; }
.page.active { display: block; }

/* ─── PAGE HEADER ─── */
.page-title {
  font-size: 17px;
  font-weight: 800;
  color: var(--blue-dark);
  margin-bottom: 16px;
  padding-bottom: 10px;
  border-bottom: 2px solid var(--blue-pale);
}

/* ─── CARD ─── */
.card {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  overflow: hidden;
  margin-bottom: 16px;
}
.card-head {
  background: var(--blue-dark);
  color: var(--white);
  padding: 10px 16px;
  font-size: 13px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.card-head .cnt {
  background: var(--blue-light);
  color: var(--white);
  font-size: 11px;
  border-radius: 10px;
  padding: 1px 9px;
  font-weight: 700;
}
.card-body { padding: 0; }

/* ─── STUDENT BANNER ─── */
.stu-banner {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  margin-bottom: 16px;
  display: flex;
  align-items: stretch;
}
.stu-banner-aside {
  background: var(--blue-dark);
  color: var(--white);
  padding: 20px 18px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border-radius: var(--radius) 0 0 var(--radius);
  min-width: 120px;
}
.stu-av {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: var(--blue-light);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: 800;
  color: var(--white);
  border: 2px solid rgba(255,255,255,0.3);
}
.stu-status-tag {
  background: rgba(255,255,255,0.15);
  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 10px;
  font-size: 10px;
  font-weight: 700;
  padding: 2px 10px;
  color: var(--white);
}
.stu-banner-body {
  padding: 16px 20px;
  flex: 1;
}
.stu-name {
  font-size: 18px;
  font-weight: 800;
  color: var(--blue-dark);
  margin-bottom: 12px;
}
.stu-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px 20px;
}
.stu-field .lbl {
  font-size: 10px;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 2px;
}
.stu-field .val {
  font-size: 13px;
  font-weight: 700;
  color: var(--text);
}
.stu-field .val.gpa {
  font-size: 18px;
  color: var(--blue);
  font-weight: 900;
}

/* ─── STATS ROW ─── */
.stats-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin-bottom: 16px;
}
.stat-card {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  border-top: 3px solid var(--blue-light);
  padding: 14px 16px;
  box-shadow: var(--shadow);
}
.stat-card .s-val {
  font-size: 24px;
  font-weight: 900;
  color: var(--blue-dark);
  line-height: 1;
}
.stat-card .s-lbl {
  font-size: 11px;
  color: var(--text-light);
  margin-top: 4px;
}

/* ─── TABLE ─── */
.tbl { width: 100%; border-collapse: collapse; }
.tbl th {
  background: #f0f4f9;
  border-bottom: 2px solid var(--blue-border);
  padding: 9px 14px;
  font-size: 11px;
  font-weight: 700;
  color: var(--blue-dark);
  text-align: right;
}
.tbl td {
  padding: 9px 14px;
  border-bottom: 1px solid var(--border);
  font-size: 13px;
  vertical-align: middle;
}
.tbl tr:last-child td { border-bottom: none; }
.tbl tbody tr:hover td { background: #fafcff; }
.tbl .code {
  font-size: 11px;
  color: var(--text-light);
  font-family: monospace;
  direction: ltr;
  text-align: right;
  display: block;
  margin-top: 2px;
}
.tbl .course-name {
  font-weight: 600;
  color: var(--blue-dark);
}

/* ─── BADGES ─── */
.badge-hrs {
  background: var(--blue-pale);
  color: var(--blue);
  font-size: 11px;
  font-weight: 700;
  border-radius: 10px;
  padding: 2px 9px;
}
.badge-type {
  font-size: 10px;
  font-weight: 700;
  border-radius: 10px;
  padding: 2px 9px;
}
.badge-type.eng { background: #e8f0fb; color: #1a4f8a; }
.badge-type.stat { background: #e8f5fb; color: #1a6b8a; }
.badge-type.elec { background: #f0ebfb; color: #5a3a8a; }

/* ─── GRADE BADGES ─── */
.gr {
  font-size: 12px;
  font-weight: 800;
  border-radius: 4px;
  padding: 3px 10px;
  display: inline-block;
}
.gr-ap { background: #dff0d8; color: #2d6a4f; }
.gr-a  { background: #e5f5e0; color: #3d8b5e; }
.gr-bp { background: #dbeafe; color: #1e40af; }
.gr-b  { background: #e0edfb; color: #2563ae; }
.gr-p  { background: #eff6ff; color: #3b82f6; }

/* ─── RANK TAG ─── */
.rank-tag {
  background: var(--blue-dark);
  color: var(--white);
  font-size: 11px;
  font-weight: 800;
  border-radius: 10px;
  padding: 3px 14px;
  display: inline-block;
  letter-spacing: 0.3px;
}

/* ─── GPA WIDGET ─── */
.gpa-widget {
  padding: 16px;
  display: flex;
  gap: 20px;
  align-items: center;
}
.gpa-circle {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: conic-gradient(var(--blue) 0% 97.8%, #dde6f0 97.8% 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: 0 3px 10px rgba(26,79,138,0.2);
}
.gpa-inner {
  width: 76px;
  height: 76px;
  background: var(--white);
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.gpa-inner .num { font-size: 22px; font-weight: 900; color: var(--blue-dark); line-height: 1; }
.gpa-inner .denom { font-size: 9px; color: var(--text-light); margin-top: 2px; }
.gpa-meta { flex: 1; }
.gpa-meta .rank-tag { margin-bottom: 10px; }
.gpa-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}
.gpa-item {
  background: var(--blue-pale);
  border-radius: 4px;
  padding: 6px 10px;
}
.gpa-item .lbl { font-size: 10px; color: var(--text-light); }
.gpa-item .val { font-size: 13px; font-weight: 700; color: var(--blue-dark); }

/* ─── PROGRESS ─── */
.progress-wrap {
  padding: 12px 16px 14px;
  border-top: 1px solid var(--border);
}
.progress-lbl {
  font-size: 11px;
  color: var(--text-mid);
  font-weight: 600;
  margin-bottom: 5px;
  display: flex;
  justify-content: space-between;
}
.progress-track {
  background: #dde6f0;
  border-radius: 10px;
  height: 8px;
  overflow: hidden;
}
.progress-fill {
  background: linear-gradient(to left, var(--blue-light), var(--blue-dark));
  height: 100%;
  border-radius: 10px;
}

/* ─── SEMESTER LABEL ─── */
.sem-bar {
  background: var(--blue-pale);
  border-bottom: 1px solid var(--blue-border);
  padding: 8px 14px;
  font-size: 12px;
  font-weight: 700;
  color: var(--blue-dark);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.sem-bar .sem-tag {
  background: var(--blue);
  color: var(--white);
  font-size: 10px;
  border-radius: 4px;
  padding: 2px 8px;
  font-weight: 700;
}

/* ─── TABLE FOOTER ─── */
.tbl-foot {
  background: #f0f4f9;
  border-top: 1px solid var(--blue-border);
  padding: 8px 14px;
  display: flex;
  justify-content: flex-end;
  gap: 24px;
  font-size: 12px;
  font-weight: 700;
  color: var(--blue-dark);
}

/* ─── TRANSCRIPT ─── */
.trans-sem { margin-bottom: 18px; }
.trans-head {
  background: var(--blue-dark);
  color: var(--white);
  padding: 8px 14px;
  font-size: 12px;
  font-weight: 700;
  border-radius: 5px 5px 0 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.trans-head .year-tag {
  font-size: 10px;
  opacity: 0.75;
  background: rgba(255,255,255,0.15);
  border-radius: 8px;
  padding: 1px 8px;
}
.trans-foot {
  background: var(--blue-pale);
  padding: 7px 14px;
  border-top: 1px solid var(--blue-border);
  border-radius: 0 0 5px 5px;
  display: flex;
  justify-content: flex-end;
  gap: 24px;
  font-size: 12px;
  font-weight: 700;
  color: var(--blue-dark);
}
.cumulative-bar {
  background: var(--blue-dark);
  color: var(--white);
  padding: 12px 18px;
  border-radius: 5px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 4px;
}
.cumulative-bar .lbl { font-size: 13px; font-weight: 700; }
.cumulative-bar .sub { font-size: 11px; opacity: 0.7; margin-top: 2px; }
.cumulative-bar .big { font-size: 32px; font-weight: 900; }
.cumulative-bar .tag { font-size: 11px; font-weight: 700; opacity: 0.85; text-align: center; }

/* ─── SCHEDULE ─── */
.sched-body { padding: 12px 16px; }
.sched-day { margin-bottom: 14px; }
.sched-day-title {
  font-size: 12px;
  font-weight: 700;
  color: var(--white);
  background: var(--blue);
  padding: 4px 10px;
  border-radius: 4px;
  display: inline-block;
  margin-bottom: 6px;
}
.sched-slot {
  display: grid;
  grid-template-columns: 110px 1fr auto;
  align-items: center;
  gap: 10px;
  padding: 7px 10px;
  border-bottom: 1px dashed var(--border);
  border-right: 3px solid var(--blue-light);
  background: var(--blue-pale);
  border-radius: 0 4px 4px 0;
  margin-bottom: 4px;
}
.sched-time { font-size: 11px; color: var(--text-mid); font-family: monospace; direction: ltr; }
.sched-course { font-size: 12px; font-weight: 700; color: var(--blue-dark); }
.sched-loc { font-size: 11px; color: var(--text-light); text-align: left; }

/* ─── TOOLS GRID ─── */
.tools-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
}
.tool-card {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 18px 16px;
  text-align: center;
  cursor: pointer;
  transition: box-shadow .15s, border-color .15s;
  box-shadow: var(--shadow);
}
.tool-card:hover { box-shadow: 0 4px 14px rgba(26,79,138,0.15); border-color: var(--blue-border); }
.tool-icon {
  width: 44px;
  height: 44px;
  background: var(--blue-pale);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 10px;
}
.tool-icon svg { color: var(--blue); }
.tool-name { font-size: 13px; font-weight: 700; color: var(--blue-dark); margin-bottom: 3px; }
.tool-desc { font-size: 11px; color: var(--text-light); }

/* ─── COURSES GRID ─── */
.courses-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}
.course-card {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  border-right: 4px solid var(--blue);
  padding: 14px 16px;
  box-shadow: var(--shadow);
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}
.course-card.stat { border-right-color: #1a6b8a; }
.course-card.elec { border-right-color: #5a3a8a; }
.cc-left {}
.cc-name { font-size: 13px; font-weight: 700; color: var(--blue-dark); margin-bottom: 4px; }
.cc-code { font-size: 11px; color: var(--text-light); font-family: monospace; direction: ltr; display: block; margin-bottom: 6px; }
.cc-right { text-align: left; display: flex; flex-direction: column; gap: 4px; align-items: flex-end; }

/* ─── GRADE SCALE ─── */
.grade-scale-row { display: flex; flex-wrap: wrap; gap: 8px; padding: 14px 16px; }
.gs-item {
  background: var(--blue-pale);
  border: 1px solid var(--blue-border);
  border-radius: 5px;
  padding: 8px 14px;
  text-align: center;
  min-width: 90px;
}
.gs-item .gr { margin-bottom: 4px; }
.gs-item .pts { font-size: 13px; font-weight: 800; color: var(--blue-dark); display: block; }
.gs-item .rng { font-size: 10px; color: var(--text-light); display: block; }
.gs-item .desc { font-size: 10px; color: var(--text-mid); font-weight: 600; display: block; margin-top: 2px; }

/* ─── FOOTER ─── */
.footer {
  background: var(--blue-dark);
  color: rgba(255,255,255,0.55);
  text-align: center;
  padding: 11px;
  font-size: 11px;
}
.footer a { color: rgba(255,255,255,0.75); text-decoration: none; }

</style>
</head>
<body>

<!-- TOP BAR -->
<header class="topbar">
  <div class="topbar-brand">
    <div class="brand-logo">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/>
      </svg>
    </div>
    <div class="brand-text">
      نظام بلاك بورد – جامعة الملك سعود
      <small>King Saud University · Blackboard Learn</small>
    </div>
  </div>
  <div class="topbar-actions">
    <button class="tb-btn" onclick="showPage('tools')">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>
      الخدمات
    </button>
    <button class="tb-btn">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 01-3.46 0"/></svg>
      الإشعارات
    </button>
    <button class="user-chip">
      <div class="user-avatar">وم</div>
      وليد العنزي
    </button>
  </div>
</header>

<!-- SECONDARY NAV -->
<nav class="subnav">
  <button class="subnav-link active" onclick="showPage('home',this)">الرئيسية</button>
  <button class="subnav-link" onclick="showPage('courses',this)">مقرراتي</button>
  <button class="subnav-link" onclick="showPage('grades',this)">الدرجات والمعدل</button>
  <button class="subnav-link" onclick="showPage('schedule',this)">الجدول الدراسي</button>
  <button class="subnav-link" onclick="showPage('transcript',this)">السجل الأكاديمي</button>
  <button class="subnav-link" onclick="showPage('tools',this)">الأدوات والخدمات</button>
</nav>

<!-- BODY -->
<div class="wrap">

  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="sb-section">
      <div class="sb-heading">القائمة الرئيسية</div>
      <button class="sb-item active" onclick="showPage('home',null)">
        <div class="sb-dot"></div> الصفحة الرئيسية
      </button>
      <button class="sb-item" onclick="showPage('courses',null)">
        <div class="sb-dot"></div> مقرراتي
        <span class="sb-badge">12</span>
      </button>
      <button class="sb-item" onclick="showPage('grades',null)">
        <div class="sb-dot"></div> الدرجات والمعدل
      </button>
      <button class="sb-item" onclick="showPage('schedule',null)">
        <div class="sb-dot"></div> الجدول الدراسي
      </button>
      <button class="sb-item" onclick="showPage('transcript',null)">
        <div class="sb-dot"></div> السجل الأكاديمي
      </button>
    </div>
    <div class="sb-section">
      <div class="sb-heading">الأدوات</div>
      <button class="sb-item" onclick="showPage('tools',null)">
        <div class="sb-dot"></div> الأدوات والخدمات
      </button>
      <button class="sb-item">
        <div class="sb-dot"></div> الواجبات
        <span class="sb-badge">2</span>
      </button>
      <button class="sb-item">
        <div class="sb-dot"></div> التقويم الأكاديمي
      </button>
      <button class="sb-item">
        <div class="sb-dot"></div> المحتوى الدراسي
      </button>
    </div>
    <div class="sb-section">
      <div class="sb-heading">الدعم</div>
      <button class="sb-item">
        <div class="sb-dot"></div> الدعم الفني
      </button>
      <button class="sb-item">
        <div class="sb-dot"></div> الإرشاد الأكاديمي
      </button>
      <button class="sb-item">
        <div class="sb-dot"></div> البوابة الإلكترونية
      </button>
    </div>
  </aside>

  <!-- MAIN CONTENT -->
  <main class="main">

    <!-- ═══════════ HOME ═══════════ -->
    <div class="page active" id="page-home">
      <div class="page-title">الصفحة الرئيسية</div>

      <!-- Student Banner -->
      <div class="stu-banner">
        <div class="stu-banner-aside">
          <div class="stu-av">وم</div>
          <div class="stu-status-tag">مسجّل ونشط</div>
        </div>
        <div class="stu-banner-body">
          <div class="stu-name">وليد مخلف العنزي</div>
          <div class="stu-grid">
            <div class="stu-field">
              <div class="lbl">الرقم الجامعي</div>
              <div class="val" style="font-family:monospace;direction:ltr;text-align:right;">446101289</div>
            </div>
            <div class="stu-field">
              <div class="lbl">الكلية</div>
              <div class="val">كلية الهندسة</div>
            </div>
            <div class="stu-field">
              <div class="lbl">التخصص</div>
              <div class="val">هندسة عامة</div>
            </div>
            <div class="stu-field">
              <div class="lbl">المستوى الدراسي</div>
              <div class="val">السنة الإعدادية الهندسية</div>
            </div>
            <div class="stu-field">
              <div class="lbl">الفصل الدراسي</div>
              <div class="val">الأول – 1446/1447 هـ</div>
            </div>
            <div class="stu-field">
              <div class="lbl">المعدل التراكمي</div>
              <div class="val gpa">4.89 / 5.00</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Stats -->
      <div class="stats-row">
        <div class="stat-card">
          <div class="s-val">12</div>
          <div class="s-lbl">المقررات المسجّلة</div>
        </div>
        <div class="stat-card">
          <div class="s-val">4.89</div>
          <div class="s-lbl">المعدل التراكمي</div>
        </div>
        <div class="stat-card">
          <div class="s-val">34</div>
          <div class="s-lbl">الساعات المكتسبة (الحالية)</div>
        </div>
        <div class="stat-card">
          <div class="s-val">59</div>
          <div class="s-lbl">إجمالي الساعات المكتسبة</div>
        </div>
      </div>

      <!-- Two columns -->
      <div style="display:grid;grid-template-columns:1fr 320px;gap:16px;">

        <!-- Course List -->
        <div class="card">
          <div class="card-head">
            مقررات الفصل الحالي
            <span class="cnt">12 مادة</span>
          </div>
          <div class="sem-bar">
            الفصل الدراسي الأول – السنة الإعدادية الهندسية – 1446/1447 هـ
            <span class="sem-tag">جارٍ</span>
          </div>
          <table class="tbl">
            <thead>
              <tr>
                <th>المقرر</th>
                <th>النوع</th>
                <th>الساعات</th>
                <th>الدرجة</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><span class="course-name">حساب التفاضل والتكامل 1</span><span class="code">MATH 101</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">4 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">الفيزياء العامة 1</span><span class="code">PHYS 101</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">الكيمياء العامة</span><span class="code">CHEM 101</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">مقدمة في الهندسة</span><span class="code">ENGD 100</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">2 س</span></td>
                <td><span class="gr gr-a">A</span></td>
              </tr>
              <tr>
                <td><span class="course-name">الرسم الهندسي</span><span class="code">ENGD 102</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">2 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">برمجة الحاسب</span><span class="code">CS 101</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-a">A</span></td>
              </tr>
              <tr>
                <td><span class="course-name">اللغة الإنجليزية التقني</span><span class="code">ENG 101</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">الميكانيكا الهندسية</span><span class="code">ENGD 110</span></td>
                <td><span class="badge-type eng">هندسة عامة</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">مبادئ الاحتمالات والإحصاء</span><span class="code">STAT 101</span></td>
                <td><span class="badge-type stat">إحصاء</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-a">A</span></td>
              </tr>
              <tr>
                <td><span class="course-name">الإحصاء الهندسي</span><span class="code">STAT 201</span></td>
                <td><span class="badge-type stat">إحصاء</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">مهارات الاتصال والتقديم</span><span class="code">GE 110</span></td>
                <td><span class="badge-type elec">اختياري</span></td>
                <td><span class="badge-hrs">2 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
              <tr>
                <td><span class="course-name">التفكير الإبداعي</span><span class="code">GE 120</span></td>
                <td><span class="badge-type elec">اختياري</span></td>
                <td><span class="badge-hrs">3 س</span></td>
                <td><span class="gr gr-ap">A+</span></td>
              </tr>
            </tbody>
          </table>
          <div class="tbl-foot">
            <span>مجموع الساعات: 34</span>
            <span>المعدل الفصلي: 4.89</span>
          </div>
        </div>

        <!-- GPA Widget -->
        <div>
          <div class="card">
            <div class="card-head">المعدل التراكمي والتصنيف</div>
            <div class="gpa-widget">
              <div class="gpa-circle">
                <div class="gpa-inner">
                  <span class="num">4.89</span>
                  <span class="denom">من 5.00</span>
                </div>
              </div>
              <div class="gpa-meta">
                <div class="rank-tag">متفوق</div>
                <div style="height:8px;"></div>
                <div class="gpa-grid">
                  <div class="gpa-item">
                    <div class="lbl">الساعات الكلية</div>
                    <div class="val">59 ساعة</div>
                  </div>
                  <div class="gpa-item">
                    <div class="lbl">المقررات</div>
                    <div class="val">24 مقرر</div>
                  </div>
                  <div class="gpa-item">
                    <div class="lbl">السنة الدراسية</div>
                    <div class="val">إعدادية هندسية</div>
                  </div>
                  <div class="gpa-item">
                    <div class="lbl">الرتبة</div>
                    <div class="val">الأول</div>
                  </div>
                </div>
              </div>
            </div>
            <div class="progress-wrap">
              <div class="progress-lbl">
                <span>مستوى المعدل التراكمي</span>
                <span style="color:var(--blue);font-weight:800;">4.89 / 5.00</span>
              </div>
              <div class="progress-track">
                <div class="progress-fill" style="width:97.8%;"></div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- ═══════════ COURSES ═══════════ -->
    <div class="page" id="page-courses">
      <div class="page-title">مقرراتي المسجّلة – الفصل الأول 1446/1447 هـ</div>
      <div class="courses-grid">

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">حساب التفاضل والتكامل 1</div>
            <span class="cc-code">MATH 101 – 4 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">الفيزياء العامة 1</div>
            <span class="cc-code">PHYS 101 – 3 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">الكيمياء العامة</div>
            <span class="cc-code">CHEM 101 – 3 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">مقدمة في الهندسة</div>
            <span class="cc-code">ENGD 100 – 2 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-a">A</span>
            <span style="font-size:11px;color:var(--text-light);">4.75 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">الرسم الهندسي</div>
            <span class="cc-code">ENGD 102 – 2 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">برمجة الحاسب</div>
            <span class="cc-code">CS 101 – 3 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-a">A</span>
            <span style="font-size:11px;color:var(--text-light);">4.75 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">اللغة الإنجليزية التقني</div>
            <span class="cc-code">ENG 101 – 3 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card">
          <div class="cc-left">
            <div class="cc-name">الميكانيكا الهندسية</div>
            <span class="cc-code">ENGD 110 – 3 ساعات</span>
            <span class="badge-type eng">هندسة عامة</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card stat">
          <div class="cc-left">
            <div class="cc-name">مبادئ الاحتمالات والإحصاء</div>
            <span class="cc-code">STAT 101 – 3 ساعات</span>
            <span class="badge-type stat">إحصاء</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-a">A</span>
            <span style="font-size:11px;color:var(--text-light);">4.75 نقطة</span>
          </div>
        </div>

        <div class="course-card stat">
          <div class="cc-left">
            <div class="cc-name">الإحصاء الهندسي</div>
            <span class="cc-code">STAT 201 – 3 ساعات</span>
            <span class="badge-type stat">إحصاء</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card elec">
          <div class="cc-left">
            <div class="cc-name">مهارات الاتصال والتقديم</div>
            <span class="cc-code">GE 110 – 2 ساعات</span>
            <span class="badge-type elec">اختياري</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

        <div class="course-card elec">
          <div class="cc-left">
            <div class="cc-name">التفكير الإبداعي</div>
            <span class="cc-code">GE 120 – 3 ساعات</span>
            <span class="badge-type elec">اختياري</span>
          </div>
          <div class="cc-right">
            <span class="gr gr-ap">A+</span>
            <span style="font-size:11px;color:var(--text-light);">5.00 نقطة</span>
          </div>
        </div>

      </div>
    </div>

    <!-- ═══════════ GRADES ═══════════ -->
    <div class="page" id="page-grades">
      <div class="page-title">الدرجات والمعدل التراكمي</div>

      <div class="card" style="margin-bottom:16px;">
        <div class="card-head">نتائج الفصل الدراسي الحالي – السنة الإعدادية الهندسية</div>
        <table class="tbl">
          <thead>
            <tr>
              <th>رمز المادة</th>
              <th>اسم المادة</th>
              <th>النوع</th>
              <th>الساعات</th>
              <th>الدرجة الحرفية</th>
              <th>النقاط</th>
              <th>الحالة</th>
            </tr>
          </thead>
          <tbody>
            <tr><td style="font-family:monospace;direction:ltr;">MATH 101</td><td>حساب التفاضل والتكامل 1</td><td><span class="badge-type eng">هندسة عامة</span></td><td>4</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PHYS 101</td><td>الفيزياء العامة 1</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">CHEM 101</td><td>الكيمياء العامة</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENGD 100</td><td>مقدمة في الهندسة</td><td><span class="badge-type eng">هندسة عامة</span></td><td>2</td><td><span class="gr gr-a">A</span></td><td>4.75</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENGD 102</td><td>الرسم الهندسي</td><td><span class="badge-type eng">هندسة عامة</span></td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">CS 101</td><td>برمجة الحاسب</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-a">A</span></td><td>4.75</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENG 101</td><td>اللغة الإنجليزية التقني</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENGD 110</td><td>الميكانيكا الهندسية</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">STAT 101</td><td>مبادئ الاحتمالات والإحصاء</td><td><span class="badge-type stat">إحصاء</span></td><td>3</td><td><span class="gr gr-a">A</span></td><td>4.75</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">STAT 201</td><td>الإحصاء الهندسي</td><td><span class="badge-type stat">إحصاء</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">GE 110</td><td>مهارات الاتصال والتقديم</td><td><span class="badge-type elec">اختياري</span></td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">GE 120</td><td>التفكير الإبداعي</td><td><span class="badge-type elec">اختياري</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td><td style="color:#2d6a4f;font-weight:700;">ناجح</td></tr>
          </tbody>
        </table>
        <div class="tbl-foot">
          <span>مجموع الساعات: 34</span>
          <span>المعدل الفصلي: 4.89</span>
          <span class="rank-tag">التصنيف: متفوق</span>
        </div>
      </div>

      <!-- Grade Scale -->
      <div class="card">
        <div class="card-head">مقياس الدرجات المعتمد في الجامعة</div>
        <div class="grade-scale-row">
          <div class="gs-item"><span class="gr gr-ap">A+</span><span class="pts">5.00</span><span class="rng">95 – 100</span><span class="desc">ممتاز +</span></div>
          <div class="gs-item"><span class="gr gr-a">A</span><span class="pts">4.75</span><span class="rng">90 – 94</span><span class="desc">ممتاز</span></div>
          <div class="gs-item"><span class="gr gr-bp">B+</span><span class="pts">4.50</span><span class="rng">85 – 89</span><span class="desc">جيد جداً +</span></div>
          <div class="gs-item"><span class="gr gr-b">B</span><span class="pts">4.00</span><span class="rng">80 – 84</span><span class="desc">جيد جداً</span></div>
          <div class="gs-item"><span class="gr gr-p">C+</span><span class="pts">3.50</span><span class="rng">75 – 79</span><span class="desc">جيد +</span></div>
          <div class="gs-item"><span class="gr gr-p">C</span><span class="pts">3.00</span><span class="rng">70 – 74</span><span class="desc">جيد</span></div>
          <div class="gs-item"><span class="gr gr-p">D+</span><span class="pts">2.50</span><span class="rng">65 – 69</span><span class="desc">مقبول +</span></div>
          <div class="gs-item"><span class="gr gr-p">D</span><span class="pts">2.00</span><span class="rng">60 – 64</span><span class="desc">مقبول</span></div>
        </div>
      </div>
    </div>

    <!-- ═══════════ SCHEDULE ═══════════ -->
    <div class="page" id="page-schedule">
      <div class="page-title">الجدول الدراسي – الفصل الأول 1446/1447 هـ</div>
      <div class="card">
        <div class="card-head">الجدول الأسبوعي</div>
        <div class="sched-body">

          <div class="sched-day">
            <div class="sched-day-title">الأحد</div>
            <div class="sched-slot"><span class="sched-time">08:00 – 08:50</span><span class="sched-course">حساب التفاضل والتكامل 1 (MATH 101)</span><span class="sched-loc">مبنى 3 / قاعة 201</span></div>
            <div class="sched-slot"><span class="sched-time">10:00 – 10:50</span><span class="sched-course">الكيمياء العامة (CHEM 101)</span><span class="sched-loc">مبنى 5 / قاعة 105</span></div>
            <div class="sched-slot"><span class="sched-time">12:00 – 12:50</span><span class="sched-course">مبادئ الاحتمالات والإحصاء (STAT 101)</span><span class="sched-loc">مبنى 7 / قاعة 310</span></div>
          </div>

          <div class="sched-day">
            <div class="sched-day-title">الاثنين</div>
            <div class="sched-slot"><span class="sched-time">08:00 – 08:50</span><span class="sched-course">الفيزياء العامة 1 (PHYS 101)</span><span class="sched-loc">مبنى 2 / قاعة 115</span></div>
            <div class="sched-slot"><span class="sched-time">10:00 – 10:50</span><span class="sched-course">الرسم الهندسي (ENGD 102)</span><span class="sched-loc">مبنى 9 / مختبر 01</span></div>
            <div class="sched-slot"><span class="sched-time">13:00 – 13:50</span><span class="sched-course">برمجة الحاسب (CS 101)</span><span class="sched-loc">مبنى 1 / مختبر CS-2</span></div>
          </div>

          <div class="sched-day">
            <div class="sched-day-title">الثلاثاء</div>
            <div class="sched-slot"><span class="sched-time">08:00 – 08:50</span><span class="sched-course">حساب التفاضل والتكامل 1 – تمارين (MATH 101)</span><span class="sched-loc">مبنى 3 / قاعة 202</span></div>
            <div class="sched-slot"><span class="sched-time">10:00 – 10:50</span><span class="sched-course">الميكانيكا الهندسية (ENGD 110)</span><span class="sched-loc">مبنى 4 / قاعة 220</span></div>
            <div class="sched-slot"><span class="sched-time">12:00 – 12:50</span><span class="sched-course">الإحصاء الهندسي (STAT 201)</span><span class="sched-loc">مبنى 7 / قاعة 311</span></div>
          </div>

          <div class="sched-day">
            <div class="sched-day-title">الأربعاء</div>
            <div class="sched-slot"><span class="sched-time">09:00 – 09:50</span><span class="sched-course">اللغة الإنجليزية التقني (ENG 101)</span><span class="sched-loc">مبنى 6 / قاعة 103</span></div>
            <div class="sched-slot"><span class="sched-time">11:00 – 11:50</span><span class="sched-course">التفكير الإبداعي (GE 120)</span><span class="sched-loc">مبنى 8 / قاعة 205</span></div>
            <div class="sched-slot"><span class="sched-time">13:00 – 13:50</span><span class="sched-course">مهارات الاتصال والتقديم (GE 110)</span><span class="sched-loc">مبنى 6 / قاعة 210</span></div>
          </div>

          <div class="sched-day">
            <div class="sched-day-title">الخميس</div>
            <div class="sched-slot"><span class="sched-time">08:00 – 08:50</span><span class="sched-course">الفيزياء – مختبر (PHYS 101L)</span><span class="sched-loc">مبنى 2 / مختبر PH-1</span></div>
            <div class="sched-slot"><span class="sched-time">10:00 – 10:50</span><span class="sched-course">مقدمة في الهندسة (ENGD 100)</span><span class="sched-loc">مبنى 4 / قاعة 101</span></div>
          </div>

        </div>
      </div>
    </div>

    <!-- ═══════════ TRANSCRIPT ═══════════ -->
    <div class="page" id="page-transcript">
      <div class="page-title">السجل الأكاديمي الرسمي</div>

      <!-- Student summary -->
      <div class="card" style="margin-bottom:14px;">
        <div style="padding:12px 16px;display:grid;grid-template-columns:repeat(4,1fr);gap:12px;text-align:center;border-bottom:1px solid var(--border);">
          <div><div style="font-size:10px;color:var(--text-light);">اسم الطالب</div><div style="font-size:13px;font-weight:700;">وليد مخلف العنزي</div></div>
          <div><div style="font-size:10px;color:var(--text-light);">الرقم الجامعي</div><div style="font-size:13px;font-weight:700;font-family:monospace;direction:ltr;">446101289</div></div>
          <div><div style="font-size:10px;color:var(--text-light);">المعدل التراكمي</div><div style="font-size:20px;font-weight:900;color:var(--blue-dark);">4.89</div></div>
          <div><div style="font-size:10px;color:var(--text-light);">التصنيف الأكاديمي</div><div style="margin-top:3px;"><span class="rank-tag">متفوق</span></div></div>
        </div>
        <div style="padding:8px 16px;display:grid;grid-template-columns:repeat(3,1fr);gap:10px;font-size:12px;background:#fafcff;">
          <div><span style="color:var(--text-light);">الكلية: </span><strong>الهندسة</strong></div>
          <div><span style="color:var(--text-light);">التخصص: </span><strong>هندسة عامة</strong></div>
          <div><span style="color:var(--text-light);">إجمالي الساعات المكتسبة: </span><strong>59 ساعة</strong></div>
        </div>
      </div>

      <!-- YEAR 1 SEM 1 -->
      <div class="trans-sem">
        <div class="trans-head">
          السنة الأولى المشتركة (التحضيري) – الفصل الأول
          <span class="year-tag">1445/1446 هـ</span>
        </div>
        <table class="tbl">
          <thead><tr><th>الرمز</th><th>المادة</th><th>الساعات</th><th>الدرجة</th><th>النقاط</th></tr></thead>
          <tbody>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 101</td><td>الرياضيات التحضيرية</td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 102</td><td>الفيزياء التحضيرية</td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 103</td><td>الكيمياء التحضيرية</td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 104</td><td>مهارات الدراسة الجامعية</td><td>2</td><td><span class="gr gr-a">A</span></td><td>4.75</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 105</td><td>اللغة العربية</td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
          </tbody>
        </table>
        <div class="trans-foot"><span>الساعات: 13</span><span>المعدل الفصلي: 4.92</span></div>
      </div>

      <!-- YEAR 1 SEM 2 -->
      <div class="trans-sem">
        <div class="trans-head">
          السنة الأولى المشتركة (التحضيري) – الفصل الثاني
          <span class="year-tag">1445/1446 هـ</span>
        </div>
        <table class="tbl">
          <thead><tr><th>الرمز</th><th>المادة</th><th>الساعات</th><th>الدرجة</th><th>النقاط</th></tr></thead>
          <tbody>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 201</td><td>مقدمة في حساب التفاضل والتكامل</td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 202</td><td>الحاسب ومهاراته</td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 203</td><td>اللغة الإنجليزية</td><td>3</td><td><span class="gr gr-a">A</span></td><td>4.75</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 204</td><td>التربية الوطنية</td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PREP 205</td><td>مهارات التواصل</td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
          </tbody>
        </table>
        <div class="trans-foot"><span>الساعات: 12</span><span>المعدل الفصلي: 4.90</span></div>
      </div>

      <!-- After year 1 GPA -->
      <div style="background:var(--blue-pale);border:1px solid var(--blue-border);border-radius:5px;padding:10px 16px;margin-bottom:16px;display:flex;justify-content:space-between;align-items:center;font-size:13px;font-weight:700;color:var(--blue-dark);">
        <span>المعدل التراكمي بعد السنة الأولى المشتركة (التحضيري)</span>
        <span style="font-size:18px;font-weight:900;">4.90 / 5.00</span>
      </div>

      <!-- YEAR 2 SEM 1 (current) -->
      <div class="trans-sem">
        <div class="trans-head">
          السنة الإعدادية الهندسية – الفصل الأول
          <span class="year-tag" style="background:rgba(255,255,255,0.25);opacity:1;font-weight:700;">جارٍ الآن – 1446/1447 هـ</span>
        </div>
        <table class="tbl">
          <thead><tr><th>الرمز</th><th>المادة</th><th>النوع</th><th>الساعات</th><th>الدرجة</th><th>النقاط</th></tr></thead>
          <tbody>
            <tr><td style="font-family:monospace;direction:ltr;">MATH 101</td><td>حساب التفاضل والتكامل 1</td><td><span class="badge-type eng">هندسة عامة</span></td><td>4</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">PHYS 101</td><td>الفيزياء العامة 1</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">CHEM 101</td><td>الكيمياء العامة</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENGD 100</td><td>مقدمة في الهندسة</td><td><span class="badge-type eng">هندسة عامة</span></td><td>2</td><td><span class="gr gr-a">A</span></td><td>4.75</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENGD 102</td><td>الرسم الهندسي</td><td><span class="badge-type eng">هندسة عامة</span></td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">CS 101</td><td>برمجة الحاسب</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-a">A</span></td><td>4.75</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENG 101</td><td>اللغة الإنجليزية التقني</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">ENGD 110</td><td>الميكانيكا الهندسية</td><td><span class="badge-type eng">هندسة عامة</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">STAT 101</td><td>مبادئ الاحتمالات والإحصاء</td><td><span class="badge-type stat">إحصاء</span></td><td>3</td><td><span class="gr gr-a">A</span></td><td>4.75</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">STAT 201</td><td>الإحصاء الهندسي</td><td><span class="badge-type stat">إحصاء</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">GE 110</td><td>مهارات الاتصال والتقديم</td><td><span class="badge-type elec">اختياري</span></td><td>2</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
            <tr><td style="font-family:monospace;direction:ltr;">GE 120</td><td>التفكير الإبداعي</td><td><span class="badge-type elec">اختياري</span></td><td>3</td><td><span class="gr gr-ap">A+</span></td><td>5.00</td></tr>
          </tbody>
        </table>
        <div class="trans-foot"><span>الساعات: 34</span><span>المعدل الفصلي: 4.89</span></div>
      </div>

      <!-- CUMULATIVE -->
      <div class="cumulative-bar">
        <div>
          <div class="lbl">المعدل التراكمي الإجمالي</div>
          <div class="sub">إجمالي الساعات المكتسبة: 59 ساعة – 24 مقرر</div>
        </div>
        <div>
          <div class="big">4.89</div>
          <div class="tag">متفوق</div>
        </div>
      </div>
    </div>

    <!-- ═══════════ TOOLS ═══════════ -->
    <div class="page" id="page-tools">
      <div class="page-title">الأدوات والخدمات الإلكترونية</div>
      <div class="tools-grid">

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg>
          </div>
          <div class="tool-name">البوابة الأكاديمية</div>
          <div class="tool-desc">عرض وتعديل بيانات الطالب</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
          </div>
          <div class="tool-name">البريد الجامعي</div>
          <div class="tool-desc">البريد الإلكتروني الرسمي</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><path d="M2 3h6a4 4 0 014 4v14a3 3 0 00-3-3H2z"/><path d="M22 3h-6a4 4 0 00-4 4v14a3 3 0 013-3h7z"/></svg>
          </div>
          <div class="tool-name">المكتبة الرقمية</div>
          <div class="tool-desc">الوصول للمصادر العلمية والبحثية</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><rect x="1" y="4" width="22" height="16" rx="2" ry="2"/><line x1="1" y1="10" x2="23" y2="10"/></svg>
          </div>
          <div class="tool-name">الشؤون المالية</div>
          <div class="tool-desc">الرسوم والمدفوعات الجامعية</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14,2 14,8 20,8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10,9 9,9 8,9"/></svg>
          </div>
          <div class="tool-name">طلب الوثائق</div>
          <div class="tool-desc">شهادات ووثائق رسمية معتمدة</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
          </div>
          <div class="tool-name">التقويم الأكاديمي</div>
          <div class="tool-desc">جدول الفعاليات والمواعيد الرسمية</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
          </div>
          <div class="tool-name">الإرشاد الأكاديمي</div>
          <div class="tool-desc">تواصل مع المرشد الأكاديمي</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
          </div>
          <div class="tool-name">الدعم الفني</div>
          <div class="tool-desc">مساعدة تقنية وحل المشكلات</div>
        </div>

        <div class="tool-card">
          <div class="tool-icon">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#1a4f8a" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg>
          </div>
          <div class="tool-name">الخدمات الطبية</div>
          <div class="tool-desc">حجز المواعيد الصحية الجامعية</div>
        </div>

      </div>
    </div>

  </main>
</div>

<!-- FOOTER -->
<footer class="footer">
  جامعة الملك سعود &nbsp;·&nbsp; نظام إدارة التعلم Blackboard Learn &nbsp;·&nbsp;
  للدعم الفني: <a href="#">support.ksu.edu.sa</a> &nbsp;·&nbsp;
  &copy; 1446 هـ / 2025 م – جميع الحقوق محفوظة
</footer>

<script>
function showPage(name, clickedEl) {
  // Hide all pages
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  // Show target
  var pg = document.getElementById('page-' + name);
  if (pg) pg.classList.add('active');

  // Update subnav active state
  document.querySelectorAll('.subnav-link').forEach(el => el.classList.remove('active'));
  if (clickedEl && clickedEl.classList.contains('subnav-link')) {
    clickedEl.classList.add('active');
  } else {
    // Find matching subnav link by onclick attribute
    document.querySelectorAll('.subnav-link').forEach(el => {
      if (el.getAttribute('onclick') && el.getAttribute('onclick').includes("'" + name + "'")) {
        el.classList.add('active');
      }
    });
  }

  // Update sidebar active state
  document.querySelectorAll('.sb-item').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('.sb-item').forEach(el => {
    var oc = el.getAttribute('onclick');
    if (oc && oc.includes("'" + name + "'")) {
      el.classList.add('active');
    }
  });
}
</script>

</body>
</html>
