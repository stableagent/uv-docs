# [cache کردن](#caching)

## [cache کردن dependencyها](#dependency-caching)

uv از cache کردن تهاجمی استفاده می‌کند تا از دانلود دوباره (و بیلد دوبارهٔ) dependencyهایی که در اجراهای قبلی به آن‌ها دسترسی پیدا شده است، جلوگیری کند.

جزئیات معنای cache کردن در uv بسته به ماهیت dependency متفاوت است:

- **برای dependencyهای registry** (مانند مواردی که از PyPI دانلود می‌شوند)، uv به هدرهای cache کردن HTTP احترام می‌گذارد.
- **برای dependencyهای URL مستقیم**، uv به هدرهای cache کردن HTTP احترام می‌گذارد و همچنین بر اساس خود URL، cache می‌کند.
- **برای dependencyهای Git**، uv بر اساس هش کامیت Git که کاملاً حل شده است، cache می‌کند. به همین دلیل، `uv pip compile` هنگام نوشتن مجموعهٔ dependency حل‌شده، dependencyهای Git را به یک هش کامیت خاص پین می‌کند.
- **برای dependencyهای محلی**، uv بر اساس زمان آخرین تغییر آرشیو منبع (یعنی فایل محلی `.whl` یا `.tar.gz`) cache می‌کند. برای پوشه‌ها، uv بر اساس زمان آخرین تغییر فایل `pyproject.toml`، `setup.py` یا `setup.cfg` cache می‌کند.
- **برای indexهای تخت** (یعنی مکان‌های `--find-links`)، uv فرض می‌کند که محتوای index تغییرناپذیر است و هر فایل را بر اساس نام cache می‌کند. به همین دلیل، جایگزین‌کردن یک فایل با محتوای جدید تحت همان نام (مثلاً بیلد دوبارهٔ یک wheel در یک پوشهٔ `--find-links`) تا زمانی که cache تازه‌سازی نشود، شناسایی نمی‌شود.

اگر با مشکلاتی در cache کردن مواجه شدید، uv چند راه فرار دارد:

- برای پاک‌کردن کامل cache، `uv cache clean` را اجرا کنید. برای پاک‌کردن cache یک package خاص، `uv cache clean <package-name>` را اجرا کنید. برای مثال، `uv cache clean ruff`، cache مربوط به package `ruff` را پاک می‌کند.
- برای وادارکردن uv به اعتبارسنجی دوبارهٔ داده‌های cacheشده برای همهٔ dependencyها، `--refresh` را به هر دستوری بدهید (مثلاً `uv sync --refresh` یا `uv pip install --refresh ...`).
- برای وادارکردن uv به اعتبارسنجی دوبارهٔ داده‌های cacheشده برای یک dependency خاص، `--refresh-package` را به هر دستوری بدهید (مثلاً `uv sync --refresh-package ruff` یا `uv pip install --refresh-package ruff ...`).
- برای وادارکردن uv به نادیده‌گرفتن نسخه‌های نصب‌شدهٔ موجود، `--reinstall` را به هر دستور نصبی بدهید (مثلاً `uv sync --reinstall` یا `uv pip install --reinstall ...`). (بهتر است اول `uv cache clean <package-name>` را اجرا کنید تا مطمئن شوید cache پیش از نصب دوباره پاک شده است.)

به‌عنوان یک مورد خاص، uv همیشه dependencyهای پوشهٔ محلی را که به‌صراحت در خط دستور داده شده‌اند، دوباره بیلد و نصب می‌کند (مثلاً `uv pip install .`).

## [metadata پویا](#dynamic-metadata)

به‌طور پیش‌فرض، uv dependencyهای پوشهٔ محلی (مثلاً editableها) را *فقط* در صورتی دوباره بیلد و نصب می‌کند که فایل `pyproject.toml`، `setup.py` یا `setup.cfg` در ریشهٔ پوشه تغییر کرده باشد یا یک پوشهٔ `src` اضافه یا حذف شده باشد. این یک روش اکتشافی است و در برخی موارد ممکن است به نصب‌های دوبارهٔ کمتری نسبت به مقدار موردنظر منجر شود.

