# [فایل‌های پیکربندی](#configuration-files)

uv از فایل‌های پیکربندی پایدار هم در سطح project و هم در سطح کاربر پشتیبانی می‌کند.

به‌طور مشخص، uv در پوشهٔ جاری یا در نزدیک‌ترین پوشهٔ والد، به‌دنبال فایل `pyproject.toml` یا `uv.toml` می‌گردد.

Note

برای دستورهای `tool` که در سطح کاربر عمل می‌کنند، فایل‌های پیکربندی محلی نادیده گرفته می‌شوند. در عوض، uv فقط از پیکربندی سطح کاربر (مثلاً `~/.config/uv/uv.toml`) و پیکربندی سطح سیستم (مثلاً `/etc/uv/uv.toml`) می‌خواند.

در workspaceها، uv جست‌وجوی خود را از ریشهٔ workspace آغاز می‌کند و هر پیکربندی تعریف‌شده در اعضای workspace را نادیده می‌گیرد. از آنجا که workspace به‌عنوان یک واحد قفل می‌شود، پیکربندی بین همهٔ اعضا مشترک است.

اگر فایل `pyproject.toml` پیدا شود، uv پیکربندی را از جدول `[tool.uv]` می‌خواند. برای مثال، برای تنظیم یک index URL پایدار، موارد زیر را به یک `pyproject.toml` اضافه کنید:

pyproject.toml

```
[[tool.uv.index]]
url = "https://test.pypi.org/simple"
default = true
```

(اگر چنین جدولی وجود نداشته باشد، فایل `pyproject.toml` نادیده گرفته می‌شود و uv به جست‌وجو در سلسله‌مراتب پوشه‌ها ادامه می‌دهد.)

uv همچنین به‌دنبال فایل‌های `uv.toml` می‌گردد که ساختاری یکسان دارند، اما پیشوند `[tool.uv]` را ندارند. برای مثال:

uv.toml

```
[[index]]
url = "https://test.pypi.org/simple"
default = true
```

Note

فایل‌های `uv.toml` بر فایل‌های `pyproject.toml` اولویت دارند، پس اگر هر دو فایل `uv.toml` و `pyproject.toml` در یک پوشه وجود داشته باشند، پیکربندی از `uv.toml` خوانده می‌شود و بخش `[tool.uv]` در `pyproject.toml` همراه نادیده گرفته می‌شود.

