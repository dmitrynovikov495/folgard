# ФОЛЬГАРД — список растровых картинок и запросы для генератора

Векторная графика (логотип, радар, иконки, рамка, печать, эскизы наград) уже сделана в SVG и лежит в папке `svg/`. Здесь только то, что должно быть фотореалистичным или с металлической детализацией.

**Как пользоваться.** У каждой картинки есть запрос на английском для Midjourney (он лучше понимает английский) и на русском для Kandinsky и Шедеврума. Размер в пикселях — это итоговый файл. Генератор выдаёт картинку в своих пропорциях, её нужно уменьшить или обрезать до нужного размера.

**Прозрачный фон.** Midjourney прозрачный фон не делает. Поэтому там, где нужна прозрачность, в запросе указан сплошной чёрный фон: его потом убирают любым инструментом удаления фона. Умеют ли Kandinsky и Шедеврум делать прозрачность сами, отсюда не определяется.

**Общие правила для всех лиц:** только несуществующие люди без сходства с реальными; никаких национальных и религиозных признаков, униформы, знаков различия и логотипов; без крови и оружия.

---

## Заставка и фоны

### R-01. Фон заставки — ночная сцена
- Где: заставка, кадры 1–4 (поверх анимируются луч, метки и купол).
- Размер: 1080×2340, формат WebP (исходник PNG).

Midjourney:
```
cinematic night street scene, no drones, no military objects, in a generic post-soviet residential district, two lattice cellular towers with antenna panels on rooftops glowing faintly, a small satellite visible in the starry sky, a crowd of ordinary people seen from behind and in profile under sodium street lights, two people in the crowd have barely noticeable vertical slit pupils reflecting light, realistic photo, muted teal and dark olive palette, light haze, calm not horror, no text, no logos, no flags, no religious symbols --ar 9:19 --style raw
```
Kandinsky / Шедеврум:
```
кинематографичная ночная улица без дронов и военной техники, в обычном спальном районе, на крышах две решётчатые вышки сотовой связи с антеннами, в звёздном небе маленький спутник, толпа обычных людей под оранжевыми фонарями, у двоих в толпе едва заметные вертикальные зрачки, бликующие в свете, реалистичная фотография, приглушённые сине-зелёные и тёмно-оливковые тона, лёгкая дымка, спокойно, без ужасов, без надписей, без логотипов, без флагов, без религиозных символов
```

### R-02. Текстура фона приложения
- Где: подложка всех экранов, под цветом «Ночь» с прозрачностью 8–12%.
- Размер: 1024×1024, бесшовная, WebP.

Midjourney:
```
seamless tileable texture of dark graphite painted metal panel, fine brushed grain, very subtle scratches and worn edges, almost black with a slight green tint, even lighting, no text, no logos --ar 1:1 --tile --style raw
```
Kandinsky / Шедеврум:
```
бесшовная текстура тёмного графитового крашеного металла, мелкая шлифовка, очень слабые царапины и потёртости, почти чёрная с лёгким зелёным оттенком, ровный свет, без надписей
```

### R-03. Защитная бумага сертификата
- Где: фон QR-сертификата в приложении и картинки для истории ВК (с прозрачностью 15–25%).
- Размер: 1080×1920, WebP.

Midjourney:
```
dark security paper background with fine guilloche line pattern, intricate concentric engraved rosettes, deep green and black, very low contrast, like a banknote or official certificate background, no text, no numbers, no emblems, no portraits --ar 9:16 --style raw
```
Kandinsky / Шедеврум:
```
тёмная защитная бумага с тонким гильоширным узором, сложные концентрические гравированные розетки, глубокий зелёный и чёрный, очень низкий контраст, как фон официального документа, без надписей, без цифр, без гербов и эмблем, без портретов
```

---

## Рептилоиды и «почти люди»

### R-04. Рептилоид, мужчина — портрет
- Где: карточка объекта на радаре (по нажатию на метку) и будущая серия «В розыске».
- Размер: 1024×1280, WebP.

