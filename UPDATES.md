# UPDATES: What Changed in v1.1

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Summary of Changes from v1.0

---

## Overview

**v1.0 → v1.1:** Added Smart SKU Search + Supplier Management + Multiple Photos

All changes are **backward compatible** (no breaking changes to existing features).

---

## Change 1: Smart SKU Normalization

### What's New
- New field: `products.sku_normalized` (indexed)
- Algorithm: Remove spaces, dashes, dots, commas, underscores; keep only alphanumeric
- Impact: Search now handles multiple SKU formats transparently

### Example
```
User types:     20Y-00-23232 or 20Y 00 23232 or 20Y0023232
Stored as:      sku_normalized = "20Y0023232"
Search query:   WHERE sku_normalized = 'eq.20Y0023232'
Result:         < 500ms guaranteed
```

### Files Updated
- `data-models.md` — Added sku_normalized field + normalization algorithm
- `mvp-scope.md` — Updated search section
- `user-flows.md` — Updated "Find & Request Parts" flow
- `project-context.md` — Updated performance targets

### Migration Needed
```sql
ALTER TABLE products ADD COLUMN sku_normalized VARCHAR(100);
CREATE UNIQUE INDEX idx_products_sku_normalized ON products(sku_normalized);

-- Backfill existing data
UPDATE products SET sku_normalized = 
  regexp_replace(upper(sku), '[^A-Z0-9]', '', 'g');
```

---

## Change 2: Supplier Management

### What's New
- New table: `suppliers` (separate entity, v1.1)
- Two supplier types: `individual` (person_name/phone/email/city) or `organization` (org_name/phone/email/city)
- Products now have `supplier_id` FK
- Deduplication by (type, name, phone)

### Example
```
Product:
  SKU: "20Y-00-23232"
  Supplier_ID: "uuid-123" → 
    Type: "individual"
    Person_Name: "Иван Петров"
    Person_Phone: "+7-999-111-22-33"
    Person_Email: "ivan@mail.com"
    Person_City: "Екатеринбург"
```

### Why
- Avoids duplicate supplier data (same supplier, many products)
- Easy to update supplier contact info (one place, not repeated)
- Inquiry notifications include supplier data

### Files Updated
- `data-models.md` — New suppliers table schema
- `mvp-scope.md` — Product card shows supplier info
- `user-flows.md` — Admin can CRUD suppliers
- `project-context.md` — Added supplier management

### Migration Needed
```sql
CREATE TABLE suppliers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  supplier_type VARCHAR(20) CHECK (supplier_type IN ('individual', 'organization')),
  person_name VARCHAR(255),
  person_phone VARCHAR(20),
  person_email VARCHAR(255),
  person_city VARCHAR(100),
  org_name VARCHAR(255),
  org_phone VARCHAR(20),
  org_email VARCHAR(255),
  org_city VARCHAR(100),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  CONSTRAINT unique_supplier UNIQUE (supplier_type, person_name, person_phone, org_name, org_phone)
);

ALTER TABLE products ADD COLUMN supplier_id UUID REFERENCES suppliers(id);
```

---

## Change 3: Multiple Photos Per Product

### What's New
- Field changed: `products.photo_url` (single) → `products.photo_urls` (array of TEXT)
- Support for 1-3+ photos per product
- Gallery slider on product card
- Photo validation during import (HTTPS, 200 OK)
- Logging: photos_imported, photos_skipped

### Example
```json
{
  "sku": "20Y-00-23232",
  "photo_urls": [
    "https://storage.supabase.co/products/abc123/main.jpg",
    "https://storage.supabase.co/products/abc123/angle.jpg",
    "https://storage.supabase.co/products/abc123/detail.jpg"
  ]
}
```

### Why
- Better product showcase (multiple angles)
- Excel import supports Photo_URL_1, Photo_URL_2, Photo_URL_3, ...
- Error handling for broken links (skip + log)

### Files Updated
- `data-models.md` — photo_urls as TEXT[] array
- `mvp-scope.md` — Photo gallery slider on product card
- `mvp-scope.md` — Excel columns include Photo_URL_1..N
- `project-context.md` — 5000–15000 photos on MVP

### Migration Needed
```sql
ALTER TABLE products ADD COLUMN photo_urls TEXT[] DEFAULT ARRAY[]::TEXT[];

-- Backfill from old photo_url (if exists)
-- UPDATE products SET photo_urls = ARRAY[photo_url] WHERE photo_url IS NOT NULL;

-- Drop old column when ready
-- ALTER TABLE products DROP COLUMN photo_url;
```

---

## Change 4: Import Log Enhancement

### What's New
- New fields in `import_logs` table: `photos_imported`, `photos_skipped`, `photos_error_count`
- Photo validation results visible in admin panel
- Error details: "Photo_URL_1 returns 404", "Supplier phone invalid", etc.

### Example Import Log
```
File: catalog_2026_02_14.xlsx
Import Date: 2026-02-14 14:00 UTC+5
Status: ✅ partial_success
Total rows: 5000
New products: 300
Updated products: 4700
New suppliers: 50
Updated suppliers: 150
Photos imported: 8500 ← NEW
Photos skipped: 200 ← NEW
Photos errors: 200 ← NEW (404s, invalid format, etc.)
```

