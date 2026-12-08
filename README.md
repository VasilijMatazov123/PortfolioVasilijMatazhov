<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Василий Матяжов — портфолио</title>
  <style>
    :root {
      --bg: #ffffff;
      --text: #111111;
      --muted: #999999;
      --line: #e5e5e5;
      --link: #00739F;
      --content-width: 50%;
      --min-width: 640px;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      font-size: 19px;
      line-height: 1.65;
      color: var(--text);
      background: var(--bg);
    }

    a {
      color: var(--link);
    }

    .site-header,
    .content,
    .contacts {
      width: var(--content-width);
      min-width: var(--min-width);
      margin: 0 auto;
      padding: 0 20px;
    }

    .site-header {
      padding-top: 72px;
    }

    .header-row {
      display: flex;
      align-items: flex-start;
      gap: 32px;
      margin-bottom: 64px;
    }

    .logo {
      font-size: 56px;
      font-weight: 600;
      line-height: 1.0;
      margin-bottom: 20px;
    }

    .header-text {
      flex: 1;
    }

    .intro {
      margin-bottom: 16px;
    }

    .photo {
      width: 200px;
      flex-shrink: 0;
      align-self: flex-start;
      /* верх фото на уровне верха строчных букв логотипа */
      margin-top: 15px;
    }

    .photo img {
      width: 100%;
      display: block;
    }

    .section {
      margin-bottom: 80px;
    }

    h2 {
      font-size: 32px;
      font-weight: 600;
      margin-top: 80px;
      margin-bottom: 20px;
      line-height: 1.4;
    }

    h3 {
      font-size: 21px;
      font-weight: 600;
      margin: 40px 0 10px;
    }

    p {
      margin-bottom: 16px;
    }

    .media-single {
      margin: 10px 0;
    }

    .media-single img {
      width: 100%;
      display: block;
    }

    .caption-gap {
      margin-bottom: 48px;
    }

    .media-pair {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      align-items: start;
      margin: 40px 0;
    }

    .media-with-caption {
      display: grid;
      grid-template-columns: 4fr 1fr;
      gap: 20px;
      align-items: start;
      margin: 40px 0;
    }

    .media-with-caption img {
      width: 100%;
      display: block;
    }

    .media-with-caption .side-caption {
      font-size: 14px;
      line-height: 1.3;
      margin: 0;
    }

    .media-hight-caption {
      display: grid;
      grid-template-columns: 1fr 4fr;
      gap: 20px;
      align-items: start;
      margin: 40px 0;
    }

    .media-hight-caption img {
      width: 100%;
      display: block;
    }

    .media-hight-caption .side-caption {
      font-size: 14px;
      line-height: 1.3;
      margin: 0;
    }

    .media-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
      align-items: start;
      margin: 36px 0;
    }

    .grid-tight {
      margin-top: 8px;
      margin-bottom: 8px;
    }

    .link-gap {
      margin-bottom: 48px;
    }

    /* Элемент сетки на две колонки */
    .span-2 {
      grid-column: span 2;
    }

    /* В сетке статей крупная карточка занимает 2 колонки и 2 ряда:
       справа от неё — 2 картинки сверху и 2 снизу */
    .articles-grid .span-2 {
      grid-row: span 2;
    }

    .media-pair img,
    .media-grid img {
      width: 100%;
      display: block;
    }

    figcaption {
      font-size: 16px;
      line-height: 1.2;
      margin-top: 8px;
    }

    img.zoomable {
      cursor: zoom-in;
    }

    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 1000;
      background: rgba(0, 0, 0, 0.85);
      align-items: center;
      justify-content: center;
      cursor: zoom-out;
      padding: 20px;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox img {
      max-width: 92vw;
      max-height: 92vh;
      width: auto;
      height: auto;
    }

    .certs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-top: 24px;
    }

    .certs__item {
      border: 1px solid var(--line);
      padding: 20px;
    }

    .certs__title {
      font-weight: 600;
      margin-bottom: 8px;
    }

    .certs__note {
      font-size: 15px;
      color: var(--muted);
      margin: 0;
    }

    .review {
      margin: 32px 0;
      font-style: italic;
    }

    .review p {
      margin-bottom: 12px;
    }

    .review cite {
      font-style: normal;
      color: var(--muted);
      font-size: 16px;
    }

    .credits {
      font-size: 15px;
      color: var(--muted);
      margin-top: 32px;
    }

    .articles {
      list-style: none;
    }

    .articles li {
      margin-bottom: 12px;
    }

    .articles a {
      text-decoration: none;
      border-bottom: 1px solid var(--line);
    }

    .articles a:hover {
      color: var(--text);
      border-bottom-color: var(--text);
    }

    .contacts {
      padding-bottom: 96px;
    }

    .copy-btn {
      font: inherit;
      padding: 10px 20px;
      border: 1px solid var(--text);
      border-radius: 8px;
      background: none;
      cursor: pointer;
      margin-top: 8px;
    }

    .copy-btn:hover {
      background: var(--text);
      color: var(--bg);
    }

    .tg-link {
      display: inline-block;
      margin-top: 16px;
    }

    .copy-status {
      margin-top: 12px;
      font-size: 14px;
      color: var(--muted);
    }

    @media (max-width: 900px) {
      .site-header,
      .content,
      .contacts {
        width: 100%;
        min-width: 0;
      }
    }

    @media (max-width: 600px) {
      body { font-size: 17px; }
      .site-header,
      .content,
      .contacts {
        padding: 0 16px;
      }
      .site-header { padding-top: 48px; }
      .header-row {
        flex-direction: column;
        gap: 20px;
      }
      .photo {
        width: 160px;
        margin-top: 0;
      }
      .media-pair,
      .media-grid,
      .media-with-caption,
      .media-hight-caption,
      .certs { grid-template-columns: 1fr; }
      /* на мобильных крупные карточки занимают всю ширину */
      .span-2 {
        grid-column: auto;
        grid-row: auto;
      }
      .media-hight-caption img { order: 1; }
      .media-hight-caption .side-caption { order: 2; }
    }
  </style>
