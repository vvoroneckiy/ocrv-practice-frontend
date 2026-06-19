<script setup>
import { ref, onMounted } from 'vue'
import DynamicLayout from './components/DynamicLayout.vue'
import ChatPanel from './components/ChatPanel.vue'
import { predictLayoutBatch } from './utils/aiClassifier'
import { fetchNews, fetchLiveNews, checkStatus } from './utils/api'
import layoutDescriptions from './layouts/layoutDescriptions'

const VISIBLE_COUNT = 6

const darkMode = ref(localStorage.getItem('app-theme') === 'dark')
const newsSection = ref(null)

function toggleTheme() {
  darkMode.value = !darkMode.value
  localStorage.setItem('app-theme', darkMode.value ? 'dark' : 'light')
  document.documentElement.classList.toggle('app-dark', darkMode.value)
}

function scrollToNews() {
  if (newsSection.value) {
    newsSection.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

onMounted(() => {
  if (darkMode.value) document.documentElement.classList.add('app-dark')
})

const FALLBACK_NEWS = [
  {
    title: 'Сборная России вышла в полуфинал чемпионата мира по футболу',
    text: 'Сборная России одержала убедительную победу в четвертьфинале чемпионата мира, обыграв команду Бразилии со счётом 3:1. Дубль оформил нападающий Александр Смирнов, забивший на 23-й и 67-й минутах. Третий гол был забит после великолепной комбинации с участием четырёх игроков. Бразильцы ответили лишь голом престижа на 89-й минуте. Главный тренер сборной России отметил самоотдачу команды и тактическую дисциплину. Стадион «Лужники» был заполнен до отказа — 81 000 зрителей стали свидетелями исторического матча.',
    imageUrl: 'https://placehold.co/800x500/2e7d32/81c784?text=World+Cup',
    score: '3:1',
    teams: ['Россия', 'Бразилия'],
    stats: { Владение: '58%', Удары: '14 (7)', Фолы: '12', 'Жёлтые карточки': '3', 'Угловые': '8' },
    chart: { type: 'bar', data: { labels: ['Владение %', 'Удары', 'Фолы', 'ЖК', 'Угловые'], datasets: [{ label: 'Россия', data: [58, 14, 12, 3, 8], backgroundColor: 'rgba(46,125,50,0.7)' }, { label: 'Бразилия', data: [42, 9, 15, 4, 5], backgroundColor: 'rgba(33,150,243,0.7)' }] }, options: { responsive: true, plugins: { legend: { position: 'bottom' } } } },
    date: '2026-06-05'
  },
  {
    title: 'NASA запустила миссию к спутнику Юпитера Европе',
    text: 'Космический аппарат «Europa Clipper» отправился в семилетнее путешествие к спутнику Юпитера, под ледяной корой которого обнаружен океан жидкой воды. Миссия стоимостью $5.2 миллиарда оснащена девятью научными приборами, включая радар для просвечивания ледяного панциря. Ученые надеются обнаружить признаки внеземной жизни в подледном океане, который может содержать вдвое больше воды, чем все океаны Земли вместе взятые. Аппарат достигнет цели в 2033 году и совершит 45 пролётов над поверхностью Европы.',
    videoUrl: 'https://www.w3schools.com/html/mov_bbb.mp4',
    researcher: 'Доктор Александра Петрова',
    institution: 'NASA JPL',
    findings: ['Подледный океан глубиной до 100 км', 'Гейзеры на южном полюсе', 'Наличие органических соединений', 'Толщина льда 15-25 км'],
    date: '2026-06-01'
  },
  {
    title: 'Саммит БРИКС в Казани: принята историческая декларация',
    text: 'Лидеры стран БРИКС подписали декларацию о создании независимой платёжной системы для расчётов в национальных валютах. Участие в саммите подтвердили 15 стран. Новая система BRICS Pay позволит проводить трансграничные платежи без привязки к доллару США. Тестовый запуск запланирован на первый квартал 2027 года. Эксперты называют это событие началом новой эры в международных финансах. К системе уже выразили желание присоединиться ещё 12 стран, включая Турцию, Саудовскую Аравию и Нигерию.',
    imageUrl: 'https://placehold.co/800x450/1a237e/7986cb?text=BRICS',
    quote: 'Мы создаём новую финансовую архитектуру, независимую от геополитического давления и основанную на взаимном уважении',
    source: 'Итоговая декларация',
    parties: ['Россия', 'Китай', 'Индия', 'Бразилия', 'ЮАР'],
    votes: '15 из 15',
    location: 'Казань, Россия',
    date: '2026-05-26'
  },
  {
    title: 'Интервью: нобелевский лауреат о будущем искусственного интеллекта',
    text: 'В эксклюзивном интервью нашему изданию нобелевский лауреат по физике Джеймс Хопфилд рассказал о рисках и возможностях развития искусственного интеллекта. По его мнению, человечество стоит на пороге технологической сингулярности, но успеет создать эффективные механизмы контроля. Учёный призвал правительства стран мира объединить усилия в регулировании ИИ, сравнив текущую ситуацию с ядерной гонкой XX века.',
    imageUrl: 'https://placehold.co/700x450/1a1a2e/e94560?text=Interview',
    quote: 'ИИ — это не просто очередная технология, это новый вид интеллекта, с которым нам предстоит научиться сосуществовать',
    author: 'Джеймс Хопфилд',
    rating: 5,
    date: '2026-05-19'
  },
  {
    title: 'Фотовыставка «Утраченные шедевры» в парижском музее Орсе',
    text: 'В музее Орсе открылась уникальная выставка пяти ранее неизвестных картин Ван Гога, обнаруженных на чердаке особняка в Провансе. Полотна находились в частной коллекции более ста лет и были атрибутированы только после смерти последнего владельца. Выставка включает также работы Гогена, Сезанна и Тулуз-Лотрека из запасников музея. Особый интерес представляет письмо Ван Гога к брату Тео, где он описывает работу над одной из представленных картин.',
    gallery: ['https://placehold.co/800x500/4a148c/ce93d8?text=Van+Gogh+1', 'https://placehold.co/800x500/6a1b9a/e1bee7?text=Van+Gogh+2', 'https://placehold.co/800x500/8e24aa/f3e5f5?text=Van+Gogh+3', 'https://placehold.co/800x500/9c27b0/fce4ec?text=Van+Gogh+4'],
    curator: 'Мари Дюпон',
    tickets: '18€ полный / 10€ льготный',
    location: 'Музей Орсе, Париж',
    duration: 'до 30 августа 2026',
    genre: 'Живопись XIX века',
    date: '2026-05-28'
  },
  {
    title: '7 простых правил здорового сна от ведущих сомнологов мира',
    text: 'Специалисты по медицине сна из Гарвардского университета составили обновлённые рекомендации для борьбы с бессонницей. Новые исследования показывают, что качество сна влияет на иммунитет, когнитивные способности и продолжительность жизни. Особое внимание уделено влиянию синего света от экранов гаджетов на выработку мелатонина.',
    tips: ['Ложитесь и вставайте в одно и то же время', 'Проветривайте спальню 15 минут перед сном', 'Не используйте смартфон за час до сна', 'Откажитесь от кофеина после 16:00', 'Спите в полной темноте', 'Температура в спальне 18-20°C', 'Используйте тяжелое одеяло'],
    chart: { type: 'bar', data: { labels: ['Советы', 'Симптомы', 'Недель до улучшения'], datasets: [{ label: 'Количество', data: [7, 4, 3], backgroundColor: ['#42A5F5', '#FFA726', '#66BB6A'] }] }, options: { responsive: true, plugins: { legend: { display: false } } } },
    date: '2026-05-31'
  },
  {
    title: 'Складной смартфон TechMobile X: первый взгляд и характеристики',
    text: 'Компания TechMobile официально представила свой первый складной смартфон с 10-дюймовым гибким OLED-экраном Samsung Display, складывающийся втрое. Устройство получило бронестекло UTG третьего поколения, выдерживающее до 400 000 циклов складывания. Шарнирный механизм новой конструкции практически незаметен при раскладывании. Предзаказы стартуют 15 июля по цене от $1 999.',
    imageUrl: 'https://placehold.co/700x400/283593/9fa8da?text=TechMobile+X',
    specs: { Экран: '10" OLED 2K', Процессор: 'Snapdragon 9 Gen 3', Память: '16/512 ГБ', Камера: '108+48+12 МП', Батарея: '6000 мАч', ОС: 'Android 17' },
    price: '$1 999',
    rating: 4.7,
    chart: { type: 'bar', data: { labels: ['Geekbench 6', 'AnTuTu 10', '3DMark', 'PCMark'], datasets: [{ label: 'TechMobile X', data: [2420, 1850000, 180, 14], backgroundColor: ['#42A5F5', '#66BB6A', '#FFA726', '#AB47BC'] }] }, options: { responsive: true, plugins: { legend: { display: false } } } },
    date: '2026-05-30'
  },
  {
    title: 'Прямой репортаж: вулкан Этна выбросил столб пепла на 8 километров',
    text: 'Вулкан Этна на Сицилии проснулся после четырёхмесячной спячки — столб пепла поднялся на высоту 8 километров. Аэропорт Катании временно приостановил работу. Жителям окрестных деревень рекомендовано не выходить на улицу без медицинских масок. Потоки лавы движутся в юго-восточном направлении по безлюдной местности. Национальный институт геофизики и вулканологии Италии зафиксировал серию подземных толчков магнитудой до 3.4.',
    videoUrl: 'https://www.w3schools.com/html/mov_bbb.mp4',
    location: 'Сицилия, Италия',
    date: '2026-05-25'
  },
  {
    title: 'Аномальная жара в Европе побила столетние рекорды температуры',
    text: 'Температура в Париже достигла 42°C, побив рекорд 1923 года. Власти Франции ввели «красный» уровень опасности. В городе открыты 200 прохладительных центров. В метро и поездах ограничена скорость движения из-за риска деформации рельсов. Школы переведены на дистанционный режим. Врачи рекомендуют находиться в помещениях с 12:00 до 17:00.',
    imageUrl: 'https://placehold.co/700x400/e65100/ffcc80?text=Heatwave',
    location: 'Париж, Франция',
    temperature: '42°C',
    condition: 'Красный уровень опасности',
    wind: '5 км/ч, южный',
    humidity: '18%',
    forecast: ['Ср 42°C ясно', 'Чт 38°C облачно', 'Пт 35°C гроза', 'Сб 33°C ясно', 'Вс 34°C облачно'],
    chart: { type: 'line', data: { labels: ['Ср', 'Чт', 'Пт', 'Сб', 'Вс'], datasets: [{ label: 'Температура °C', data: [42, 38, 35, 33, 34], borderColor: '#e65100', backgroundColor: 'rgba(230,81,0,0.1)', fill: true, tension: 0.3 }] }, options: { responsive: true, plugins: { legend: { display: false } } } },
    date: '2026-06-03'
  },
  {
    title: 'Колонка редактора: почему я закрыл подписку на десять онлайн-сервисов',
    text: 'Шеф-редактор Дмитрий Васильев делится личным опытом цифрового минимализма. В погоне за удобством мы подписываемся на десятки сервисов, не замечая, как они выкачивают не только деньги, но и внимание. За год я сократил количество активных подписок с 23 до 7, сэкономил 84 000 рублей и вернул ощущение контроля над собственной жизнью.',
    imageUrl: 'https://placehold.co/700x400/37474f/90a4ae?text=Column',
    author: 'Дмитрий Васильев, шеф-редактор',
    rating: 4,
    chart: { type: 'bar', data: { labels: ['Было подписок', 'Стало', 'Экономия тыс. ₽'], datasets: [{ label: 'Цифры', data: [23, 7, 84], backgroundColor: ['#ef5350', '#66bb6a', '#42a5f5'] }] }, options: { responsive: true, plugins: { legend: { display: false } } } },
    date: '2026-05-22'
  },
  {
    title: 'Фестиваль «Алые паруса» в Санкт-Петербурге: фото и видео',
    text: 'Грандиозный праздник выпускников «Алые паруса» собрал на Дворцовой площади и набережных Невы более 1.2 миллиона человек. Кульминацией стало прохождение брига «Россия» под алыми парусами в сопровождении грандиозного пиротехнического шоу, которое длилось 25 минут. Организаторы впервые использовали 300 синхронизированных дронов для создания световых фигур в небе. Концертная программа включала выступления звёзд российской эстрады.',
    imageUrl: 'https://placehold.co/800x450/1a237e/7e57c2?text=Scarlet+Sails',
    gallery: ['https://placehold.co/800x500/283593/9fa8da?text=Sails+Evening', 'https://placehold.co/800x500/3949ab/c5cae9?text=Fireworks', 'https://placehold.co/800x500/4a148c/ce93d8?text=Drone+Show'],
    videoUrl: 'https://www.w3schools.com/html/mov_bbb.mp4',
    quote: 'Алые паруса — это символ надежды и веры в будущее, который объединяет поколения',
    location: 'Санкт-Петербург, Россия',
    date: '2026-05-16'
  },
  {
    title: 'Срочно: землетрясение магнитудой 7,2 у берегов Камчатки',
    text: 'Землетрясение магнитудой 7,2 произошло в Тихом океане в 120 километрах от побережья Камчатки. Эпицентр залегал на глубине 18 километров. Объявлена угроза цунами — волна высотой до 3 метров. Спасательные службы проводят эвакуацию прибрежных посёлков. На Камчатке прекращено авиасообщение. Сейсмологи предупреждают о возможных повторных толчках в ближайшие 48 часов.',
    imageUrl: 'https://placehold.co/700x450/bf360c/ff8a65?text=Earthquake',
    rating: 4,
    author: 'МЧС России',
    location: 'Камчатка, Россия',
    chart: { type: 'bar', data: { labels: ['Магнитуда', 'Глубина км', 'Волна м', 'Толчки'], datasets: [{ label: 'Параметры', data: [7.2, 18, 3, 48], backgroundColor: ['#ef5350', '#ff7043', '#ffa726', '#66bb6a'] }] }, options: { responsive: true, plugins: { legend: { display: false } } } },
    date: '2026-06-02'
  },
  {
    title: 'Спецпроект: Байкал во льдах — уникальные кадры из глубин озера',
    text: 'Команда подводных операторов и учёных Лимнологического института завершила уникальную экспедицию по съёмке подлёдной жизни озера Байкал. В течение трёх недель исследователи работали в экстремальных условиях при температуре -35°C. С помощью глубоководных аппаратов сняты редчайшие кадры нерп под водой, гигантских колоний губок и уникальных рачков-эпишур.',
    imageUrl: 'https://placehold.co/800x450/0d47a1/64b5f6?text=Baikal-Ice',
    videoUrl: 'https://www.w3schools.com/html/mov_bbb.mp4',
    gallery: ['https://placehold.co/800x500/0d47a1/90caf9?text=Baikal+1', 'https://placehold.co/800x500/1565c0/bbdefb?text=Baikal+2', 'https://placehold.co/800x500/1976d2/e3f2fd?text=Baikal+3'],
    quote: 'Байкал — это не просто озеро, это живой организм, который мы только начинаем понимать',
    date: '2026-05-12'
  },
  {
    title: 'Книжные новинки июня: что читать этим летом — подборка редакции',
    text: 'Редакция составила список самых ожидаемых книжных новинок июня. В подборку вошли новый роман Виктора Пелевина «Круть», долгожданное продолжение саги Мартина «Ветра зимы» наконец-то увидевшее свет, и нашумевший нон-фикшн Юваля Харари о будущем человечества. Отдельного внимания заслуживает дебютный роман молодой писательницы из Екатеринбурга, который уже сравнивают с лучшими образцами магического реализма. Все книги доступны в электронном и аудиоформате.',
    chart: { type: 'bar', data: { labels: ['Пелевин', 'Мартин', 'Харари', 'Дебют'], datasets: [{ label: 'Рейтинг ожиданий', data: [9.2, 9.8, 8.5, 7.8], backgroundColor: 'rgba(99,102,241,0.7)' }] }, options: { responsive: true, plugins: { legend: { display: false } } } },
    date: '2026-06-04'
  },
  {
    title: 'Итальянская паста с морепродуктами: рецепт от шеф-повара из Портофино',
    text: 'Шеф-повар ресторана «La Dolce Vita» делится секретом идеальной пасты с морепродуктами в сливочном соусе. Главный секрет — не переварить морепродукты: креветки и мидии обжариваются отдельно на сильном огне по 2-3 минуты. Сливочный соус готовится на основе бульона из панцирей креветок с добавлением белого вина и чеснока. Подавайте с пармезаном и свежей петрушкой.',
    imageUrl: 'https://placehold.co/700x400/bf360c/ffab91?text=Pasta',
    ingredients: ['Паста лингуине 300 г', 'Креветки 200 г', 'Мидии 200 г', 'Сливки 33% 250 мл', 'Чеснок 3 зубчика', 'Белое вино 100 мл', 'Пармезан 50 г'],
    cookTime: '25 минут',
    nutrition: { Калории: '620 ккал', Белки: '35 г', Жиры: '28 г', 'Углеводы': '52 г' },
    date: '2026-05-10'
  }
]

const mode = ref('feed')
const allNews = ref([])
const loading = ref(true)

let cache = null

async function loadNews() {
  loading.value = true
  try {
    const data = await fetchLiveNews()
    allNews.value = Array.isArray(data) && data.length ? data : FALLBACK_NEWS
    cache = allNews.value
  } catch {
    try {
      const data = await fetchNews()
      allNews.value = Array.isArray(data) && data.length ? data : FALLBACK_NEWS
      cache = allNews.value
    } catch {
      if (cache) {
        allNews.value = cache
      } else {
        allNews.value = FALLBACK_NEWS
      }
    }
  } finally {
    loading.value = false
  }
}

const visibleNews = ref([])
const predictedLayouts = ref([])

onMounted(async () => {
  await loadNews()
  if (allNews.value.length) {
    visibleNews.value = allNews.value.slice(0, VISIBLE_COUNT)
    try {
      predictedLayouts.value = await predictLayoutBatch(visibleNews.value, layoutDescriptions)
    } catch {
      predictedLayouts.value = visibleNews.value.map(() => 0)
    }
  }
})

function onCommand(action) {
  if (action === 'showNews') {
    mode.value = 'feed'
  }
}
</script>

<template>
  <div class="app-wrapper">
    <header class="app-header px-4 py-3">
      <div class="flex align-items-center gap-3" style="max-width:1400px;margin:0 auto">
        <div class="flex align-items-center gap-2 cursor-pointer" @click="mode = 'feed'">
          <i class="pi pi-megaphone text-2xl" style="color:var(--p-primary-color)" />
          <span class="text-xl font-bold">CyberHerald</span>
        </div>
        <div class="flex-1"></div>
        <div class="flex align-items-center gap-1">
          <Button
            icon="pi pi-list"
            label="Лента"
            :severity="mode === 'feed' ? 'primary' : 'secondary'"
            :outlined="mode !== 'feed'"
            size="small"
            @click="mode = 'feed'"
          />
          <Button
            icon="pi pi-comments"
            label="AI Чат"
            :severity="mode === 'chat' ? 'primary' : 'secondary'"
            :outlined="mode !== 'chat'"
            size="small"
            @click="mode = 'chat'"
          />
        </div>
        <Button
          :icon="darkMode ? 'pi pi-moon' : 'pi pi-sun'"
          severity="secondary"
          rounded
          text
          v-tooltip.bottom="darkMode ? 'Светлая тема' : 'Тёмная тема'"
          @click="toggleTheme"
        />
      </div>
    </header>

    <main class="app-main">
      <transition name="fade" mode="out-in">
        <div v-if="mode === 'chat'" key="chat" style="max-width:800px;margin:0 auto;height:calc(100vh - 65px);display:flex;flex-direction:column;padding:0">
          <ChatPanel @command="onCommand" />
        </div>

        <div v-else key="feed">
          <div class="hero-section px-4 pt-5 pb-6">
            <div class="text-center" style="max-width:700px;margin:0 auto">
              <div class="hero-icon flex align-items-center justify-content-center border-circle bg-primary mb-3" style="width:72px;height:72px;margin:0 auto">
                <i class="pi pi-megaphone text-white text-3xl" />
              </div>
              <h1 class="text-4xl font-bold m-0 mb-2">Добро пожаловать в <span class="text-primary">CyberHerald</span></h1>
              <p class="text-lg text-color-secondary m-0 mb-4">Ваш AI-ассистент для поиска и анализа новостей. Задавайте вопросы голосом и получайте структурированные ответы с графиками и источниками.</p>
              <div class="flex align-items-center gap-2 justify-content-center">
                <Button icon="pi pi-comments" label="Начать чат" severity="primary" size="large" @click="mode = 'chat'" />
                <Button icon="pi pi-arrow-down" label="Новости дня" severity="secondary" size="large" outlined @click="scrollToNews" />
              </div>
            </div>
          </div>

          <div ref="newsSection" class="px-4" style="margin-top:-2rem">
            <div style="max-width:1400px;margin:0 auto">
              <div v-if="loading" class="flex flex-column align-items-center justify-content-center py-8">
                <ProgressSpinner />
                <p class="text-color-secondary mt-3">Загрузка новостей...</p>
              </div>
              <template v-else>
                <div class="flex align-items-center gap-2 mb-4">
                  <div class="flex-1" style="height:1px;background:var(--surface-border)"></div>
                  <i class="pi pi-star-fill text-primary"></i>
                  <span class="font-semibold text-lg text-color">Главные новости</span>
                  <div class="flex-1" style="height:1px;background:var(--surface-border)"></div>
                </div>
                <div class="grid">
                  <div v-for="(item, i) in visibleNews" :key="i" class="col-12 lg:col-6 xl:col-6">
                    <div class="news-card anim-enter" :style="{ animationDelay: (i * 0.08) + 's' }">
                      <DynamicLayout
                        :news="item"
                        :best-index="predictedLayouts[i] ?? 0"
                      />
                    </div>
                  </div>
                </div>
              </template>
            </div>
          </div>

          <div class="text-center py-5 text-color-secondary text-sm">
            <span>CyberHerald &copy; 2026 &mdash; AI-powered news aggregation</span>
          </div>
        </div>
      </transition>
    </main>
  </div>
</template>

<style>
body {
  margin: 0;
}
.app-wrapper {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
.app-main {
  flex: 1;
}
.hero-section {
  position: relative;
  overflow: hidden;
}
.hero-icon {
  box-shadow: 0 8px 32px rgba(59,130,246,0.3);
}
.news-card {
  animation: cardEnter 0.5s ease backwards;
}
@keyframes cardEnter {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
