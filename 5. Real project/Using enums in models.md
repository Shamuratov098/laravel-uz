# 🎯 Modelda Enum bilan ishlash

> **Maqsad:** Ma'lumotlar bazasidagi `enum` ustunlarini Laravel modelida to'g'ri va qulay ishlatishni o'rganish.

---

## 📌 1. Enum nima?

**Enum** — bu ustunda faqat **oldindan belgilangan qiymatlardan biri** turishi mumkin degani.

> 🎯 **Oddiy misol:**
> Buyurtma holati (`status`) faqat shu qiymatlardan biri bo'lishi mumkin:
> `pending`, `processing`, `completed`, `cancelled`
> Boshqa hech narsa yozib bo'lmaydi!

```
❌ Odatdagi string ustuni:       ✅ Enum ustuni:
──────────────────────────       ─────────────────────────
"pending"    → ✅ qabul           "pending"    → ✅ qabul
"processing" → ✅ qabul           "processing" → ✅ qabul
"completed"  → ✅ qabul           "completed"  → ✅ qabul
"jonatildi"  → ✅ qabul (xato!)   "jonatildi"  → ❌ rad etiladi
"holat"      → ✅ qabul (xato!)   "holat"      → ❌ rad etiladi
```

---

## 📌 2. Ikki xil Enum usuli

Laravelda enum bilan ishlashning **2 ta yo'li** bor:

| Usul | Qachon ishlatiladi |
|------|--------------------|
| **PHP Enum klassi** (zamonaviy) | Laravel 9+ va PHP 8.1+ ✅ Tavsiya etiladi |
| **Migration da oddiy enum** (eski) | Eski loyihalarda |

---

## 📌 3. PHP Enum klassi yaratish

```bash
php artisan make:enum OrderStatus
```

Yoki qo'lda `app/Enums/` papkasida fayl yarating:

### 3.1 String Enum (eng ko'p ishlatiladigan)

```php
<?php

namespace App\Enums;

enum OrderStatus: string
{
    case Pending    = 'pending';
    case Processing = 'processing';
    case Completed  = 'completed';
    case Cancelled  = 'cancelled';
}
```

> 📝 **Izoh:**
> - `case` — bu enum qiymati
> - `= 'pending'` — bazaga yoziladigan haqiqiy qiymat
> - Klasda yozilgan nom (`Pending`) PHP kodi uchun
> - `'pending'` qiymati esa bazaga saqlanadi

### 3.2 Integer Enum

```php
<?php

namespace App\Enums;

enum UserRole: int
{
    case Admin   = 1;
    case Manager = 2;
    case User    = 3;
}
```

---

## 📌 4. Migration da Enum ustuni yaratish

```php
public function up(): void
{
    Schema::create('orders', function (Blueprint $table) {
        $table->id();
        $table->string('customer_name');

        // ✅ Zamonaviy usul — PHP Enum klassi bilan
        $table->enum('status', array_column(OrderStatus::cases(), 'value'));
        // Bu avtomatik ['pending', 'processing', 'completed', 'cancelled'] qiladi

        // Yoki qo'lda yozish:
        // $table->enum('status', ['pending', 'processing', 'completed', 'cancelled']);

        $table->decimal('total', 10, 2);
        $table->timestamps();
    });
}
```

> 💡 **`array_column(OrderStatus::cases(), 'value')`** nima qiladi?
> Enum klassidagi barcha qiymatlarni array ga yig'adi: `['pending', 'processing', 'completed', 'cancelled']`
> Yangi case qo'shsangiz — migration avtomatik yangilanadi!

---

## 📌 5. Modelda Enum ni ulash ($casts)

```php
<?php

namespace App\Models;

use App\Enums\OrderStatus;
use Illuminate\Database\Eloquent\Model;

class Order extends Model
{
    protected $fillable = [
        'customer_name',
        'status',
        'total',
    ];

    // 🔑 Asosiy qism — shu yerda enum bilan bog'laymiz
    protected $casts = [
        'status' => OrderStatus::class,
    ];
}
```

> ✅ Endi `$order->status` — oddiy string emas, balki `OrderStatus` obyektiga aylanadi!

---

## 📌 6. Enum bilan CRUD amallar

### 6.1 Yangi yozuv qo'shish

```php
// ✅ Usul 1 — Enum case orqali (tavsiya etiladi)
Order::create([
    'customer_name' => 'Ali Valiyev',
    'status'        => OrderStatus::Pending,
    'total'         => 250000,
]);

// ✅ Usul 2 — String qiymat bilan
Order::create([
    'customer_name' => 'Vali Aliyev',
    'status'        => 'pending',
    'total'         => 150000,
]);

// ✅ Usul 3 — from() metodi bilan
Order::create([
    'customer_name' => 'Sardor Rahimov',
    'status'        => OrderStatus::from('pending'),
    'total'         => 300000,
]);
```