</head>
<body>

  <header class="site-header">
    <div class="header-row">
      <div class="photo">
        <img src="https://sun9-51.userapi.com/s/v1/ig2/EtmyjeND7xbgZ0f4M-woVW9rfIY_-rbbmTrY65FrFAYcj_fhxIbFj40ZrxNhf5ek_k_MeaXWTizctO6bDN5pCFG7.jpg?quality=95&as=32x32,48x48,72x72,108x108,160x160,240x240,360x360,480x480,540x540,640x640,720x720,1080x1080&from=bu&u=JMgiNDSPPMn90nYfQLT4oWKpMSbmp8il-qgBm8lBmKQ&cs=1080x0" alt="Фотография Василия Матяжова">
      </div>
      <div class="header-text">
        <h1 class="logo">Василий Матяжов</h1>
        <p class="intro">
Пишу и редактирую тексты, упаковываю соцсети. Умею составить анализ ЦА и смысловую карту продукта. Знаю, как собрать презентацию в Фигме и сверстать сайт на Тильде или HTML.
        </p>
        <p class="intro">
Оформлен как самозанятый.  <a href="https://bureau.ru/school/editors/24/#rating/1"> Учусь на первой ступени Школы Редакторов</a>.
        </p>
        <p class="intro">
<a href="https://t.me/vasiliymatyazhov"> Написать в телеграм</a>
        </p>
      </div>
    </div>
  </header>

  <main class="content">

    <!-- Проект -->
    <section class="section">
      <h2>Написал 7 статей для онлайн-журнала «Кто студент»</h2>
      <p>
Изучил информацию о героях, подготовил вопросы, созвонился и провел интервью. Затем написал статью в формате «вопрос-ответ».    </p>
      <p>
Для чересчур насыщенных и длинных интервью разделил информацию на смысловые единицы и подготовил две статьи, которые раскрыли героя с разных сторон. Поставил ТЗ дизайнеру на создание иллюстраций. Готовую статью согласовал с главредом и героем.
	</p>

      <div class="media-pair">
        <figure>
          <a href="https://ktostudent.ru/nikolaj-markovich-1/">
            <img src="https://sun9-45.vkuserphoto.ru/s/v1/ig2/n0V9Mw73xA6uXaz2TtTI8aA88GTYD5NEkNUNs4d43T1eixj5v6_3UqVmPJUCJjRC5a7jTL_UIbTho8SdWnVjkaLzUd1EvQ.jpg?quality=95&as=32x47,48x70,72x105,108x158,160x234,240x352,360x528,480x703,540x791,640x938,720x1055,1080x1583,1280x1876,1440x2110,1747x2560&from=bu&u=r2Go6Hk-yHozq2YxUKCSKerUQ8w6Azizp_pMUusJ69Q&cs=1080x0" alt="Интервью с Николаем Марковичем-1">
          </a>
          <figcaption>Взял интервью у Николая Марковича, режиссера, сценариста, создателя мультсериала «Хранители слов»</figcaption>
        </figure>
        <figure>
          <a href="https://ktostudent.ru/ekaterina-stringel-1/">
            <img src="https://sun9-51.vkuserphoto.ru/s/v1/ig2/BHNwoLvLQqoLiuVlvPGLdaW01GhPkI3R2GRV8PdtgrH2tsgOpT_ogXRqFSAH-IkKb9xFposC98kTj4ehGBFruakZjKKIVw.jpg?quality=95&as=32x47,48x70,72x105,108x158,160x234,240x351,360x527,480x703,540x791,640x937,720x1054,1080x1582,1280x1875,1440x2109,1748x2560&from=bu&u=WGlBQSMtcxQuxKf3kXIC8nM0_djHg_OKMbASq55Vy9A&cs=1080x0" alt="Интервью с Екатериной Стрингель-1">
          </a>
          <figcaption>Поговорил с Екатериной Стрингель</figcaption>
        </figure>
      </div>

      <div class="media-with-caption">
        <a href="https://ktostudent.ru/3-ulovki-zakazchikov/">
          <img src="https://sun9-50.vkuserphoto.ru/s/v1/ig2/_-u5nVqSTMIl77qGK1AtxqLWHQeyIPNWn7caTLkOlettMheDAmVeRqX5eekT-nhZe9sgz2NH6WXjNA20zXuaxSHs.jpg?quality=95&as=32x44,48x66,72x98,108x147,160x218,240x328,360x492,480x655,540x737,640x874,720x983,1080x1475,1280x1748,1440x1966,1875x2560&from=bu&u=lHtlrllL-hoWO7WCS11RyVoalRJ5QSd9dPCoUnC5RQA&cs=1080x0" alt="Три уловки заказчиков">
        </a>
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
      </div>

      <div class="media-pair">
        <figure>
          <a href="https://ktostudent.ru/nikolaj-markovich-2/">
            <img src="https://sun9-85.vkuserphoto.ru/s/v1/ig2/1T_b57Iequ_RQ5lVnfoVZ2PydL1bQWAKMsRgs6hMlndoJdMlP77fqEPkQl87ZxUO13o9domaoVh6tjAGqGItleM7.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x91,240x136,360x204,480x272,540x306,640x362,720x408,1080x611,1280x724,1440x815,2560x1449&from=bu&u=0GUWUL8Q1I6sk0mAHLCNufhJQykTw_SwVCe9iJmx6U&cs=2560x0" alt="Интервью с Екатериной Стрингель-2">
          </a>
          <figcaption>Взял интервью у Николая Марковича, режиссера, сценариста, создателя мультсериала «Хранители слов»</figcaption>
        </figure>
        <figure>
          <a href="https://ktostudent.ru/ekaterina-stringel-2/">
            <img src="https://sun9-51.vkuserphoto.ru/s/v1/ig2/2toRL91TjdYCh3dBqLH1uCXDfPTG0youL5-btVH5QWiLqfjiUqpttoyDBywVGmn2JO_XYKcb8dZmrotY5adZahwNQ2EsfQ.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x91,240x136,360x204,480x272,540x306,640x362,720x408,1080x611,1280x724,1440x815,2560x1449&from=bu&u=R1j8c3vsQZCzPEt634sZz9JaM3KmpVBFljiocdjpYjA&cs=2560x0" alt="Интервью с Николаем Марковичем-2">
          </a>
          <figcaption>Поговорил с Екатериной Стрингель</figcaption>
        </figure>
      </div>

      <div class="media-pair">
        <figure>
          <a href="https://ktostudent.ru/olga-sinkileva/">
            <img src="https://sun9-37.vkuserphoto.ru/s/v1/ig2/zpCAV1iEOdV3QCHblkqt-XkA02gPeLK5e51o04ZSc4XvmCVTvE26SScTeMPQbdclZVC1mv4OPpRmoybWDx_cgnFr6ocL-g.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x91,240x136,360x204,480x272,540x306,640x362,720x408,1080x611,1280x724,1440x815,2560x1449&from=bu&u=HBY-qcRK6cfT6AqO7lqITdYcmEJ0ouHBfyV1BQCZYS8&cs=2560x0" alt="Интервью с Ольгой Синкилевой">
          </a>
          <figcaption>Взял интервью у Николая Марковича, режиссера, сценариста, создателя мультсериала «Хранители слов»</figcaption>
        </figure>
        <figure>
          <a href="https://ktostudent.ru/v-pogone-za-ballami/">
            <img src="https://sun9-48.vkuserphoto.ru/s/v1/ig2/ISnCJt9A6XnDRsXW_hBa-hxqSCqviqAB8ooBxwUfYdKbsMcyQw6QTQpRUJkOfIoqnNv-UMievEH3YC1OKZr-gM4QdJFprw.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x91,240x136,360x204,480x272,540x306,640x362,720x408,1080x611,1280x724,1440x815,2560x1449&from=bu&u=LFx2siJ2Z8cK-gAShxceghYZzgzRXyh5ZLV5DLaw2Hw&cs=2560x0" alt="В погоне за баллами">
          </a>
          <figcaption>Поговорил с Екатериной Стрингель</figcaption>
        </figure>
      </div>

      <h2>Сделал презентацию для производителя детских площадок «КСИЛ Калининград»</h2>

      <p>
        Для продвижения проекта создал и веду Telegram-канал
        «Бизнес без англицизмов»
      </p>

      <div class="media-with-caption">
        <img class="zoomable" src="https://sun9-85.vkuserphoto.ru/s/v1/ig2/Wf9mfBseqSBLdtA8cOXpbf-hfqIu8OiK4o9dnps-xR1TuBjG45fOZZjKyuLRhTwQ_2LdW-2Kszq6mPq8ew0TJ39TiuT-nQ.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x135,360x203,480x271,540x305,640x361,720x406,1080x610,1280x722,1440x813,2560x1445&from=bu&u=8asyHPfUuoJjP0KulMy_XnKH8Gf6MtAq1UWX8NRXxgw&cs=2560x0" alt="Презентация 1">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
      </div>

      <div class="media-hight-caption">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
        <img class="zoomable" src="https://sun9-68.vkuserphoto.ru/s/v1/ig2/TAOJuLdnoZivJ97O6hWcvdzn4s5Es1aiHAblvinFUAx-1GuJrL2UN_MqLHu1ogBLojLH0FV9B7vyK66f-AZLO-jct9IZIQ.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x135,360x203,480x271,540x305,640x361,720x406,1080x610,1280x722,1440x813,2560x1445&from=bu&u=p_M7WpW8ABEof2lQ-jQoUULcONQr5XCyZYWAgjQsH9g&cs=2560x0" alt="Презентация 2">
      </div>

      <div class="media-with-caption">
        <img class="zoomable" src="https://sun9-47.vkuserphoto.ru/s/v1/ig2/te2XbYx4FeyW7eFqThz0HGUkqlGViYeR8oLh952AshSoNRXtaHhOwJlAMt6PvOxRFamD4dv8xfqRTu2b8lUbjfS3at6ELw.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x135,360x203,480x271,540x305,640x361,720x406,1080x610,1280x722,1440x813,2560x1445&from=bu&u=L20_Wh_-e_SMWzctzTJYrCBQKl-oNzHdYJ6muCVTkJw&cs=2560x0" alt="Презентация 3">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
      </div>

      <p>
