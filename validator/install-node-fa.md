# نصب نود PGB

این راهنما مراحل آماده‌سازی سرور لینوکس، نصب فایل اجرایی رسمی نود PGB و دریافت فایل مشخصات زنجیره شبکه آزمایشی پرشین گلف بلاکچین را توضیح می‌دهد.

[صفحه اصلی مستندات فارسی](../README-fa.md)

## ۱. پیش‌نیازهای سرور

محیط پیشنهادی:

- Ubuntu Server 24.04 LTS
- معماری ۶۴ بیتی x86_64
- دسترسی SSH
- اتصال پایدار اینترنت
- فضای ذخیره‌سازی کافی برای همگام‌سازی بلاکچین

## ۲. اتصال به سرور

با استفاده از SSH به سرور اوبونتو متصل شوید:

```bash
ssh root@YOUR_SERVER_IP
```

به‌جای `YOUR_SERVER_IP` آدرس IP عمومی سرور خود را وارد کنید.

## ۳. به‌روزرسانی سرور و نصب پیش‌نیازها

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y wget ca-certificates coreutils
```

## ۴. ایجاد پوشه‌های PGB

```bash
sudo mkdir -p /opt/pgb/bin
sudo mkdir -p /etc/pgb
sudo mkdir -p /var/lib/pgb
```

| مسیر | کاربرد |
|---|---|
| `/opt/pgb/bin` | نگهداری فایل اجرایی نود |
| `/etc/pgb` | تنظیمات شبکه و فایل Chain Spec |
| `/var/lib/pgb` | پایگاه داده بلاکچین و اطلاعات نود |

## ۵. دانلود فایل اجرایی رسمی نود PGB

فایل اجرایی نود را مستقیماً از نسخه منتشرشده در گیت‌هاب رسمی پروژه دانلود کنید:

```bash
sudo wget https://github.com/PGBOfficial/persian-gulf-blockchain/releases/download/testnet-v1.0.0/pgb-node -O /opt/pgb/bin/pgb-node
```

## ۶. دانلود فایل رسمی مشخصات زنجیره تست‌نت

```bash
sudo wget https://github.com/PGBOfficial/persian-gulf-blockchain/releases/download/testnet-v1.0.0/pgb-testnet.json -O /etc/pgb/pgb-testnet.json
```

فایل‌های شبکه را فقط از مخازن رسمی پروژه PGB دانلود کنید.

## ۷. بررسی صحت فایل‌های دانلودشده

برای بررسی SHA256 فایل اجرایی نود، دستور زیر را اجرا کنید:

```bash
sha256sum /opt/pgb/bin/pgb-node
```

مقدار مورد انتظار:

```text
5ec66aa60ff4df56be96126f0b191bb5b1306d345286fc16b8421fd24595dd4d
```

برای بررسی SHA256 فایل مشخصات زنجیره، دستور زیر را اجرا کنید:

```bash
sha256sum /etc/pgb/pgb-testnet.json
```

مقدار مورد انتظار:

```text
b7ee39a857d80874d2e0ea86f172fe7edf0fc5c112a4dd9bb023a93dbc80362c
```

همچنین می‌توانید با دستورات زیر صحت هر دو فایل را به‌صورت خودکار بررسی کنید:

```bash
echo "5ec66aa60ff4df56be96126f0b191bb5b1306d345286fc16b8421fd24595dd4d  /opt/pgb/bin/pgb-node" | sha256sum -c -

echo "b7ee39a857d80874d2e0ea86f172fe7edf0fc5c112a4dd9bb023a93dbc80362c  /etc/pgb/pgb-testnet.json" | sha256sum -c -
```

نتیجه هر دو دستور باید `OK` باشد.

در صورت عدم تطابق، مراحل نصب را متوقف کرده و فایل موردنظر را مجدداً از منبع رسمی دانلود کنید.

تطابق SHA256 نشان می‌دهد فایل دانلودشده با مقدار مرجع منتشرشده مطابقت دارد، اما به‌تنهایی گواهی مستقل امنیت نرم‌افزار نیست.

## ۸. فعال‌سازی مجوز اجرای نود

پس از تأیید صحت هر دو فایل، دستور زیر را اجرا کنید:

```bash
sudo chmod +x /opt/pgb/bin/pgb-node
```

## ۹. بررسی نصب نود PGB

```bash
/opt/pgb/bin/pgb-node --version
```

در صورت نصب موفق، نسخه نود PGB بدون خطا نمایش داده می‌شود.

## ۱۰. پایان مراحل نصب

فایل‌ها و مسیرهای زیر باید روی سرور موجود باشند:

```text
/opt/pgb/bin/pgb-node
/etc/pgb/pgb-testnet.json
/var/lib/pgb/
```

اکنون فایل اجرایی نود و فایل رسمی مشخصات زنجیره تست‌نت نصب شده‌اند.

برای ادامه، به مستندات تنظیم و راه‌اندازی نود مراجعه کنید.

نصب نود به‌تنهایی باعث شروع همگام‌سازی بلاکچین یا ثبت نود به‌عنوان ولیداتور نمی‌شود.

## منابع رسمی پروژه

- [وب‌سایت رسمی PGB](https://persiangulfchain.com)
- [اکسپلورر رسمی شبکه](https://explorer.persiangulfchain.com)
- [نسخه‌های رسمی منتشرشده شبکه](https://github.com/PGBOfficial/persian-gulf-blockchain/releases)
- [مستندات رسمی PGB](https://github.com/PGBOfficial/PGB-Docs)

---

**Persian Gulf Blockchain | PGB**

**راهنمای نصب نود شبکه آزمایشی عمومی**
