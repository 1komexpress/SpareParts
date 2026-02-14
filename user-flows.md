# User Flows: CataloG Parts

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Finalized

---

## Flow 1: Find & Request Parts (End User)

### Trigger
User (механик, техник, менеджер) нужна запасная часть.

### Steps

```
1. User opens catalog.ru
   ↓
2. Sees search box "Введите артикул"
   ↓
3. Types "20Y-00-23232" (or variations: "20Y 00 23232", "20Y0023232")
   ↓
4. System normalizes to "20Y0023232" internally
   ↓
5. Autocomplete shows suggestions (if any)
   ↓
6. User presses Enter or clicks search
   ↓
7. Results page shows:
   - Product 1: name, brand, SKU, price, stock, supplier
   - Product 2: (if similar products exist)
   ↓
8. User clicks on Product 1
   ↓
9. Product detail card shows:
   - Main photo + gallery
   - Name, brand, price, stock
   - Compatibility (CAT 320D, etc.)
   - Analogues (similar SKUs)
   - Supplier: "Иван Петров, +7-999-111-22-33, ivan@mail.com, Екатеринбург"
   - Buttons: "Add to Cart" | "Request Price"
   ↓
10. User clicks "Add to Cart"
    ↓
11. Product added to localStorage cart
    - Show toast notification "Added to cart"
    ↓
12. User continues shopping (search more parts) OR clicks "View Cart"
    ↓
13. Cart page shows:
    - 1x Product 1 (price, quantity controls)
    - 1x Product 2 (price, quantity controls)
    - Total: 25000 ₽
    - Button: "Proceed to Checkout"
    ↓
14. User clicks "Proceed to Checkout"
    ↓
15. Inquiry form shows:
    - Name: [text input]
    - Email: [email input]
    - Phone: [phone input with mask +7-XXX-XXX-XX-XX]
    - Company: [optional text input]
    - Comment: [optional textarea]
    - Summary: "Your request includes: 1x Product 1 (from Иван Петров), 1x Product 2 (from ООО Механик)"
    ↓
16. User fills form & clicks "Send Request"
    ↓
17. Form validation:
    - Name: not empty
    - Email: valid format
    - Phone: valid format
    ↓
18. If valid → Submit
    ↓
19. Inquiry saved to DB + cart cleared from localStorage
    ↓
20. Show success page: "Request sent! We'll contact you within 24 hours"
    ↓
21. Owner receives:
    - Email: "New inquiry from Ivan Petrov"
    - Telegram: 📦 "New inquiry: Product 1 from Иван Петров, Product 2 from ООО Механик"
```

### Variations

**Variation A: User finds product but stock is 0**
- Show "Out of stock" instead of "Add to Cart"
- Button: "Request availability" (goes to form anyway)

**Variation B: User searches for non-existent SKU**
- Show "No products found"
- Suggest: "Try searching for similar: KMP-5501" (if analogues available)

**Variation C: Multiple suppliers have same product**
- Show list of all suppliers + prices (future, not MVP)
- For MVP: show first match only

---

## Flow 2: Browse Products (Discovery)

### Trigger
User wants to explore catalog without specific SKU in mind.

### Steps

```
1. User opens catalog.ru homepage
   ↓
2. Sees categories or featured products (future - for MVP just search)
   ↓
3. For MVP: only search available
   ↓
4. User types partial SKU: "20Y" (or brand "CAT")
   ↓
5. Autocomplete shows suggestions:
   - 20Y-00-23232 (Гидроцилиндр)
   - 20Y-00-45678 (Фильтр)
   - 20Y-00-90123 (Подшипник)
   ↓
6. User clicks suggestion or types more
   ↓
7. Browse similar products in results
```

**Note:** Advanced filters (brand, price, compatibility) are NOT MVP. Only search by SKU/partial SKU.

---

## Flow 3: Import Products & Suppliers (Admin)