Midjourney:
```
realistic close-up portrait of a non-existent middle-aged man in a plain grey coat at night, completely ordinary appearance, the only oddity is narrow vertical slit pupils in amber-green eyes, unblinking calm stare into the camera, skin is normal human skin with no scales, cold street light, documentary photo style, shallow depth of field, slightly unsettling but not horror, no text, does not resemble any real person --ar 4:5 --style raw
```
Kandinsky / Шедеврум:
```
реалистичный крупный портрет несуществующего мужчины средних лет в простом сером пальто ночью, совершенно обычная внешность, единственная странность — узкие вертикальные зрачки в янтарно-зелёных глазах, неморгающий спокойный взгляд в камеру, обычная человеческая кожа без чешуи, холодный уличный свет, документальная фотография, слегка тревожно, но не страшно, без надписей, не похож на реальных людей
```

### R-05. Рептилоид, женщина — портрет
- Где: там же, что R-04.
- Размер: 1024×1280, WebP.

Midjourney:
```
realistic portrait of a non-existent woman around 40 in a beige raincoat standing at a bus stop at night, ordinary friendly face, subtle anomalies: vertical slit pupils and a slightly too long index finger holding a phone, normal human skin, no scales, soft sodium light, candid documentary photo, no text, does not resemble any real person --ar 4:5 --style raw
```
Kandinsky / Шедеврум:
```
реалистичный портрет несуществующей женщины около сорока лет в бежевом плаще на остановке ночью, обычное доброжелательное лицо, едва заметные странности: вертикальные зрачки и чуть слишком длинный указательный палец на телефоне, обычная кожа без чешуи, мягкий оранжевый свет фонаря, документальная фотография, без надписей, не похожа на реальных людей
```

### R-06. «Агент в чёрном»
- Где: карточка объекта на радаре.
- Размер: 1024×1280, WebP.

Midjourney:
```
realistic photo of a non-existent man in a plain black suit and black sunglasses standing still near a parked dark car at night, expressionless, slightly too symmetrical face, generic street with no signs, cold light, documentary style, no badges, no insignia, no logos, no text, no weapons, does not resemble any real person --ar 4:5 --style raw
```
Kandinsky / Шедеврум:
```
реалистичное фото несуществующего мужчины в простом чёрном костюме и чёрных очках, неподвижно стоит у тёмной машины ночью, без выражения лица, лицо чуть слишком симметричное, обычная улица без вывесок, холодный свет, документальный стиль, без значков, без нашивок, без логотипов, без надписей, без оружия
```

### R-07. Слой толпы для заставки
- Где: передний план заставки, отдельным слоем, чтобы глаза можно было подсветить анимацией.
- Размер: 1080×700, PNG с прозрачным фоном (генерировать на чёрном и вырезать).

Midjourney:
```
dark silhouettes of a crowd of ordinary people from the shoulders up, seen from behind and in three-quarter view, backlit by street light, two figures turning their heads with faintly glowing amber eyes with vertical pupils, isolated on solid pure black background, no text --ar 3:2 --style raw
```
Kandinsky / Шедеврум:
```
тёмные силуэты толпы обычных людей по плечи, вид сзади и вполоборота, контровой свет фонарей, две фигуры поворачивают голову, у них слабо светятся янтарные глаза с вертикальными зрачками, на сплошном чёрном фоне, без надписей
```

---

## Фото и шапки

### R-08. Фото-заглушка для макетов и демо
- Где: сертификат, картинка для истории ВК, рекламные материалы.
- Размер: 1080×1350, WebP.

Midjourney:
```
selfie of a non-existent cheerful man around 65 in a cozy kitchen wearing a hand-made pointed hat of crumpled aluminum foil, serious proud expression, not smiling, warm evening light, realistic smartphone photo, no text, does not resemble any real person --ar 4:5 --style raw
```
Kandinsky / Шедеврум:
```
селфи несуществующего мужчины около 65 лет на уютной кухне в самодельной остроконечной шапке из мятой алюминиевой фольги, серьёзное гордое выражение, не улыбается, тёплый вечерний свет, реалистичное фото со смартфона, без надписей
```

### V-01…V-33. Виртуальные шапки для наложения на селфи
- Где: камера-селфи, режим «Нет, экрана нет».
- Размер: 1024×1024, PNG с прозрачным фоном, вид строго спереди, низ шапки ровный (по нему шапка садится на голову).
- Шаблон запроса: в него подставляется описание модели. Готовы эскизы всех 33 моделей (таблица ниже).

