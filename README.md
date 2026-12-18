<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Задание 18 ЕГЭ — Тренажёр (133 задания)</title>
<style>
  :root{
    --bg:#0f1226; --panel:#171a33; --panel2:#1f2347; --text:#e8e9f5;
    --muted:#9aa0c4; --accent:#7c6cf0; --accent2:#5b8cff;
    --ok:#2fbf71; --bad:#ff5c6c; --warn:#ffb020; --radius:16px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{
    font-family:"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif;
    background:radial-gradient(1200px 600px at 10% -10%,#2a2a6a 0%,var(--bg) 55%) fixed;
    color:var(--text); min-height:100vh; padding:24px 14px 60px;
  }
  .wrap{max-width:1000px;margin:0 auto}
  header{text-align:center;margin-bottom:26px}
  header h1{
    font-size:clamp(22px,3.4vw,34px);
    background:linear-gradient(90deg,var(--accent),var(--accent2));
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  header p{color:var(--muted);margin-top:8px;font-size:14px}
  .tabs{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-bottom:22px}
  .tab{
    padding:10px 20px;border-radius:999px;border:1px solid #2c3160;
    background:var(--panel);color:var(--muted);cursor:pointer;
    font-size:14px;font-weight:600;transition:.2s;
  }
  .tab:hover{color:#fff;border-color:var(--accent)}
  .tab.active{
    background:linear-gradient(90deg,var(--accent),var(--accent2));
    color:#fff;border-color:transparent;
  }
  .card{
    background:var(--panel);border:1px solid #262a55;border-radius:var(--radius);
    padding:22px;margin-bottom:18px;
  }
  .theory h2{font-size:19px;margin-bottom:12px;color:#c9c9ff}
  .theory h3{font-size:15px;margin:18px 0 8px;color:var(--accent2)}
  .theory ul{margin-left:20px;color:var(--muted);font-size:14px;line-height:1.9}
  .theory li b{color:#fff}
  .chip{
    display:inline-block;background:var(--panel2);border:1px solid #30356a;
    padding:4px 10px;border-radius:8px;margin:3px 4px;font-size:13px;color:#dfe0ff;
  }
  .chip.never{background:#3a1c26;border-color:#6b2b3a;color:#ffb3bf}
  .group-title{
    display:inline-block;font-size:13px;font-weight:700;color:var(--accent);
    margin-top:12px;text-transform:uppercase;letter-spacing:1px;
  }
  .q-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
  .q-counter{font-size:13px;color:var(--muted)}
  .q-text{
    font-size:18px;line-height:2.2;background:var(--panel2);
    padding:20px;border-radius:12px;border:1px solid #2b3060;
  }
  .num{
    display:inline-block;cursor:pointer;padding:2px 7px;margin:0 2px;
    border-radius:8px;font-weight:700;font-size:15px;
    background:#2a2f5e;border:2px solid #3a3f7a;color:#9aa0c4;
    transition:.15s;user-select:none;
  }
  .num:hover{background:#353b7a;color:#fff;border-color:var(--accent2)}
  .num.selected{background:#4a4fc0;border-color:var(--accent2);color:#fff}
  .num.answered{cursor:default}
  .num.ok{background:rgba(47,191,113,.3);border-color:var(--ok);color:#9cf0bd}
  .num.bad{background:rgba(255,92,108,.3);border-color:var(--bad);color:#ffb3bb}
  .num.missed{background:rgba(255,176,32,.3);border-color:var(--warn);color:#ffd591}
  .hint{font-size:13px;color:var(--muted);margin-top:14px}
  .controls{display:flex;gap:12px;flex-wrap:wrap;margin-top:18px}
  .btn{padding:11px 22px;border-radius:12px;border:none;cursor:pointer;
       font-size:14px;font-weight:700;transition:.2s;}
  .btn-primary{background:linear-gradient(90deg,var(--accent),var(--accent2));color:#fff}
  .btn-primary:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(124,108,240,.4)}
  .btn-ghost{background:transparent;border:1px solid #3a3f7a;color:var(--muted)}
  .btn-ghost:hover{color:#fff;border-color:var(--accent)}
  .btn:disabled{opacity:.45;cursor:not-allowed;transform:none}
  .feedback{margin-top:16px;padding:14px 16px;border-radius:12px;
            font-size:14px;line-height:1.7;display:none;}
  .feedback.show{display:block}
  .feedback.correct{background:rgba(47,191,113,.12);border:1px solid rgba(47,191,113,.4);color:#a9f0c7}
  .feedback.wrong{background:rgba(255,92,108,.12);border:1px solid rgba(255,92,108,.4);color:#ffb9c1}
  .feedback .mark{font-weight:700}
  .meme{margin-top:14px;border-radius:14px;overflow:hidden;
        border:1px solid #3a3f7a;background:#12152e;display:none;}
  .meme.show{display:block;animation:pop .35s ease}
  @keyframes pop{from{transform:scale(.95);opacity:0}to{transform:scale(1);opacity:1}}
  .meme img{width:100%;max-height:280px;object-fit:cover;display:block}
  .meme .cap{padding:10px 14px;font-size:14px;font-weight:700;text-align:center;color:#fff;}
  .meme.right .cap{background:linear-gradient(90deg,rgba(47,191,113,.35),rgba(91,140,255,.25))}
  .meme.fail .cap{background:linear-gradient(90deg,rgba(255,92,108,.35),rgba(255,176,32,.25))}
  .progress{height:8px;background:#22264d;border-radius:999px;overflow:hidden;margin-bottom:18px;}
  .progress .fill{height:100%;width:0;border-radius:999px;
    background:linear-gradient(90deg,var(--accent),var(--accent2));transition:.4s;}
  .stats{display:flex;gap:12px;flex-wrap:wrap;margin-top:10px}
  .stat{flex:1;min-width:110px;background:var(--panel2);border:1px solid #2b3060;
        border-radius:12px;padding:14px;text-align:center;}
  .stat .num{font-size:24px;font-weight:800;color:#fff}
  .stat .lbl{font-size:12px;color:var(--muted);margin-top:4px}
  .result-title{font-size:22px;text-align:center;margin-bottom:6px}
  .result-sub{text-align:center;color:var(--muted);font-size:14px;margin-bottom:18px}
  .footer{text-align:center;color:#5c6090;font-size:12px;margin-top:30px}
</style>
</head>
<body>
<div class="wrap">

  <header>
    <h1>Задание 18 ЕГЭ · Русский язык</h1>
    <p>Вводные слова · Обращения · Междометия — 133 задания в формате ФИПИ</p>
  </header>

  <div class="tabs">
    <button class="tab active" data-tab="theory">📚 Теория</button>
    <button class="tab" data-tab="practice">✏️ Практика</button>
    <button class="tab" data-tab="result" style="display:none">🏁 Результат</button>
  </div>

  <section id="theory" class="theory">
    <div class="card">
      <h2>Формат задания 18</h2>
      <p style="color:var(--muted);font-size:14px;line-height:1.8;margin-bottom:10px">
        В предложении стоят <b style="color:#fff">цифры в скобках</b> — это места, где <b style="color:#fff">может</b> стоять запятая.
        Нужно выбрать <b style="color:#fff">только те цифры</b>, где запятая <b style="color:#fff">действительно нужна</b>.
      </p>
      <p style="color:var(--muted);font-size:14px;line-height:1.8">
        <b style="color:#fff">Пример:</b> Стало быть <b style="color:#ffb020">(1)</b> этот немец <b style="color:#ffb020">(2)</b> теперь <b style="color:#ffb020">(3)</b> выезжает.
        Значит <b style="color:#ffb020">(4)</b> на четвёртом этаже остаётся <b style="color:#ffb020">(5)</b> только одна квартира.<br>
        <b style="color:#2fbf71">Ответ: 14</b>.
      </p>
    </div>
    <div class="card">
      <h2>Что нужно помнить о вводных</h2>
      <ul>
        <li>Вводные слова <b>обособляются с обеих сторон</b>.</li>
        <li>Они <b>не являются членами предложения</b>: к ним нельзя задать вопрос.</li>
        <li>Есть слова, которые <b>никогда не бывают вводными</b>.</li>
        <li>Есть слова <b>двойные</b> — смотри контекст.</li>
      </ul>
    </div>
    <div class="card">
      <h2>Классификация вводных слов</h2>
      <div class="group-title">1. Уверенность</div>
      <div><span class="chip">без сомнения</span><span class="chip">безусловно</span><span class="chip">бесспорно</span><span class="chip">в сущности</span><span class="chip">действительно</span><span class="chip">естественно</span><span class="chip">как правило</span><span class="chip">конечно</span><span class="chip">несомненно</span><span class="chip">очевидно</span><span class="chip">подлинно</span><span class="chip">разумеется</span></div>
      <div class="group-title">2. Неуверенность</div>
      <div><span class="chip">вероятно</span><span class="chip">видимо</span><span class="chip">возможно</span><span class="chip">должно быть</span><span class="chip">думаю</span><span class="chip">кажется</span><span class="chip">наверное</span><span class="chip">может быть</span><span class="chip">надеюсь</span><span class="chip">надо полагать</span><span class="chip">по всей вероятности</span><span class="chip">пожалуй</span><span class="chip">по-видимому</span></div>
      <div class="group-title">3. Чувства</div>
      <div><span class="chip">в самом деле</span><span class="chip">к нашему удовольствию</span><span class="chip">к несчастью</span><span class="chip">к сожалению</span><span class="chip">к стыду</span><span class="chip">к счастью</span><span class="chip">к удивлению</span><span class="chip">на беду</span><span class="chip">на радость</span><span class="chip">не ровен час</span><span class="chip">нечего греха таить</span><span class="chip">странное дело</span><span class="chip">чего доброго</span></div>
      <div class="group-title">4. Источник сообщения</div>
      <div><span class="chip">говорят</span><span class="chip">дескать</span><span class="chip">как известно</span><span class="chip">мол</span><span class="chip">по-моему</span><span class="chip">по-твоему</span><span class="chip">помнится</span><span class="chip">по моему мнению</span><span class="chip">по словам кого-либо</span><span class="chip">по слухам</span></div>
      <div class="group-title">5. Последовательность, связь мыслей, итог</div>
      <div><span class="chip">в общем</span><span class="chip">в частности</span><span class="chip">во-первых</span><span class="chip">во-вторых</span><span class="chip">впрочем</span><span class="chip">главное</span><span class="chip">далее</span><span class="chip">значит</span><span class="chip">итак</span><span class="chip">к примеру</span><span class="chip">к слову сказать</span><span class="chip">кроме того</span><span class="chip">кстати</span><span class="chip">между прочим</span><span class="chip">наконец</span><span class="chip">наоборот</span><span class="chip">например</span><span class="chip">напротив</span><span class="chip">прежде всего</span><span class="chip">с одной стороны</span><span class="chip">с другой стороны</span><span class="chip">следовательно</span><span class="chip">стало быть</span><span class="chip">таким образом</span></div>
      <div class="group-title">6. Способ оформления мыслей</div>
      <div><span class="chip">другими словами</span><span class="chip">если можно так выразиться</span><span class="chip">иначе говоря</span><span class="chip">иными словами</span><span class="chip">коротко говоря</span><span class="chip">лучше сказать</span><span class="chip">мягко выражаясь</span><span class="chip">одним словом</span><span class="chip">по совести говоря</span><span class="chip">попросту говоря</span><span class="chip">прямо скажем</span><span class="chip">словом</span><span class="chip">так сказать</span><span class="chip">что называется</span></div>
      <div class="group-title">7. Привлечение внимания</div>
      <div><span class="chip">будьте добры</span><span class="chip">вообразите</span><span class="chip">веришь (ли)</span><span class="chip">видишь (ли)</span><span class="chip">видите (ли)</span><span class="chip">если хотите знать</span><span class="chip">знаешь (ли)</span><span class="chip">заметьте себе</span><span class="chip">знаете (ли)</span><span class="chip">извините</span><span class="chip">поверьте</span><span class="chip">пожалуйста</span><span class="chip">пойми</span><span class="chip">поймите</span><span class="chip">помилуйте</span><span class="chip">понимаете (ли)</span><span class="chip">понимаешь (ли)</span><span class="chip">послушайте</span><span class="chip">представьте себе</span><span class="chip">простите</span><span class="chip">сделайте милость</span><span class="chip">скажите на милость</span><span class="chip">согласитесь</span></div>
      <div class="group-title">8. Степень обычности</div>
      <div><span class="chip">бывало</span><span class="chip">как правило</span><span class="chip">по обыкновению</span><span class="chip">по обычаю</span><span class="chip">случается</span><span class="chip">случалось</span></div>
      <div class="group-title">9. Оценка меры</div>
      <div><span class="chip">без преувеличений</span><span class="chip">самое большее</span><span class="chip">самое меньшее</span></div>
    </div>
    <div class="card">
      <h2>Слова, которые НИКОГДА не вводные</h2>
      <div><span class="chip never">авось</span><span class="chip never">буквально</span><span class="chip never">будто</span><span class="chip never">вдобавок</span><span class="chip never">вдруг</span><span class="chip never">ведь</span><span class="chip never">в конечном счёте</span><span class="chip never">вроде бы</span><span class="chip never">вряд ли</span><span class="chip never">всё-таки</span><span class="chip never">даже</span><span class="chip never">едва ли</span><span class="chip never">исключительно</span><span class="chip never">именно</span><span class="chip never">к тому же</span><span class="chip never">как будто</span><span class="chip never">как бы</span><span class="chip never">как раз</span><span class="chip never">лишь</span><span class="chip never">между тем</span><span class="chip never">непременно</span><span class="chip never">отчасти</span><span class="chip never">по постановлению</span><span class="chip never">по решению</span><span class="chip never">почти</span><span class="chip never">приблизительно</span><span class="chip never">примерно</span><span class="chip never">притом</span><span class="chip never">причём</span><span class="chip never">просто</span><span class="chip never">решительно</span><span class="chip never">словно</span><span class="chip never">тем не менее</span><span class="chip never">якобы</span></div>
    </div>
    <div class="card">
      <h2>Сложные случаи</h2>
      <h3>ОДНАКО</h3>
      <ul><li><b>Вводное</b>, если нельзя заменить на НО: <i>Он, однако, смог нас удивить.</i></li><li><b>Союз</b>, если можно заменить на НО: <i>Мне не хотелось спать, однако я всё равно уснул.</i></li></ul>
      <h3>ДЕЙСТВИТЕЛЬНО</h3>
      <ul><li><b>Вводное</b> в начале: <i>Действительно, все дороги замело.</i></li><li><b>Не вводное</b> в середине: <i>Мастерство этого скрипача действительно впечатляло.</i></li></ul>
      <h3>НАКОНЕЦ</h3>
      <ul><li><b>Вводное</b> в конце перечисления: <i>Во-первых…, во-вторых…, и, наконец, …</i></li><li><b>Не вводное</b> = «в конце концов»: <i>Мы долго поднимались и наконец оказались на площадке.</i></li></ul>
      <h3>ЗНАЧИТ</h3>
      <ul><li><b>Вводное</b> = «следовательно»: <i>Наступила зима, значит, скоро Новый год.</i></li><li><b>Не вводное</b> = «означает»: <i>Опоздать — значит не успеть.</i></li></ul>
      <h3>Простые случаи</h3>
      <ul><li><i>Он может быть полезным.</i> (не вводное) — <i>Дом, может быть, восстановят.</i> (вводное)</li><li><i>Луна кажется бледной.</i> (не вводное) — <i>Кажется, дождь начинается.</i> (вводное)</li><li><i>Эти данные внесены верно?</i> (не вводное) — <i>Мой друг, верно, задержится.</i> (вводное)</li><li><i>Ошибку возможно исправить.</i> (не вводное) — <i>Осёл, возможно, ещё поумнеет.</i> (вводное)</li><li><i>Из окна видно лес.</i> (не вводное) — <i>Лес, видно, расположен севернее.</i> (вводное)</li></ul>
    </div>
    <div class="card">
      <h2>Обращения</h2>
      <ul>
        <li>Выделяются <b>запятыми с обеих сторон</b>: <i>Иван Васильевич, как будем решать проблему?</i></li>
        <li>Выделяются <b>вместе со всеми относящимися словами</b>: <i>Разрешите, дорогой друг, продолжить.</i></li>
        <li>Выражаются существительным в И.п. или субстантивированной частью речи: <i>Розовый свитер, подойди сюда!</i></li>
        <li><b>ТЫ и ВЫ — не обращения</b>. Но могут быть, если нет другого обращения: <i>Эх, вы!</i> — и тогда не выделяются, если входят в состав обращения: <i>Милый друг ты мой…</i></li>
        <li>Обращения могут <b>повторяться</b> и быть <b>однородными</b>: <i>Вы слышите, Аня, Катя и Миша?</i></li>
        <li>При однородных с повторяющимся <b>И</b> перед первым И запятая не ставится: <i>Вернитесь и Аня, и Катя!</i></li>
        <li>Несколько обращений в разных местах — каждое выделяется: <i>Сергей, расскажите, дорогой товарищ, о чём книга!</i></li>
      </ul>
      <p class="hint">Без запятых: <i>господи помилуй, боже упаси, упаси господи, господи прости, слава тебе господи</i>.</p>
    </div>
    <div class="card">
      <h2>Междометия</h2>
      <ul>
        <li>Отделяются <b>запятыми</b>, если без восклицательной интонации: <i>Ох, принесите бренди!</i></li>
        <li>С восклицательной интонацией — <b>восклицательный знак</b>: <i>Тьфу! Испугал…</i></li>
        <li>Различай междометия и частицы: <b>О, НУ, АХ</b> запятыми не отделяются: <i>О нет, ни в коем случае.</i> / <i>Ну как не помочь сестре!</i></li>
        <li>Внутри цельных сочетаний запятая не ставится: <i>ах ты, ах вы, ух ты, эх ты, ай да, ох эти, эк его</i>.</li>
        <li>Перед «как», «какой» со значением «очень» — не отделяется: <i>Это мне ах как приятно!</i></li>
      </ul>
    </div>
  </section>

  <section id="practice" style="display:none">
    <div class="progress"><div class="fill" id="progressFill"></div></div>
    <div class="card">
      <div class="q-head">
        <span class="q-counter" id="qCounter">Задание 1 из 133</span>
        <span class="q-counter" id="scoreCounter">Верно: 0</span>
      </div>
      <div class="q-text" id="qText"></div>
      <p class="hint">👆 Нажимай на <b>цифры</b>, где, по-твоему, должна стоять запятая. Потом «Проверить».</p>
      <div class="controls">
        <button class="btn btn-primary" id="checkBtn">Проверить</button>
        <button class="btn btn-ghost" id="clearBtn">Сбросить</button>
        <button class="btn btn-ghost" id="nextBtn" style="display:none">Следующее →</button>
      </div>
      <div class="feedback" id="feedback"></div>
      <div class="meme" id="memeBox">
        <img id="memeImg" src="" alt="meme">
        <div class="cap" id="memeCap"></div>
      </div>
    </div>
  </section>

  <section id="result" style="display:none">
    <div class="card">
      <div class="result-title" id="resTitle">Результат</div>
      <div class="result-sub" id="resSub"></div>
      <div class="stats">
        <div class="stat"><div class="num" id="resCorrect">0</div><div class="lbl">Верно</div></div>
        <div class="stat"><div class="num" id="resTotal">0</div><div class="lbl">Всего</div></div>
        <div class="stat"><div class="num" id="resPercent">0%</div><div class="lbl">Процент</div></div>
      </div>
      <div class="controls" style="justify-content:center">
        <button class="btn btn-primary" id="restartBtn">Пройти заново</button>
      </div>
    </div>
  </section>

  <div class="footer">Тренажёр по заданию 18 ЕГЭ · 133 задания · Формат ФИПИ</div>
</div>

<script>
/* ===== МЕМЫ ===== */
const RIGHT_MEMES = [
  {src:"right1.jpg", cap:"😎 «Ты просто сияешь! Так держать!»"},
  {src:"right2.jpg", cap:"📜 «Молодец! Ты заслужил золото!»"},
  {src:"right3.jpg", cap:"💎 «Идеально! Это алмазный ответ!»"},
  {src:"right4.jpg", cap:"🧽 «Спанчбоб одобряет! Молодец!»"},
  {src:"right5.jpg", cap:"👍 «Іба чотко! Ты крут!»"},
  {src:"right6.jpg", cap:"☢️ «УСТРАИВАЕТ! Отличная работа!»"},
  {src:"right7.jpg", cap:"🐱 «ОХ ЧЁРТ, КАК ЖЕ ТЫ КРУТ!»"}
];
const FAIL_MEMES = [
  {src:"fail1.jpg", cap:"🎱 «Бильярд? Не расстраивайся, у тебя всё получится!»"},
  {src:"fail2.jpg", cap:"☢️ «УСТРАИВАЕТ! Ошибаться — это часть пути. Ты справишься!»"},
  {src:"fail3.jpg", cap:"🟢 «Шрек верит в тебя! Не сдавайся!»"},
  {src:"fail4.jpg", cap:"🐕 «Ты чо, дура? Шучу! Всё получится, главное — не бросай!»"},
  {src:"fail5.jpg", cap:"🤔 «Очень хуёво, зайка… но не расстраивайся, у тебя всё получится!»"}
];
const OVER_MEME = {
  src:"over.jpg",
  cap:"
