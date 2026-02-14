# Data Models: CataloG Parts (v1.1)

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Production-Ready

---

## Database Schema (Supabase PostgreSQL)

### Table: products

```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- SKU fields
  sku VARCHAR(100) NOT NULL,              -- Original format (e.g., "20Y-00-23232")
  sku_normalized VARCHAR(100) NOT NULL UNIQUE INDEX,  -- Normalized (e.g., "20Y0023232")
  
  -- Product info
  name VARCHAR(500) NOT NULL,
  brand VARCHAR(100),
  description TEXT,
  
  -- Pricing & inventory
  price DECIMAL(12,2) NOT NULL CHECK (price > 0),
  quantity_available INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
  
  -- Photos
  photo_urls TEXT[] NOT NULL DEFAULT ARRAY[]::TEXT[],  -- ["url1", "url2", "url3"]
  
  -- Compatibility & alternatives
  compatibility TEXT,  -- "CAT 320D, CAT 330D, CAT 340D"
  analogues TEXT,      -- "KMP-5501, KMP-5502-ALT"
  
  -- Foreign key
  supplier_id UUID NOT NULL REFERENCES suppliers(id) ON DELETE RESTRICT,
  
  -- Audit
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

-- Indexes for performance
CREATE INDEX idx_products_sku_normalized ON products(sku_normalized);
CREATE INDEX idx_products_supplier_id ON products(supplier_id);
```

**Constraints:**
- `sku_normalized` is unique (no duplicates)
- `price` > 0
- `quantity_available` >= 0
- `supplier_id` required (every product must have supplier)
- Cannot delete supplier if products reference it

---

### Table: suppliers (NEW in v1.1)

```sql
CREATE TABLE suppliers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- Type determines which fields are used
  supplier_type VARCHAR(20) NOT NULL CHECK (supplier_type IN ('individual', 'organization')),
  
  -- For individuals (type = 'individual')
  person_name VARCHAR(255),
  person_phone VARCHAR(20),
  person_email VARCHAR(255),
  person_city VARCHAR(100),
  
  -- For organizations (type = 'organization')
  org_name VARCHAR(255),
  org_phone VARCHAR(20),
  org_email VARCHAR(255),
  org_city VARCHAR(100),
  
  -- Status
  is_active BOOLEAN DEFAULT true,
  
  -- Audit
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  
  -- Unique constraint: (type, name, phone)
  CONSTRAINT unique_supplier UNIQUE (
    supplier_type,
    CASE WHEN supplier_type = 'individual' THEN person_name ELSE org_name END,
    CASE WHEN supplier_type = 'individual' THEN person_phone ELSE org_phone END
  )
);

-- Indexes
CREATE INDEX idx_suppliers_type ON suppliers(supplier_type);
CREATE INDEX idx_suppliers_is_active ON suppliers(is_active);
```

**Logic:**
- If type = 'individual' → use person_* fields, org_* = NULL
- If type = 'organization' → use org_* fields, person_* = NULL
- Uniqueness by (type + name + phone) prevents duplicates

---

### Table: inquiries

```sql
CREATE TABLE inquiries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- Customer info
  customer_name VARCHAR(255) NOT NULL,
  customer_email VARCHAR(255) NOT NULL,
  customer_phone VARCHAR(20) NOT NULL,
  customer_company VARCHAR(255),
  customer_comment TEXT,
  
  -- Items (JSON array)
  items JSONB NOT NULL,  -- [{"product_id": "uuid", "quantity": 2}, ...]
  
  -- Status tracking
  status VARCHAR(50) DEFAULT 'new' CHECK (status IN ('new', 'in_progress', 'completed', 'rejected')),
  status_updated_at TIMESTAMP DEFAULT now(),
  
  -- Totals
  total_amount DECIMAL(12,2),
  
  -- Audit
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_inquiries_status ON inquiries(status);
CREATE INDEX idx_inquiries_created_at ON inquiries(created_at DESC);
```

**Sample items JSON:**
```json
[
  {
    "product_id": "550e8400-e29b-41d4-a716-446655440000",
    "quantity": 2
  },
  {
    "product_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    "quantity": 1
  }
]
```

---

### Table: import_logs

```sql
CREATE TABLE import_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- File info
  file_name VARCHAR(500) NOT NULL,
  import_date TIMESTAMP DEFAULT now(),
  duration_seconds INT,
  
  -- Counters
  total_rows INT NOT NULL,
  new_products INT DEFAULT 0,
  updated_products INT DEFAULT 0,
  new_suppliers INT DEFAULT 0,
  updated_suppliers INT DEFAULT 0,
  
  -- NEW in v1.1: Photo stats
  photos_imported INT DEFAULT 0,
  photos_skipped INT DEFAULT 0,
  photos_error_count INT DEFAULT 0,
  
  -- Status
  status VARCHAR(50) NOT NULL CHECK (status IN ('success', 'partial_success', 'failed')),
  error_message TEXT,
  
  -- Error details (JSON array)
  errors JSONB DEFAULT '[]'::JSONB,  -- [{"row": 1234, "error": "Photo 404"}, ...]
  
  -- Audit
  created_by VARCHAR(255),
  created_at TIMESTAMP DEFAULT now()
);
```

