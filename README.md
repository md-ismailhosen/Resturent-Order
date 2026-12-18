# Restaurant Ordering System (DIU Campus Bistro)

**Course:** Object-Oriented Programming (Java) Lab — Mini Lab Project (Project #7)  
**Institution:** Daffodil International University (DIU), Department of Computer Science and Engineering (CSE)

---

## 1. Project Overview
A console-based Java application for managing a restaurant's daily ordering workflow:
- **Menu Management:** View the categorized menu, add new Food/Beverage/Dessert items, update prices, toggle availability, remove items, and search by keyword or maximum price.
- **Customer Orders:** Create Dine-In (with table number), Takeaway, or Home Delivery orders; add/update/remove items with optional kitchen notes; track order status (`PENDING`, `PAID`, `CANCELLED`).
- **Flexible Discounts:** Apply VIP/loyalty percentage discounts, flat discounts with minimum spend, or promo codes (`DIU10`, `FEAST20`, `VIP15`).
- **Billing & Printed Receipts:** Calculates subtotal, discount, 5% VAT, grand total, and change returned; prints formatted receipts on the console and saves each receipt to `receipts/<OrderId>_receipt.txt`.

---

## 2. OOP Concepts Applied

| OOP Concept | How It Is Implemented in This Project |
|---|---|
| **Classes & Objects** | 18+ cohesive classes across `model`, `discount`, `service`, `exception`, and `util` packages instantiated during menu, order, and billing operations. |
| **Constructors** | Parameterized and overloaded constructors (`MenuItem`, `Customer`, `OrderItem`, `PercentageDiscount`, `Order`) using `this(...)` and `super(...)`. |
| **Encapsulation** | All fields are `private` with validation inside getters/setters (`MenuItem`, `FoodItem`, `OrderItem`, `Order`). |
| **Inheritance** | `FoodItem`, `BeverageItem`, and `DessertItem` extend the abstract `MenuItem` superclass; custom exceptions extend `Exception`. |
| **Polymorphism** | **Runtime overriding:** `calculatePrice()`, `getCategory()`, `getItemDetails()` in `MenuItem` subclasses; `calculateDiscount()` in `Discountable` implementations; `formatReceipt()` in `Printable`. **Compile-time overloading:** `Order.addItem(...)` (3 overloads) and `MenuManager.searchMenuItems(...)` (2 overloads). |
| **Abstraction** | Abstract class `MenuItem` plus interfaces `Discountable` and `Printable`. |
| **Collections** | `ArrayList<MenuItem>`, `ArrayList<OrderItem>`, `ArrayList<Order>`, and `LinkedHashMap<String, Discountable>` for promo codes. |
| **Exception Handling** | Custom checked exceptions (`InvalidMenuItemException`, `InvalidOrderException`, `InsufficientPaymentException`) and `try-catch` input validation in `InputHelper`. |

---

## 3. Project Structure

```text
RestaurantOrderingSystem/
├── src/com/restaurant/
│   ├── Main.java                              # Menu-driven console UI
│   ├── model/
│   │   ├── MenuItem.java                      # Abstract base class
│   │   ├── FoodItem.java                      # Subclass (Regular / Large 1.25x)
│   │   ├── BeverageItem.java                  # Subclass (volume ml, chilled/hot)
│   │   ├── DessertItem.java                   # Subclass (sugar-free, +40 BDT topping)
│   │   ├── Customer.java                      # Customer info & VIP status
│   │   ├── Order.java                         # Order logic, VAT, payment & receipt
│   │   ├── OrderItem.java                     # Line item (MenuItem + quantity + note)
│   │   ├── OrderStatus.java                   # PENDING, PAID, CANCELLED
│   │   ├── OrderType.java                     # DINE_IN, TAKEAWAY, DELIVERY
│   │   └── Printable.java                     # Receipt formatting interface
│   ├── discount/
│   │   ├── Discountable.java                  # Discount strategy interface
│   │   ├── NoDiscount.java
│   │   ├── PercentageDiscount.java
│   │   ├── FlatDiscount.java
│   │   └── PromoCodeDiscount.java
│   ├── service/
│   │   ├── MenuManager.java                   # Catalog CRUD & overloaded search
│   │   └── OrderManager.java                  # Order lifecycle, promos, file export
│   ├── exception/
│   │   ├── InvalidMenuItemException.java
│   │   ├── InvalidOrderException.java
│   │   └── InsufficientPaymentException.java
│   └── util/
│       └── InputHelper.java                   # Safe Scanner input validation
├── test/com/restaurant/
│   └── RestaurantSystemTest.java              # Self-contained verification tests
├── docs/
│   ├── Project_Report.pdf                     # Short project report
│   ├── UML_Class_Diagram.md                   # Mermaid UML diagram
│   ├── uml_class_diagram.svg                  # Vector UML class diagram
│   └── screenshots/                           # Terminal output screenshots
└── receipts/                                  # Auto-generated printed receipts
```

---

## 4. How to Compile & Run

### Using Terminal (Windows PowerShell / CMD / Linux / macOS)
```bash
# Compile source files
javac -d out src/com/restaurant/exception/*.java src/com/restaurant/discount/*.java src/com/restaurant/model/*.java src/com/restaurant/service/*.java src/com/restaurant/util/*.java src/com/restaurant/Main.java

# Run the application
java -cp out com.restaurant.Main
```

On Windows PowerShell, you can compile all `.java` files cleanly with:
```powershell
New-Item -ItemType Directory -Force -Path "out" | Out-Null
$files = Get-ChildItem -Recurse -Filter *.java -Path "src" | ForEach-Object { $_.FullName }
javac -d out $files
java -cp out com.restaurant.Main
```

### Run Automated Verification Tests
```powershell
javac -cp out -d out test/com/restaurant/RestaurantSystemTest.java
java -cp out com.restaurant.RestaurantSystemTest
```

---

## 5. Sample Printed Receipt

```text
========================================================
                   DIU CAMPUS BISTRO
          Daffodil Smart City, Ashulia, Dhaka
                 Tel: +880 1700-000000
========================================================
Order ID   : ORD-1001           Status : PAID
Date/Time  : 18-Dec-2026 06:21 PM
Customer   : Tasnim Islam (01715001122)
Order Type : Dine-In (Table #4)
--------------------------------------------------------
Item                      Qty   Unit(BDT)    Total(BDT)
--------------------------------------------------------
Kacchi Biryani              2      320.00        640.00
   Note: Less oil
Borhani                     2       80.00        160.00
Chocolate Brownie           1      200.00        200.00
--------------------------------------------------------
Subtotal:                                    1000.00 BDT
Discount (Promo FEAST20 (20% up t...):       -200.00 BDT
VAT (5%):                                      40.00 BDT
--------------------------------------------------------
GRAND TOTAL:                                  840.00 BDT
--------------------------------------------------------
Payment Method:                                     Cash
Amount Paid:                                 1500.00 BDT
Change Returned:                              660.00 BDT
========================================================
             Thank you for dining with us!
                   Please come again.
========================================================
```
