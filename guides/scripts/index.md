# [اجرای scriptها](#running-scripts)

یک script در Python فایلی است که برای اجرای مستقل در نظر گرفته شده است، مثلاً با `python <script>.py`. استفاده از uv برای اجرای scriptها تضمین می‌کند که dependencyهای script بدون مدیریت دستی environmentها مدیریت شوند.

Note

اگر با environmentهای Python آشنا نیستید: هر نصب Python یک environment دارد که packageها می‌توانند در آن نصب شوند. معمولاً توصیه می‌شود برای جداسازی packageهای موردنیاز هر script، [*virtual* environments](https://docs.python.org/3/library/venv.html) ایجاد کنید. uv به‌طور خودکار virtual environmentها را برای شما مدیریت می‌کند و رویکرد [اعلانی](#declaring-script-dependencies) را برای dependencyها ترجیح می‌دهد.

## [اجرای یک script بدون dependency](#running-a-script-without-dependencies)

اگر script شما dependency ندارد، می‌توانید آن را با `uv run` اجرا کنید:

example.py

```
print("Hello world")
```

```
$ uv run example.py
Hello world
```

به همین ترتیب، اگر script شما به یک module در کتابخانهٔ استاندارد وابسته است، کار دیگری لازم نیست:

example.py

```
import os

print(os.path.expanduser("~"))
```

```
$ uv run example.py
/Users/astral
```

می‌توان به script آرگومان داد:

example.py

```
import sys

print(" ".join(sys.argv[1:]))
```

```
$ uv run example.py test
test

$ uv run example.py hello world!
hello world!
```

همچنین، script شما می‌تواند مستقیماً از stdin خوانده شود:

```
$ echo 'print("hello world!")' | uv run -
```

یا، اگر shell شما از [here-documentها](https://en.wikipedia.org/wiki/Here_document) پشتیبانی می‌کند:

```
uv run - <<EOF
print("hello world!")
EOF
```

توجه کنید که اگر از `uv run` در یک *project* استفاده کنید، یعنی در پوشه‌ای که یک `pyproject.toml` دارد، پیش از اجرای script، project فعلی نصب می‌شود. اگر script شما به project وابسته نیست، برای رد کردن این کار از فلگ `--no-project` استفاده کنید:

```
$ # Note: the `--no-project` flag must be provided _before_ the script name.
$ uv run --no-project example.py
```

برای جزئیات بیشتر دربارهٔ کار در projectها، به [راهنمای projectها](https://stableagent.github.io/uv-docs/guides/projects/index.md) مراجعه کنید.

## [اجرای یک script با dependencyها](#running-a-script-with-dependencies)

وقتی script شما به packageهای دیگری نیاز دارد، آن‌ها باید در environmentای نصب شوند که script در آن اجرا می‌شود. uv ترجیح می‌دهد این environmentها را در صورت نیاز ایجاد کند، به‌جای استفاده از یک virtual environment بلندمدت با dependencyهایی که به‌صورت دستی مدیریت می‌شوند. این کار به اعلان صریح dependencyهای موردنیاز script نیاز دارد. به‌طور کلی، توصیه می‌شود برای اعلان dependencyها از یک [project](https://stableagent.github.io/uv-docs/guides/projects/index.md) یا [inline metadata](#declaring-script-dependencies) استفاده کنید، اما uv از درخواست dependency در هر فراخوانی نیز پشتیبانی می‌کند.

برای مثال، script زیر به `rich` نیاز دارد.

example.py

```
import time
from rich.progress import track

for i in track(range(20), description="For example:"):
    time.sleep(0.05)
```

اگر این script بدون مشخص کردن dependency اجرا شود، با خطا مواجه می‌شود:

```
$ uv run --no-project example.py
Traceback (most recent call last):
  File "/Users/astral/example.py", line 2, in <module>
    from rich.progress import track
ModuleNotFoundError: No module named 'rich'
```

dependency را با گزینهٔ `--with` درخواست کنید:

```
$ uv run --with rich example.py
For example: ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:01
```

اگر به نسخه‌های خاصی نیاز است، می‌توان به dependency درخواستی constraint اضافه کرد:

```
$ uv run --with 'rich>12,<13' example.py
```

با تکرار گزینهٔ `--with` می‌توان چند dependency درخواست کرد.

توجه کنید که اگر `uv run` در یک *project* استفاده شود، این dependencyها *علاوه بر* dependencyهای project لحاظ می‌شوند. برای انصراف از این رفتار، از فلگ `--no-project` استفاده کنید.

## [ایجاد یک script در Python](#creating-a-python-script)

Python به‌تازگی یک قالب استاندارد برای [inline script metadata](https://packaging.python.org/en/latest/specifications/inline-script-metadata/#inline-script-metadata) اضافه کرده است. این قالب امکان انتخاب Python versionها و تعریف dependencyها را فراهم می‌کند. برای مقداردهی اولیهٔ scriptها با inline metadata از `uv init --script` استفاده کنید:

```
$ uv init --script example.py --python 3.12
```

## [اعلان dependencyهای script](#declaring-script-dependencies)

قالب inline metadata امکان می‌دهد dependencyهای یک script در خود script اعلان شوند.

uv افزودن و به‌روزرسانی inline script metadata را برای شما پشتیبانی می‌کند. برای اعلان dependencyهای script از `uv add --script` استفاده کنید:

```
$ uv add --script example.py 'requests<3' 'rich'
```

این کار یک بخش `script` در بالای script اضافه می‌کند که dependencyها را با TOML اعلان می‌کند:

example.py

```
# /// script
# dependencies = [
#   "requests<3",
#   "rich",
# ]
# ///

import requests
from rich.pretty import pprint

resp = requests.get("https://peps.python.org/api/peps.json")
data = resp.json()
pprint([(k, v["title"]) for k, v in data.items()][:10])
```

uv به‌طور خودکار یک environment با dependencyهای لازم برای اجرای script ایجاد می‌کند، مثلاً:

```
$ uv run example.py
[
│   ('1', 'PEP Purpose and Guidelines'),
│   ('2', 'Procedure for Adding New Modules'),
│   ('3', 'Guidelines for Handling Bug Reports'),
│   ('4', 'Deprecation of Standard Modules'),
│   ('5', 'Guidelines for Language Evolution'),
│   ('6', 'Bug Fix Releases'),
│   ('7', 'Style Guide for C Code'),
│   ('8', 'Style Guide for Python Code'),
│   ('9', 'Sample Plaintext PEP Template'),
│   ('10', 'Voting Guidelines')
]
```

Important

هنگام استفاده از inline script metadata، حتی اگر `uv run` در یک [*project*](https://stableagent.github.io/uv-docs/concepts/projects/run/index.md) استفاده شود، dependencyهای project نادیده گرفته می‌شوند. فلگ `--no-project` لازم نیست.

uv به الزامات Python version نیز احترام می‌گذارد:

example.py

```
# /// script
# requires-python = ">=3.12"
# dependencies = []
# ///

# Use some syntax added in Python 3.12
type Point = tuple[float, float]
print(Point)
```

Note

فیلد `dependencies` حتی اگر خالی باشد نیز باید ارائه شود.

`uv run` نسخهٔ موردنیاز Python را جستجو و استفاده می‌کند. اگر Python version نصب نشده باشد، دانلود می‌شود — برای جزئیات بیشتر به مستندات [Python versionها](https://stableagent.github.io/uv-docs/concepts/python-versions/index.md) مراجعه کنید.

## [استفاده از shebang برای ایجاد یک فایل اجرایی](#using-a-shebang-to-create-an-executable-file)

می‌توان یک shebang اضافه کرد تا script بدون استفاده از `uv run` اجرایی شود — این کار اجرای scriptهایی را که در `PATH` شما یا در پوشهٔ فعلی هستند آسان می‌کند.

برای مثال، فایلی به نام `greet` با محتوای زیر ایجاد کنید:

greet

```
#!/usr/bin/env -S uv run --script

print("Hello, world!")
```

مطمئن شوید script شما اجرایی است، مثلاً با `chmod +x greet`، سپس script را اجرا کنید:

```
$ ./greet
Hello, world!
```

اعلان dependencyها در این زمینه نیز پشتیبانی می‌شود، برای مثال:

example

```
#!/usr/bin/env -S uv run --script
#
# /// script
# requires-python = ">=3.12"
# dependencies = ["httpx"]
# ///

import httpx

print(httpx.get("https://example.com"))
```

## [استفاده از indexهای جایگزین package](#using-alternative-package-indexes)

اگر می‌خواهید برای resolve کردن dependencyها از یک [package index](https://stableagent.github.io/uv-docs/concepts/indexes/index.md) جایگزین استفاده کنید، می‌توانید index را با گزینهٔ `--index` ارائه دهید:

```
$ uv add --index "https://example.com/simple" --script example.py 'requests<3' 'rich'
```

این کار داده‌های package را در inline metadata قرار می‌دهد:

```
# [[tool.uv.index]]
# url = "https://example.com/simple"
```

اگر برای دسترسی به package index به احراز هویت نیاز دارید، به مستندات [package index](https://stableagent.github.io/uv-docs/concepts/indexes/index.md) مراجعه کنید.

## [قفل کردن dependencyها](#locking-dependencies)

uv قفل کردن dependencyها برای scriptهای PEP 723 را با قالب فایل `uv.lock` پشتیبانی می‌کند. برخلاف projectها، scriptها باید به‌صورت صریح با `uv lock` قفل شوند:

```
$ uv lock --script example.py
```

اجرای `uv lock --script` یک فایل `.lock` در کنار script ایجاد می‌کند (مثلاً `example.py.lock`).

پس از قفل شدن، عملیات‌های بعدی مانند `uv run --script`، `uv add --script`، `uv export --script` و `uv tree --script` از dependencyهای قفل‌شده دوباره استفاده می‌کنند و در صورت نیاز lockfile را به‌روزرسانی می‌کنند.

اگر چنین lockfileای وجود نداشته باشد، دستورهایی مانند `uv export --script` همچنان طبق انتظار کار می‌کنند، اما lockfile ایجاد نمی‌کنند.

## [بهبود تکرارپذیری](#improving-reproducibility)

علاوه بر قفل کردن dependencyها، uv از یک فیلد `exclude-newer` در بخش `tool.uv` از inline script metadata پشتیبانی می‌کند تا uv را به در نظر گرفتن تنها distributionهایی که پیش از یک تاریخ مشخص منتشر شده‌اند محدود کند. این کار برای بهبود تکرارپذیری script شما هنگام اجرا در زمانی دیگر مفید است.

تاریخ باید به‌صورت یک timestamp به قالب [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339.html) مشخص شود (مثلاً `2006-12-02T02:07:43Z`).

example.py

```
# /// script
# dependencies = [
#   "requests",
# ]
# [tool.uv]
# exclude-newer = "2023-10-16T00:00:00Z"
# ///

import requests

print(requests.__version__)
```

## [استفاده از Python versionهای مختلف](#using-different-python-versions)

uv امکان می‌دهد در هر فراخوانی script، Python versionهای دلخواه درخواست شوند، برای مثال:

example.py

```
import sys

print(".".join(map(str, sys.version_info[:3])))
```

```
$ # Use the default Python version, may differ on your machine
$ uv run example.py
3.12.6
```

```
$ # Use a specific Python version
$ uv run --python 3.10 example.py
3.10.15
```

برای جزئیات بیشتر دربارهٔ درخواست Python versionها، به مستندات [درخواست Python version](https://stableagent.github.io/uv-docs/concepts/python-versions/#requesting-a-version) مراجعه کنید.

## [استفاده از scriptهای GUI](#using-gui-scripts)

در Windows، `uv` script شما را که با پسوند `.pyw` تمام می‌شود با `pythonw` اجرا می‌کند:

example.pyw

```
from tkinter import Tk, ttk

root = Tk()
root.title("uv")
frm = ttk.Frame(root, padding=10)
frm.grid()
ttk.Label(frm, text="Hello World").grid(column=0, row=0)
root.mainloop()
```

```
PS> uv run example.pyw
```

به همین ترتیب، با dependencyها نیز کار می‌کند:

example_pyqt.pyw

```
import sys
from PyQt5.QtWidgets import QApplication, QWidget, QLabel, QGridLayout

app = QApplication(sys.argv)
widget = QWidget()
grid = QGridLayout()

text_label = QLabel()
text_label.setText("Hello World!")
grid.addWidget(text_label)

widget.setLayout(grid)
widget.setGeometry(100, 100, 200, 50)
widget.setWindowTitle("uv")
widget.show()
sys.exit(app.exec_())
```

```
PS> uv run --with PyQt5 example_pyqt.pyw
```

## [گام‌های بعدی](#next-steps)

برای آشنایی بیشتر با `uv run`، به [مرجع دستور](https://stableagent.github.io/uv-docs/guides/reference/cli.md#uv-run) مراجعه کنید.

یا، برای یادگیری [اجرا و نصب toolها](https://stableagent.github.io/uv-docs/guides/tools/index.md) با uv ادامه دهید.