### Trigger
Owner has updated Excel file with new products, suppliers, and photos.

### Steps

```
1. Admin logs in to /admin
   - Password prompt (basic auth)
   ↓
2. Clicks "Import Catalog"
   ↓
3. File upload form shows:
   - Choose .xlsx or .csv file
   - Preview option
   ↓
4. Admin selects file (e.g., "catalog_2026_02_14.xlsx")
   ↓
5. Click "Preview"
   ↓
6. System shows:
   - First 10 rows preview
   - Column mapping (automatic)
   - Total rows: 5000
   - Estimated time: ~2 min
   ↓
7. Click "Apply Import"
   ↓
8. Processing starts (progress bar):
   - Row 1: SKU "20Y-00-23232" → normalize to "20Y0023232"
   - Check supplier: (individual, "Иван Петров", "+7-999-111-22-33")
   - CREATE Supplier if not exists
   - CREATE Product if sku_normalized not exists
   - UPDATE Product if sku_normalized exists
   - Add photo URLs to photo_urls array
   - ... continue for all 5000 rows ...
   ↓
9. On completion: show results
   - ✅ Import successful
   - Total rows: 5000
   - New products: 300
   - Updated products: 4700
   - New suppliers: 50
   - Updated suppliers: 150
   - Photos imported: 8500
   - Photos skipped: 200 (404 errors)
   - Errors: 200
   ↓
10. Click "View Errors" to see details:
    - Row 1234: Photo_URL_1 returns 404
    - Row 2567: Supplier phone invalid
    - ...
   ↓
11. Log entry created in import_logs table
    - File name, date, status, all metrics
```

### Validation During Import

For each row:
1. SKU not empty → ERROR if missing
2. sku_normalized unique → ERROR if duplicate
3. Price > 0 → ERROR if negative/zero
4. Quantity >= 0 → ERROR if negative
5. Supplier_type in ["individual", "organization"] → ERROR if invalid
6. If type="individual": name, phone, email, city required → ERROR if missing
7. If type="organization": name, phone, email, city required → ERROR if missing
8. Photo URLs must start with "https://" → SKIP if http://
9. Photo URLs must return 200 OK → SKIP if 404/timeout, log error
10. Email format basic check (contains @) → ERROR if invalid

