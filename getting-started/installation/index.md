# [نصب uv](#installing-uv)

## [روش‌های نصب](#installation-methods)

uv را با installer های مستقل ما یا package manager دلخواه خود نصب کنید.

### [نصب‌کنندهٔ مستقل](#standalone-installer)

uv یک installer مستقل برای دانلود و نصب uv ارائه می‌دهد:

از `curl` برای دانلود script استفاده کنید و آن را با `sh` اجرا کنید:

```
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

اگر سیستم شما `curl` ندارد، می‌توانید از `wget` استفاده کنید:

```
$ wget -qO- https://astral.sh/uv/install.sh | sh
```

با گنجاندن version موردنظر در URL، یک version مشخص درخواست کنید:

```
$ curl -LsSf https://astral.sh/uv/0.13.9/install.sh | sh
```

از `irm` برای دانلود script استفاده کنید و آن را با `iex` اجرا کنید:

```
PS> powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

تغییر [execution policy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4#powershell-execution-policies) امکان اجرای یک script از اینترنت را می‌دهد.

با گنجاندن version موردنظر در URL، یک version مشخص درخواست کنید:

```
PS> powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/0.13.9/install.ps1 | iex"
```

Tip

می‌توانید script نصب را پیش از استفاده بررسی کنید:

```
$ curl -LsSf https://astral.sh/uv/install.sh | less
```

```
PS> powershell -c "irm https://astral.sh/uv/install.ps1 | more"
```

همچنین، می‌توانید installer یا binary ها را مستقیم از [GitHub](#github-releases) دانلود کنید.

برای جزئیات سفارشی‌سازی نصب uv خود، مستندات مرجع [installer](https://stableagent.github.io/uv-docs/reference/installer/index.md) را ببینید.

### [PyPI](#pypi)

برای راحتی، uv در [PyPI](https://pypi.org/project/uv/) منتشر شده است.

اگر از PyPI نصب می‌کنید، توصیه می‌کنیم uv را در یک environment مجزا نصب کنید؛ مثلاً با `pipx`:

```
$ pipx install uv
```

با این حال، می‌توان از `pip` هم استفاده کرد:

```
$ pip install uv
```

Note

uv با distribution های ازپیش‌ساخته‌شده (wheel) برای platform های زیادی عرضه می‌شود؛ اگر برای یک platform مشخص wheel در دسترس نباشد، uv از source ساخته می‌شود که به یک Rust toolchain نیاز دارد. برای جزئیات ساخت uv از source، [راهنمای راه‌اندازی مشارکت](https://github.com/astral-sh/uv/blob/main/CONTRIBUTING.md#setup) را ببینید.

### [Homebrew](#homebrew)

uv در package های اصلی Homebrew در دسترس است.

```
$ brew install uv
```

### [MacPorts](#macports)

uv از طریق [MacPorts](https://ports.macports.org/port/uv/) در دسترس است.

```
$ sudo port install uv
```

### [WinGet](#winget)

uv از طریق [WinGet](https://winstall.app/apps/astral-sh.uv) در دسترس است.

```
$ winget install --id=astral-sh.uv  -e
```

### [Scoop](#scoop)

uv از طریق [Scoop](https://scoop.sh/#/apps?q=uv) در دسترس است.

```
$ scoop install main/uv
```

### [Docker](#docker)

uv یک image Docker در [`ghcr.io/astral-sh/uv`](https://github.com/astral-sh/uv/pkgs/container/uv) ارائه می‌دهد.

برای جزئیات بیشتر، راهنمای ما دربارهٔ [استفاده از uv در Docker](https://stableagent.github.io/uv-docs/guides/integration/docker/index.md) را ببینید.

### [GitHub Releases](#github-releases)

artifact های انتشار uv را می‌توان مستقیم از [GitHub Releases](https://github.com/astral-sh/uv/releases) دانلود کرد.

هر صفحهٔ انتشار شامل binary هایی برای همهٔ platform های پشتیبانی‌شده و همچنین دستورالعمل‌هایی برای استفاده از installer مستقل از طریق `github.com` به‌جای `astral.sh` است.

### [Cargo](#cargo)

uv از طریق [crates.io](https://crates.io) در دسترس است.

```
$ cargo install --locked uv
```

Note

این روش uv را از source می‌سازد که به یک Rust toolchain سازگار نیاز دارد.

## [به‌روزرسانی uv](#upgrading-uv)

وقتی uv با installer مستقل نصب شده باشد، می‌تواند در صورت نیاز خودش را به‌روز کند:

```
$ uv self update
```

Tip

به‌روزرسانی uv، installer را دوباره اجرا می‌کند و می‌تواند profile های shell شما را تغییر دهد. برای غیرفعال کردن این رفتار، `UV_NO_MODIFY_PATH=1` را تنظیم کنید.

وقتی روش نصب دیگری استفاده شود، به‌روزرسانی خودکار غیرفعال است. به‌جای آن از روش ارتقای package manager استفاده کنید؛ مثلاً با `pip`:

```
$ pip install --upgrade uv
```

## [تکمیل خودکار shell](#shell-autocompletion)

Tip

می‌توانید `echo $SHELL` را اجرا کنید تا shell خود را مشخص کنید.

برای فعال کردن تکمیل خودکار shell برای دستورهای uv، یکی از موارد زیر را اجرا کنید:

```
echo 'eval "$(uv generate-shell-completion bash)"' >> ~/.bashrc
```

```
echo 'eval "$(uv generate-shell-completion zsh)"' >> ~/.zshrc
```

```
echo 'uv generate-shell-completion fish | source' > ~/.config/fish/completions/uv.fish
```

```
echo 'eval (uv generate-shell-completion elvish | slurp)' >> ~/.elvish/rc.elv
```

```
if (!(Test-Path -Path $PROFILE)) {
  New-Item -ItemType File -Path $PROFILE -Force
}
Add-Content -Path $PROFILE -Value '(& uv generate-shell-completion powershell) | Out-String | Invoke-Expression'
```

برای فعال کردن تکمیل خودکار shell برای uvx، یکی از موارد زیر را اجرا کنید:

```
echo 'eval "$(uvx --generate-shell-completion bash)"' >> ~/.bashrc
```

```
echo 'eval "$(uvx --generate-shell-completion zsh)"' >> ~/.zshrc
```

```
echo 'uvx --generate-shell-completion fish | source' > ~/.config/fish/completions/uvx.fish
```

```
echo 'eval (uvx --generate-shell-completion elvish | slurp)' >> ~/.elvish/rc.elv
```

```
if (!(Test-Path -Path $PROFILE)) {
  New-Item -ItemType File -Path $PROFILE -Force
}
Add-Content -Path $PROFILE -Value '(& uvx --generate-shell-completion powershell) | Out-String | Invoke-Expression'
```

سپس shell را دوباره راه‌اندازی کنید یا فایل پیکربندی shell را source کنید.

## [حذف نصب](#uninstallation)

اگر نیاز دارید uv را از سیستم خود حذف کنید، این مراحل را دنبال کنید:

1. پاک کردن داده‌های ذخیره‌شده (اختیاری):

   ```
   $ uv cache clean
   $ rm -r "$(uv python dir)"
   $ rm -r "$(uv tool dir)"
   ```

   Tip

   پیش از حذف binary ها، شاید بخواهید داده‌هایی را که uv ذخیره کرده است حذف کنید. برای جزئیات محل ذخیرهٔ داده‌ها توسط uv، [مرجع storage](https://stableagent.github.io/uv-docs/reference/storage/index.md) را ببینید.

1. binary های uv و uvx و uvw را حذف کنید:

   ```
   $ rm ~/.local/bin/uv ~/.local/bin/uvx
   ```

   ```
   PS> rm $HOME\.local\bin\uv.exe
   PS> rm $HOME\.local\bin\uvx.exe
   PS> rm $HOME\.local\bin\uvw.exe
   ```

   Note

   پیش از 0.5.0، uv در `~/.cargo/bin` نصب می‌شد. برای حذف نصب، می‌توان binary ها را از آنجا حذف کرد. ارتقا از یک version قدیمی‌تر، binary ها را به‌صورت خودکار از `~/.cargo/bin` حذف نمی‌کند.

## [قدم‌های بعدی](#next-steps)

[قدم‌های اول](https://stableagent.github.io/uv-docs/getting-started/first-steps/index.md) را ببینید یا مستقیم به [راهنماها](https://stableagent.github.io/uv-docs/guides/index.md) بروید تا استفاده از uv را شروع کنید.