Midjourney (шаблон, вместо [МОДЕЛЬ] — описание на английском):
```
front view product photo of a hat shaped like [МОДЕЛЬ] made entirely of crumpled shiny aluminum kitchen foil, visible folds and creases, handmade look, centered, flat bottom edge, isolated on solid pure black background, studio light, no head, no mannequin, no text --ar 1:1 --style raw
```
Подстановки для всех 33 моделей (эскизы — `svg/hats/hat-01…33.svg`, доска «В · Виртуальные шапки» на холсте):

| № | Модель | [МОДЕЛЬ] для Midjourney | [МОДЕЛЬ] для Kandinsky / Шедеврума |
|---|---|---|---|
| V-01 | Шишак богатырский | a tall pointed old-russian style helmet with a rounded dome, a short spike on top and a rim band | высокий остроконечный шлем-шишак с округлым куполом, коротким шпилем и ободом |
| V-02 | Ушанка экранирующая | a fur-hat shape with ear flaps hanging down and a folded front band | шапка-ушанка с опущенными ушами и отворотом спереди |
| V-03 | Колпак ночной | a long soft nightcap flopping to one side with a pompom at the tip | длинный мягкий ночной колпак, свисающий набок, с помпоном на конце |
| V-04 | Панама дачная | a bucket hat with a low crown and a wide brim | панама с низкой тульей и широкими полями |
| V-05 | Кокошник праздничный | a tall rounded festive headdress shaped like a halo, with a row of beads along the edge | высокий округлый праздничный головной убор-кокошник с рядом бусин по краю |
| V-06 | Берет инженерный | a soft tilted beret with a small stalk on top | мягкий берет набок с маленьким хвостиком сверху |
| V-07 | Цилиндр академический | a tall top hat with a narrow band and a brim | высокий цилиндр с узкой лентой и полями |
| V-08 | Каска «Прораб» | a construction hard hat with ribs and a brim | строительная каска с рёбрами жёсткости и козырьком |
| V-09 | Сфера «Купол» | a round space-style dome helmet with a dark visor stripe and a short antenna with a green light | круглый шлем-сфера с тёмной полосой визора и короткой антенной с зелёным огоньком |
| V-10 | Забрало рыцарское | a knight helmet with the visor raised open, rivets, face opening | рыцарский шлем с поднятым забралом, заклёпки, открытый проём для лица |
| V-11 | Бескозырка морская | a round sailor cap with a flat wide top, a band and two short ribbon tails, no text, no insignia | круглая морская бескозырка с плоским широким верхом, околышем и двумя короткими ленточками, без надписей и эмблем |
| V-12 | Шлем космический | a round space helmet with a large dark visor and a neck ring | круглый космический шлем с большим тёмным визором и шейным кольцом |
| V-13 | Тиара бальная | a jewelry tiara with pointed peaks and one green gem, not religious | ювелирная бальная тиара с острыми зубцами и одним зелёным камнем, без религиозных деталей |
| V-14 | Шляпа ковбойская | a cowboy hat with a pinched crown and curled brim | ковбойская шляпа с заломом на тулье и загнутыми полями |
| V-15 | Котелок | a bowler hat with a rounded crown and narrow brim | шляпа-котелок с круглой тульей и узкими полями |
| V-16 | Канотье | a flat-topped boater hat with a band and a wide flat brim | канотье с плоским верхом, лентой и широкими ровными полями |
| V-17 | Треуголка | an 18th century tricorn hat | треуголка XVIII века |
| V-18 | Каска пожарная | a firefighter helmet with a top crest and a long back brim, no emblems | пожарная каска с гребнем сверху и длинным задним козырьком, без эмблем |
| V-19 | Шапочка для плавания | a smooth swimming cap with a few small dots | гладкая шапочка для плавания с несколькими точками |
| V-20 | Обруч «Приёмник» | a headband with two antennas ending in small green lights and round ear cups | обруч с двумя антеннами с зелёными огоньками и круглыми наушниками |
| V-21 | Шлем водолазный | a vintage brass diving helmet with a front porthole and two side portholes | старинный водолазный шлем с передним и двумя боковыми иллюминаторами |
| V-22 | Колпак поварской | a tall puffy chef hat | высокий пышный поварской колпак |
| V-23 | Шапка лыжная | a knitted ski hat with a ribbed cuff and a pompom | вязаная лыжная шапка с отворотом в рубчик и помпоном |
| V-24 | Бейсболка | a baseball cap with a curved visor, no logos | бейсболка с изогнутым козырьком, без логотипов |
| V-25 | Шлем лётный | a vintage leather aviator cap with ear flaps and round goggles | старинный лётный шлем с ушами и круглыми очками |
| V-26 | Конус дорожный | a traffic cone with two reflective stripes | дорожный конус с двумя светоотражающими полосами |
| V-27 | Ведро садовое | an upside-down garden bucket with a handle | перевёрнутое садовое ведро с ручкой |
| V-28 | Абажур торшерный | a pleated floor-lamp shade | плиссированный абажур от торшера |
| V-29 | Шлем велосипедный | an aerodynamic bicycle helmet with vents | аэродинамический велосипедный шлем с прорезями |
| V-30 | Корона картонная | a simple party crown with five points | простая праздничная корона с пятью зубцами |
| V-31 | Шлем-антенна «Тарелка» | a dome helmet with a small satellite dish on a short mast | шлем-купол с маленькой спутниковой тарелкой на короткой мачте |
| V-32 | Шлем мотоциклетный | a full-face motorcycle helmet with a dark visor, no logos | закрытый мотоциклетный шлем с тёмным визором, без логотипов |
| V-33 | Колпак звездочёта | a tall pointed astronomer hat with small stars and a narrow brim | высокий остроконечный колпак звездочёта со звёздочками и узкими полями |

