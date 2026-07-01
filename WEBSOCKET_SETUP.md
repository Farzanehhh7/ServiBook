# ServiBook — راهنمای اجرای محلی (با WebSocket)

## نکته مهم درباره اجرا

این پروژه از Django Channels برای اعلان لحظه‌ای (WebSocket) استفاده می‌کند.
به همین دلیل **نمی‌توان** فقط با `python manage.py runserver` اجرا کرد —
چون سرور توسعه‌ی پیش‌فرض Django از پروتکل WebSocket پشتیبانی نمی‌کند.

به‌جای آن باید با **Daphne** (که به‌صورت ASGI کار می‌کند) اجرا شود.

---

## نصب

```bash
cd servibook
pip install -r requirements.txt
```

پکیج‌های جدید اضافه‌شده برای WebSocket:
- `channels==4.3.2`
- `daphne==4.1.2`

---

## مایگریشن و اجرا

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

### اجرای سرور (با پشتیبانی WebSocket)

```bash
daphne -p 8000 servibook.asgi:application
```

به‌جای:
```bash
python manage.py runserver   # ❌ این WebSocket را پشتیبانی نمی‌کند
```

> اگر در حین توسعه نیاز به auto-reload دارید، می‌توانید موقتاً با
> `python manage.py runserver` کار کنید — API های معمولی REST درست کار
> می‌کنند، فقط مسیر `/ws/notifications/` پاسخ نمی‌دهد.

---

## تست اتصال WebSocket (بدون Frontend)

برای اطمینان از کارکرد صحیح، می‌توانید با کتابخانه‌ی `websocket-client` تست بگیرید:

```bash
pip install websocket-client --break-system-packages
```

```python
import websocket

# اول از /api/auth/login/ یک access token بگیرید
token = "your_access_token_here"

ws = websocket.create_connection(
    f"ws://localhost:8000/ws/notifications/?token={token}"
)
print(ws.recv())  # باید پیام connection_established دریافت کنید
ws.close()
```

---

## اجرای تست‌ها (شامل تست‌های WebSocket)

```bash
python -m pytest tests/ -v
```

تست‌های WebSocket (`tests/test_websocket.py`) به‌صورت async با
`channels.testing.WebsocketCommunicator` اجرا می‌شوند و نیازی به
اجرای واقعی سرور ندارند.

---

## ساختار اضافه‌شده برای WebSocket

```
servibook/
├── servibook/
│   ├── asgi.py              ← مسیریابی HTTP + WebSocket
│   └── settings.py          ← CHANNEL_LAYERS (In-Memory)
└── apps/bookings/
    ├── consumers.py         ← NotificationConsumer
    ├── routing.py           ← websocket_urlpatterns
    ├── middleware.py        ← احراز هویت JWT برای WebSocket
    └── signals.py           ← broadcast لحظه‌ای بعد از ساخت Notification
```

---

## نحوه کار (خلاصه معماری)

```
Customer رزرو می‌کند
        │
        ▼
Django signal (signals.py) فعال می‌شود
        │
        ├─→ Notification در دیتابیس ذخیره می‌شود (همیشه)
        │
        └─→ اگر Provider به WebSocket متصل است:
                پیام لحظه‌ای به گروه notif_user_<provider_id> ارسال می‌شود
                        │
                        ▼
                Provider در React بلافاصله toast می‌بیند
                و شمارنده اعلان به‌روز می‌شود — بدون رفرش صفحه
```

اگر کاربر آنلاین نباشد، هیچ داده‌ای از دست نمی‌رود — اعلان در دیتابیس
ذخیره شده و با ورود بعدی (یا اتصال مجدد WebSocket) قابل مشاهده است.

---

## محدودیت نسخه فعلی (In-Memory Channel Layer)

`CHANNEL_LAYERS` با `InMemoryChannelLayer` تنظیم شده — یعنی:
- ✅ برای اجرای محلی/پروژه دانشگاهی روی یک لپ‌تاپ کاملاً کافی است
- ✅ نیازی به نصب Redis نیست
- ⚠️ اگر سرور با چند process/worker اجرا شود (مثل production واقعی
  با gunicorn + چند worker)، پیام‌ها بین process ها به اشتراک گذاشته
  نمی‌شوند. برای آن حالت باید `channels_redis` نصب و جایگزین شود
  (در کامنت بالای `CHANNEL_LAYERS` در settings.py توضیح داده شده).