<a href="https://drive.google.com/file/d/1X-3r0MUA3ecVvGH10zx6lRFAm1Upm2C4/view?usp=sharing"> Открыть презентацию</a>
      </p>

      <h2>Написал лид-магнит и кейс на vs.ru для разработчика телеграм-ботов HaveBot</h2>
      <p>
        Прописал контентную воронку для телеграм-бота. Подпичик запускал бот, отвечал на вопросы и после этого получал лид-магнит. Вопросы помогали сегментировать его. Затем в течении трех дней подписчик получал цепочку сообщений, которые прогревали его зарегистрироваться на консультацию с экспертом HaveBot
      </p>

      <figure class="media-single caption-gap">
        <img class="zoomable" src="https://sun9-9.vkuserphoto.ru/s/v1/ig2/KqsVYcA-oz2Szgt6RbCeK-evXHwdN1-ayrrZjeNukygag0GA7r49Ia0fNCKzg32h2m06rpzRPTrTGlver-aQHz80.jpg?quality=95&as=32x8,48x13,72x19,108x29,160x42,240x64,360x95,480x127,540x143,640x170,720x191,1080x286,1280x339,1440x382,2560x679&from=bu&u=cPhm9iBkH0ByfS5LVD9LEHj5cXXctvG7lX2ThBVoH8E&cs=2560x0" alt="Схема телеграм-бота">
        <figcaption>Макет сайта — учебная работа по вёрстке</figcaption>
      </figure>

      <p>
        Написал лид-магнит для контентной воронки. Подготовил ТЗ дизайнеру. Получился PDF-документ который показывал, какие задачаи онлайн-магазина можно автоматизировать с помощью телеграм-бота.
      </p>

      <figure class="media-grid grid-tight">
        <img class="zoomable" src="https://sun9-38.vkuserphoto.ru/s/v1/ig2/xq_buhRqXEdcg-AzGsHd5-qUUWa844JvKjGzdq44B9445OG_tWqabDyqczKockS33cfXYmJpGDK61YVRIUaT5LwY.jpg?quality=95&as=32x45,48x68,72x102,108x153,160x227,240x340,360x510,480x680,540x765,640x907,720x1020,1080x1530,1250x1771&from=bu&u=dON0KGiu0U9lBO05-kzqCAPL0yrMHZs99cyVXOgwQaQ&cs=1080x0" alt="Лид-магнит-1">
        <img class="zoomable" src="https://sun9-81.vkuserphoto.ru/s/v1/ig2/LOkEBbt60mpIGbJ184SHRLuI6-a-hWategXtOLGctBLWCvVR5SzzpvfcOiA-Zb9yMAn13pAFUH-Mib1rI3-r76YkMXBMvQ.jpg?quality=95&as=32x45,48x68,72x102,108x152,160x226,240x339,360x508,480x678,540x762,640x904,720x1017,1080x1525,1250x1765&from=bu&u=1AC404UwqIREFxptvVjybtLKdLAfnVs8IjogMcC9_68&cs=1080x0" alt="Лид-магнит-2">
        <img class="zoomable" src="https://sun9-68.vkuserphoto.ru/s/v1/ig2/WBJmhCgfi7Jttfv7-i45aA1NY__yyDP7jCAy10dfHH_BDRvhlHXFMrLtzICNeLaGjuf8YSzAz_7PcmKMPeJLK6H1.jpg?quality=95&as=32x45,48x68,72x102,108x152,160x226,240x339,360x508,480x678,540x762,640x904,720x1017,1080x1525,1250x1765&from=bu&u=aqEuFvcqGSKFqw7BIQGVZxZepOgpOcZ1ryfVS2h0B4E&cs=1080x0" alt="Лид-магнит-3">
        <img class="zoomable" src="https://sun9-2.vkuserphoto.ru/s/v1/ig2/pU8Zi1XfcHvGqkKcoaDS5cuWR1Y6QJvyaFhl_ThHK7GNJu5u2O9fK4pxfe9z9NczVXSHci6h_NmZun7zINSU1BN5.jpg?quality=95&as=32x45,48x68,72x102,108x153,160x226,240x339,360x509,480x679,540x763,640x905,720x1018,1080x1527,1250x1767&from=bu&u=6py5A_wmDN9CvVZZWSiLZ5_P1H5Ea5My5Zf3dRO1K9I&cs=1080x0" alt="Лид-магнит-4">

        <figcaption>Telegram-канал: посты 1–4</figcaption>
      </figure>

      <p class="link-gap">
