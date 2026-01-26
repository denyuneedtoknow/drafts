# Вирішення помилки SSL Handshake Failure в Cursor IDE

## Опис проблеми

```
[internal] 1357210710720:error:10000410:SSL routines:OPENSSL_internal:SSLV3_ALERT_HANDSHAKE_FAILURE:../../third_party/boringssl/src/ssl/tls_record.cc:486:SSL alert number 40
```

Ця помилка виникає, коли Cursor IDE не може встановити безпечне SSL/TLS з'єднання з сервером.

## ⚡ ШВИДКЕ РІШЕННЯ (для українських користувачів)

**Ця проблема відома команді Cursor і переважно впливає на користувачів з українськими IP адресами при увімкненому HTTP/2.**

### Рішення — вимкнути HTTP/2:

1. Відкрийте **Cursor**
2. Перейдіть в **Settings** (Cmd + , на Mac або Ctrl + , на Windows)
3. Пошукайте **"HTTP/2"**
4. Змініть **HTTP Compatibility Mode** на **HTTP/1.1**
5. **Перезапустіть Cursor**

Після цього чат та інші AI функції повинні працювати!

---

## Можливі причини

1. **HTTP/2 несумісність** (особливо для українських IP адрес) — **найчастіша причина!**
2. **Проксі-сервер або корпоративний firewall** блокує SSL з'єднання
3. **Антивірусне ПЗ** перехоплює SSL трафік
4. **Застарілі налаштування SSL/TLS**
5. **Проблеми з мережевим з'єднанням**
6. **VPN втручається в з'єднання**

## Інші рішення (якщо вимкнення HTTP/2 не допомогло)

### 1. Перевірте мережеве з'єднання

- Переконайтесь, що у вас стабільне інтернет-з'єднання
- Спробуйте відкрити https://cursor.sh у браузері

### 2. Вимкніть антивірус/firewall тимчасово

Деякі антивіруси (наприклад, Avast, Kaspersky, ESET) можуть перехоплювати SSL трафік. Спробуйте:
- Тимчасово вимкнути антивірус
- Додати Cursor до виключень антивіруса
- Вимкнути "SSL/HTTPS сканування" в налаштуваннях антивіруса

### 3. Налаштування проксі в Cursor

Якщо ви за корпоративним проксі:

1. Відкрийте Cursor
2. Перейдіть до **Settings** → **Proxy**
3. Налаштуйте проксі-сервер:
   - HTTP Proxy
   - HTTPS Proxy
4. Або вимкніть "Proxy Strict SSL"

### 4. Перевірте системні налаштування проксі

**На macOS:**
```bash
# Перегляд поточних налаштувань
networksetup -getwebproxy "Wi-Fi"
networksetup -getsecurewebproxy "Wi-Fi"
```

**На Windows:**
```powershell
# Перегляд налаштувань проксі
netsh winhttp show proxy
```

**На Linux:**
```bash
echo $HTTP_PROXY
echo $HTTPS_PROXY
```

### 5. Очистіть кеш Cursor

**На macOS:**
```bash
rm -rf ~/Library/Application\ Support/Cursor/Cache
rm -rf ~/Library/Application\ Support/Cursor/CachedData
```

**На Windows:**
```powershell
Remove-Item -Recurse -Force "$env:APPDATA\Cursor\Cache"
Remove-Item -Recurse -Force "$env:APPDATA\Cursor\CachedData"
```

**На Linux:**
```bash
rm -rf ~/.config/Cursor/Cache
rm -rf ~/.config/Cursor/CachedData
```

### 6. Встановіть змінні середовища для Node.js SSL

Додайте до вашого профілю оболонки або запустіть перед Cursor:

```bash
# Вимкнути суворе SSL (НЕ рекомендується для production)
export NODE_TLS_REJECT_UNAUTHORIZED=0

# Або вказати шлях до сертифікатів
export NODE_EXTRA_CA_CERTS=/path/to/certificate.pem
```

### 7. Перевстановіть Cursor

1. Видаліть Cursor повністю
2. Очистіть всі залишкові дані (див. розділ 5)
3. Завантажте найновішу версію з https://cursor.sh
4. Встановіть заново

### 8. Перевірте VPN

Якщо ви використовуєте VPN:
- Спробуйте вимкнути VPN
- Або спробуйте інший VPN сервер
- Перевірте налаштування VPN щодо SSL/TLS

### 9. Оновіть системні сертифікати

**На macOS:**
```bash
# Оновіть сертифікати через Homebrew
brew install ca-certificates
```

**На Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install --reinstall ca-certificates
sudo update-ca-certificates
```

**На Windows:**
- Запустіть Windows Update для оновлення кореневих сертифікатів

### 10. Зверніться до підтримки Cursor

Якщо жодне з рішень не допомогло:
1. Зберіть логи: **Help** → **Toggle Developer Tools** → **Console**
2. Створіть issue на https://github.com/getcursor/cursor/issues
3. Або зверніться через https://cursor.sh/support

## Додаткова інформація

- **SSL Alert Number 40** означає `handshake_failure` - сервер і клієнт не змогли узгодити параметри шифрування
- Ця помилка часто пов'язана з мережевим оточенням, а не з самим Cursor

## Корисні посилання

- [Cursor Documentation](https://cursor.sh/docs)
- [Cursor GitHub Issues](https://github.com/getcursor/cursor/issues)
- [OpenSSL Error Codes](https://www.openssl.org/docs/man1.1.1/man3/SSL_get_error.html)