uv همچنین فایل‌های پیکربندی `uv.toml` را در [پوشه‌های پیکربندی](https://stableagent.github.io/uv-docs/reference/storage/#configuration-directories) سطح کاربر و سطح سیستم پیدا می‌کند؛ مثلاً پیکربندی سطح کاربر در `~/.config/uv/uv.toml` در macOS و Linux یا `%APPDATA%\uv\uv.toml` در Windows، و پیکربندی سطح سیستم در `/etc/uv/uv.toml` در macOS و Linux یا `%PROGRAMDATA%\uv\uv.toml` در Windows.

Important

فایل‌های پیکربندی سطح کاربر و سطح سیستم نمی‌توانند از قالب `pyproject.toml` استفاده کنند.

اگر فایل‌های پیکربندی سطح project و سطح کاربر و سطح سیستم پیدا شوند، تنظیمات ادغام می‌شوند؛ به‌این صورت که پیکربندی سطح project بر پیکربندی سطح کاربر اولویت دارد و پیکربندی سطح کاربر بر پیکربندی سطح سیستم اولویت دارد. (اگر چند فایل پیکربندی سطح سیستم پیدا شوند، مثلاً هم در `/etc/uv/uv.toml` و هم در `$XDG_CONFIG_DIRS/uv/uv.toml`، فقط اولین فایلِ پیدا‌شده استفاده می‌شود و XDG اولویت دارد.)

برای مثال، اگر یک رشته، عدد یا مقدار بولی در هر دو جدول پیکربندی سطح project و سطح کاربر وجود داشته باشد، مقدار سطح project استفاده می‌شود و مقدار سطح کاربر نادیده گرفته می‌شود. اگر یک آرایه در هر دو جدول وجود داشته باشد، آرایه‌ها به هم متصل می‌شوند و تنظیمات سطح project در آرایهٔ ادغام‌شده زودتر ظاهر می‌شوند.

تنظیماتی که از طریق environment variableها ارائه می‌شوند، بر پیکربندی پایدار اولویت دارند و تنظیماتی که از طریق خط دستور ارائه می‌شوند، بر هر دو اولویت دارند.

uv یک آرگومان خط دستور `--no-config` می‌پذیرد که هنگام ارائه، کشف هرگونه پیکربندی پایدار را غیرفعال می‌کند.

uv همچنین یک آرگومان خط دستور `--config-file` می‌پذیرد که مسیری به یک `uv.toml` را می‌گیرد تا به‌عنوان فایل پیکربندی استفاده شود. هنگام ارائه، این فایل به‌جای *هر* فایل پیکربندیِ کشف‌شده‌ای استفاده می‌شود (مثلاً پیکربندی سطح کاربر نادیده گرفته می‌شود).

## [تنظیمات](#settings)

برای فهرست تنظیمات موجود، [مرجع تنظیمات](https://stableagent.github.io/uv-docs/concepts/reference/settings.md) را ببینید.

## [فایل‌های environment variable](#environment-variable-files)

`uv run` می‌تواند environment variableها را از فایل‌های dotenv (مثلاً `.env`، `.env.local`، `.env.development`) بارگذاری کند؛ این قابلیت با crate [`dotenvy`](https://github.com/allan2/dotenvy) پیاده‌سازی شده است.

برای بارگذاری یک فایل `.env` از یک مکان مشخص، environment variable `UV_ENV_FILE` را تنظیم کنید یا فلگ `--env-file` را به `uv run` بدهید.

برای مثال، برای بارگذاری environment variableها از یک فایل `.env` در پوشهٔ کاری جاری:

```
$ echo "MY_VAR='Hello, world!'" > .env
$ uv run --env-file .env -- python -c 'import os; print(os.getenv("MY_VAR"))'
Hello, world!
```

فلگ `--env-file` را می‌توان چند بار ارائه کرد و فایل‌های بعدی، مقادیر تعریف‌شده در فایل‌های قبلی را بازنویسی می‌کنند. برای ارائهٔ چند فایل از طریق environment variable `UV_ENV_FILE`، مسیرها را با فاصله از هم جدا کنید (مثلاً `UV_ENV_FILE="/path/to/file1 /path/to/file2"`).

برای غیرفعال‌کردن بارگذاری dotenv (مثلاً برای بازنویسی `UV_ENV_FILE` یا آرگومان خط دستور `--env-file`)، environment variable `UV_NO_ENV_FILE` را روی `1` تنظیم کنید یا فلگ `--no-env-file` را به `uv run` بدهید.

اگر یک متغیر هم در environment و هم در یک فایل `.env` تعریف شده باشد، مقدار environment اولویت دارد.

## [پیکربندی رابط pip](#configuring-the-pip-interface)

یک بخش اختصاصی [`[tool.uv.pip]`](https://stableagent.github.io/uv-docs/concepts/reference/settings.md#pip) برای پیکربندی *فقط* رابط خط دستور `uv pip` ارائه شده است. تنظیمات این بخش روی دستورهای `uv` خارج از فضای نام `uv pip` اعمال نمی‌شوند. با این حال، بسیاری از تنظیمات این بخش در فضای نام سطح بالا معادل‌هایی دارند که *روی* رابط `uv pip` اعمال می‌شوند، مگر اینکه با مقداری در بخش `uv.pip` بازنویسی شوند.

تنظیمات `uv.pip` طوری طراحی شده‌اند که به رابط pip نزدیک باشند و جداگانه اعلام شده‌اند تا سازگاری حفظ شود و در عین حال تنظیمات سراسری بتوانند از طراحی‌های جایگزین استفاده کنند (مثلاً `--no-build`).

به‌عنوان مثال، تنظیم `index-url` در بخش `[tool.uv.pip]`، مانند `pyproject.toml` زیر، فقط روی زیردستورهای `uv pip` اثر می‌گذارد (مثلاً `uv pip install`، اما نه `uv sync`، `uv lock` یا `uv run`):

pyproject.toml

```
[tool.uv.pip]
index-url = "https://test.pypi.org/simple"
```