<a href="https://drive.google.com/file/d/10arWvXSHJhWFC6cYfrjkatj_hogH5JsV/view?usp=sharing"> Перейти к лид-магниту</a>
      </p>

      <p>
        Для продвижения проекта создал и веду Telegram-канал
        «Бизнес без англицизмов»
      </p>

      <div class="media-pair">
        <figure>
          <a href="https://vc.ru/id5315979/2236658-sotrudniki-uchatsya-zalipaya-v-telefon-kak-zapustili-telegram-bot-dlya-obucheniya-3500-chelovek-v-kompanii-magnit">
            <img src="https://sun9-37.vkuserphoto.ru/s/v1/ig2/k3YUDn_5-VnNLwgV2V4xurJ__SMSXfOW082_JWf9fS9Se59UIVVK8QFbyzq1eO-ABsgAs0nDkSzcjDYXtQWvd3HWtRTeDQ.jpg?quality=95&as=32x50,48x76,72x113,108x170,160x252,240x378,360x566,480x755,540x850,640x1007,720x1133,1080x1699,1280x2014,1440x2266,1627x2560&from=bu&u=wxmSxGjR_-HFqzB-eTMvLOrJOUsVvjSqGPj0mlvhKKo&cs=1080x0" alt="Кейс на vc-1">
          </a>
        </figure>
        <figure>
          <a href="https://vc.ru/id5315979/2236658-sotrudniki-uchatsya-zalipaya-v-telefon-kak-zapustili-telegram-bot-dlya-obucheniya-3500-chelovek-v-kompanii-magnit">
            <img src="https://sun9-40.vkuserphoto.ru/s/v1/ig2/8dkz4Zpblla1eonsaA255Qcx2Dkj76zWbrfw1TxJAIS8wn1nAW8ohmCUE7XeXq3Visf56OyhtI7f026FFnirpVxF.jpg?quality=95&as=32x50,48x76,72x113,108x170,160x252,240x378,360x566,480x755,540x850,640x1007,720x1133,1080x1699,1280x2014,1440x2266,1627x2560&from=bu&u=m6Hhr_lmsVDZMid5trEasUliKkk_qlwd3IQf4ix_LSQ&cs=1080x0" alt="Кейс на vc-2">
          </a>
        </figure>
        <figcaption>Telegram-канал: посты 1–4</figcaption>
      </div>

      <h2>Выпустил 200+ единиц контента для консалтинговой компании theTeam</h2>

      <p>
theTeam занимается развитием команд в HR-сфере. Я сотрудничал с компанией 1,5 года.
      </p>
      <p>