Папскую тиару заменил бальной: религиозные символы по заданию не используем.

Kandinsky / Шедеврум (шаблон):
```
шапка в форме [МОДЕЛЬ] целиком из мятой блестящей пищевой алюминиевой фольги, видны складки и заломы, самодельный вид, вид строго спереди, по центру, ровный нижний край, на сплошном чёрном фоне, студийный свет, без головы, без манекена, без надписей
```

---

## Награды (A-01…A-12)

- Где: экран наград, сертификат, картинка для истории ВК.
- Размер: 1024×1024, PNG с прозрачным фоном (генерировать на чёрном и вырезать). Для списков есть уменьшенная копия 256×256.
- Форма и сюжет каждой награды заданы векторным эскизом `svg/award-NN-*.svg`. Эскиз можно загрузить в генератор как картинку-образец (в Midjourney — ссылкой в начале запроса).

Общая часть запроса (Midjourney), в конец подставляется описание из таблицы:
```
highly detailed game award icon, realistic polished metal and glossy enamel, fine engraving, bevelled edges, subtle wear and scratches, soft studio rim light, centered, isolated on solid pure black background, no text other than specified, no flags, no national or religious symbols, no real insignia, [ОПИСАНИЕ] --ar 1:1 --style raw
```
Общая часть (Kandinsky / Шедеврум):
```
очень детализированная наградная иконка для игры, реалистичный полированный металл и глянцевая эмаль, тонкая гравировка, фаски, лёгкие потёртости, мягкий студийный контровой свет, по центру, на сплошном чёрном фоне, без флагов, без государственных и религиозных символов, без настоящих орденов, [ОПИСАНИЕ]
```

