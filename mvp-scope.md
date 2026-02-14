# MVP Scope: CataloG Parts

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Final

---

## What IS in MVP?

### Catalog & Search
- ✅ Поиск по артикулу (SKU) с нормализацией
  - Ввод: "20Y-00-23232" или "20Y 00 23232" или "20Y0023232"
  - Система нормализует все в "20Y0023232"
  - Результат за < 500ms
- ✅ Autocomplete при вводе
- ✅ Результаты: список товаров с названием, ценой, остатком
- ✅ Сортировка по релевантности (по умолчанию)

### Product Detail Card
- ✅ Название товара, артикул (sku), бренд
- ✅ Фотографии: основная + галерея (slider)
- ✅ Цена в рублях
- ✅ Остаток ("5 шт на складе" или "0 шт")
- ✅ Совместимость (список моделей техники: "CAT 320D, CAT 330D, CAT 340D")
- ✅ Аналоги (похожие артикулы: "KMP-5501, KMP-5502-ALT")
- ✅ **[NEW]** Поставщик (контакты):
  - Если физ. лицо: имя, город, телефон, email
  - Если организация: название, город, телефон, email
  - Кнопка "Связаться с поставщиком" (mailto: или tel:)
- ✅ Кнопка "Добавить в корзину"
- ✅ Кнопка "Запросить цену/наличие"

### Shopping Cart
- ✅ Корзина в localStorage (без регистрации)
- ✅ Показывает: товар, кол-во, цену за шт, сумму
- ✅ Кнопки: +/-, удалить товар, очистить корзину
- ✅ Итоговая сумма
- ✅ Кнопка "Оформить запрос"

### Inquiry Form (Checkout)
- ✅ Поля:
  - Имя (обязательное)
  - Email (обязательное, проверка формата)
  - Телефон (обязательное, маска +7-XXX-XXX-XX-XX)
  - Компания/Организация (опционально)
  - Комментарий (опционально)
- ✅ Показывает сводку по товарам в корзине
- ✅ Кнопка "Отправить запрос"
- ✅ Сообщение об успехе

### Notifications (Backend)
- ✅ Email уведомление владельцу (с информацией о поставщиках по товарам)
- ✅ Telegram уведомление владельцу (+ items + supplier info)
- ✅ Форматы:
  ```
  Email: 
  Subject: "Новая заявка #123"
  Body: Данные клиента + список товаров + поставщики по каждому товару
  
  Telegram:
  "📦 Новая заявка от Иван Петров
  Телефон: +7-999-123-45-67
  Email: ivan@example.com
  Компания: ООО Механик
  
  Товары:
  1. 20Y-00-23232 - Гидроцилиндр (x2)
     Поставщик: АО Запчасти (тел: +7-495-123-45-67)
  2. 7N-2111 - Фильтр (x1)
     Поставщик: Иван Сергеев (тел: +7-999-111-22-33)
  
  Комментарий: Срочно нужны до завтра"
  ```

### Responsive Design
- ✅ Desktop (1920+)
- ✅ Tablet (768–1024)
- ✅ Mobile (375–600)
- ✅ Без горизонтального скролла на мобилях
- ✅ Крупные шрифты (16px+ для основного текста)
- ✅ Крупные кнопки (min 44px high на мобилях)
- ✅ Адаптивные фото (max-width: 100%)

### Admin Panel
- ✅ Protected route (/admin с паролем)
- ✅ Product CRUD:
  - Список товаров (paginated, 100 per page)
  - Add new (форма с полями SKU, name, brand, price, quantity, compatibility, analogues, supplier_id, photo_urls)
  - Edit product (редактирование всех полей)
  - Delete product (с подтверждением)
- ✅ Supplier CRUD:
  - Список поставщиков
  - Add new (форма с type, person_* или org_*)
  - Edit supplier
  - Delete supplier (if no products linked)