Создал маркетинг-кит, где раскрыл ценности и цели компании
      </p>

      <div class="media-with-caption">
        <img class="zoomable" src="https://sun9-67.vkuserphoto.ru/s/v1/ig2/GqvEPGNeaXKIAZbZkiCpDxkZA7sQbOZgZfDnAq_by1z3FISiogZ4mexVJE-XfI4QOhTrD165_zfY32O4Yw-L5oTET1skGg.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x136,360x203,480x271,540x305,640x362,720x407,1080x610,1280x723,1440x814,2008x1135&from=bu&u=OU2xH7orUAnf9dhnJ8hJSLyw18-dN4iM5dh4UCVHeGc&cs=2008x0" alt="Маркетинг-кит-1">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
      </div>

      <div class="media-hight-caption">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
        <img class="zoomable" src="https://sun9-37.vkuserphoto.ru/s/v1/ig2/jfqkXbRRD1nPEnGrPUqhMerVVK5NFMw-XqSaW80ePwFAKHzinX8ms5MK2GGHabQEM821UkzHdAPKFBr19trCD5CWUVWBrw.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x136,360x203,480x271,540x305,640x362,720x407,1080x610,1280x723,1440x814,2008x1135&from=bu&u=ltd9hkW3feCDxyTvTTQ7v4gFA2xCnSOr6mxwU8GVFWs&cs=2008x0" alt="Маркетинг-кит-2">
      </div>

      <div class="media-with-caption">
        <img class="zoomable" src="https://sun9-46.vkuserphoto.ru/s/v1/ig2/aRUIPFH-gK31Pp4B0wzzzCk6e8rdMMA-ufVk18uX7Y5opHqP3qRCr9Q-kpwvCtdq7LJ2yhQSP0KoJzGoO0Bs3-Qx.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x136,360x203,480x271,540x305,640x362,720x407,1080x610,1280x723,1440x814,2008x1135&from=bu&u=oMpFxReWSU-1_aBEtROS6Zm9pq0Z-Lkq5yAU6Bg_fc8&cs=2008x0" alt="Маркетинг-кит-3">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
      </div>

      <div class="media-hight-caption">
        <p class="side-caption">
Поговорил с тремя студентами Школы Бюро насчет манипуляций, которыми заказчики уменьшают их гонорар. На основе ситуаций из их практики написал статью, как противостоять уловкам в переговорах
        </p>
        <img class="zoomable" src="https://sun9-50.vkuserphoto.ru/s/v1/ig2/jIx6m2DXOje8_mAb5S9KkrtRLwajWuuN3TWbD1mjJQQXS2kGQInO-EGfKDNMlGFhmxqjEikVJGgMCRAooUfOm0Ouq3LfNA.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x136,360x203,480x271,540x305,640x362,720x407,1080x610,1280x723,1440x814,2008x1135&from=bu&u=bhAlI14U9QvT8C37gTAzuJ5WYSicEU__coQGJg2VL0Y&cs=2008x0" alt="Маркетинг-кит-4">
      </div>

      <p>
<a href="https://drive.google.com/file/d/1UKJrWdYlC6ZNCMSpcTTZqce0D9vO6ZHs/view?usp=sharing"> Открыть маркетинг-кит theTeam</a>
      </p>

      <figure class="media-grid">

        <a class="span-2" href="https://drive.google.com/file/d/1752xhZVooAagr6PpzUdHnnNPd_Enf1o_/view?usp=sharing">
            <img src="https://sun9-4.vkuserphoto.ru/s/v1/ig2/FIYJta5Bhnq9TPx6lVugROL9P_ei-EuULNF1ss-cLp40ew41-hiCNYrG-ssU5dVGU9T6C40LgbzcWjtN3SlvQvB-DjaM4g.jpg?quality=95&as=32x9,48x14,72x20,108x31,160x45,240x68,360x102,480x136,540x153,640x181,720x204,1080x305,1280x362,1440x407,2560x724&from=bu&u=87IIGw7Mxy7LeT6s3kRj_Z0O_XsukfFY8T8tU9V-p-8&cs=2560x0" alt="Презентация theTeam-1">
          </a>
        <a href="https://drive.google.com/file/d/1EKw__sFKu2GwUqu1F-MYZeAoUSIwE19m/view?usp=sharing">
            <img src="https://sun9-8.vkuserphoto.ru/s/v1/ig2/JOeuL3oAR6F9DGj2O5b8rbgaGIFOizKRWq5878K1530dMEr4vH4VMgMyPuXbfzHcdSDV9fx_6FulU14JjD2p_rW2PljXPg.jpg?quality=95&as=32x18,48x27,72x40,108x61,160x90,240x135,360x202,480x270,540x304,640x360,720x405,1080x607,1280x720,1440x810,1599x899&from=bu&u=pj_-ynmfKdSqNLT9n98VLvstSlStrLCXEdnYJumUymw&cs=1599x0" alt="Презентация theTeam-2">
          </a>
        <a href="https://drive.google.com/file/d/1Ly9jUY8TTCD8bf3gzn_jUjayDcdiL1nV/view?usp=sharing">
            <img src="https://sun9-37.vkuserphoto.ru/s/v1/ig2/eXjS4dozRfxHCtKmLDUnhFYz7Np1QaA6BSa0yZBv7dFoSnxI2Fd-jrFfm5dxAqkf82406fsP3YXgc25Vs4mzCeXu.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x135,360x203,480x270,540x304,640x360,720x405,1080x608,1280x721,1440x811,1600x901&from=bu&u=d5FNUBGBqO-7WYVgohUBEeNgc5f-Hn1Ra4Ck2GwB9Hs&cs=1600x0" alt="Презентация theTeam-3">
          </a>
        <a href="https://drive.google.com/file/d/1LYXApCDPKILAvIU-nZM2aq3dGt-gt2D_/view?usp=sharing">
            <img src="https://sun9-61.vkuserphoto.ru/s/v1/ig2/EZeJ_FHIn0U2KcTqko8G-OMxLGKXhDZiTMCvafKRC77U6Pmwima8rTzSDrcvWE44hX1qtfm3KXACtoAo5aqhptmA.jpg?quality=95&as=32x18,48x27,72x40,108x61,160x90,240x135,360x202,480x269,540x303,640x359,720x404,1080x606,1280x718,1440x808,1602x899&from=bu&u=ynlY1Dhqx10aofCuyc_Acd58LMg6AxBh4u8JvVwxr9Q&cs=1602x0" alt="Презентация theTeam-4">
          </a>

        <a href="https://drive.google.com/file/d/1J4CHmPWR7n4c7pX6icxWu1M_82YaW4BT/view?usp=sharing">
            <img src="https://sun9-7.vkuserphoto.ru/s/v1/ig2/lnCO1veExcUlNksFhJO-T5KNFI6tHyw9YNGNBZnPboMnq_pztp3IrnlW0q8v1ALZYgSqxxIsEaUctQeMwXvBibo1.jpg?quality=95&as=32x18,48x27,72x40,108x61,160x90,240x135,360x202,480x270,540x304,640x360,720x405,1080x607,1280x720,1440x810,1599x899&from=bu&u=H5huxIdaTd9H0v6XnBTOjXwizACbMnoiyLJe2DfrPuU&cs=1599x0" alt="Презентация theTeam-5">
          </a>
        <a href="https://drive.google.com/file/d/1dpbQB-98V1L7QE5vMBSzd7X0mU0Yhmu-/view?usp=sharing">
            <img src="https://sun9-15.vkuserphoto.ru/s/v1/ig2/Y-zjUALG6jmVW5D6-bk0yYS1JlvjfWjbayYjE5zcnPURzQ8M8S3R7MCGePpSmvWmpBwYql3Rkd9XurA2i_9tNK7n.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x90,240x135,360x203,480x270,540x304,640x360,720x405,1080x608,1280x720,1440x810,1601x901&from=bu&u=8luzM5d83J7Ixmyb0zIsDumpwbRsjFuvN95jkfaeOAw&cs=1601x0" alt="Презентация theTeam-6">
          </a>
        <a href="https://drive.google.com/file/d/1ojw5a6bh6xBBt1ReD-qVuiMKCcRtX9zH/view?usp=sharing">
            <img src="https://sun9-38.vkuserphoto.ru/s/v1/ig2/jZgrejBLHCCEISL9_8Uug3PKDfrbVV-EoX_l5pvwnAW1lt_rPocmp7qPKqp50XFjC_CQmisiq9u1MvgOTKvzTW8KTO3KAQ.jpg?quality=95&as=32x18,48x27,72x41,108x61,160x91,240x136,360x204,480x272,540x306,640x362,720x407,1080x611,1280x724,1440x815,1589x899&from=bu&u=Gq5qi2UckPZ2-aVwlmYeBE-Botj75h7ml8ildhUuprk&cs=1589x0" alt="Презентация theTeam-7">
          </a>

        <figcaption>Telegram-канал: посты 1–4</figcaption>
      </figure>

      <p>
