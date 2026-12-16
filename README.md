<!doctype html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#120b20">
<title>StudyFlow — Покращений навчальний планувальник</title>
<!-- Tailwind CSS for robust, modern utility styling -->
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    darkMode: 'class',
    theme: {
      extend: {
        colors: {
          bg: '#120b20',
          panel: '#1e142e',
          panel2: '#271c3b',
          line: '#49345f',
          gold: '#ffe45c',
          violet: '#c39aff',
          green: '#69d6a0',
          red: '#ff8799'
        }
      }
    }
  }
</script>
<style>
  body {
    background: radial-gradient(circle at 15% 15%, #382052 0%, transparent 40%), #120b20;
    color: #fffaff;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  }
  .custom-scroll::-webkit-scrollbar { width: 6px; }
  .custom-scroll::-webkit-scrollbar-track { background: rgba(255,255,255,0.02); }
  .custom-scroll::-webkit-scrollbar-thumb { background: rgba(195,154,255,0.2); border-radius: 4px; }
  .custom-scroll::-webkit-scrollbar-thumb:hover { background: rgba(195,154,255,0.4); }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .animate-fade { animation: fadeIn 0.3s ease-out forwards; }
</style>
</head>
<body class="min-h-screen pb-12">
<div class="max-w-6xl mx-auto px-4 sm:px-6 pt-6 sm:pt-10">
  
  <!-- Header -->
  <header class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-8 bg-[#1a102c]/80 backdrop-blur-md border border-[#49345f]/60 p-5 rounded-2xl shadow-xl">
    <div class="flex items-center gap-3.5">
      <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-yellow-300 to-amber-500 text-[#21152f] flex items-center justify-center text-2xl font-black shadow-lg">S</div>
      <div>
        <h1 class="text-xl sm:text-2xl font-extrabold tracking-wide text-white">StudyFlow</h1>
        <p class="text-xs sm:text-sm text-[#bbaaca]">Твій інтерактивний простір для навчання ✨</p>
      </div>
    </div>
    <div class="flex items-center gap-2.5 w-full sm:w-auto justify-end">
      <button class="btn border border-[#49345f] bg-[#271c3b] hover:bg-[#34244f] text-white px-4 py-2.5 rounded-xl font-semibold text-sm transition shadow flex items-center gap-2 cursor-pointer" id="export">
        <span>⇩ Експорт</span>
      </button>
      <button class="btn border border-[#49345f] bg-[#271c3b] hover:bg-[#34244f] text-white px-4 py-2.5 rounded-xl font-semibold text-sm transition shadow flex items-center gap-2 cursor-pointer" id="import">
        <span>⇧ Імпорт</span>
      </button>
      <input id="file" type="file" accept=".json,application/json" hidden>
    </div>
  </header>

  <!-- Hero Banner -->
  <section class="p-6 sm:p-8 border border-[#60477c] rounded-2xl bg-gradient-to-br from-[#38204f] to-[#1e1330] mb-6 shadow-2xl relative overflow-hidden">
    <div class="absolute -right-10 -bottom-10 w-48 h-48 bg-purple-500/10 rounded-full blur-2xl pointer-events-none"></div>
    <h2 class="text-2xl sm:text-3xl font-extrabold mb-2 text-white">Плануй розумно. Навчайся спокійно. 🎯</h2>
    <p class="text-sm sm:text-base text-[#d5c5e5] max-w-2xl">Усі твої навчальні завдання, дедлайни та проєкти в одному надійному місці з миттєвим пошуком та фільтрацією.</p>
  </section>

  <!-- Stats Grid -->
  <section class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-6">
    <div class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-4 sm:p-5 shadow-lg">
      <span class="text-[#bbaaca] text-xs font-semibold uppercase tracking-wider">Усього завдань</span>
      <b id="total" class="text-2xl sm:text-3xl font-black mt-1 block text-white">0</b>
    </div>
    <div class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-4 sm:p-5 shadow-lg">
      <span class="text-[#bbaaca] text-xs font-semibold uppercase tracking-wider">Виконано</span>
      <b id="done" class="text-2xl sm:text-3xl font-black mt-1 block text-emerald-400">0</b>
    </div>
    <div class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-4 sm:p-5 shadow-lg">
      <span class="text-[#bbaaca] text-xs font-semibold uppercase tracking-wider">Залишилося</span>
      <b id="left" class="text-2xl sm:text-3xl font-black mt-1 block text-amber-300">0</b>
    </div>
    <div class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-4 sm:p-5 shadow-lg flex flex-col justify-between">
      <div>
        <span class="text-[#bbaaca] text-xs font-semibold uppercase tracking-wider">Загальний прогрес</span>
        <b id="percent" class="text-2xl sm:text-3xl font-black mt-1 block text-purple-300">0%</b>
      </div>
      <div class="h-2 bg-white/10 rounded-full mt-3 overflow-hidden">
        <i id="progress" class="block h-full w-0 bg-gradient-to-r from-[#c39aff] to-[#ffe45c] transition-all duration-500"></i>
      </div>
    </div>
  </section>

  <!-- Main Content & Sidebar Layout -->
  <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 items-start">
    
    <!-- Left Column (Form & Task List) -->
    <div class="lg:col-span-2 space-y-6">
      
      <!-- Task Form Panel -->
      <section class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-5 sm:p-6 shadow-xl">
        <h3 id="formTitle" class="text-lg font-bold mb-4 text-white flex items-center gap-2">
          <span>＋ Додати нове завдання</span>
        </h3>
        <form id="taskForm">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="sm:col-span-2 flex flex-col gap-1.5">
              <label for="title" class="text-xs font-bold text-[#bbaaca] uppercase tracking-wider">Назва завдання *</label>
              <input id="title" type="text" maxlength="120" placeholder="Наприклад: Підготувати проєкт з біології" required
                class="w-full bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition">
            </div>
            
            <div class="flex flex-col gap-1.5">
              <label for="subject" class="text-xs font-bold text-[#bbaaca] uppercase tracking-wider">Предмет</label>
              <select id="subject" class="w-full bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition">
                <option value="">Без предмета</option>
                <option>Українська мова</option>
                <option>Українська література</option>
                <option>Математика</option>
                <option>Історія</option>
                <option>Англійська мова</option>
                <option>Біологія</option>
                <option>Географія</option>
                <option>Фізика</option>
                <option>Хімія</option>
                <option>Інформатика</option>
                <option>Інше</option>
              </select>
            </div>

            <div class="flex flex-col gap-1.5">
              <label for="deadline" class="text-xs font-bold text-[#bbaaca] uppercase tracking-wider">Дедлайн</label>
              <input id="deadline" type="date" class="w-full bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition">
            </div>

            <div class="flex flex-col gap-1.5">
              <label for="priority" class="text-xs font-bold text-[#bbaaca] uppercase tracking-wider">Пріоритет</label>
              <select id="priority" class="w-full bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition">
                <option value="medium">Середній</option>
                <option value="high">Високий</option>
                <option value="low">Низький</option>
              </select>
            </div>

            <div class="flex flex-col gap-1.5">
              <label for="kind" class="text-xs font-bold text-[#bbaaca] uppercase tracking-wider">Тип завдання</label>
              <select id="kind" class="w-full bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition">
                <option>Домашня робота</option>
                <option>Контрольна</option>
                <option>Проєкт</option>
                <option>Читання</option>
                <option>Інше</option>
              </select>
            </div>

            <div class="sm:col-span-2 flex flex-col gap-1.5">
              <label for="note" class="text-xs font-bold text-[#bbaaca] uppercase tracking-wider">Нотатка чи деталі</label>
              <textarea id="note" maxlength="350" placeholder="Сторінки, номери вправ, посилання або деталі..."
                class="w-full bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition resize-y min-h-[75px]"></textarea>
            </div>
          </div>

          <div class="flex justify-end gap-3 mt-5 pt-3 border-t border-white/5">
            <button type="button" class="btn border border-[#49345f] bg-[#271c3b] hover:bg-[#34244f] text-white px-5 py-2.5 rounded-xl font-semibold text-sm transition cursor-pointer" id="cancel" hidden>Скасувати</button>
            <button class="btn bg-gradient-to-r from-yellow-300 to-amber-400 hover:from-yellow-400 hover:to-amber-500 text-[#21152f] px-6 py-2.5 rounded-xl font-bold text-sm transition shadow-lg cursor-pointer" type="submit" id="submitBtn">＋ Додати завдання</button>
          </div>
        </form>
        <p class="text-xs text-[#bbaaca] mt-3 pt-2 border-t border-white/5" id="saveStatus" aria-live="polite">Дані автоматично зберігаються у цьому браузері.</p>
      </section>

      <!-- Tasks List & Controls Panel -->
      <section class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-5 sm:p-6 shadow-xl">
        <h3 class="text-lg font-bold mb-4 text-white flex items-center justify-between">
          <span>📚 Мої завдання</span>
        </h3>
        
        <!-- Toolbar & Filters -->
        <div class="flex flex-col sm:flex-row gap-3 mb-4">
          <input id="search" placeholder="Пошук за назвою, предметом..." class="flex-1 bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition">
          <select id="subjectFilter" class="bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition sm:w-44">
            <option value="">Усі предмети</option>
          </select>
          <select id="sort" class="bg-[#140d21] text-white border border-[#58436d] rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-yellow-400 transition sm:w-44">
            <option value="deadline">За дедлайном</option>
            <option value="priority">За пріоритетом</option>
            <option value="new">Спочатку нові</option>
          </select>
        </div>

        <!-- Tabs for filtering status -->
        <div class="flex gap-2 flex-wrap mb-5 pb-3 border-b border-white/5">
          <button class="tab px-3.5 py-1.5 rounded-xl text-sm font-semibold transition active bg-yellow-400/10 text-yellow-300 border border-yellow-400/30 cursor-pointer" data-filter="all">Усі</button>
          <button class="tab px-3.5 py-1.5 rounded-xl text-sm font-semibold transition bg-transparent text-[#bbaaca] hover:text-white border border-transparent cursor-pointer" data-filter="active">Активні</button>
          <button class="tab px-3.5 py-1.5 rounded-xl text-sm font-semibold transition bg-transparent text-[#bbaaca] hover:text-white border border-transparent cursor-pointer" data-filter="done">Виконані</button>
          <button class="tab px-3.5 py-1.5 rounded-xl text-sm font-semibold transition bg-transparent text-[#bbaaca] hover:text-white border border-transparent cursor-pointer" data-filter="late">Прострочені</button>
        </div>

        <!-- Task Items Container -->
        <div class="space-y-3" id="list"></div>
        
        <!-- Empty State -->
        <div class="text-center py-12 text-[#bbaaca]" id="empty">
          <div class="text-4xl mb-2">📝</div>
          <p class="text-sm">Поки що завдань немає. Додай перше вище ☝️</p>
        </div>
      </section>

    </div>

    <!-- Right Sidebar -->
    <aside class="space-y-6">
      
      <!-- Subject Progress Stats -->
      <section class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-5 shadow-xl">
        <h3 class="text-base font-bold mb-3 text-white">📊 Прогрес за предметами</h3>
        <div id="subjects" class="text-sm text-[#bbaaca]">Тут з’явиться статистика після додавання завдань.</div>
      </section>

      <!-- Tip Panel -->
      <section class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-5 shadow-xl">
        <h3 class="text-base font-bold mb-2 text-white">💡 Корисна порада</h3>
        <p id="tip" class="text-sm text-[#d5c5e5] leading-relaxed">Почни з маленького кроку. Навіть 15 хвилин зосередженої роботи мають велике значення.</p>
      </section>

      <!-- Instructions Panel -->
      <section class="bg-[#1e142e] border border-[#49345f] rounded-2xl p-5 shadow-xl space-y-3">
        <h3 class="text-base font-bold text-white">📌 Як користуватися StudyFlow?</h3>
        <ol class="text-xs text-[#bbaaca] space-y-1.5 list-decimal list-inside leading-relaxed">
          <li>Введи назву завдання у форму вище.</li>
          <li>Обери предмет, дедлайн та пріоритет.</li>
          <li>Натисни кнопку додавання.</li>
          <li>Відмічай виконане галочкою у списку.</li>
          <li>Користуйся фільтрами та пошуком для зручності.</li>
        </ol>
      </section>

    </aside>

  </div>
</div>

<!-- Toast Notification Popup -->
<div class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-[#271c3b] border border-violet-400 text-white px-5 py-3 rounded-2xl shadow-2xl transition-all duration-300 opacity-0 pointer-events-none z-50 flex items-center gap-2.5" id="toast" role="status">
  <span id="toastText">Готово!</span>
</div>

<script>
(function(){
'use strict';
const $=id=>document.getElementById(id), KEY='studyflow_v3_tasks_v2';
let tasks=[], filter='all', editing=null;

// Toast notification helper
function say(msg){
  const t=$('toast');
  const txt=$('toastText');
  txt.textContent=msg;
  t.classList.remove('opacity-0', 'pointer-events-none');
  t.classList.add('opacity-100', 'translate-y-0');
  setTimeout(()=>{
    t.classList.remove('opacity-100', 'translate-y-0');
    t.classList.add('opacity-0', 'pointer-events-none');
  }, 2500);
}

// XSS Sanitizer
function safe(s){
  return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}

function dateNow(){
  const d=new Date();
  return new Date(d-d.getTimezoneOffset()*60000).toISOString().slice(0,10);
}

function overdue(t){
  return !t.done && t.date && t.date < dateNow();
}

function persist(){
  try {
    localStorage.setItem(KEY, JSON.stringify(tasks));
    $('saveStatus').textContent='✓ Дані успішно збережено у браузері.';
  } catch(e) {
    $('saveStatus').textContent='Браузер не дозволив локальне збереження. Скористайся експортом у файл.';
  }
}

function load(){
  try {
    const v=localStorage.getItem(KEY);
    if(v) {
      const parsed=JSON.parse(v);
      if(Array.isArray(parsed)) tasks=parsed;
    }
  } catch(e) {
    tasks=[];
  }
}

function resetForm(){
  editing=null;
  $('taskForm').reset();
  $('priority').value='medium';
  $('formTitle').innerHTML='<span>＋ Додати нове завдання</span>';
  $('submitBtn').textContent='＋ Додати завдання';
  $('cancel').hidden=true;
}

function render(){
  // Stats calculation
  const total = tasks.length;
  const completed = tasks.filter(t=>t.done).length;
  const left = total - completed;
  const p = total ? Math.round(completed / total * 100) : 0;
  
  $('total').textContent = total;
  $('done').textContent = completed;
  $('left').textContent = left;
  $('percent').textContent = p + '%';
  $('progress').style.width = p + '%';

  // Update subject filter options dynamically
  const oldVal = $('subjectFilter').value;
  const subs = [...new Set(tasks.map(t=>t.subject).filter(Boolean))].sort();
  $('subjectFilter').innerHTML = '<option value="">Усі предмети</option>' + subs.map(s=>'<option value="'+safe(s)+'">'+safe(s)+'</option>').join('');
  $('subjectFilter').value = subs.includes(oldVal) ? oldVal : '';

  // Filter & Search logic
  const q = $('search').value.trim().toLocaleLowerCase('uk');
  const subject = $('subjectFilter').value;
  
  let arr = tasks.filter(t => {
    const matchesQuery = !q || (t.title + ' ' + (t.subject||'') + ' ' + (t.note||'')).toLocaleLowerCase('uk').includes(q);
    const matchesSubject = !subject || t.subject === subject;
    return matchesQuery && matchesSubject;
  });

  arr = arr.filter(t => {
    if(filter === 'active') return !t.done;
    if(filter === 'done') return t.done;
    if(filter === 'late') return overdue(t);
    return true;
  });

  // Sorting
  const rank = {high:0, medium:1, low:2};
  const sort = $('sort').value;
  arr.sort((a,b)=>{
    if(sort === 'priority') return (rank[a.priority] ?? 1) - (rank[b.priority] ?? 1);
    if(sort === 'new') return (b.created || 0) - (a.created || 0);
    // default sort by deadline
    if(!a.date) return 1;
    if(!b.date) return -1;
    return a.date.localeCompare(b.date);
  });

  // Render list
  const list = $('list');
  list.innerHTML = '';
  
  arr.forEach(t => {
    const el = document.createElement('article');
    el.className = 'bg-white/[0.04] border border-white/10 p-4 rounded-2xl flex items-start gap-3.5 transition hover:bg-white/[0.06] animate-fade' + (t.done ? ' opacity-60' : '');
    
    const formattedDate = t.date ? safe(new Date(t.date+'T00:00:00').toLocaleDateString('uk-UA')) : 'Без дедлайну';
    const isLate = overdue(t);
    const priorityLabel = {high:'Високий', medium:'Середній', low:'Низький'}[t.priority] || 'Середній';
    const priorityClass = {high:'text-red-400 bg-red-400/10', medium:'text-amber-300 bg-amber-400/10', low:'text-emerald-400 bg-emerald-400/10'}[t.priority] || '';

    el.innerHTML = `
      <input class="check mt-1.5 w-5 h-5 accent-emerald-400 rounded cursor-pointer" type="checkbox" ${t.done ? 'checked' : ''} aria-label="Виконано">
      <div class="flex-1 min-w-0">
        <div class="font-bold text-white break-words text-base ${t.done ? 'line-through text-[#bbaaca]' : ''}">${safe(t.title)}</div>
        <div class="flex flex-wrap gap-2 mt-2 text-xs text-[#bbaaca]">
          <span class="bg-white/10 px-2.5 py-1 rounded-lg">${safe(t.subject || 'Без предмета')}</span>
          <span class="bg-white/10 px-2.5 py-1 rounded-lg">${safe(t.kind)}</span>
          <span class="px-2.5 py-1 rounded-lg ${priorityClass}">${priorityLabel}</span>
          <span class="px-2.5 py-1 rounded-lg bg-white/10 ${isLate ? 'text-red-400 font-bold bg-red-400/10' : ''}">${isLate ? 'Прострочено: ' + formattedDate : formattedDate}</span>
        </div>
        ${t.note ? '<div class="text-xs text-[#d5c5e5] mt-2.5 whitespace-pre-wrap bg-[#120b20]/60 p-2.5 rounded-xl border border-white/5">'+safe(t.note)+'</div>' : ''}
      </div>
      <div class="flex gap-1">
        <button type="button" class="icon edit p-2 bg-white/5 hover:bg-white/10 text-white rounded-xl border border-white/10 text-xs transition cursor-pointer" title="Редагувати">✎</button>
        <button type="button" class="icon delete p-2 bg-red-500/10 hover:bg-red-500/20 text-red-400 rounded-xl border border-red-500/20 text-xs transition cursor-pointer" title="Видалити">×</button>
      </div>
    `;

    // Event listeners for item actions
    el.querySelector('.check').addEventListener('change', e => {
      t.done = e.target.checked;
      persist();
      render();
      say(t.done ? 'Завдання виконано! 🎉' : 'Завдання знову активне.');
    });

    el.querySelector('.edit').addEventListener('click', () => {
      editing = t.id;
      $('title').value = t.title;
      $('subject').value = t.subject || '';
      $('deadline').value = t.date || '';
      $('priority').value = t.priority || 'medium';
      $('kind').value = t.kind || 'Домашня робота';
      $('note').value = t.note || '';
      $('formTitle').innerHTML = '<span>✎ Редагувати завдання</span>';
      $('submitBtn').textContent = 'Зберегти зміни';
      $('cancel').hidden = false;
      window.scrollTo({top: 0, behavior: 'smooth'});
      $('title').focus();
    });

    el.querySelector('.delete').addEventListener('click', () => {
      if(confirm('Ви впевнені, що хочете видалити це завдання?')) {
        tasks = tasks.filter(x => x.id !== t.id);
        persist();
        render();
        say('Завдання видалено.');
      }
    });

    list.appendChild(el);
  });

  $('empty').hidden = arr.length > 0;

  // Render subject progress statistics
  const groups = {};
  tasks.forEach(t => {
    let k = t.subject || 'Без предмета';
    groups[k] ??= {all: 0, done: 0};
    groups[k].all++;
    if(t.done) groups[k].done++;
  });

  const entries = Object.entries(groups);
  $('subjects').innerHTML = entries.length ? entries.map(([k,v]) => {
    const subPercent = Math.round(v.done / v.all * 100);
    return `
      <div class="mb-3.5 last:mb-0">
        <div class="flex justify-between text-xs text-white mb-1.5 font-medium">
          <span>${safe(k)}</span>
          <span class="text-[#bbaaca]">${v.done}/${v.all} (${subPercent}%)</span>
        </div>
        <div class="h-2 bg-white/10 rounded-full overflow-hidden">
          <div class="h-full bg-gradient-to-r from-purple-400 to-yellow-300 transition-all duration-500" style="width: ${subPercent}%"></div>
        </div>
      </div>
    `;
  }).join('') : '<p class="text-xs text-[#bbaaca]">Тут з’явиться статистика після додавання завдань.</p>';
}

// Form submission logic
$('taskForm').addEventListener('submit', function(e){
  e.preventDefault();
  const title = $('title').value.trim();
  if(!title) {
    say('Будь ласка, введи назву завдання!');
    $('title').focus();
    return;
  }

  const data = {
    title,
    subject: $('subject').value,
    date: $('deadline').value,
    priority: $('priority').value,
    kind: $('kind').value,
    note: $('note').value.trim()
  };

  if(editing) {
    const t = tasks.find(x => x.id === editing);
    if(t) {
      Object.assign(t, data);
      say('Зміни успішно збережено! ✨');
    }
  } else {
    const newTask = {
      ...data,
      id: Date.now().toString(36) + Math.random().toString(36).slice(2),
      created: Date.now(),
      done: false
    };
    tasks.unshift(newTask);
    say('Завдання успішно додано! 🚀');
  }

  persist();
  resetForm();
  render();
});

$('cancel').addEventListener('click', resetForm);

// Search, filter, and sorting bindings
['search', 'subjectFilter', 'sort'].forEach(id => {
  $(id).addEventListener(id === 'search' ? 'input' : 'change', render);
});

// Tab filter buttons
document.querySelectorAll('[data-filter]').forEach(b => {
  b.addEventListener('click', () => {
    filter = b.dataset.filter;
    document.querySelectorAll('[data-filter]').forEach(x => {
      const isActive = x === b;
      x.classList.toggle('bg-yellow-400/10', isActive);
      x.classList.toggle('text-yellow-300', isActive);
      x.classList.toggle('border-yellow-400/30', isActive);
      x.classList.toggle('text-[#bbaaca]', !isActive);
      x.classList.toggle('border-transparent', !isActive);
    });
    render();
  });
});

// Export & Import handlers
$('export').addEventListener('click', () => {
  const blob = new Blob([JSON.stringify(tasks, null, 2)], {type: 'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'studyflow-backup-' + dateNow() + '.json';
  a.click();
  setTimeout(() => URL.revokeObjectURL(url), 1000);
  say('Резервну копію завантажено!');
});

$('import').addEventListener('click', () => $('file').click());

$('file').addEventListener('change', async e => {
  const f = e.target.files[0];
  if(!f) return;
  try {
    const text = await f.text();
    const parsed = JSON.parse(text);
    if(!Array.isArray(parsed) || !parsed.every(x => x && typeof x.title === 'string')) {
      throw new Error('Invalid format');
    }
    if(confirm('Замінити поточний список завдань даними з файлу?')) {
      tasks = parsed;
      persist();
      render();
      say('Дані успішно імпортовано!');
    }
  } catch(err) {
    say('Не вдалося прочитати файл резервної копії.');
  }
  e.target.value = '';
});

// Rotating tips
const tips = [
  'Почни з найважливішого завдання.',
  'Розділи велику справу на маленькі кроки.',
  'Після інтенсивного навчання зроби коротку перерву.',
  'Записуй дедлайни одразу, щоб нічого не забути.',
  'Спробуй працювати 20 хвилин зосереджено без відволікань.'
];
$('tip').textContent = tips[new Date().getDate() % tips.length];

// Initial load
load();
render();
})();
</script>
</body>
</html>