- ✅ Inquiry List:
  - Список заявок (новые сверху)
  - Фильтр по статусу (новая, в работе, готово, отклонено)
  - Просмотр деталей заявки (товары + контакты клиента)
  - Отметить как прочитанную / в работе / готово
- ✅ Import Log:
  - История импортов
  - File name, date, status, total rows, new_products, updated_products, new_suppliers, updated_suppliers
  - **[NEW]** photos_imported, photos_skipped, error_count
  - Кнопка "View Details" (показать все ошибки)
- ✅ Excel Import:
  - Форма для загрузки .xlsx / .csv файла
  - Preview перед применением (первые 10 rows)
  - Кнопка "Apply import"
  - Логирование результатов

### Data Synchronization
- ✅ Manual import (admin uploads Excel)
- ✅ Columns in Excel:
  ```
  SKU | Name | Brand | Price | Quantity | Compatibility | Analogues |
  Supplier_Type | Supplier_Name | Supplier_Phone | Supplier_Email | Supplier_City |
  Photo_URL_1 | Photo_URL_2 | Photo_URL_3 | ...
  ```
- ✅ Normalization: SKU → sku_normalized (remove spaces/dashes/dots/commas)
- ✅ Upsert logic:
  - Product: by sku_normalized (UPDATE if exists, CREATE if not)
  - Supplier: by (type + name + phone) (UPDATE if exists, CREATE if not)
  - Photo URLs: append to photo_urls array
- ✅ Validation:
  - SKU not empty
  - sku_normalized unique
  - Price > 0
  - Quantity >= 0
  - Supplier_type in [individual, organization]
  - Email valid (basic check @)
  - Photo URLs must be HTTPS (and return 200 OK on check)
