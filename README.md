# ChefConnect: وصفات في المتصفح · ChefConnect: recipes in the browser

[العربية](#arabic) · [English](#english)

---

<a id="arabic" name="arabic"></a>
## العربية

تطبيق وصفات يعمل بالكامل داخل المتصفح. يبدأ بثلاث وصفات جاهزة، وتضيف وصفاتك من النموذج، وتُخزن كل وصفة في `localStorage` فتبقى موجودة بعد إغلاق الصفحة والعودة إليها.

### ما يفعله التطبيق

- **ثلاث وصفات جاهزة:** عند أول فتح للصفحة تُزرع تلقائيًا (ستير فراي الدجاج، وشوربة العدس، وكوكيز الشوكولاتة).
- **بطاقات وصفات:** صورة وعنوان ووصف، في شبكة تتحول إلى عمود واحد على الهاتف.
- **View Recipe:** يفتح نافذة تعرض مكونات الوصفة وخطواتها ومصدرها.
- **إضافة وصفة:** العنوان والمكونات والخطوات مطلوبة، والوصف ورابط الصورة والمصدر اختيارية. وإذا نقص شيء، ينبهك قبل الإضافة.
- **تخزين محلي:** كل الوصفات في `localStorage` تحت المفتاح `chefConnectRecipes`.
- **تصميم متجاوب:** تحت 768 بكسل تصبح الشبكة عمودًا واحدًا ويترتب رأس الصفحة عموديًا.

### الملفات

| الملف | الوصف |
|---|---|
| `index.html` | الصفحة: القسم الرئيسي، والوصفات، ونموذج الإضافة، وخطة الأسبوع، About |
| `script.js` | عرض الوصفات، والإضافة، والتحقق من الحقول |
| `style.css` | التنسيق |
| `assets/` | صور الـ README |

### طريقة التشغيل

افتح `index.html` في المتصفح. لا تثبيت ولا build.

إذا رغبت في تشغيله على خادم محلي:

```
python3 -m http.server 8000
```

ثم افتح `http://localhost:8000`.

ولعرضه على الإنترنت، فعّل GitHub Pages من Settings ← Pages واختر الفرع `main` والمجلد الجذر.

### الصور

على سطح المكتب، بعرض 1440، الصفحة كاملة:

![الصفحة على سطح المكتب](assets/desktop.png)

وعلى الهاتف، بعرض 390:

![الصفحة على الهاتف](assets/mobile.png)

### ما لا يقدمه التطبيق

- **Add to Plan غير مرتبط بأي كود:** الزر يُرسم على كل بطاقة ولا يوجد له handler، فالضغط عليه لا يفعل شيئًا.
- **خطة الأسبوع ثابتة:** سبع بطاقات من الاثنين إلى الأحد مكتوب فيها "No plan yet"، ولا يوجد drag and drop ولا تخزين للخطة. والنص الذي فوقها في الصفحة يقول ذلك بنفسه.
- **لا مشاركة ولا حسابات ولا خادم:** الوصفات على المتصفح الذي أضفتها فيه فقط، ولا يراها أحد آخر.
- **لا حذف ولا تعديل ولا بحث:** تضيف وصفة وتطّلع عليها، وانتهى الأمر.
- **صور الوصفات الجاهزة من `via.placeholder.com`:** تحتاج إلى إنترنت، وإذا لم تكن الخدمة متاحة تظهر مربعات رمادية.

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