**On error:** Log the issue but continue processing (don't stop entire import).

---

## Flow 4: Manage Products (Admin CRUD)

### Create Product

```
1. Admin clicks "Add Product"
   ↓
2. Form shows:
   - SKU: [text input] *required
   - Name: [text input] *required
   - Brand: [text input] *required
   - Price: [number input] *required
   - Quantity: [number input] *required
   - Compatibility: [textarea] e.g. "CAT 320D, CAT 330D"
   - Analogues: [textarea] e.g. "KMP-5501, KMP-5502"
   - Supplier: [dropdown] *required
   - Photo URLs: [textarea] one per line (optional for MVP, can be blank)
   ↓
3. Admin fills all fields
   ↓
4. Click "Save"
   ↓
5. Validation: SKU unique by sku_normalized
   ↓
6. If valid → Product created
   ↓
7. Show success message, redirect to product detail
```

### Edit Product

```
Similar to Create, but pre-populated with existing values
```

### Delete Product

```
1. Admin clicks delete icon
   ↓
2. Confirmation modal: "Are you sure?"
   ↓
3. Click "Confirm"
   ↓
4. Product deleted (also from cart if user had it)
   ↓
5. Show success message
```

### List Products

```
1. Admin clicks "Products"
   ↓
2. Table shows:
   - SKU | Name | Brand | Price | Stock | Supplier | Actions
   ↓
3. Pagination: 100 per page
   ↓
4. Search box: search by SKU or name (frontend filter)
   ↓
5. Click row to edit or delete
```

---

## Flow 5: Manage Suppliers (Admin CRUD)

### Create Supplier

```
1. Admin clicks "Add Supplier"
   ↓
2. Form shows:
   - Supplier Type: [radio] Individual | Organization *required
   ↓
3. If Individual:
   - Person Name: [text input] *required
   - Person Phone: [tel input] *required
   - Person Email: [email input] *required
   - Person City: [text input] *required
   ↓
4. If Organization:
   - Org Name: [text input] *required
   - Org Phone: [tel input] *required
   - Org Email: [email input] *required
   - Org City: [text input] *required
   ↓
5. Admin fills fields
   ↓
6. Click "Save"
   ↓
7. Validation: (type, name, phone) must be unique
   ↓
8. If valid → Supplier created
```

### Edit/Delete Supplier

```
Same as Products (CRUD flows are similar)
```

### List Suppliers

```
Table shows:
- Type | Name | Phone | Email | City | Products Count | Actions
```

---

## Flow 6: View Inquiries (Admin)

### List Inquiries

```
1. Admin clicks "Inquiries"
   ↓
2. Table shows:
   - Date | Customer Name | Email | Phone | Status | Actions
   - Sorted by newest first
   ↓
3. Filter by status: [All] [New] [In Progress] [Completed] [Rejected]
   ↓
4. Click row to see details
```

### View Inquiry Details

```
1. Admin clicks inquiry row
   ↓
2. Detail card shows:
   - Customer info: name, email, phone, company, comment
   - Items in request:
     * Product 1 (x2) - from Supplier A
     * Product 2 (x1) - from Supplier B
   - Supplier contact info for each product
   - Status dropdown: [New] [In Progress] [Completed] [Rejected]
   ↓
3. Admin can:
   - Change status
   - Copy supplier phone numbers (for callback)
   - Email customer (future)
   ↓
4. When status changes: log timestamp
```

---

## Flow 7: View Import Logs (Admin)

### List Import Logs

```
1. Admin clicks "Import Logs"
   ↓
2. Table shows:
   - Date | File Name | Total Rows | New Products | Updated Products | 
     New Suppliers | Updated Suppliers | Photos Imported | Photos Skipped | 
     Status | Actions
   - Sorted by newest first
   ↓
3. Click row to see details
```

### View Import Log Details

```
1. Admin clicks log row
   ↓
2. Detail card shows:
   - File name, upload date, duration
   - Total rows: 5000
   - New products: 300
   - Updated products: 4700
   - New suppliers: 50
   - Updated suppliers: 150
   - Photos imported: 8500
   - Photos skipped: 200
   - Errors: 200
   ↓
3. Click "View Errors"
   ↓
4. Shows list:
   - Row 1234: Photo_URL_1 returns 404
   - Row 2567: Supplier phone has invalid format
   - ...
```

---

## Mobile-Specific Flows

### Search on Mobile (375px)

```
1. Hero takes 60% of viewport (search box + large input)
2. Search input: 48px height (tap-friendly)
3. Autocomplete: full-width dropdown
4. Results: stacked vertically (not grid)
5. Product card: large thumbnail + text below
6. "Add to Cart" button: 48px height, full-width
```

### Cart on Mobile

```
1. Cart icon sticky at bottom (shows count badge)
2. Cart page: swipe gestures for +/- quantity
3. Checkout form: one field per row, large inputs
4. Success page: share option (future)
```

---

## Error Handling

### Network Errors
```
If API fails (search, add to cart, submit form):
- Show toast: "Something went wrong, please try again"
- Retry button (auto-retry after 2 sec)
```

### Validation Errors
```
If form validation fails:
- Highlight invalid field (red border)
- Show error message: "Email is invalid" etc.
- Don't submit until fixed
```

### 404 Errors
```
If user navigates to non-existent product:
- Show 404 page
- Suggest: "Go to search" button
```

---

**Версия:** 1.1  
**Дата:** 2026-02-14  
**Статус:** ✅ Ready for Development