### 6.2 Qiymatni o'qish

```php
$order = Order::find(1);

// Enum obyektini olish
$status = $order->status;         // OrderStatus::Pending (obyekt)

// Bazadagi haqiqiy qiymatni olish
$value = $order->status->value;   // "pending"

// Enum nomini olish
$name = $order->status->name;     // "Pending"

// Taqqoslash
if ($order->status === OrderStatus::Pending) {
    echo "Buyurtma kutilmoqda";
}

// ⚠️ Bu noto'g'ri:
if ($order->status === 'pending') { ... }   // false qaytaradi! (string != enum)

// ✅ Bu to'g'ri:
if ($order->status->value === 'pending') { ... }  // true
```

### 6.3 Yangilash

```php
$order = Order::find(1);

// ✅ Usul 1
$order->status = OrderStatus::Processing;
$order->save();

// ✅ Usul 2
$order->update([
    'status' => OrderStatus::Completed,
]);

// ✅ Usul 3 — string dan enum ga o'girish
$order->update([
    'status' => OrderStatus::from('completed'),
]);
```

### 6.4 Status bo'yicha qidirish (WHERE)

```php
// Faqat kutilayotgan buyurtmalar
$orders = Order::where('status', OrderStatus::Pending)->get();

// Yoki string bilan
$orders = Order::where('status', 'pending')->get();

// Bir nechta status
$orders = Order::whereIn('status', [
    OrderStatus::Pending,
    OrderStatus::Processing,
])->get();

// Bekor qilinganlardan boshqasi
$orders = Order::where('status', '!=', OrderStatus::Cancelled)->get();
```

---

## 📌 7. Enum ga qo'shimcha metodlar qo'shish

PHP Enum klassiga o'z metodlaringizni qo'shishingiz mumkin — bu juda qulay!

```php
<?php

namespace App\Enums;

enum OrderStatus: string
{
    case Pending    = 'pending';
    case Processing = 'processing';
    case Completed  = 'completed';
    case Cancelled  = 'cancelled';

    // O'zbek tilida nomi
    public function label(): string
    {
        return match($this) {
            OrderStatus::Pending    => 'Kutilmoqda',
            OrderStatus::Processing => 'Jarayonda',
            OrderStatus::Completed  => 'Yakunlandi',
            OrderStatus::Cancelled  => 'Bekor qilindi',
        };
    }

    // Badge rangi (CSS class)
    public function color(): string
    {
        return match($this) {
            OrderStatus::Pending    => 'yellow',
            OrderStatus::Processing => 'blue',
            OrderStatus::Completed  => 'green',
            OrderStatus::Cancelled  => 'red',
        };
    }

    // Bu status o'zgartirilishi mumkinmi?
    public function canChangeTo(OrderStatus $newStatus): bool
    {
        return match($this) {
            OrderStatus::Pending    => in_array($newStatus, [self::Processing, self::Cancelled]),
            OrderStatus::Processing => in_array($newStatus, [self::Completed, self::Cancelled]),
            OrderStatus::Completed  => false, // yakunlangan o'zgartirib bo'lmaydi
            OrderStatus::Cancelled  => false, // bekor qilingan o'zgartirib bo'lmaydi
        };
    }

    // Barcha qiymatlarni array shaklida olish (select uchun)
    public static function options(): array
    {
        return array_map(
            fn($case) => ['value' => $case->value, 'label' => $case->label()],
            self::cases()
        );
    }
}
```

Ishlatish:

```php
$order = Order::find(1);

echo $order->status->label();   // "Kutilmoqda"
echo $order->status->color();   // "yellow"

// Status o'zgartirish mumkinligini tekshirish
if ($order->status->canChangeTo(OrderStatus::Processing)) {
    $order->update(['status' => OrderStatus::Processing]);
    echo "Status yangilandi!";
} else {
    echo "Bu statusni o'zgartirib bo'lmaydi!";
}

// Barcha variantlar (forma uchun)
$options = OrderStatus::options();
// [
//   ['value' => 'pending',    'label' => 'Kutilmoqda'],
//   ['value' => 'processing', 'label' => 'Jarayonda'],
//   ...
// ]
```

---

## 📌 8. Blade View da ishlatish

```blade
{{-- Buyurtma holati --}}
<span class="badge badge-{{ $order->status->color() }}">
    {{ $order->status->label() }}
</span>

{{-- Forma uchun select --}}
<select name="status">
    @foreach (App\Enums\OrderStatus::cases() as $status)
        <option
            value="{{ $status->value }}"
            {{ $order->status === $status ? 'selected' : '' }}
        >
            {{ $status->label() }}
        </option>
    @endforeach
</select>
```

---

## 📌 9. Scope bilan birga ishlatish