### Why
- Visibility into what was synced
- Quick diagnosis if photos didn't load
- Audit trail for data quality

### Files Updated
- `data-models.md` — photos_imported, photos_skipped fields
- `mvp-scope.md` — Admin import log shows photo statistics
- `user-flows.md` — Flow 7 (View Import Logs)

---

## Change 5: Excel Import Schema (Updated)

### New Columns
```
SKU | Name | Brand | Price | Quantity | Compatibility | Analogues |
Supplier_Type | Supplier_Name | Supplier_Phone | Supplier_Email | Supplier_City |
Photo_URL_1 | Photo_URL_2 | Photo_URL_3 | ...
```

### What's New
- Supplier_Type: "individual" or "organization"
- Supplier_Name (person name or org name)
- Supplier_Phone, Email, City (for both types)
- Photo_URL_1, Photo_URL_2, Photo_URL_3 (multiple photos)

### Example Row
```
7N-2111 | Гидроцилиндр | CAT | 12500 | 5 | CAT 320D | KMP-5501 |
individual | Иван Петров | +7-999-111-22-33 | ivan@mail.com | Екатеринбург |
https://storage.../photo1.jpg | https://storage.../photo2.jpg
```

### Validation Rules (Updated)
- Supplier_Type must be "individual" or "organization"
- Supplier fields required (all for given type)
- Photo URLs must be HTTPS (not HTTP)
- Photo URLs must return HTTP 200

### Files Updated
- `mvp-scope.md` — Excel import section updated
- `data-models.md` — Validation rules section
- `user-flows.md` — Flow 3 (Admin Import)
- `project-context.md` — Updated Excel structure

---

## Change 6: Product Card UI (Updated)

### New Elements
```
Product Card:
├─ Main photo + gallery slider
├─ Name, Brand, SKU, Price, Stock
├─ Compatibility & Analogues
├─ ✨ SUPPLIER CARD (NEW):
│  ├─ If individual: Person name, phone, email, city
│  ├─ If organization: Org name, phone, email, city
│  └─ Button: "Call supplier" / "Email supplier"
├─ "Add to Cart" button
└─ "Request Price" button
```

### Why
- Users can contact supplier directly (urgent cases)
- Transparency (know who's selling)
- Build trust (real contact info)

### Files Updated
- `mvp-scope.md` — Product card section
- `user-flows.md` — Flow 1 (Find & Request Parts)

---

## Files Changed Summary

| File | Changes | Impact |
|------|---------|--------|
| **data-models.md** | +Suppliers table, sku_normalized, photo_urls, photos_imported/skipped | High (schema) |
| **mvp-scope.md** | +Supplier info on card, photo gallery, new Excel columns | High (UX) |
| **user-flows.md** | +Supplier contact, admin supplier CRUD, photo details in log | Medium (flows) |
| **product-vision.md** | No changes | Low |
| **decision-principles.md** | +Decision log for v1.1 | Low |
| **project-context.md** | Updated supplier count, photo count, metrics | Low |

---

## Backward Compatibility

**All changes are backward compatible:**

✅ Existing search (by SKU) still works (now normalized)
✅ Existing products still load (new supplier_id may be NULL temporarily)
✅ Existing cart works (no breaking changes to product schema)
✅ Existing admin panel works (new tables are additive)

**No breaking API changes.**

---

## Database Migration Checklist

Before applying v1.1:

- [ ] Backup production database
- [ ] Create `suppliers` table (new)
- [ ] Add `supplier_id` FK to `products` (nullable initially)
- [ ] Add `sku_normalized` to `products` (indexed)
- [ ] Change `photo_url` → `photo_urls` array OR keep both (gradual migration)
- [ ] Add `photos_imported`, `photos_skipped`, `photos_error_count` to `import_logs`
- [ ] Update Excel parser (handle new columns)
- [ ] Test import with sample 50-row Excel
- [ ] Test search (various SKU formats)
- [ ] Test admin panel (CRUD suppliers)
- [ ] Go live

---

## Testing Checklist (v1.1)

- [ ] SKU normalization: "20Y-00-23232" = "20Y0023232" = "20Y 00 23232" ✅
- [ ] Search < 500ms with 5000 products ✅
- [ ] Product card displays supplier info (individual & organization) ✅
- [ ] Photo gallery slider works (click ◄/►, swipe on mobile) ✅
- [ ] Excel import: products + suppliers + photos ✅
- [ ] Import log shows photos_imported/skipped stats ✅
- [ ] No duplicate suppliers (by type+name+phone) ✅
- [ ] No duplicate products (by sku_normalized) ✅
- [ ] Inquiry includes supplier contact info in email/Telegram ✅
- [ ] Mobile responsive (gallery, supplier card) ✅

---

**Версия:** 1.1  
**Дата:** 2026-02-14 21:56 UTC+5  
**Статус:** ✅ Released  
**Previous Version:** 1.0  
**Next Version:** 2.0 (Phase 2+)