Написал 25 статей в блог компании.
      </p>
      <div class="media-pair">
        <figure>
          <a href="https://theteam.expert/blog/nam-nikto-ne-skazal-poetomu-my-ne-sdelali-chto-stoit-za-passivnostyu-komandy-i-kak-hr-funkczii-eto-izmenit/">
            <img src="https://sun9-72.vkuserphoto.ru/s/v1/ig2/h4Wnwy8XFO2C04Mkdzc6MSrTk-ymXMNqpMHKtxlHbGH84s7NtYP5LlVMNBPaU2bfNhghpChfKIJlNw_wAku02n8o.jpg?quality=95&as=32x69,48x104,72x156,108x234,160x347,240x520,360x780,480x1040,540x1170,640x1386,720x1559,1080x2339,1182x2560&from=bu&u=WenEWZQSbw-WdtC9G2DpD0N3bVATyNkgdkUzkbHyl_g&cs=640x0" alt="Статья theTeam-1">
          </a>
          <figcaption>Взял интервью у Николая Марковича, режиссера, сценариста, создателя мультсериала «Хранители слов»</figcaption>
        </figure>
        <figure>
          <a href="https://theteam.expert/blog/konflikt-mezhdu-funkcziyami-chto-delat-hrd-esli-komandy-vmesto-sovmestnoj-raboty-rugayutsya-i-sporyat/">
            <img src="https://sun9-37.vkuserphoto.ru/s/v1/ig2/Y4EDXJSsvNRQJb8-Gdsyrr2lqagxPN9YWau7ILcqWDV7qKuzt0g-Q1_E7UcsSzJ-fJmULrINAypjCuUVUDgxKupk.jpg?quality=95&as=32x69,48x104,72x156,108x234,160x347,240x520,360x780,480x1040,540x1170,640x1386,720x1559,1080x2339,1182x2560&from=bu&u=AlBeYKhsUShDvd5if757MpYV5CG_Q_Bm-4VO53MMjPs&cs=640x0" alt="Статья theTeam-2">
          </a>
          <figcaption>Поговорил с Екатериной Стрингель</figcaption>
        </figure>
      </div>

      <figure class="media-grid articles-grid">
        <a href="https://theteam.expert/blog/pojmi-menya-esli-smozhesh-ili-chto-delat-hr-kogda-lider-i-komanda-ne-ponimayut-drug-druga/">
            <img src="https://sun9-85.vkuserphoto.ru/s/v1/ig2/gG1wGWoEIC8Kab-H1b-Ih_Ob5UYuIv-NxmRkeq-zt_ZTfCKKz0Gsw54xL1WvhiA398hqhMncuYRmd4FSvNFNd2VlSdWb7g.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1070x802&from=bu&u=HzbZ4b6EhCGLCRweuW_ONZeBbgdory6Bp7UarnGMCac&cs=1070x0" alt="Статья theTeam-3">
          </a>
        <a href="https://theteam.expert/blog/fasilitaczii-mnogo-a-dejstvij-nol-kejs-kak-sdvinuli-s-mertvoj-tochki-proekty-razrabotannye-na-strategicheskoj-sessii/">
            <img src="https://sun9-64.vkuserphoto.ru/s/v1/ig2/qIRE40Gn2DfgzyOq7rIZ1nNTO9lmlu212iEEGwBrt6rb06dapdmz4sAm_iaawrqcXJrXKlynfMUwikq8_kwdlwCd.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=Vqeam6aA72wmu_SCmHs0jEWMGoDNkQwnyeoRwZ0VOyo&cs=1024x0" alt="Статья theTeam-4">
          </a>
        <a href="https://theteam.expert/blog/kejs-kompanii-astrazeneka-zamenili-shablonnoe-obuchenie-na-upravlyaemoe-razvitie-i-sokratili-srok-adaptaczii-sotrudnikov-v-2-raza/">
            <img src="https://sun9-37.vkuserphoto.ru/s/v1/ig2/1k6Dnbg57eJg2eXW-oVyDQ-YbEU6NJ7dde__fECxCGW2mITrnOAWFLhR7rUIJ0PSPBNX50THRlnFDbmdItYZvpbd.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=tmbRnZpo1p4ujv579ZOMBxdhP7R9L4EB1SnYu0a8GUU&cs=1024x0" alt="Статья theTeam-5">
          </a>
        <a href="https://theteam.expert/blog/gde-vzyat-sily-esli-vnutrennyaya-batarejka-na-nule-povyshaem-produktivnost-komandy-v-usloviyah-stressa/">
            <img src="https://sun9-81.vkuserphoto.ru/s/v1/ig2/gER7_9rKHgA9YnPmOekMxIciAk9GZn0ai4DAaRM-xtHuYoY41gWaLlqKd1XUPyV2RlmosUIJChNdqvwwEVov3UAhoT2Bgg.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=v4NlikwVK-tPp_Dnu5sr2hly9K3pTY-4z6ghO0HCzpM&cs=1024x0" alt="Статья theTeam-6">
          </a>

        <!-- Крупная карточка: 2 колонки и 2 ряда; справа от неё 2x2 картинки -->
        <a class="span-2" href="https://theteam.expert/blog/kak-sformirovat-i-kakimi-czennostyami-obedinit-komandu-kusta-razbor-antikejsa/">
            <img src="https://sun9-56.vkuserphoto.ru/s/v1/ig2/IDilJFtxPr4W7l-xrFVc8NVjepqx3zk_JCBFx-kdakRmRu-0RL5VR3Ipc5sGqTyU9e7F_HYWqzuxRUWJpQF5VEel0XTvxQ.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=X64IXT6uyNz6avtJFnvh7uy4M7lW6Ze2-ab67sX9EVw&cs=1024x0" alt="Статья theTeam-7">
          </a>
        <a href="https://theteam.expert/blog/biznes-menya-ne-slyshit-kak-hrd-hrbp-i-td-prodat-rukovoditelyu-idei-po-razvitiyu-komandy-i-stat-nezamenimym-partnerom-dlya-biznesa/">
            <img src="https://sun9-87.vkuserphoto.ru/s/v1/ig2/uXNuTu2pAdaulyaEeXRotfVjs3Y4EoEraw6qikezaJDqd5kG0bvnkYimC0tRLk47inwXdC96anon38zygayaNtzEAquVAw.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=6MqjvdZ1YUzjfRSIUp6SSw4kN0-D4VUWdEOd0T1NY10&cs=1024x0" alt="Статья theTeam-8">
          </a>
        <a href="https://theteam.expert/blog/vizhu-czel-ne-vizhu-prepyatstvij-kak-motivirovat-komandu-stremitsya-k-obshhej-czeli-s-maksimalnoj-vovlechennostyu/">
            <img src="https://sun9-55.vkuserphoto.ru/s/v1/ig2/kOFhZF05OPOOwC4nuNVAN_EluIrlCFZkutWFKUB9SEdRt7vi_fqG879CvDXHricSSBSyqzHBL7CNEF9jC048RXO6.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=wt_SyqzxgBjRgURSyQIfJXdzR9D5J-NtPXa_K1hDA8M&cs=1024x0" alt="Статья theTeam-9">
          </a>
        <a href="https://theteam.expert/blog/snizhaem-tekuchest-i-ukreplyaem-hr-brend-kak-hrd-hrbp-i-td-reshit-kadrovyj-vopros-cherez-karernye-treki/">
            <img src="https://sun9-2.vkuserphoto.ru/s/v1/ig2/9dr7Ol6HGgJ1ANosjYoFU76UJwKY8HSGLqQbUepM-cSL5BSgHsZf53vM_ZwPzlMBv9yzQ1Zoo3rVz15mWm9InuJL.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=ygggVcUvFmF5_Lvl1OzpinrGJQclFj1WHQ83q7EdClA&cs=1024x0" alt="Статья theTeam-14">
          </a>
        <a href="https://theteam.expert/blog/kejs-lider-ne-rukovodit-a-povelevaet-kak-hrbp-pomog-najti-obshhij-yazyk-komande-i-avtoritarnomu-rukovoditelyu/">
            <img src="https://sun9-56.vkuserphoto.ru/s/v1/ig2/AqMlFwRqyPBkC4YRQjraxq1TpI1GSjf_63C1Aude_CQTZcr608T1D0_X-hPU-LG9YjRk_NyBhffa7Yn9ItP7xyLj.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1070x802&from=bu&u=F96vDBa4-aJap9n8S_f3mLnM_YM9i6508haI9zVcKW8&cs=1070x0" alt="Статья theTeam-15">
          </a>

        <a href="https://theteam.expert/blog/motivirovali-2300-sotrudnikov-dostich-ambiczioznuyu-czel-kak-organizovali-slazhennuyu-rabotu-i-razrabotali-obshhie-kpi/">
            <img src="https://sun9-49.vkuserphoto.ru/s/v1/ig2/jMzNPLuuCDwtOZlPLCKsnnDMoBZqJIO1noExytzAJvGR3_ey_2uy1c-9FhYTgvKZqUyN-05wv9VZgHd-aSlyjXkNNtQZFQ.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=GfFqXpKt9NnqKjAZc_pFgMONEqNpi64LlFr25Uz2_BM&cs=1024x0" alt="Статья theTeam-10">
          </a>
        <a href="https://theteam.expert/blog/sokratili-period-obucheniya-novichka-v-2-raza-bez-poteri-kachestva-delimsya-kejsom-kak-vnedrit-professionalnoe-nastavnichestvo/">
            <img src="https://sun9-81.vkuserphoto.ru/s/v1/ig2/Y2oWIdLhKp66373AQkbxX_3xfNUlf0uCr70om7ZniarLn6MHat0AbyLewL16JkxbR-ggwr39yVP-E12ebdD3ZF20BrcS3w.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=QO-EtQFMBAtEoEIThL2HgluqbefLmmtMoouO3wfJr8s&cs=1024x0" alt="Статья theTeam-11">
          </a>
        <a href="https://theteam.expert/blog/bez-zatrat-na-obuchenie-uvelichili-rezultaty-top-komandy-zadejstvovav-ee-sobstvennye-znaniya-i-navyki/">
            <img src="https://sun9-39.vkuserphoto.ru/s/v1/ig2/wgUkae0M4UO9BGyyUa6L2t1Da49erDWr2KeJPu4MvZCC2Iq6QwtgXkuihlRtjWcizpk1DNw2s8Q2jOKwqEH5n4TH11WOkw.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=k4JcPuULRIYL01rO728D8GUVr5twMOep6uvnasWX2nc&cs=1024x0" alt="Статья theTeam-12">
          </a>
        <a href="https://theteam.expert/blog/czennosti-i-kpi-kak-soedinit-chtoby-motivirovat-komandu-rabotat-s-maksimalnoj-effektivnostyu/">
            <img src="https://sun9-16.vkuserphoto.ru/s/v1/ig2/N8XzpXqbWXBEu0IF3eUxVI4GUcB02klG-XO2m-MkWSF_7mP0Rnrj0LUVMm1ulaRDPvfXuTyQj4MPm3DkDjK9S7SPWADYWw.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1024x768&from=bu&u=U6c1OJrH_kmyfl1vaDjDG1mJYiU3FA9GOlkxWGTQ1Pg&cs=1024x0" alt="Статья theTeam-13">
          </a>

        <figcaption>Telegram-канал: посты 1–4</figcaption>
      </figure>


      <h2>Написал 50+ постов для канала репетитора английского языка</h2>

      <figure class="media-grid">
        <img class="zoomable" src="https://sun9-50.vkuserphoto.ru/s/v1/ig2/SWl9pycTNvOIBqfauUfj-MQrHl3oyYz-yIi-r1i9DoDWJ3OgmP_uqpdQICrNo6w7iM3nlBQfoC-HSFNhLa1N1sXD.jpg?quality=95&as=32x75,48x112,72x168,108x252,160x373,240x560,360x840,437x1020&from=bu&u=BXZuW_oxXLqW9pRMIyl-9GYGA-55fHrf9QMg6mqVDfo&cs=437x0" alt="Telegram-канал: пост 1">
        <img class="zoomable" src="https://sun9-49.vkuserphoto.ru/s/v1/ig2/Oe3Jbzd5Ea7sZrzxZOOHE2qju7JpCU1LThTB3e6SR2wm08bkidxXAkGrT8VuOo7qLT0TQoS-hQI7IbKvbdFjZdp5ZfG8tw.jpg?quality=95&as=32x67,48x101,72x151,108x227,160x336,240x505,360x757,438x921&from=bu&u=etZOYXQUawZnmvDiLaxZDofxuLyUnCfL2QjvCq6Bilg&cs=438x0" alt="Telegram-канал: пост 2">
        <img class="zoomable" src="https://sun9-9.vkuserphoto.ru/s/v1/ig2/aCLQRfNmO6TWbfSbW7BUP56LhLrfJSr2gQKmg3mpQVzsIQv8xnB4-_apYfxaTDbGArgYdIy2pZO2Q-RnMTwepC_qcvGh2Q.jpg?quality=95&as=32x59,48x88,72x132,108x198,160x293,240x440,360x660,438x803&from=bu&u=nOBh7ifAR7IwMUsU0gcPk5O2Gl4j9SRkaUmExCjM8Fw&cs=438x0" alt="Telegram-канал: пост 3">
        <img class="zoomable" src="https://sun9-52.vkuserphoto.ru/s/v1/ig2/rq57nIWThsejjL0zy1rocBaQK7b-KLcPAvZbIWAiCpi9nppbIDwZvn0TnXSI2HU0GJp1pFqkJW_W3PmTBWc1P9ovzioe7A.jpg?quality=95&as=32x57,48x86,72x129,108x193,160x286,240x429,360x644,437x782&from=bu&u=QOpCOGuqkRB-HiOe9HZLevyjjvecWqxW4OZboOBLBes&cs=437x0" alt="Telegram-канал: пост 4">

        <figcaption>Telegram-канал: посты 1–4</figcaption>
      </figure>





    <!-- Контакты -->
    <footer class="contacts">
      <h2>Контакты</h2>
      <p>Если вам нужна помощь с контентом, напишите мне на почту или в телеграм:</p>
      <button class="copy-btn" data-email="vasilijmatazov@gmail.com">
        vasilijmatazov@gmail.com
      </button>
      <br>
      <a class="tg-link" href="https://t.me/vasiliymatyazhov" target="_blank" rel="noopener">Телеграм</a>
 <br>
      <a class="tg-link" href="https://t.me/matazhov" target="_blank" rel="noopener">Мой канал «Тексты и пеленки | Блог папы-копирайтера»</a>

      <p class="copy-status" hidden>Адрес почты скопирован</p>
    </footer>

  </main>

  <!-- Полноэкранный просмотр увеличенных картинок -->
  <div class="lightbox" id="lightbox">
    <img src="" alt="">
  </div>

  <script>
    const btn = document.querySelector('.copy-btn');
    const status = document.querySelector('.copy-status');
    btn.addEventListener('click', async () => {
      try {
        await navigator.clipboard.writeText(btn.dataset.email);
      } catch {
        // фолбэк для открытия файла двойным кликом
        const ta = document.createElement('textarea');
        ta.value = btn.dataset.email;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        ta.remove();
      }
      status.hidden = false;
      setTimeout(() => status.hidden = true, 2000);
    });

    // Лайтбокс: увеличение картинок по клику
    const lightbox = document.getElementById('lightbox');
    const lightboxImg = lightbox.querySelector('img');

    document.querySelectorAll('img.zoomable').forEach(img => {
      img.addEventListener('click', () => {
        lightboxImg.src = img.src;
        lightboxImg.alt = img.alt;
        lightbox.classList.add('open');
      });
    });

    lightbox.addEventListener('click', () => {
      lightbox.classList.remove('open');
    });

    document.addEventListener('keydown', e => {
      if (e.key === 'Escape') lightbox.classList.remove('open');
    });
  </script>
</body>
</html>
