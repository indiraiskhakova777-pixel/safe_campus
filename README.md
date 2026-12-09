
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SafeCampus ВШН: Стоп — Проверь — Сообщи</title>
<style>
  :root{
    --bg:#0f172a; --card:#1e293b; --card2:#273449;
    --text:#e2e8f0; --muted:#94a3b8; --accent:#f59e0b; --accent2:#fbbf24;
    --good:#34d399; --bad:#f87171; --line:#334155;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{
    font-family:-apple-system,"Segoe UI",Roboto,Arial,sans-serif;
    background:linear-gradient(160deg,#0f172a 0%,#1b2540 60%,#0f172a 100%);
    color:var(--text); min-height:100vh; display:flex; justify-content:center; padding:24px 14px 48px;
  }
  .wrap{width:100%; max-width:720px;}
  header{ text-align:center; margin-bottom:22px;}
  .logo{display:inline-flex; align-items:center; gap:10px; font-weight:800; font-size:20px; letter-spacing:.3px;}
  .logo .dot{width:34px;height:34px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#d97706);
    display:grid;place-items:center;font-size:18px;color:#111827;}
  .logo span small{display:block;font-size:11px;color:var(--muted);font-weight:500;letter-spacing:2px;}
  h1{font-size:clamp(26px,5vw,38px); margin:14px 0 8px; line-height:1.15;}
  h1 em{font-style:normal; color:var(--accent);}
  .sub{color:var(--muted); max-width:560px; margin:0 auto; font-size:15px; line-height:1.55;}
  .card{background:var(--card); border:1px solid var(--line); border-radius:18px; padding:26px; margin-top:20px;
    box-shadow:0 10px 30px rgba(0,0,0,.35);}
  .disclaimer{display:flex; gap:10px; align-items:flex-start; background:var(--card2); border:1px solid var(--line);
    border-radius:12px; padding:12px 14px; color:var(--muted); font-size:13px; margin-top:18px; text-align:left;}
  .btn{display:inline-block; border:none; cursor:pointer; font-size:16px; font-weight:700;
    padding:14px 30px; border-radius:12px; transition:.18s; font-family:inherit;}
  .btn-primary{background:linear-gradient(135deg,var(--accent),var(--accent2)); color:#111827;}
  .btn-primary:hover{transform:translateY(-2px); box-shadow:0 8px 20px rgba(245,158,11,.35);}
  .btn-ghost{background:transparent; color:var(--muted); border:1px solid var(--line);}
  .btn-ghost:hover{color:var(--text); border-color:var(--muted);}
  .btn-block{width:100%;}
  /* quiz */
  .progress{height:8px; background:var(--card2); border-radius:99px; overflow:hidden; margin-bottom:16px;}
  .progress i{display:block; height:100%; background:linear-gradient(90deg,var(--accent),var(--accent2));
    border-radius:99px; transition:width .4s;}
  .qmeta{display:flex; justify-content:space-between; color:var(--muted); font-size:13px; margin-bottom:14px;}
  .tag{display:inline-block; padding:4px 12px; border-radius:99px; font-size:12px; font-weight:700;
    background:rgba(245,158,11,.15); color:var(--accent2); border:1px solid rgba(245,158,11,.35); margin-bottom:12px;}
  h2{font-size:20px; margin-bottom:14px; line-height:1.3;}
  .msg{background:var(--card2); border:1px solid var(--line); border-radius:14px; padding:16px 18px;
    font-size:15px; line-height:1.6; margin-bottom:18px; white-space:pre-line;}
  .msg .from{display:block; font-size:12px; color:var(--accent2); font-weight:700; margin-bottom:8px;}
  .opts{display:flex; flex-direction:column; gap:10px;}
  .opt{text-align:left; background:var(--card2); color:var(--text); border:1px solid var(--line);
    border-radius:12px; padding:14px 16px; font-size:15px; cursor:pointer; transition:.15s; font-family:inherit; line-height:1.45;}
  .opt:hover:not(:disabled){border-color:var(--accent); transform:translateX(3px);}
  .opt:disabled{cursor:default; opacity:.75;}
  .opt.correct{border-color:var(--good); background:rgba(52,211,153,.12);}
  .opt.wrong{border-color:var(--bad); background:rgba(248,113,113,.12);}
  .feedback{margin-top:16px; border-radius:12px; padding:14px 16px; font-size:14.5px; line-height:1.55; display:none;}
  .feedback.ok{display:block; background:rgba(52,211,153,.1); border:1px solid rgba(52,211,153,.4);}
  .feedback.err{display:block; background:rgba(248,113,113,.1); border:1px solid rgba(248,113,113,.4);}
  .verdict{font-weight:800; margin-bottom:6px;}
  .actions{margin-top:18px; text-align:right;}
  /* result */
  .score-ring{text-align:center; margin-bottom:18px;}
  .score-big{font-size:56px; font-weight:800; color:var(--accent);}
  .memo{display:grid; gap:12px;}
  .memo .item{background:var(--card2); border:1px solid var(--line); border-radius:12px; padding:14px 16px;
    display:flex; gap:14px; font-size:14.5px; line-height:1.55; text-align:left;}
  .memo .item b{color:var(--accent2);}
  .memo .icon{font-size:22px; flex-shrink:0;}
  .center{text-align:center;}
  .hidden{display:none;}
  footer{text-align:center; color:var(--muted); font-size:12px; margin-top:26px;}
  @media(max-width:520px){ .card{padding:18px;} }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <div class="logo"><span class="dot">🛡️</span><span>SafeCampus&nbsp;ВШН<small>СТОП — ПРОВЕРЬ — СООБЩИ</small></span></div>
    <h1 id="mainTitle">Стоп — Проверь — <em>Сообщи</em></h1>
    <p class="sub" id="introSub">Восемь ситуаций из жизни студента Высшей школы нефти: чаты, звонки, практика, общежитие, лаборатория. Выбирайте то, что сделали бы на самом деле, а потом сравните с разбором. Займёт 5–7 минут.</p>
  </header>

  <!-- ЭКРАН СТАРТА -->
  <section class="card center" id="screenStart">
    <p style="color:var(--muted); margin-bottom:6px;">Как работает тренажёр</p>
    <p style="line-height:1.6; font-size:15px; margin-bottom:8px;">Вам покажут сообщение, звонок или объявление — как в жизни. Прочитайте внимательно и выберите одно действие из трёх. Сразу после ответа появится разбор: почему это сработало бы или подвело бы.</p>
    <p style="color:var(--muted); font-size:14px; margin-bottom:20px;">За верные решения начисляются баллы. Списка «правильных ответов» заранее нет — как и в жизни.</p>
    <button class="btn btn-primary" onclick="startQuiz()">Начать</button>
    <div class="disclaimer">
      <span>ℹ️</span>
      <span>Тренажёр учебный. Ничего не сохраняется и никуда не отправляется. Персональные данные вводить не нужно.</span>
    </div>
  </section>

  <!-- ЭКРАН ВОПРОСА -->
  <section class="card hidden" id="screenQuiz">
    <div class="progress"><i id="progressBar" style="width:0%"></i></div>
    <div class="qmeta"><span id="qCounter"></span><span id="qScore"></span></div>
    <span class="tag" id="qTag"></span>
    <h2 id="qTitle"></h2>
    <div class="msg"><span class="from" id="qFrom"></span><span id="qText"></span></div>
    <div class="opts" id="qOpts"></div>
    <div class="feedback" id="qFeedback"><div class="verdict" id="fbVerdict"></div><div id="fbText"></div></div>
    <div class="actions"><button class="btn btn-primary hidden" id="btnNext" onclick="nextQ()">Дальше</button></div>
  </section>

  <!-- ЭКРАН РЕЗУЛЬТАТА -->
  <section class="card hidden" id="screenResult">
    <div class="score-ring">
      <div class="score-big" id="resScore"></div>
      <div id="resTitle" style="font-size:18px; font-weight:700; margin-bottom:6px;"></div>
      <div id="resNote" style="color:var(--muted); font-size:14px;"></div>
    </div>
    <h2 style="text-align:center;">Памятка</h2>
    <div class="memo">
      <div class="item"><span class="icon">✋</span><span><b>Стоп.</b> Срочность, секретность, «начальство», выгода или угроза — это признаки давления. Сделайте паузу.</span></div>
      <div class="item"><span class="icon">🔍</span><span><b>Проверь.</b> Через другой канал: сами откройте приложение или сайт, сами перезвоните по номеру с карты или с сайта вуза. Коды из СМС не называйте никому.</span></div>
      <div class="item"><span class="icon">📣</span><span><b>Сообщи.</b> Банку, куратору, службе информационной безопасности вуза и чату группы. Ошибиться не стыдно, стыдно промолчать.</span></div>
    </div>
    <div class="center" style="margin-top:22px;">
      <button class="btn btn-primary" onclick="location.reload()">Пройти ещё раз</button>
    </div>
  </section>

  <footer>SafeCampus ВШН · учебный тренажёр по кибербезопасности для студентов</footer>
</div>

<script>
const SCENARIOS = [
  {
    tag:"Звонок", title:"«Служба безопасности банка»",
    from:"Входящий звонок, вечер",
    text:"«Здравствуйте! Ваша карта замечена в подозрительной операции. Говорите с сотрудником службы безопасности банка. Чтобы заблокировать операцию, продиктуйте код из СМС, который сейчас придёт».",
    opts:[
      {t:"Продиктовать код — иначе спишут деньги", ok:false, fb:"Классическая схема. Сотрудники банка НИКОГДА не спрашивают коды из СМС, ПИН и CVV. Прервите разговор и перезвоните в банк сами — по номеру с обратной стороны карты."},
      {t:"Положить трубку и перезвонить в банк по номеру с карты", ok:true, fb:"Верно! Единственно правильный сценарий: прервать разговор и позвонить в банк самостоятельно по официальному номеру. Если звонящий давит и торопит — это ещё один признак мошенничества."},
      {t:"Спросить у звонящего ФИО и должность и продолжить разговор", ok:false, fb:"Имя и должность мошенники легко назовут любые. Проверка «через того же собеседника» ничего не даёт — проверять нужно через ДРУГОЙ канал: звонок в банк по номеру с карты."}
    ]
  },
  {
    tag:"Чат группы", title:"«Куратор» просит срочно оплатить",
    from:"Сообщений от «куратора Ивановой» в чате группы, утром",
    text:"«Всем привет! Срочно переведите 3500 ₽ за доплату за практику на эту карту. Дедлайн — до 15:00, потом руководитель не примет документы. Детали по ссылке: vshn-praktika-pay[.]ru»",
    opts:[
      {t:"Оплатить, куратору виднее, времени мало", ok:false, fb:"Срочность + деньги + ссылка = связка признаков давления. Реальные сборы в вузе не собирают переводами на карту по ссылке из чата."},
      {t:"Написать куратору лично в рабочий мессенджер и спросить про сбор", ok:true, fb:"Верно! Проверка через другой канал — главный навык. Напишите куратору в тот мессенджер, который используется в вузе официально, а не в ответ на сообщение в чате. И предупредите группу."},
      {t:"Попросить отправить «официальный документ» и ждать", ok:false, fb:"Частично верная мысль, но опасная пауза: пока вы «ждёте документ», кто-то из группы уже переведёт деньги. Правильнее сразу проверить через официальный канал и предупредить чат."}
    ]
  },
  {
    tag:"SMS", title:"«Вы отчислены — подтвердите данные»",
    from:"СМС с незнакомого номера",
    text:"«ВНИМАНИЕ! Отчисление из ВШН. Причина: неоплаченное обучение. Подтвердите статус студента в течение 24 часов: stud-vshn[.]verify[.]ru/login. Игнорирование приведёт к потере места».",
    opts:[
      {t:"Срочно перейти по ссылке и войти с паролем вуза", ok:false, fb:"Фишинг. Ссылка имитирует сайт вуза, логин и пароль попадут к злоумышленникам. Никогда не входите в аккаунты по ссылкам из СМС и мессенджеров."},
      {t:"Проигнорировать и ничего не делать", ok:false, fb:"Не переходить по ссылке — правильно, но пассивность плохой ответ: если вас действительно отчисляют, вы узнаете слишком поздно. А рассылка может дойти и до других студентов."},
      {t:"Самостоятельно открыть официальный сайт вуза или личный кабинет и проверить статус; странное СМС — сообщить в ИБ-службу и в чат группы", ok:true, fb:"Отлично! Самостоятельно открыть сайт (не по ссылке из СМС), проверить свой статус и предупредить остальных — это и есть «Проверь» и «Сообщи»."}
    ]
  },
  {
    tag:"Лаборатория", title:"«ИТ-отдел» просит сменить пароль",
    from:"Письмо на студенческую почту",
    text:"«Уважаемый студент! В связи с обновлением систем вуза просим в течение 2 часов сменить пароль через форму: its-support-vshn[.]example[.]com. Не смените — доступ к лабораторным работам будет заблокирован».",
    opts:[
      {t:"Перейти по ссылке и сменить пароль, чтобы не потерять доступ", ok:false, fb:"Ссылка ведёт на подставной сайт. Настоящие рассылки ИТ-отдела не приходят с внешних доменов и не ставят 2-часовой дедлайн с блокировкой за неисполнение."},
      {t:"Ответить на письмо и уточнить, настоящее ли оно", ok:false, fb:"Ответ на фишинговое письмо идёт злоумышленникам — они с радостью «подтвердят» любую легенду. Проверять нужно не через отправителя, а через другой канал."},
      {t:"Проверить адрес отправителя и домен, зайти на сайт вуза самостоятельно, при сомнении — написать в ИБ-службу вуза напрямую", ok:true, fb:"Верно! Сомнительный домен, давление сроком, угроза блокировки — всё это признаки фишинга. Самостоятельный заход на официальный сайт и прямое письмо в ИБ-службу — правильная линия."}
    ]
  },
  {
    tag:"Общежитие", title:"QR-код «для оплаты Wi-Fi»",
    from:"Объявление на двери комнаты в общежитии",
    text:"На двери висит распечатка: «Оплата доступа в интернет — 199 ₽/мес. Отсканируйте QR-код и оплатите сейчас, иначе доступ отключат сегодня в 18:00».",
    opts:[
      {t:"Оплатить по QR — сумма небольшая", ok:false, fb:"Маленькая сумма — часть уловки: на неё реже проверяют. QR-код из случайной распечатки может вести куда угодно, вплоть до платежа мошеннику."},
      {t:"Сорвать объявление, чтобы никто не пострадал", ok:false, fb:"Хорошая мысль уберечь соседей! Но одного действия мало: о подставном объявлении нужно сообщить — коменданту, в ИБ-службу вуза и в чат общежития."},
      {t:"Не платить, сообщить коменданту и ИБ-службе вуза, предупредить чат этажа", ok:true, fb:"Именно так. Настоящие тарифы на интернет в общежитии публикуются на официальных ресурсах вуза. Объявление с дедлайном «сегодня в 18:00» — признак давления. Сообщить — значит уберечь всех."}
    ]
  },
  {
    tag:"Звонок", title:"«Родственник в беде»",
    from:"Звонок с незнакомого номера",
    text:"«Алло, это мама студента Петрова? Ваш сын попал в аварию. Чтобы избежать проблем с полицией, срочно переведите деньги. Не говорите никому, приезжайте сразу».",
    opts:[
      {t:"Перевести деньги — вдруг правда беда", ok:false, fb:"Схема «родственник в беде» рассчитана именно на панику. Никогда не переводите деньги по одному звонку — эмоциональное давление это первый признак мошенничества."},
      {t:"Сбросить и всё", ok:false, fb:"Неплохо, что не перевели. Но оставлять схему без реакции плохо: она заработает на ком-то менее осторожном. Плюс стоит убедиться, что с родными всё в порядке."},
      {t:"Самому дозвониться до родственника по его личному номеру, деньги не переводить, о звонке сообщить в полицию и родным", ok:true, fb:"Верно! Проверка через другой канал (свой личный контакт родственника) опровергает легенду за минуту. А сообщение в полицию и близким — то самое «Сообщи»."}
    ]
  },
  {
    tag:"Практика", title:"«HR» запрашивает данные карты",
    from:"Сообщение в мессенджере от «HR-менеджера» компании",
    text:"«Добрый день! По итогам собеседования готовы вас взять. Для оформления зарплатной карты пришлите номер карты, CVV и код из СМС, который придёт для проверки карты. Начало работы — завтра».",
    opts:[
      {t:"Отправить данные, работа важнее", ok:false, fb:"CVV и коды из СМС не запрашивает ни один работодатель — никогда. С этими данными карту опустошат в течение минуты. Оформление карт проходит только в приложении банка или офисе."},
      {t:"Сказать, что передадите данные лично в офисе при оформлении", ok:false, fb:"Интуиция верная, но осторожнее: договориться «встретиться» с фейковым HR — тоже потеря времени и риск. Работодатель не должен запрашивать CVV и коды ни при каких условиях."},
      {t:"Отказаться передавать CVV и коды, проверить компанию через официальный сайт, сообщить о схеме куратору практики", ok:true, fb:"Отлично! CVV и код из СМС не называют никому и никогда — это правило без исключений. Проверка компании по официальным каналам и сообщение куратору защищают и других студентов."}
    ]
  },
  {
    tag:"Соцсети", title:"«Продайте аккаунт» или «пройдите верификацию»",
    from:"Сообщение в соцсети от «администрации»",
    text:"«Ваш аккаунт нарушает правила. Пройдите верификацию: пришлите код из СМС и данные карты для подтверждения личности, иначе страница будет удалена через 1 час».",
    opts:[
      {t:"Прислать код и данные карты — жалко терять аккаунт", ok:false, fb:"Код из СМС часто нужен не для входа в вашу соцсеть, а для входа в ваш банк или для регистрации аккаунтов под ваши данные. «Администрация» коды не запрашивает никогда."},
      {t:"Проигнорировать сообщение", ok:false, fb:"Не отправлять данные — верно. Но лучше не просто игнорировать: сообщение о «нарушении правил» легко проверить в самом приложении, а о попытке взлома стоит сообщить."},
      {t:"Проверить уведомления внутри официального приложения соцсети, никому не передавать коды, сообщить о попытке взлома в поддержку и друзьям", ok:true, fb:"Абсолютно верно! Все проверки — только внутри официального приложения. Коды никому, а предупреждённые друзья не попадутся на аккаунт, взломанный бы позже."}
    ]
  }
];

let cur = 0, score = 0, answered = false;

function startQuiz(){
  document.getElementById('screenStart').classList.add('hidden');
  document.getElementById('screenQuiz').classList.remove('hidden');
  document.getElementById('mainTitle').innerHTML = 'SafeCampus ВШН: <em>Тренажёр</em>';
  cur = 0; score = 0;
  showQ();
}

function showQ(){
  const s = SCENARIOS[cur];
  document.getElementById('progressBar').style.width = (cur / SCENARIOS.length * 100) + '%';
  document.getElementById('qCounter').textContent = 'Ситуация ' + (cur+1) + ' из ' + SCENARIOS.length;
  document.getElementById('qScore').textContent = 'Баллы: ' + score;
  document.getElementById('qTag').textContent = s.tag;
  document.getElementById('qTitle').textContent = s.title;
  document.getElementById('qFrom').textContent = s.from;
  document.getElementById('qText').textContent = s.text;
  const box = document.getElementById('qOpts');
  box.innerHTML = '';
  document.getElementById('qFeedback').className = 'feedback';
  document.getElementById('btnNext').classList.add('hidden');
  answered = false;
  s.opts.forEach((o, i) => {
    const b = document.createElement('button');
    b.className = 'opt'; b.textContent = o.t;
    b.onclick = () => pick(i);
    box.appendChild(b);
  });
}

function pick(i){
  if(answered) return;
  answered = true;
  const s = SCENARIOS[cur];
  const btns = document.querySelectorAll('#qOpts .opt');
  btns.forEach((b, j) => {
    b.disabled = true;
    if(s.opts[j].ok) b.classList.add('correct');
  });
  const ok = s.opts[i].ok;
  if(ok) score++;
  btns[i].classList.add(ok ? 'correct' : 'wrong');
  const fb = document.getElementById('qFeedback');
  fb.className = 'feedback ' + (ok ? 'ok' : 'err');
  document.getElementById('fbVerdict').textContent = ok ? '✅ Отлично! Балл зачтён.' : '⚠️ Не самый лучший ход — вот что важно понять:';
  document.getElementById('fbText').textContent = s.opts[i].fb;
  document.getElementById('qScore').textContent = 'Баллы: ' + score;
  document.getElementById('btnNext').classList.remove('hidden');
  document.getElementById('btnNext').textContent = (cur === SCENARIOS.length - 1) ? 'К результату' : 'Дальше';
}

function nextQ(){
  cur++;
  if(cur < SCENARIOS.length){ showQ(); }
  else { showResult(); }
}

function showResult(){
  document.getElementById('screenQuiz').classList.add('hidden');
  document.getElementById('screenResult').classList.remove('hidden');
  const n = SCENARIOS.length;
  document.getElementById('resScore').textContent = score + ' / ' + n;
  let t, note;
  if(score === n){ t = 'Вы не поддаётесь давлению'; note = 'Идеально. Такой рефлекс «Стоп — Проверь — Сообщи» стоит и закрепить: расскажите о тренажёре группе.'; }
  else if(score >= n * 0.6){ t = 'Крепкий уровень'; note = 'Основное вы видите. Загляните ещё раз в разборы ситуаций, где потеряли балл, — там самое ценное.'; }
  else { t = 'Есть над чем поработать'; note = 'Ничего страшного: для этого тренажёр и нужен. Перечитайте памятку ниже и пройдите сценарии ещё раз.'; }
  document.getElementById('resTitle').textContent = t;
  document.getElementById('resNote').textContent = note;
  document.getElementById('mainTitle').innerHTML = 'Стоп — Проверь — <em>Сообщи</em>';
}
</script>
</body>
</html>