**Sample errors JSON:**
```json
[
  {"row": 1234, "error": "Photo_URL_1 returns 404"},
  {"row": 2567, "error": "Supplier phone invalid format"},
  {"row": 3891, "error": "Price is negative"}
]
```

---

## Data Relationships (ERD)

```
┌──────────────┐
│  suppliers   │
├──────────────┤
│ id (PK)      │
│ supplier_type│
│ person_*     │
│ org_*        │
└──────┬───────┘
       │ 1:N (one supplier : many products)
       │
       ▼
┌──────────────────────┐
│    products          │
├──────────────────────┤
│ id (PK)              │
│ sku, sku_normalized  │
│ name, brand, price   │
│ photo_urls[]         │
│ supplier_id (FK) ────┼─→ suppliers.id
└──────────────────────┘
       ▲
       │ many:1 (many items : one product)
       │
┌──────┴──────────┐
│   inquiries      │
├──────────────────┤
│ id (PK)          │
│ customer_name    │
│ items (JSONB)    │── references products.id
│ status           │
│ created_at       │
└──────────────────┘
       │
       │ logged in
       ▼
┌──────────────────────┐
│  import_logs         │
├──────────────────────┤
│ id (PK)              │
│ file_name            │
│ photos_imported      │
│ photos_skipped       │
│ errors (JSONB)       │
│ created_at           │
└──────────────────────┘
```

---

## Data Import Normalization (v1.1)

### SKU Normalization Algorithm

**Input:** Any format
```
"20Y-00-23232"
"20Y 00 23232"
"20Y0023232"
"20Y.00.23232"
"20Y,00,23232"
"20Y_00_23232"
```

**Processing:**
1. Convert to uppercase
2. Remove: spaces, dashes, dots, commas, underscores
3. Keep only: alphanumeric (A-Z, 0-9)

**Output:** "20Y0023232" (stored in `sku_normalized`)

**Example implementation (JavaScript):**
```javascript
function normalizeSKU(sku) {
  return sku
    .toUpperCase()
    .replace(/[\s\-\.\_,]/g, '')  // Remove spaces, dashes, dots, commas, underscores
    .replace(/[^A-Z0-9]/g, '');   // Keep only alphanumeric
}

console.log(normalizeSKU("20Y-00-23232"));    // "20Y0023232"
console.log(normalizeSKU("20Y 00 23232"));    // "20Y0023232"
console.log(normalizeSKU("20Y0023232"));      // "20Y0023232"
```

---

## Supplier Deduplication Logic (v1.1)

### Unique Key
```
(supplier_type, name, phone)
```

### Matching Algorithm

When importing a supplier from Excel:

```
1. Extract: type, name, phone from row
2. Query: SELECT * FROM suppliers 
           WHERE supplier_type = @type 
           AND (
             (supplier_type = 'individual' AND person_phone = @phone AND person_name = @name)
             OR
             (supplier_type = 'organization' AND org_phone = @phone AND org_name = @name)
           )
3. Result:
   - If found: UPDATE (refresh email, city)
   - If not found: INSERT (create new)
```

### Example Matching

**Row 1:**
```
Type: individual
Name: "Иван Петров"
Phone: "+7-999-111-22-33"
```

Query finds: No existing supplier with this combo
→ INSERT new supplier

**Row 2 (duplicate):**
```
Type: individual
Name: "Иван Петров"
Phone: "+7-999-111-22-33"
Email: "ivan.new@mail.com"  (different email)
```

Query finds: Existing supplier (from Row 1)
→ UPDATE (refresh email)
→ No duplicate created ✅

---

## Photo URLs Storage & Validation (v1.1)

### Storage Format

**In Database:**
```sql
photo_urls: TEXT[] = ["url1", "url2", "url3"]
```

**In JSON (from API):**
```json
{
  "product_id": "uuid",
  "photo_urls": [
    "https://storage.supabase.co/products/abc123/photo1.jpg",
    "https://storage.supabase.co/products/abc123/photo2.jpg",
    "https://storage.supabase.co/products/abc123/photo3.jpg"
  ]
}
```

### Validation Rules

1. **Protocol:** Must be HTTPS (not HTTP)
   ```
   ✅ https://example.com/image.jpg
   ❌ http://example.com/image.jpg
   ```