| № | Награда | [ОПИСАНИЕ] для Midjourney | [ОПИСАНИЕ] для Kandinsky / Шедеврума |
|---|---|---|---|
| A-01 | Орден Фарадея II степени | eight-pointed silver radiant star order, central blue enamel medallion with an engraved white dome made of a grid cage, gold rim, small gold plaque at the bottom with roman numeral II | восьмиконечная серебряная лучистая звезда-орден, в центре синий эмалевый медальон с гравированным белым куполом из сетки-клетки, золотой ободок, внизу маленькая золотая планка с римской цифрой II |
| A-02 | Почётный уфолог | round silver medal hanging on a pentagonal ribbon mount with navy and light blue stripes, engraved radio telescope dish on a stand aimed at a few stars, thin orbit ellipse behind it, dark blue enamel field, restrained scientific style | круглая серебряная медаль на пятиугольной колодке с тёмно-синими и голубыми полосами, гравированная тарелка радиотелескопа на опоре, направленная на несколько звёзд, за ней тонкий эллипс орбиты, тёмно-синяя эмаль, сдержанный научный стиль |
| A-03 | Знак «За отражение 5G» | gold shield-shaped badge with dark red enamel field, large cream letters 5G crossed out by a diagonal bar, three reflected wave arcs below | золотой знак в форме щита с тёмно-красной эмалью, крупные кремовые буквы 5G, перечёркнутые диагональной полосой, снизу три отражённые дуги волн |
| A-04 | Знак «Отличник экранирования» | gold pennant-shaped badge with green enamel and a cream five-pointed star, gold scroll ribbon at the bottom with engraved word ОТЛИЧНИК | золотой знак в форме вымпела с зелёной эмалью и кремовой пятиконечной звездой, внизу золотая лента-свиток с гравировкой ОТЛИЧНИК |
| A-05 | Орден Лёгкого сплава III степени | five-pointed star order of brushed light aluminum alloy with crisp facets, smooth central silver disc with concentric engraved rings and the letters Al, small roman numeral III below | пятиконечная звезда-орден из шлифованного лёгкого алюминиевого сплава с чёткими гранями, в центре гладкий серебряный диск с гравированными концентрическими кольцами и буквами Al, внизу римская цифра III |
| A-06 | Медаль «За бдительность при магнитных бурях» | round bronze medal on a pentagonal ribbon with olive and gold stripes, small blue enamel planet in the center with symmetric engraved magnetic field loops around it, small engraving Kp ≥ 5 | круглая бронзовая медаль на колодке с оливковыми и золотыми полосами, в центре маленькая планета из синей эмали, вокруг симметричные гравированные петли магнитного поля, маленькая гравировка Kp ≥ 5 |
| A-07 | Нагрудный знак «Заслуженный шуршатель» | rhombus-shaped silver badge with dark green enamel, central cream sound level bars like an audio equalizer, small engraved text ЗАСЛУЖЕННЫЙ ШУРШАТЕЛЬ | ромбовидный серебряный знак с тёмно-зелёной эмалью, в центре кремовые столбики уровня звука как у эквалайзера, маленькая гравировка ЗАСЛУЖЕННЫЙ ШУРШАТЕЛЬ |
| A-08 | Почётная грамота ГСК «Восход» | framed honorary certificate on aged cream paper in a gold frame, rising sun over a row of garage doors, red heading ПОЧЁТНАЯ ГРАМОТА, small text ГСК «ВОСХОД» | почётная грамота на состаренной кремовой бумаге в золотой рамке, восходящее солнце над рядом гаражных ворот, красный заголовок ПОЧЁТНАЯ ГРАМОТА, внизу мелко ГСК «ВОСХОД» |
| A-09 | Орден «Рептилоидный глаз» | twelve-pointed gold radiant star with silver inner rays, central green enamel medallion with a realistic eye with an amber iris and a vertical slit pupil | двенадцатиконечная золотая лучистая звезда с серебряными внутренними лучами, в центре зелёный эмалевый медальон с реалистичным глазом: янтарная радужка и вертикальный зрачок |
| A-10 | Медаль «Всевидящее око» | round gold medal on a ribbon with grey and gold stripes, simple engraved triangle with a green eye inside, no rays, no clouds, no other symbols | круглая золотая медаль на колодке с серыми и золотыми полосами, простой гравированный треугольник с зелёным глазом внутри, без лучей, без облаков, без других символов |
| A-11 | Медаль «Ветеран экранирования» | round silver medal on a ribbon with dark green and silver stripes, two olive branches around large engraved text 60+, small word ВЕТЕРАН | круглая серебряная медаль на колодке с тёмно-зелёными и серебряными полосами, две оливковые ветви вокруг крупной гравировки 60+, внизу мелко ВЕТЕРАН |
| A-12 | Знак «За фотофиксацию без улыбки» | rectangular silver plaque badge with four gold rivets, navy enamel field, engraved camera with a round face inside that has a straight unsmiling mouth, small gold banner below with text БЕЗ УЛЫБКИ | прямоугольная серебряная табличка с четырьмя золотыми заклёпками, тёмно-синяя эмаль, гравированный фотоаппарат с круглым лицом внутри и прямой линией рта без улыбки, снизу маленькая золотая лента с надписью БЕЗ УЛЫБКИ |

**Риск с буквами.** Генераторы часто искажают кириллицу. Для A-04, A-07, A-08, A-11, A-12 надёжнее сгенерировать награду без надписи (дописать в конце запроса `no text` / «без надписей»), а надпись наложить потом шрифтом Jura.