- ✅ Error handling:
  - Show list of errors per row
  - Continue processing (don't stop on first error)
  - Log to ImportLog table

---

## What is NOT in MVP?

### User Authentication & Accounts
- ❌ User registration / login
- ❌ Account profiles
- ❌ Order history for users
- ❌ Wishlist / favorites
- ❌ User reviews / ratings

### Payment & Transactions
- ❌ Payment integration (Stripe, YooKassa, etc.)
- ❌ Invoice generation
- ❌ Subscription models
- ❌ Refund handling
- ❌ Tax calculation

### Advanced Search & Filtering
- ❌ Filter by price range
- ❌ Filter by brand
- ❌ Filter by compatibility
- ❌ Advanced Boolean search
- ❌ Full-text search (only SKU search for MVP)

### Design & UX
- ❌ Night mode / dark theme
- ❌ Multi-language support (only Russian)
- ❌ Animations & transitions (minimal, just functional)
- ❌ Custom fonts (system fonts only)
- ❌ Voice search

### Admin Features
- ❌ Scheduled auto-sync (manual import only)
- ❌ Bulk export to Excel
- ❌ Advanced analytics dashboard
- ❌ Supplier performance metrics
- ❌ Customer segmentation
- ❌ Email marketing campaigns

### Mobile App
- ❌ Native iOS app
- ❌ Native Android app
- ❌ Push notifications (web notifications only via browser)

### Integrations
- ❌ CRM integration (future)
- ❌ Accounting software integration (future)
- ❌ 1C integration (future)
- ❌ API for third-party developers (future)

---

## Acceptance Criteria

MVP is DONE when ALL of these are TRUE:

- [ ] ✅ SKU normalization works (20Y-00-23232 = 20Y0023232 = 20Y 00 23232)
- [ ] ✅ Search returns results in < 500ms
- [ ] ✅ Product card shows all fields (including supplier info)
- [ ] ✅ Photos load and gallery slider works
- [ ] ✅ Cart persists in localStorage (across browser sessions)
- [ ] ✅ Inquiry form validates all fields
- [ ] ✅ Email sent to owner successfully
- [ ] ✅ Telegram message sent to owner successfully (with supplier data)
- [ ] ✅ Admin panel loads (/admin protected with password)
- [ ] ✅ Excel import processes 5000 rows successfully
- [ ] ✅ Products + Suppliers imported correctly (no data loss)
- [ ] ✅ Photos imported and visible on product cards
- [ ] ✅ Mobile design responsive (no horizontal scroll, readable on 375px)
- [ ] ✅ No 404 errors (all links work)
- [ ] ✅ Page load time < 2 sec (measured on 3G connection)
- [ ] ✅ All buttons have min 44px height on mobile
- [ ] ✅ Fonts readable (min 16px on mobile, 14px on desktop)
- [ ] ✅ Admin can CRUD products (add, edit, delete)
- [ ] ✅ Admin can CRUD suppliers (add, edit, delete)
- [ ] ✅ Admin can view inquiries and change status
- [ ] ✅ Import log shows photos_imported, photos_skipped, errors
- [ ] ✅ Database has no duplicate suppliers (unique by type+name+phone)
- [ ] ✅ Database has no duplicate products (unique by sku_normalized)

---

## Out of Scope Decisions

| Question | Answer | Why |
|----------|--------|-----|
| What if photo URL returns 404? | Log error, use placeholder | Don't block import |
| What if supplier has no email? | Optional field (allow NULL) | Some suppliers mobile-only |
| What if two suppliers have same name? | Allow (differentiate by phone) | Real scenario in Russia |
| What if user searches for non-existent SKU? | Show "No results" | Don't confuse user |
| What if import takes > 2 min? | Show progress bar, don't timeout | Real scenario with 5000+ rows |
| What if Telegram bot is down? | Fall back to email only | Email is more reliable |
| What about GDPR / privacy? | Store minimal data (no tracking) | We're in Russia, but best practices |

---

## Success Metrics

| Metric | MVP Target | How to Measure |
|--------|---|---|
| Catalog completeness | 5000+ products indexed | count(products) in DB |
| Supplier coverage | 100–500 suppliers | count(suppliers) in DB |
| Search speed | < 500ms | measure query time in logs |
| Page load time | < 2 sec | Lighthouse / GTmetrix |
| Mobile usability | 0 horizontal scroll | manual testing on devices |
| Data accuracy | 100% (no data loss) | diff import log vs DB |
| Photo success rate | 90%+ (photos load) | photos_imported / total |
| Email delivery | 100% (zero bounces) | SendGrid logs |
| Telegram delivery | 99%+ | Telegram Bot API logs |

---

## Testing Plan

### Unit Tests
- SKU normalization function (20Y-00-23232 → 20Y0023232)
- Email validation regex
- Phone mask formatting

### Integration Tests
- Excel import end-to-end (upload → normalize → upsert → log)
- Inquiry form → email → admin sees it
- Product card loads with all fields

### Manual Testing
- Search performance (with 5000+ products)
- Mobile responsive on real devices (iPhone SE, Samsung A50, Pixel 4)
- Gallery slider works (click ◄/►, swipe on mobile)
- Cart persists across browser close/reopen
- Admin CRUD operations
- Import log shows all metrics

### Load Testing
- 20–50 concurrent users
- 100+ simultaneous search queries
- Import 5000 rows without DB crash

---

## Release & Deployment

### Pre-Launch Checklist
- [ ] All code reviewed
- [ ] All tests passing
- [ ] Sentry configured (error tracking)
- [ ] SendGrid + Telegram Bot tested
- [ ] Supabase backups enabled
- [ ] DNS configured
- [ ] SSL certificate active
- [ ] Admin credentials secured (password changed)
- [ ] .env secrets not leaked
- [ ] README.md with setup instructions

### Go-Live Day
1. Final data import (full catalog)
2. Deploy to Vercel
3. Smoke test (search, product card, inquiry form)
4. Monitor errors for 1 hour
5. Announce to stakeholders

### Post-Launch (First Week)
- Monitor uptime & errors
- Respond to supplier issues
- Fix critical bugs ASAP
- Collect user feedback

---

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Ready for Build