```php
// Order modeli ichida
class Order extends Model
{
    protected $casts = ['status' => OrderStatus::class];

    // Faqat faol buyurtmalar (pending + processing)
    public function scopeActive($query)
    {
        return $query->whereIn('status', [
            OrderStatus::Pending,
            OrderStatus::Processing,
        ]);
    }

    // Yakunlangan buyurtmalar
    public function scopeCompleted($query)
    {
        return $query->where('status', OrderStatus::Completed);
    }
}

// Ishlatish
$activeOrders    = Order::active()->get();
$completedOrders = Order::completed()->orderBy('updated_at', 'desc')->get();
```

---

## 📌 10. Enum dan string ga, string dan Enum ga o'tkazish

```php
// String → Enum
$status = OrderStatus::from('pending');        // OrderStatus::Pending
                                               // topilmasa — xato chiqaradi!

$status = OrderStatus::tryFrom('noto\'g\'ri'); // null qaytaradi (xato chiqarmaydi)

// Enum → String
$str = OrderStatus::Pending->value;            // "pending"

// Enum → Name (PHP dagi nomi)
$name = OrderStatus::Pending->name;            // "Pending"

// Barcha case larni olish
$all = OrderStatus::cases();
// [OrderStatus::Pending, OrderStatus::Processing, ...]

// Barcha qiymatlarni (value) olish
$values = array_column(OrderStatus::cases(), 'value');
// ['pending', 'processing', 'completed', 'cancelled']
```

---

## 📌 11. Amaliy to'liq misol

```php
// ─── app/Enums/OrderStatus.php ───
enum OrderStatus: string
{
    case Pending    = 'pending';
    case Processing = 'processing';
    case Completed  = 'completed';
    case Cancelled  = 'cancelled';

    public function label(): string
    {
        return match($this) {
            self::Pending    => 'Kutilmoqda',
            self::Processing => 'Jarayonda',
            self::Completed  => 'Yakunlandi',
            self::Cancelled  => 'Bekor qilindi',
        };
    }
}

// ─── app/Models/Order.php ───
class Order extends Model
{
    protected $fillable = ['customer_name', 'status', 'total'];
    protected $casts    = ['status' => OrderStatus::class];
}

// ─── app/Http/Controllers/OrderController.php ───
class OrderController extends Controller
{
    public function index()
    {
        $orders = Order::all();
        return view('orders.index', compact('orders'));
    }

    public function store(Request $request)
    {
        Order::create([
            'customer_name' => $request->customer_name,
            'status'        => OrderStatus::Pending, // yangi buyurtma doim Pending
            'total'         => $request->total,
        ]);
        return redirect()->route('orders.index');
    }

    public function updateStatus(Request $request, Order $order)
    {
        $newStatus = OrderStatus::from($request->status);

        // Status o'zgartirishdan oldin tekshirish
        if (! $order->status->canChangeTo($newStatus)) {
            return back()->with('error', 'Bu statusni o\'zgartirib bo\'lmaydi!');
        }

        $order->update(['status' => $newStatus]);
        return back()->with('success', 'Status yangilandi: ' . $newStatus->label());
    }
}
```

---

## 📌 12. Tinker da sinab ko'rish

```bash
php artisan tinker
```

```php
>>> use App\Enums\OrderStatus;
>>> use App\Models\Order;

# Yangi buyurtma
>>> Order::create(['customer_name' => 'Test', 'status' => OrderStatus::Pending, 'total' => 100])

# Status o'qish
>>> $o = Order::first()
>>> $o->status           // => App\Enums\OrderStatus {+name: "Pending", +value: "pending"}
>>> $o->status->value    // => "pending"
>>> $o->status->label()  // => "Kutilmoqda"

# Taqqoslash
>>> $o->status === OrderStatus::Pending   // => true
>>> $o->status === OrderStatus::Completed // => false

# Qidirish
>>> Order::where('status', OrderStatus::Pending)->count()
```

---

## 🧠 Xulosa jadvali

| Amal | Kod |
|------|-----|
| Enum yaratish | `php artisan make:enum OrderStatus` |
| Modelga ulash | `$casts = ['status' => OrderStatus::class]` |
| Yozish | `'status' => OrderStatus::Pending` |
| Qiymat olish | `$order->status->value` → `"pending"` |
| Label olish | `$order->status->label()` → `"Kutilmoqda"` |
| Taqqoslash | `$order->status === OrderStatus::Pending` |
| String → Enum | `OrderStatus::from('pending')` |
| Enum → String | `OrderStatus::Pending->value` |
| WHERE da | `->where('status', OrderStatus::Pending)` |
| Barcha variantlar | `OrderStatus::cases()` |

---

> 💡 **Eslatma:**
> PHP Enum klassi ishlatish — bu **zamonaviy va xavfsiz** usul.
> Xato qiymat yozib bo'lmaydi, kod aniq va tushunarli bo'ladi.
> Katta loyihalarda har doim shu usuldan foydalaning!