2. **Format:** Must be valid image extension
   ```
   ✅ .jpg, .jpeg, .png, .webp, .gif
   ❌ .pdf, .txt, .html
   ```

3. **Availability:** Must return HTTP 200
   ```
   ✅ HEAD request returns 200 OK
   ❌ 404, 403, timeout → skip
   ```

4. **Size:** Max 5MB per image (not enforced at import, but at display)

### Import Behavior

**Per photo URL in Excel:**
1. Check format (HTTPS, valid extension)
2. Check availability (HTTP HEAD request, timeout 5s)
3. If OK → add to photo_urls array
4. If error → skip and log

**Example log:**
```
Row 1234, Photo_URL_1: https://storage.../1.jpg → OK (added)
Row 1234, Photo_URL_2: https://storage.../2.jpg → OK (added)
Row 1234, Photo_URL_3: http://storage.../3.jpg → SKIP (not HTTPS)
Row 1234, Photo_URL_4: https://storage.../404.jpg → SKIP (404)
```

---

## Validation Rules (Excel Import)

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| SKU | string | ✅ | not empty, sku_normalized unique |
| Name | string | ✅ | not empty, max 500 chars |
| Brand | string | ✅ | not empty, max 100 chars |
| Price | number | ✅ | > 0, decimal (2 places) |
| Quantity | number | ✅ | >= 0, integer |
| Compatibility | string | ❌ | free text |
| Analogues | string | ❌ | free text |
| Supplier_Type | string | ✅ | "individual" OR "organization" |
| Supplier_Name | string | ✅ | not empty, max 255 |
| Supplier_Phone | string | ✅ | not empty, at least 10 digits |
| Supplier_Email | string | ✅ | valid email (has @) |
| Supplier_City | string | ✅ | not empty, max 100 |
| Photo_URL_1..N | string | ❌ | HTTPS, image format, HTTP 200 |

---

## API Responses (Supabase REST)

### Search Products

**Request:**
```
GET /rest/v1/products?sku_normalized=eq.20Y0023232
```

**Response:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "sku": "20Y-00-23232",
    "sku_normalized": "20Y0023232",
    "name": "Гидроцилиндр рукава",
    "brand": "CAT",
    "price": "12500.00",
    "quantity_available": 5,
    "photo_urls": [
      "https://storage.../1.jpg",
      "https://storage.../2.jpg"
    ],
    "compatibility": "CAT 320D, CAT 330D, CAT 340D",
    "analogues": "KMP-5501, KMP-5502-ALT",
    "supplier_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    "created_at": "2026-02-10T10:00:00Z",
    "updated_at": "2026-02-14T20:00:00Z"
  }
]
```

### Get Product with Supplier

**Request:**
```
GET /rest/v1/products?id=eq.550e8400&select=*,suppliers(*)
```

**Response:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "sku": "20Y-00-23232",
    ... (all product fields)
    "suppliers": {
      "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "supplier_type": "individual",
      "person_name": "Иван Петров",
      "person_phone": "+7-999-111-22-33",
      "person_email": "ivan@mail.com",
      "person_city": "Екатеринбург",
      "is_active": true
    }
  }
]
```

---

## Database Setup (SQL Migrations)

### Step 1: Create suppliers table
```sql
CREATE TABLE suppliers ( ... );  -- see above
```

### Step 2: Create products table
```sql
CREATE TABLE products ( ... );  -- see above
```

### Step 3: Create inquiries table
```sql
CREATE TABLE inquiries ( ... );  -- see above
```

### Step 4: Create import_logs table
```sql
CREATE TABLE import_logs ( ... );  -- see above
```

### Step 5: Enable RLS (Row Level Security)

```sql
-- Products: public read, authenticated write
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
CREATE POLICY "products_select_all" ON products FOR SELECT USING (true);
CREATE POLICY "products_admin_insert" ON products FOR INSERT WITH CHECK (auth.role() = 'authenticated');

-- Suppliers: public read, authenticated write
ALTER TABLE suppliers ENABLE ROW LEVEL SECURITY;
CREATE POLICY "suppliers_select_all" ON suppliers FOR SELECT USING (true);
CREATE POLICY "suppliers_admin_write" ON suppliers FOR UPDATE USING (auth.role() = 'authenticated');

-- Inquiries: authenticated write, owner read
ALTER TABLE inquiries ENABLE ROW LEVEL SECURITY;
CREATE POLICY "inquiries_admin_all" ON inquiries FOR ALL USING (auth.role() = 'authenticated');

-- ImportLogs: authenticated only
ALTER TABLE import_logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY "import_logs_admin" ON import_logs FOR ALL USING (auth.role() = 'authenticated');
```

---

**Версия:** 1.1  
**Дата:** 2026-02-14 21:52 UTC+5  
**Статус:** ✅ Ready for Implementation
