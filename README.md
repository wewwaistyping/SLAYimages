# 💅🔥 SLAY Images

![SLAY Images: pictures for your SillyTavern roleplay](docs/hero.webp)

**[English](#what-it-does)** · **[Русский](#russian)** · **[Style catalogue](https://wewwaistyping.github.io/slayimagespromts/)** · **[Telegram](https://t.me/wewwajai)**

A SillyTavern extension that draws your roleplay. Your model describes the scene, SLAY sends it to an image service together with the faces, clothes and places you set up, and the picture appears right in the message.

> The interface is in Russian for now. The screenshots in this half are translated so you can see what every button does; in the app the same buttons sit in the same places, and the text gives their Russian names in «quotes».

## What it does

### Pictures in the chat

<p align="center"><img src="docs/chat-en.webp" width="720" alt="A chat message with a generated picture in it"></p>

- The picture is drawn as soon as the reply arrives.
- **↻** in the corner draws it again. The old file stays on your disk until you remove it yourself.
- Click a picture to open it large: zoom in, flip through the other pictures of the chat, change the prompt, ask for an **Edit** («Правка»), or turn it into a reference.
- Changed your mind? A drawing in progress can be cancelled.
- Didn't like the edit? Tap the notice that pops up after it, and the previous picture comes back.
- If a picture fails, a card in the message says why and has a button to try again. One button under the message redraws all of its pictures.
- Any picture can be downloaded, or shared straight from the phone.

### References: the same faces every time

<p align="center"><img src="docs/refs-en.webp" width="480" alt="Reference slots: character, user, NPCs and locations"></p>

- Slots for the character, for you, for **4 NPCs** and for **locations**. Every character card keeps its own set.
- A face is sent only when its name is in the picture prompt. Write every spelling, separated by commas: `Kate, Катя`.
- **Saved** («Сохранённые»): save a face with its names once, keep several looks per person, put it into any slot in one tap. A person or a place can be exported as a card and shared.
- Sort saved people into folders, and merge someone you saved twice.
- A picture for a slot comes from a file, the clipboard, your recent uploads, the saved ones, or straight from the avatar.
- **Ref packs** («Набор рефов»): switch all slots at once, for example for another AU.
- **Locations**: a place can have a picture, a description, or both, and AI can write the description from the picture. Mark a place as **Here now** («Сейчас здесь»), and it goes into every picture of the chat. If it has a description, the bot reads it too.

### Wardrobe

<p align="center"><img src="docs/wardrobe-en.webp" width="640" alt="Wardrobe window with outfits"></p>

- Dress the character and yourself: a full outfit, or top, bottom and shoes separately, plus accessories and hair.
- The clothes reach both the picture and your chat model, so the text and the picture agree on what everyone is wearing.
- Underwear has its own section. The bot can know about it from the text; it never goes into pictures.
- The 🤖 button describes an item from its photo. An item without a picture works too.
- **Quick menu**: hover over the wardrobe icon next to the message field to change the outfit or the place without opening the window. For phones, turn it on in the wardrobe settings.
- Keep a big wardrobe tidy with tags, favourites and hidden items. An item can belong to one character («Чей») or be shared by all.
- Add pictures from a file or the clipboard. An item can be exported as a card and shared.
- Works with picture generation switched off.

<p align="center"><img src="docs/quick-en.webp" width="760" alt="Quick menu over the chat: what everyone is wearing, outfits by tag, locations"></p>

### Crop and editor

<p align="center"><img src="docs/editor-en.webp" width="760" alt="Before, the editor with a brush, and after: the sneakers are painted over"></p>

- When you upload a reference or a piece of clothing, SLAY offers to **crop** it («Обрезать»): free frame or 3:4, 1:1, 2:3, 4:3. A picture you added earlier can be cropped again.
- The **Editor** («Редактор») opens from the crop window. The **brush** paints over anything you don't want in the picture: a pair of sneakers, a logo, a stray bag.
- The **eyedropper** takes a colour from the picture itself, so the patch matches the background.

<p align="center"><img src="docs/crop-en.webp" width="760" alt="Crop window with a frame, and the editor with names written above two people"></p>

- **Text** puts names on a reference with several people, so the model knows who is who.
- Rotate, flip, undo and redo are there too.

### Studio

<p align="center"><img src="docs/studio-en.webp" width="760" alt="Studio: idea on the left, finished pictures on the right"></p>

- A separate window for drawing anything you like. Nothing goes into the chat until you press **To chat** («В чат»).
- Pick who is in the frame, write the idea in your own words, and let the model turn it into a proper prompt by the rules of your preset.
- Templates for a portrait, a character sheet, a location, a cover and a scene from the chat.
- Save **your own templates** too («Мои шаблоны»).
- For the prompt, the model can also read the character card, the lorebooks and the last messages. You tick what it gets.
- Change references without leaving Studio, or add **your own picture** («Свой реф») just for this drawing: a pose, an item, a place.
- Draw 1, 2 or 4 pictures at once, in any style, without touching the style of the chat.
- Finished pictures can be edited, made into a reference or sent to the chat. A failed one stays as a card you can run again.
- **Other chats** («Другие чаты») shows what you drew in Studio in this character's other chats.
- Hide pictures you don't need. Deleted ones go to the Studio bin first.
- On a computer Studio opens as a window beside the chat and can be stretched to the full screen.

### Styles

<p align="center"><a href="https://wewwaistyping.github.io/slayimagespromts/"><img src="docs/styles-mix.webp" width="760" alt="Twelve pictures in twelve styles, from Monet to Minecraft"></a></p>

<p align="center"><b><a href="https://wewwaistyping.github.io/slayimagespromts/">See every style on the SLAY style site</a></b></p>

- About 150 ready styles: painting, anime, film and photo, cartoons, games, graphic art. The gallery inside SLAY shows the same ones as the site, with examples.
- Mark favourites and add your own styles. **As a style** («Как стиль») makes one from any picture in the chat, and your styles can be saved to a file and shared.
- SLAY can put the style into the picture request or write it into a toggle of your preset: **Into preset toggle** («В тогл пресета»). Your own styles work in the chat only through the toggle.

<p align="center"><img src="docs/styles-en.webp" width="700" alt="Style gallery"></p>

### Frames

<p align="center"><img src="docs/frames-en.webp" width="760" alt="List of frames in the settings, and one picture in four different frames"></p>

- More than a hundred ready frames for pictures in the chat («Рамка»), with previews right in the settings.
- One frame for all chats, or a separate one for a character or a single chat.
- Put it on new pictures only, or on the ones already in the chat too. The picture files and the preset stay as they are.

### Group chats

- Every member has their own faces, NPCs, locations and clothes. You have one look for the whole group.
- A picture gets the faces and clothes of every member named in its prompt. In Studio you choose who is in the frame yourself.

### On the phone

<p align="center"><img src="docs/phone-en.webp" width="720" alt="Chat, wardrobe and Studio on a phone screen"></p>

### And also

- **Cleanup** («Уборка картинок»): shows the files nothing uses any more, with previews. You choose what to delete.
- Connection profiles: switch between services without typing the address and key again.
- Previous pictures of the chat as references, up to 3, to keep a scene consistent. Off by default.
- Automatic retries when the service fails: up to 5, off by default.
- Picture tags inside External Blocks (extblocks) can be drawn too: there is a checkbox in **More** («Ещё»).
- Other extensions can draw through SLAY: `window.slayImages`.
- A built-in tutorial that points at the real buttons.

## Installation

1. In SillyTavern open **Extensions → Install extension**.
2. Paste the address:
   ```
   https://github.com/wewwaistyping/SLAYImages
   ```
3. Leave the branch field empty, install and reload the page.

**Already have SLAY?** Open **Extensions → Manage extensions** and press the update button next to SLAY Images. Your settings stay.

**On the experimental branch?** In the same window press the branch button next to SLAY Images and choose `main`. Your settings stay.

**By hand:** download the repository and put the folder into `SillyTavern/data/default-user/extensions/`, then restart SillyTavern.

For later updates press the same update button. SillyTavern also updates extensions by itself after its own update, if auto-update is on.

## First picture

<p align="center"><img src="docs/tutorial-en.webp" width="720" alt="The tutorial highlights the address and key fields"></p>

The tutorial offers itself on the first start and walks you through all of this. You can run it again from **More** («Ещё»), the last section of the settings.

<p align="center"><img src="docs/connection-en.webp" width="480" alt="Connection settings: profile, API type, endpoint, key, model"></p>

1. **Connection** («Подключение»): choose the API type, enter the address and key of your image service, press ↻ and pick a model. **Test** («Тест») checks the connection without drawing anything.
2. **Picture** («Картинка»): choose the aspect ratio, the size and a style. If pictures do not arrive, try 1K.
3. **References** («Рефы»): upload a portrait of the character and of yourself, and write their names.
4. Turn on a picture toggle in your preset. This is what makes the model write picture tags; ready ones are in the [catalogue](https://wewwaistyping.github.io/slayimagespromts/). The prompt must call the characters by name, otherwise their faces are not sent.

| API type | What it is | References |
|---|---|---|
| OpenAI-compatible | OpenAI and proxies with the same format | yes |
| Gemini-compatible | Gemini image models (Nano Banana) | yes |
| NovelAI Diffusion | NovelAI, by your own key: several characters in one picture, and a mode that does not spend Anlas (Opus) | no |
| Naistera | naistera.org: Grok, Nano Banana and others, plus a video test mode | depends on the model |
| Custom | your own URL | depends on the format |

## How it works

Your model writes a tag like this in its reply:

```html
<img data-iig-instruction='{"style":"anime","prompt":"Kate walking in the rain","aspect_ratio":"16:9","image_size":"2K"}' src="[IMG:GEN]">
```

SLAY finds the tag, adds the references and clothes of the people named in the prompt, asks the image service for a picture and puts the result in place of the tag. One request carries at most **5** reference pictures.

## Good to know

- **2–4 references** work best. With more, models start mixing up faces and ignoring clothes.
- Pictures of clothes should have no faces in them. A mannequin or plain cut-out clothes work best; crop or paint over the rest.
- Always keep a text description of an outfit. Models often follow the text better than the picture.
- Descriptions through the chat API can cost more than through a separate cheap model. The wardrobe settings have a field for that connection.
- The experimental collage (several clothes in one picture) saves reference slots but loses quality.

## Privacy

- Your key is stored in SillyTavern's `settings.json`, like in most extensions. Do not share that file or screenshots of it.
- Prompts and reference pictures go to the image service you chose. Naistera and any proxy are third-party services, not part of SLAY or SillyTavern.
- The style gallery loads its list and examples from the catalogue site on GitHub Pages.

---

<a name="russian"></a>

# 🇷🇺 Русский

Расширение для SillyTavern, которое рисует вашу ролёвку. Модель описывает сцену, SLAY отправляет описание в сервис картинок вместе с лицами, одеждой и местами, которые вы настроили, и картинка появляется прямо в сообщении.

## Что умеет

### Картинки в чате

<p align="center"><img src="docs/chat-ru.webp" width="720" alt="Сообщение в чате с готовой картинкой"></p>

- Картинка рисуется сразу, как пришёл ответ.
- **↻** в углу рисует заново. Старый файл остаётся на диске, пока вы не уберёте его сами.
- Нажмите на картинку, и она откроется крупно: можно приблизить, листать остальные картинки чата, поменять промпт, попросить правку или сделать картинку рефом.
- Передумали? Генерацию можно отменить.
- Не понравилась правка? Нажмите на уведомление после неё, и вернётся прошлая картинка.
- Если картинка не получилась, карточка в сообщении скажет почему, и там же кнопка «Попробовать снова». Одна кнопка под сообщением перерисовывает все его картинки.
- Любую картинку можно скачать, а с телефона сразу отправить через «Поделиться».

### Рефы: одни и те же лица

<p align="center"><img src="docs/refs-ru.webp" width="480" alt="Слоты рефов: персонаж, юзер, NPC и локации"></p>

- Слоты для персонажа, для вас, для **4 NPC** и для **локаций**. У каждой карточки свой набор.
- Лицо уходит в запрос, только если имя есть в промпте картинки. Впишите все варианты через запятую: `Kate, Катя`.
- **Сохранённые**: лицо с именами сохраняется один раз, у человека может быть несколько образов, в любой слот он ставится одним нажатием. Человека или место можно выгрузить карточкой и поделиться.
- Сохранённых можно разложить по папкам, а того, кто сохранился дважды, объединить в одного.
- Картинка в слот берётся из файла, из буфера обмена, из недавних, из сохранённых или прямо с аватарки.
- **Наборы рефов**: меняют все слоты сразу, например под другую АУ.
- **Локации**: у места может быть картинка, описание или и то и другое, а описание ИИ напишет по картинке. Отметьте место «**Сейчас здесь**», и оно пойдёт на каждую картинку чата. Если есть описание, его прочитает и бот.

### Гардероб

<p align="center"><img src="docs/wardrobe-ru.webp" width="640" alt="Окно гардероба с вещами"></p>

- Одевает персонажа и вас: полный комплект или верх, низ и обувь по отдельности, плюс аксессуары и причёска.
- Одежда уходит и в картинку, и модели чата, поэтому текст и картинка не спорят, кто во что одет.
- Для белья отдельный раздел. Бот может знать о нём из текста, на картинки оно не уходит.
- Кнопка 🤖 описывает вещь по фото. Вещь без картинки тоже работает.
- **Быстрое меню**: наведите мышку на иконку гардероба у поля ввода и смените наряд или место, не открывая окно. Для телефона оно включается в настройках гардероба.
- В большом гардеробе помогают теги, избранное и скрытые вещи. Вещь может принадлежать одному персонажу («Чей») или быть общей.
- Картинки загружаются из файла или из буфера обмена. Вещь можно выгрузить карточкой и поделиться.
- Работает и с выключенной генерацией.

<p align="center"><img src="docs/quick-ru.webp" width="760" alt="Быстрое меню над чатом: что надето, наряды по тегам, локации"></p>

### Обрезка и редактор

<p align="center"><img src="docs/editor-ru.webp" width="760" alt="Было, редактор с кистью и стало: кеды закрашены"></p>

- При загрузке рефа или одежды SLAY предлагает **обрезать** картинку: свободной рамкой или 3:4, 1:1, 2:3, 4:3. Уже добавленную картинку тоже можно обрезать ещё раз.
- **Редактор** открывается из окна обрезки. **Кисть** закрашивает всё, что не должно попасть в картинку: лишние кеды, логотип, чужую сумку.
- **Пипетка** берёт цвет с самой картинки, и закрашенное место сливается с фоном.

<p align="center"><img src="docs/crop-ru.webp" width="760" alt="Окно обрезки с рамкой и редактор с именами над двумя людьми"></p>

- **Текст** подписывает имена на рефе, где несколько человек, чтобы модель не путала, кто есть кто.
- Ещё есть поворот, отражение, отмена и повтор.

### Студия

<p align="center"><img src="docs/studio-ru.webp" width="760" alt="Студия: слева идея, справа готовые картинки"></p>

- Отдельное окно, где можно рисовать что угодно. В чат ничего не уходит, пока вы не нажмёте «В чат».
- Выберите, кто в кадре, напишите идею своими словами, а модель переделает её в промпт по правилам вашего пресета.
- Есть заготовки: портрет, лист персонажа, локация, обложка, сцена из чата.
- Можно сохранять и **свои шаблоны** («Мои шаблоны»).
- Для промпта модель может прочитать ещё карточку бота, лорбуки и последние сообщения. Что ей дать, вы отмечаете галочками.
- Рефы меняются прямо в Студии, а «**Свой реф**» добавляет картинку только для этого рисунка: позу, вещь, место.
- За раз рисуется 1, 2 или 4 картинки, в любом стиле, и стиль чата при этом не меняется.
- Готовую картинку можно поправить, сделать рефом или отправить в чат. Неудавшаяся остаётся карточкой, её можно запустить ещё раз.
- «**Другие чаты**» показывают, что вы рисовали в Студии в остальных чатах этого персонажа.
- Лишние картинки можно скрыть. Удалённые сначала попадают в корзину студии.
- На компьютере Студия открывается окном рядом с чатом, её можно развернуть на весь экран.

### Стили

<p align="center"><a href="https://wewwaistyping.github.io/slayimagespromts/"><img src="docs/styles-mix.webp" width="760" alt="Двенадцать картинок в двенадцати стилях, от Моне до Майнкрафта"></a></p>

<p align="center"><b><a href="https://wewwaistyping.github.io/slayimagespromts/">Все стили на сайте SLAY-стилей</a></b></p>

- Около 150 готовых стилей: живопись, аниме, кино и фото, мультики, игры, графика. В галерее внутри SLAY те же стили, что на сайте, и тоже с примерами.
- Можно отметить любимые и добавить свои. Кнопка «**Как стиль**» делает стиль из любой картинки в чате, а свои стили можно сохранить в файл и поделиться.
- SLAY подставляет стиль в запрос картинки или записывает его в тогл пресета (галочка «В тогл пресета»). Свои стили в чате работают только через тогл.

<p align="center"><img src="docs/styles-ru.webp" width="700" alt="Галерея стилей"></p>

### Рамки

<p align="center"><img src="docs/frames-ru.webp" width="760" alt="Список рамок в настройках и одна картинка в четырёх разных рамках"></p>

- Больше сотни готовых рамок для картинок в чате, с превью прямо в настройках.
- Одна рамка на все чаты или своя у персонажа и у отдельного чата.
- Надевается только на новые картинки или ещё и на те, что уже есть в чате. Файлы картинок и пресет не меняются.

### Групповые чаты

- У каждого участника свои лица, NPC, локации и одежда. Ваш образ один на всю группу.
- На картинку идут лица и одежда всех участников, кто назван в её промпте. В Студии вы сами выбираете, кто в кадре.

### С телефона

<p align="center"><img src="docs/phone-ru.webp" width="720" alt="Чат, гардероб и студия на экране телефона"></p>

### А ещё

- **Уборка картинок**: показывает превью файлов, которые больше нигде не нужны. Что удалить, решаете вы.
- Профили подключений: сервисы переключаются без повторного ввода адреса и ключа.
- Прошлые картинки чата как рефы, до 3 штук, чтобы сцена не «прыгала». По умолчанию выключено.
- Автоматические повторы, если сервис выдал ошибку: до 5, по умолчанию выключены.
- Теги картинок внутри External Blocks (extblocks) тоже могут рисоваться: галочка в разделе «Ещё».
- Другие расширения могут рисовать через SLAY: `window.slayImages`.
- Встроенный туториал, который показывает на настоящие кнопки.

## Установка

1. В таверне откройте **Расширения → Установить расширение**.
2. Вставьте адрес:
   ```
   https://github.com/wewwaistyping/SLAYImages
   ```
3. Поле с названием ветки оставьте пустым, установите и перезагрузите страницу.

**SLAY уже стоит?** Откройте **Расширения → Управление расширениями** и нажмите кнопку обновления рядом со SLAY Images. Настройки сохранятся.

**Сидите на экспериментальной ветке?** В том же окне нажмите кнопку ветки рядом со SLAY Images и выберите `main`. Настройки сохранятся.

**Вручную:** скачайте репозиторий, положите папку в `SillyTavern/data/default-user/extensions/` и перезапустите таверну.

Следующие обновления ставятся той же кнопкой. Ещё таверна обновляет расширения сама после собственного обновления, если автообновление включено.

## Первая картинка

<p align="center"><img src="docs/tutorial-ru.webp" width="720" alt="Туториал подсвечивает поля адреса и ключа"></p>

Туториал сам предложит пройти его при первом запуске и проведёт по всем шагам. Запустить его снова можно в разделе «Ещё», это последний раздел настроек.

<p align="center"><img src="docs/connection-ru.webp" width="480" alt="Подключение: профиль, тип API, адрес, ключ, модель"></p>

1. **Подключение**: выберите тип API, впишите адрес и ключ сервиса картинок, нажмите ↻ и выберите модель. **Тест** проверяет подключение и ничего не рисует.
2. **Картинка**: выберите соотношение сторон, разрешение и стиль. Если картинки не приходят, поставьте 1K.
3. **Рефы**: загрузите портрет персонажа и свой, впишите имена.
4. Включите в пресете тогл для картинок. Из-за него модель и пишет теги; готовые лежат в [каталоге](https://wewwaistyping.github.io/slayimagespromts/). Героев в промпте нужно называть по именам, иначе лица не отправятся.

| Тип API | Что это | Рефы |
|---|---|---|
| OpenAI-compatible | OpenAI и прокси с таким же форматом | да |
| Gemini-compatible | картиночные модели Gemini (Nano Banana) | да |
| NovelAI Diffusion | NovelAI по вашему ключу: несколько персонажей на одной картинке и режим, который не тратит Anlas (Opus) | нет |
| Naistera | naistera.org: Grok, Nano Banana и другие, есть тестовый режим видео | зависит от модели |
| Custom | свой URL | зависит от формата |

## Как это работает

Модель пишет в ответе такой тег:

```html
<img data-iig-instruction='{"style":"anime","prompt":"Kate walking in the rain","aspect_ratio":"16:9","image_size":"2K"}' src="[IMG:GEN]">
```

SLAY находит его, добавляет рефы и одежду тех, кто назван в промпте, просит картинку у сервиса и ставит её на место тега. В одном запросе не больше **5** картинок-рефов.

## Полезно знать

- Лучше всего работают **2–4 рефа**. Если больше, модели путают лица и забывают одежду.
- Картинки одежды берите без лиц. Лучше всего подходят манекен и просто вырезанная одежда, остальное можно обрезать или закрасить.
- Всегда держите у вещи текстовое описание. Модели часто слушаются текста лучше, чем картинки.
- Описания через API чата могут выйти дороже, чем через отдельную дешёвую модель. Подключить её можно в настройках гардероба.
- Экспериментальный коллаж (несколько вещей в одной картинке) экономит рефы, но теряет качество.

## Приватность

- Ключ хранится в `settings.json` таверны, как у большинства расширений. Не отправляйте никому этот файл и его скриншоты.
- Промпты и картинки-рефы уходят в тот сервис, который вы выбрали. Наистера и любые прокси — сторонние сервисы, не часть SLAY и не часть таверны.
- Список стилей и примеры к ним галерея берёт с сайта каталога на GitHub Pages.

---

## Credits

SLAY Images is built upon these projects:

- **[notsosillynotsoimages](https://github.com/aceeenvw/notsosillynotsoimages)** by **aceeenvw**: NPC reference system, iOS support, recursion protection, lightbox, debug logging
- **[sillyimages](https://github.com/0xl0cal/sillyimages)** by **0xl0cal**: the original image generation extension
- **[sillyimages wardrobe fork](https://github.com/delidgi/sillyimages)** by **delidgi**: wardrobe system, outfit management, auto-analyze, avatar references, image context, video support
- **[hydall](https://github.com/hydall)**: style gallery
- **[Maksim102c](https://github.com/Maksim102c)**: NovelAI fix

Merged and extended by **WEWWA** and silly claude code.

## License

**AGPL-3.0-or-later**, see [LICENSE](./LICENSE).

Copyright (C) 2026 Wewwa (https://github.com/wewwaistyping)

SLAY Images is a derivative work of
[notsosillynotsoimages](https://github.com/aceeenvw/notsosillynotsoimages) by **aceeenvw**,
which is licensed under AGPL-3.0. Its NPC reference system, iOS support, lightbox and
related code are still present here, so this project is distributed under the same terms.
