# ChefConnect: وصفات في المتصفح · ChefConnect: recipes in the browser

[العربية](#arabic) · [English](#english)

---

<a id="arabic" name="arabic"></a>
## العربية

تطبيق وصفات شغال كله جوه المتصفح. بيبدأ بثلاث وصفات جاهزة، وتضيف وصفاتك من الفورم، وكل وصفة بتتخزن في `localStorage` فبتفضل موجودة بعد ما تقفل الصفحة وترجع.

### إيه اللي بيعمله

- **ثلاث وصفات جاهزة:** أول مرة تفتح الصفحة بيتزرعوا تلقائيًا (ستير فراي فراخ، شوربة عدس، كوكيز شوكولاتة).
- **كروت وصفات:** صورة وعنوان ووصف، وشبكة بتتحول لعمود واحد على الموبايل.
- **View Recipe:** بيفتح نافذة فيها مكونات الوصفة وخطواتها ومصدرها.
- **إضافة وصفة:** العنوان والمكونات والخطوات مطلوبين، والوصف ورابط الصورة والمصدر اختياريين. لو ناقص حاجة، بيقولك قبل ما يضيف.
- **تخزين محلي:** كل الوصفات في `localStorage` تحت المفتاح `chefConnectRecipes`.
- **شكل متجاوب:** تحت 768 بكسل الشبكة بتبقى عمود واحد والهيدر بيترتب فوق بعضه.

### الملفات

| الملف | إيه ده |
|---|---|
| `index.html` | الصفحة: الهيرو، الوصفات، فورم الإضافة، خطة الأسبوع، About |
| `script.js` | عرض الوصفات، الإضافة، والتحقق من الحقول |
| `style.css` | التنسيق |
| `assets/` | صور الـ README |

### طريقة التشغيل

افتح `index.html` في المتصفح. مفيش تثبيت ولا build.

لو حبيت تشغله على سيرفر محلي:

```
python3 -m http.server 8000
```

وبعدها افتح `http://localhost:8000`.

وعشان تشوفه أونلاين، فعّل GitHub Pages من Settings ← Pages واختار الفرع `main` والروت.

### الصور

الديسكتوب، عرض 1440، الصفحة كاملة:

![الصفحة على الديسكتوب](assets/desktop.png)

وعلى الموبايل، عرض 390:

![الصفحة على الموبايل](assets/mobile.png)

### إيه اللي مش موجود

- **Add to Plan مش مربوطة بأي كود:** الزرار بيترسم على كل كارت ومفيش له handler، فالضغط عليه مبيعملش حاجة.
- **خطة الأسبوع ثابتة:** سبع كروت من الاثنين للأحد مكتوب فيها "No plan yet"، مفيش drag and drop ومفيش تخزين للخطة. النص اللي فوقها في الصفحة بيقول ده بنفسه.
- **مفيش مشاركة ولا حسابات ولا سيرفر:** الوصفات على المتصفح اللي ضفتها فيه بس، ومحدش تاني بيشوفها.
- **مفيش حذف ولا تعديل ولا بحث:** تضيف وصفة وتشوفها، وخلاص.
- **صور الوصفات الجاهزة من `via.placeholder.com`:** محتاجة إنترنت، ولو الخدمة مش متاحة بتظهر مربعات رمادية.

---

<a id="english" name="english"></a>
## English

A recipe app that runs entirely in the browser. It starts with three sample recipes, you add your own through the form, and every recipe is saved in `localStorage`, so it is still there when you close the page and come back.

### What it does

- **Three sample recipes:** seeded automatically the first time the page loads (chicken stir-fry, lentil soup, chocolate chip cookies).
- **Recipe cards:** image, title and description, in a grid that drops to a single column on a phone.
- **View Recipe:** opens that recipe's ingredients, instructions and source in a dialog.
- **Add a recipe:** title, ingredients and instructions are required; description, image URL and source are optional. If something required is missing, it says so before adding.
- **Local storage:** every recipe lives in `localStorage` under the key `chefConnectRecipes`.
- **Responsive layout:** below 768px the grid becomes one column and the header stacks.

### Files

| File | What it is |
|---|---|
| `index.html` | The page: hero, recipes, add form, weekly plan, About |
| `script.js` | Rendering the recipes, adding one, checking the fields |
| `style.css` | Styling |
| `assets/` | The screenshots used in this README |

### How to run

Open `index.html` in a browser. No install and no build step.

To serve it locally instead:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

To see it online, turn on GitHub Pages under Settings → Pages and pick the `main` branch and the root folder.

### Screenshots

Desktop, 1440 wide, full page:

![The page on desktop](assets/desktop.png)

On a phone, 390 wide:

![The page on a phone](assets/mobile.png)

### What is not here

- **Add to Plan is not wired to anything:** the button is drawn on every card with no click handler, so pressing it does nothing.
- **The weekly plan is static:** seven cards, Monday to Sunday, all reading "No plan yet". There is no drag and drop and no saved plan, and the paragraph above the grid says so itself.
- **No sharing, no accounts, no server:** a recipe exists only in the browser that added it, and nobody else sees it.
- **No delete, no edit, no search:** you add a recipe and read it, and that is the whole cycle.
- **The sample images come from `via.placeholder.com`:** they need a network connection, and they show as grey boxes when that service is unreachable.