برای گنجاندن اطلاعات اضافه در کلید cache یک package مشخص، می‌توانید ورودی‌های کلید cache را در بخش [`tool.uv.cache-keys`](https://stableagent.github.io/uv-docs/concepts/reference/settings.md#cache-keys) اضافه کنید که هم مسیرهای فایل و هم هش‌های کامیت Git را پوشش می‌دهد. تنظیم [`tool.uv.cache-keys`](https://stableagent.github.io/uv-docs/concepts/reference/settings.md#cache-keys) مقادیر پیش‌فرض را جایگزین می‌کند، پس هر فایل لازم (مانند `pyproject.toml`) باید همچنان در کلیدهای cache تعریف‌شده توسط کاربر گنجانده شود.

برای مثال، اگر یک project، dependencyها را در `pyproject.toml` مشخص کند اما برای مدیریت نسخهٔ خود از [`setuptools-scm`](https://pypi.org/project/setuptools-scm/) استفاده کند و در نتیجه هر زمان که هش کامیت یا dependencyها تغییر کنند باید دوباره بیلد شود، می‌توانید موارد زیر را به `pyproject.toml` آن project اضافه کنید:

pyproject.toml

```
[tool.uv]
cache-keys = [{ file = "pyproject.toml" }, { git = { commit = true } }]
```

اگر metadata پویای شما اطلاعاتی از مجموعهٔ تگ‌های Git را در بر می‌گیرد، می‌توانید کلید cache را گسترش دهید تا تگ‌ها را هم شامل شود:

pyproject.toml

```
[tool.uv]
cache-keys = [{ file = "pyproject.toml" }, { git = { commit = true, tags = true } }]
```

به‌همین ترتیب، اگر یک project برای پرکردن dependencyهای خود از یک `requirements.txt` می‌خواند، می‌توانید موارد زیر را به `pyproject.toml` آن project اضافه کنید:

pyproject.toml

```
[tool.uv]
cache-keys = [{ file = "pyproject.toml" }, { file = "requirements.txt" }]
```

برای کلیدهای `file`، globها پشتیبانی می‌شوند و از نحو crate [`glob`](https://docs.rs/glob/0.3.1/glob/struct.Pattern.html) پیروی می‌کنند. برای مثال، برای بی‌اعتبارکردن cache هر زمان که یک فایل `.toml` در پوشهٔ project یا هر یک از زیرپوشه‌های آن تغییر کند، از موارد زیر استفاده کنید:

pyproject.toml

```
[tool.uv]
cache-keys = [{ file = "**/*.toml" }]
```

Note

globها می‌توانند پرهزینه باشند، زیرا ممکن است uv برای تعیین اینکه آیا فایلی تغییر کرده است یا نه، نیاز به پیمایش پوشه‌های بزرگ یا عمیقاً تو در تو داشته باشد.

به‌همین ترتیب، اگر یک project به یک environment variable وابسته باشد، می‌توانید موارد زیر را به `pyproject.toml` آن project اضافه کنید تا هر زمان که environment variable تغییر کند، cache بی‌اعتبار شود:

pyproject.toml

```
[tool.uv]
cache-keys = [{ file = "pyproject.toml" }, { env = "MY_ENV_VAR" }]
```

در نهایت، برای بی‌اعتبارکردن یک project هر زمان که یک پوشهٔ خاص (مانند `src`) ساخته یا حذف شود، موارد زیر را به `pyproject.toml` آن project اضافه کنید:

pyproject.toml

```
[tool.uv]
cache-keys = [{ file = "pyproject.toml" }, { dir = "src" }]
```

توجه کنید که کلید `dir` فقط تغییرات خود پوشه را دنبال می‌کند و تغییرات دلخواهِ داخل پوشه را دنبال نمی‌کند.

به‌عنوان راه فرار، اگر یک project از metadata `dynamic` استفاده می‌کند که در `tool.uv.cache-keys` پوشش داده نشده است، می‌توانید با اضافه‌کردن project به فهرست `tool.uv.reinstall-package`، به uv دستور دهید که آن را *همیشه* دوباره بیلد و نصب کند:

pyproject.toml

```
[tool.uv]
reinstall-package = ["my-package"]
```

این کار uv را وادار می‌کند که `my-package` را در هر اجرا دوباره بیلد و نصب کند، صرف‌نظر از اینکه فایل `pyproject.toml`، `setup.py` یا `setup.cfg` آن package تغییر کرده باشد یا نه.

## [امنیت cache](#cache-safety)

اجرای هم‌زمان چند دستور uv امن است، حتی روی یک virtual environment. cache uv از چند خواننده و نویسندهٔ هم‌زمان پشتیبانی می‌کند. uv هنگام نصب، یک قفل مبتنی بر فایل روی virtual environment هدف اعمال می‌کند تا از تغییرات هم‌زمان در فرآیندهای مختلف جلوگیری کند.

تازه‌سازی‌های cache HTTP که قطع یا هم‌پوشانی شده‌اند، می‌توانند ورودی‌های تکی cache را بی‌اعتبار کنند. uv به‌روزرسانی‌های ناقصِ سیاست را تشخیص می‌دهد و به‌جای استفاده از ورودی نامعتبر، پاسخ را دوباره دانلود می‌کند. با `--offline`، یک ورودیِ آسیب‌دیده تا زمانی که بتوان آن را به‌صورت آنلاین تازه‌سازی کرد، در دسترس نیست.

توجه کنید که تغییر مستقیم cache *هرگز* امن نیست (مثلاً با حذف یک فایل یا پوشه).

## [پاک‌کردن cache](#clearing-the-cache)

uv چند سازوکار مختلف برای حذف ورودی‌ها از cache ارائه می‌دهد:

- `uv cache clean` *همهٔ* ورودی‌های cache را از پوشهٔ cache حذف می‌کند و آن را کاملاً پاک می‌کند. پوشه و فایل قفل آن باقی می‌مانند تا فرآیندهای دیگر uv بتوانند cache را به‌صورت امن به اشتراک بگذارند.
- `uv cache clean ruff` همهٔ ورودی‌های cache مربوط به package `ruff` را حذف می‌کند که برای بی‌اعتبارکردن cache یک package تکی یا مجموعهٔ محدودی از packageها مفید است.
- `uv cache prune` همهٔ ورودی‌های cache *استفاده‌نشده* و همهٔ environmentهای متمرکز project را حذف می‌کند. برای مثال، پوشهٔ cache ممکن است شامل ورودی‌هایی باشد که در نسخه‌های قبلی uv ساخته شده‌اند و دیگر لازم نیستند و می‌توان آن‌ها را به‌صورت امن حذف کرد. environmentهای متمرکز project در صورت نیاز دوباره ساخته می‌شوند. اجرای دوره‌ای `uv cache prune` برای تمیز نگه‌داشتن پوشهٔ cache امن است.

به‌طور پیش‌فرض، پاک‌سازی cache، فضای دیسک بازیابی‌شده را تخمین می‌زند. برای تخمین دقیق‌تری که hardlinkها و کلون‌های copy-on-write را در نظر می‌گیرد، [قابلیت پیش‌نمایش](https://stableagent.github.io/uv-docs/concepts/preview/index.md) `cache-physical-space` را فعال کنید:

```
$ uv cache clean --preview-features cache-physical-space
```

اگر اندازهٔ تخصیص‌یافتهٔ یک ورودی قابل اندازه‌گیری نباشد، مانند یک extent فشرده در Btrfs، uv یک حد پایین برای فضای بازیابی‌شده از ورودی‌های باقی‌مانده گزارش می‌کند. این قابلیت پیش‌نمایش در حال حاضر در macOS و Linux پشتیبانی می‌شود؛ platformهای دیگر همچنان تخمین درشت‌تری از فضای بازیابی‌شده گزارش می‌کنند.

uv عملیات تغییر‌دهندهٔ cache را در حالی که دستورهای دیگر uv در حال اجرا هستند، مسدود می‌کند. به‌طور پیش‌فرض، آن دستورهای `uv cache` یک مهلت ۵ دقیقه‌ای برای منتظر ماندنِ پایان فرآیندهای دیگر uv دارند تا از بن‌بست جلوگیری شود. این مهلت را می‌توان با [`UV_LOCK_TIMEOUT`](https://stableagent.github.io/uv-docs/concepts/reference/environment.md#uv_lock_timeout) تغییر داد. در مواردی که مشخص است هیچ فرآیند دیگر uv از cache نمی‌خواند یا در آن نمی‌نویسد، می‌توان از `--force` برای نادیده‌گرفتن قفل استفاده کرد.

## [cache کردن در یکپارچه‌سازی پیوسته](#caching-in-continuous-integration)

معمول است که artifactهای نصب package در environmentهای یکپارچه‌سازی پیوسته (مانند GitHub Actions یا GitLab CI) cache شوند تا اجراهای بعدی سریع‌تر شوند.

به‌طور پیش‌فرض، uv هم wheelهایی را که از منبع می‌سازد و هم wheelهای از پیش ساخته‌شده‌ای را که مستقیماً دانلود می‌کند، cache می‌کند تا نصب package با کارایی بالا ممکن شود.

با این حال، در environmentهای یکپارچه‌سازی پیوسته، نگه‌داشتن wheelهای از پیش ساخته‌شده ممکن است نامطلوب باشد. با uv، مشخص می‌شود که اغلب سریع‌تر است که wheelهای از پیش ساخته‌شده را از cache *حذف* کنیم (و در عوض در هر اجرا آن‌ها را دوباره از registry دانلود کنیم). از سوی دیگر، cache کردن wheelهایی که از منبع ساخته می‌شوند معمولاً ارزش دارد، زیرا فرآیند ساخت wheel می‌تواند پرهزینه باشد، به‌ویژه برای moduleهای افزونه‌ای.

برای پشتیبانی از این راهبرد cache کردن، uv یک دستور `uv cache prune --ci` ارائه می‌دهد که همهٔ wheelهای از پیش ساخته‌شده و distributionهای منبعِ بازشده را از cache حذف می‌کند، اما wheelهایی را که از منبع ساخته شده‌اند نگه می‌دارد. توصیه می‌کنیم `uv cache prune --ci` را در پایان job یکپارچه‌سازی پیوستهٔ خود اجرا کنید تا بیشترین کارایی cache تضمین شود. برای مثال، [راهنمای یکپارچه‌سازی GitHub](https://stableagent.github.io/uv-docs/guides/integration/github/#caching) را ببینید.

## [پوشهٔ cache](#cache-directory)

uv پوشهٔ cache را به ترتیب زیر تعیین می‌کند:

1. یک پوشهٔ cache موقت، اگر `--no-cache` درخواست شده باشد.
1. پوشهٔ cache مشخصی که از طریق `--cache-dir`، `UV_CACHE_DIR` یا [`tool.uv.cache-dir`](https://stableagent.github.io/uv-docs/concepts/reference/settings.md#cache-dir) مشخص شده است.
1. یک پوشهٔ cache مناسب سیستم، مثلاً `$XDG_CACHE_HOME/uv` یا `$HOME/.cache/uv` در Unix و `%LOCALAPPDATA%\uv\cache` در Windows

Note

uv *همیشه* به یک پوشهٔ cache نیاز دارد. وقتی `--no-cache` درخواست شود، uv همچنان از یک cache موقت برای به‌اشتراک‌گذاری داده‌ها در همان فراخوانیِ تکی استفاده می‌کند.

در بیشتر موارد، باید به‌جای `--no-cache` از `--refresh` استفاده کرد، زیرا cache را برای عملیات‌های بعدی به‌روز می‌کند اما از cache نمی‌خواند.

برای بهترین کارایی، پوشهٔ cache را در همان سیستم فایلِ environment Python قرار دهید که uv روی آن کار می‌کند. در غیر این صورت، uv نمی‌تواند فایل‌ها را از cache به environment پیوند دهد و باید به عملیات‌های کپیِ کندتر برگردد.

## [نسخه‌بندی cache](#cache-versioning)

cache uv از تعدادی bucket تشکیل شده است (مثلاً یک bucket برای wheelها، یک bucket برای distributionهای منبع، یک bucket برای مخزن‌های Git و غیره). هر bucket نسخه‌بندی شده است، به‌طوری که اگر یک نسخه شامل یک تغییر ناسازگار در قالب cache باشد، uv تلاش نمی‌کند از یک bucket ناسازگار cache بخواند یا در آن بنویسد.

برای مثال، uv 0.4.13 شامل یک تغییر ناسازگار در bucket اصلی metadata بود. به همین دلیل، نسخهٔ bucket از v12 به v13 افزایش یافت. در یک نسخهٔ cache، تضمین می‌شود که تغییرات هم سازگار با نسخه‌های بعدی و هم سازگار با نسخه‌های قبلی باشند.

از آنجا که تغییرات در قالب cache با تغییرات در نسخهٔ cache همراه است، چند نسخهٔ uv می‌توانند به‌صورت امن از یک پوشهٔ cache بخوانند و در آن بنویسند. با این حال، اگر نسخهٔ cache بین یک جفت مشخص از نسخه‌های uv تغییر کرده باشد، آن نسخه‌ها ممکن است نتوانند ورودی‌های cache زیرینِ یکسانی را به اشتراک بگذارند.

برای مثال، استفاده از یک cache مشترک تکی برای uv 0.4.12 و uv 0.4.13 امن است، هرچند خود cache ممکن است به دلیل تغییر نسخهٔ cache، ورودی‌های تکراری در bucket اصلی metadata داشته باشد.
