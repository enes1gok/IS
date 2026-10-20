# IS 503 — Chapter 3 Mini Assignment 1: Step-by-Step ER Modeling Guide

> **Course:** IS 503 — Database Concepts and Applications (METU Informatics Institute)  
> **Assignment Document:** [Ch03-MINI ASSIGNMENT1.pdf](Ch03-MINI%20ASSIGNMENT1.pdf)  
> **Official Instructor Solutions Deck:** [Ch03_ER_discussion_examples -Part3.pdf](../slides/Ch03_ER_discussion_examples%20-Part3.pdf)  
> **Classroom Discussion & Assumptions Guide:** [ch03_er_discussion_examples.md](../notes/ch03_er_discussion_examples.md#part-7-mini-assignment-case-studies--official-instructor-solutions)  
> **Related Notes:** [ch03_part1_er_model_slides.md](../notes/ch03_part1_er_model_slides.md), [ch03_part2_er_constraints_slides.md](../notes/ch03_part2_er_constraints_slides.md), [ch04_eer_model_slides.md](../notes/ch04_eer_model_slides.md)

---

## 🎯 Part 1: The 6-Step Exam Strategy for ER/EER Word Problems

When you face a dense paragraph on a quiz or exam, **never start drawing boxes randomly**. Follow this exact 6-pass algorithm over the text:

| Step | What to Hunt For in the Text | ER Symbol to Draw | Classic Exam Trap to Avoid |
| :--- | :--- | :--- | :--- |
| **Step 1: Nouns $\to$ Entities vs. Attributes** | Repeated nouns that have their own properties or lifecycle (e.g., *User, Item, Bill, Group*). | **Rectangle** (Strong Entity) | **Foreign-key-as-attribute trap:** If the prompt says *"Bill has an associated group name and person who paid"*, do **NOT** draw `GroupName` or `Payer` as ovals on `BILL`! Those are **relationships** to `GROUP` and `USER`. |
| **Step 2: Weak Entities** | Phrases like *"cannot have two X with the same name for the same user, but different users can use the same name"* or *"if User leaves, X is deleted automatically"*. | **Double Rectangle** + **Double Diamond** + **Dashed Underline** (Partial Key) | Making `Name` a global primary key when it is only unique **per owner**. |
| **Step 3: Attributes & Special Ovals** | - *"Unique ID / automatically assigned"* $\to$ **Key**<br>- *"Automatically calculated / average / total / balance"* $\to$ **Derived**<br>- *"Up to N values"* (if simple) $\to$ **Multivalued** | - **Underlined Oval** (`<u>ID</u>`)<br>- **Dashed Oval** (Derived)<br>- **Double Oval** (Multivalued) | Storing calculated totals/balances as regular stored attributes instead of **Dashed Ovals** (derived attributes). |
| **Step 4: Verbs $\to$ Relationships** | Action verbs linking two entities (*pins, creates, rates, pays, splits*). Check if the same two entities have **more than one** distinct verb between them! | **Diamond** (or **Recursive Diamond** with Role Names if an entity links to itself) | Merging two different relationships (e.g., `CREATES` vs. `FAVOURITES`, or `PAID_BY` vs. `SPLITS`) into a single diamond. |
| **Step 5: Relationship Attributes** | Quantities, ratings, or shares that change when *either* participating entity changes (e.g., *"rating a user gives a combination"*, *"amount a user owes on a bill"*). | **Oval attached to the Diamond** | Attaching `Rating` to `COMBINATION` (which only stores one rating total) instead of the `RATES` relationship between `USER` and `COMBINATION`. |
| **Step 6: `(min, max)` & Participation Constraints** | Scan for numbers and mandatory words:<br>- *"always / must / default at beginning"* $\to$ `min = 1` (Double line)<br>- *"can / may"* $\to$ `min = 0` (Single line)<br>- *"at most 5 / only one"* $\to$ `max = 5` or `max = 1` | Place `(min, max)` **next to the entity** looking away toward the diamond (or `1:N`/`M:N` + double/single lines). | Confusing `(min, max)` placement with Crow's Foot! In Chen `(min, max)` notation, `E1 --(min, max)-- <R>` describes how many times **one instance of `E1`** participates in `R`. |

---

## 👗 Part 2: Step-by-Step Walkthrough of Question 1 (Lookbook Design Application)

### Step 1 & Step 2: Identify Strong and Weak Entities

Let's scan the paragraph for objects that hold multiple attributes or participate in relationships:

1. **`USER` (Strong Entity)**
   - **Evidence:** *"Users are registered to the application by providing an account name, name, surname, e-mail address, and birthday. The system automatically assigns a user ID..."*
2. **`ITEM` (Strong Entity)**
   - **Evidence:** *"Users can pin items... Once all the data is entered, the system assigns a unique ID for the item in the system."*
   - *Design Note on `CATEGORY`:* The prompt states *"enter its category (dress, top, tunic, t-shirt, jacket, etc.)"* and at the very end *"An item can belong to only one category."*
     - **Option A (Simple Attribute):** Since Category only has a name and an item belongs to only one category (not multivalued), `Category` is a single-valued atomic attribute of `ITEM`.
     - **Option B (Entity):** Model `CATEGORY(<u>CategoryName</u>)` as an entity with `ITEM (1,1) — <BELONGS_TO> — (0,N) CATEGORY`. *(State whichever assumption you choose; both are valid in Ch03 Discussion Example 1 as long as you don't do both!)*
3. **`WARDROBE` (Weak Entity or Strong Entity owned by `USER`)**
   - **Evidence:** *"they can add any item into one of their wardrobes (aka item gallery). They can have several wardrobes to store items."*
   - Since a wardrobe belongs strictly to a specific user ("their wardrobes"), if it has no global ID of its own, it is a **Weak Entity** identified by `<u>WardrobeName</u>` (partial key, dashed underline) and owner `USER`. (If you assume the system assigns a `<u>WardrobeID</u>`, state that assumption and draw a strong entity with `(1,1)` total participation to `USER`).
4. **`LOOKBOOK` (Weak Entity — 100% Textbook Trigger!)**
   - **Evidence:**
     1. *"users can name these lookbooks, but they cannot have two lookbooks with the same name. However, the same name can be used by different users."* $\implies$ **`LookbookName` is a Partial Key (Discriminator)!**
     2. *"If a user leaves the system for good, their lookbooks and created combinations will be removed from the system automatically."* $\implies$ **Existence Dependency!**
   - **Conclusion:** `LOOKBOOK` **must** be a **Weak Entity** (double rectangle) connected via an **Identifying Relationship** `OWNS_LOOKBOOK` (double diamond) to `USER`.
5. **`COMBINATION` (Strong or Weak Entity)**
   - **Evidence:** *"Users can also create combinations of various items to create a style... Different users can name each combination without any constraint i.e. two combinations can have the same name or a combination name might be null... If a user leaves the system for good, their lookbooks and created combinations will be removed from the system automatically."*
   - **Why did the professor tell you `CombinationName` can be duplicate or null?**
     - To warn you that **`CombinationName` CANNOT be a key or partial key!**
     - Therefore, `COMBINATION` must have a system-generated identifier `<u>CombinationID</u>`. Because its existence depends on the creator `USER` (and it *"can be only saved in lookbooks"*), `COMBINATION` has **total participation `(1, 1)`** in `CREATES_COMBINATION` with `USER` and `SAVED_IN` with `LOOKBOOK`.

---

### Step 3: Classify All Attributes (Keys, Composite, Derived)

| Entity | Key Attribute(s) | Simple / Composite Attributes | Derived Attributes (Dashed Oval) |
| :--- | :--- | :--- | :--- |
| **`USER`** | `<u>UserID</u>` *(Note: `AccountName` & `Email` are also unique candidate keys)* | `AccountName`, `Email`, `Birthday`, Composite `FullName(Name, Surname)` | — |
| **`ITEM`** | `<u>ItemID</u>` | `Category`, `Price`, `BrandName`, `WebAddress`, `ImageWebAddress`, `Description`, `Season`, `Style` | — |
| **`WARDROBE`** | Partial key: `WardrobeName` (or `<u>WardrobeID</u>`) | — | — |
| **`LOOKBOOK`** | Partial key: `LookbookName` (dashed underline, weak entity of `USER`) | `Occasion` *(if stored per lookbook)*, `IsDefault` *(optional boolean)* | — |
| **`COMBINATION`** | `<u>CombinationID</u>` | `CombinationName` *(nullable)*, `Occasion` *(all, evening, daytime, work)*, `Season`, `GeneratedImage` | **`TotalCost`** *(sum of item prices)*,<br>**`AverageRating`** *(avg of user ratings)* |

---

### Step 4, 5 & 6: Relationships, Relationship Attributes & `(min, max)` Constraints

Look at how every sentence gives you the exact `(min, max)` numbers:

1. **`PINS` (`USER` — `ITEM`) — `1:N`**
   - A user can pin 0 or many items $\to$ `USER (0, N)`
   - An uploaded item is pinned by 1 user $\to$ `ITEM (1, 1)`
2. **`HAS_WARDROBE` (`USER` — `WARDROBE`) — `1:N` (Identifying if `WARDROBE` is Weak)**
   - A user can have several wardrobes $\to$ `USER (0, N)`
   - Each wardrobe belongs to 1 user $\to$ `WARDROBE (1, 1)`
3. **`STORES_ITEM` (`WARDROBE` — `ITEM`) — `M:N`**
   - *"Users can browse the uploaded items in the system and they can add any item into one of their wardrobes... However, an item can be saved in only one of the wardrobes of the user."*
   - A wardrobe can store 0 or many items $\to$ `WARDROBE (0, N)`
   - An item in the system can be saved by different users into their respective wardrobes $\to$ `ITEM (0, N)`
   - **Constraint Note to write beside diagram:** *"Business rule: For a given User, an Item can appear in at most 1 of that User's Wardrobes."* (If you instead assume an Item is only ever stored in the uploader's wardrobe, then `ITEM` has `(0, 1)`).
4. **`OWNS_LOOKBOOK` (`USER` ══ `LOOKBOOK`) — `1:N` Identifying Relationship (Double Diamond)**
   - *"Each user has a default lookbook at the beginning but they can create many lookbooks"* $\to$ **`USER (1, N)`** (**Total participation / double line** on `USER` too, because every user gets a default lookbook upon registration!).
   - Each lookbook belongs to 1 user $\to$ **`LOOKBOOK (1, 1)`** (Total participation / double line).
5. **`CREATES_COMBINATION` (`USER` — `COMBINATION`) — `1:N`**
   - A user can create 0 or many combinations $\to$ `USER (0, N)`
   - Each combination is created by 1 user (and deleted if that user leaves) $\to$ **`COMBINATION (1, 1)`** (Total participation).
6. **`SAVED_IN_LOOKBOOK` (`COMBINATION` — `LOOKBOOK`) — `1:N` (or `M:N`)**
   - *"these styles can be only saved in lookbooks."* $\to$ **`COMBINATION (1, N)`** (or `(1, 1)` if initially saved in one lookbook; total participation because a combination can *only* be saved in lookbooks!).
   - A lookbook can contain 0 or many combinations $\to$ `LOOKBOOK (0, N)`.
7. **`INCLUDES_ITEM` (`COMBINATION` — `ITEM`) — `M:N` with Upper Bound `5`!**
   - *"A combination (aka style) cannot have more than five items."*
   - Each combination must include at least 1 (or 2) items and **at most 5** items $\to$ **`COMBINATION (1, 5)`**!
   - An item can be used in 0 or many combinations (*"The same item can be used under different lookbooks of the same user"*) $\to$ **`ITEM (0, N)`**.
8. **`RATES` (`USER` — `COMBINATION`) — `M:N` with Relationship Attribute**
   - *"Users can rate combinations... The system also displays the average rating of combinations."*
   - `USER (0, N)` — `<RATES>` — `(0, N) COMBINATION`
   - **Relationship Attribute on `RATES`:** **`Rating`** (or `Score`).
   - **Derived Attribute on `COMBINATION`:** **`AverageRating`** (dashed oval).
9. **`FAVOURITES` (`LOOKBOOK` — `COMBINATION`) — `M:N`**
   - *"and add them as their favourites in their own lookbooks."*
   - A user can add any combination as a favourite into their own lookbook $\to$ `LOOKBOOK (0, N)` — `<FAVOURITES>` — `(0, N) COMBINATION`.
10. **`FOLLOWS` (`USER` — `USER`) — Recursive `M:N` Relationship**
    - *"Users can also follow other users."*
    - **Role 1:** `Follower (0, N)`
    - **Role 2:** `Followed (0, N)`

---

### Visual Architecture Diagram — Question 1

```mermaid
flowchart TB
    USER["<b>USER</b><br/><u>UserID</u>, AccountName, Email,<br/>Birthday, FullName(Name, Surname)"]
    ITEM["<b>ITEM</b><br/><u>ItemID</u>, Category, Price, BrandName,<br/>WebAddress, ImageWebAddress,<br/>Description, Season, Style"]
    WARDROBE[["<b>WARDROBE</b> (Weak)<br/><u>WardrobeName</u> (dashed)"]]
    LOOKBOOK[["<b>LOOKBOOK</b> (Weak)<br/><u>LookbookName</u> (dashed)"]]
    COMB["<b>COMBINATION</b><br/><u>CombinationID</u>, CombinationName,<br/>Occasion, Season, GeneratedImage,<br/><i>/TotalCost/ (derived)</i>,<br/><i>/AverageRating/ (derived)</i>"]

    FOLLOWS{"FOLLOWS<br/>(Recursive M:N)"}
    PINS{"PINS<br/>(1:N)"}
    HAS_W{{"HAS_WARDROBE<br/>(1:N Identifying)"}}
    STORES{"STORES_ITEM<br/>(M:N)"}
    OWNS_LB{{"OWNS_LOOKBOOK<br/>(1:N Identifying)"}}
    CREATES_C{"CREATES<br/>(1:N)"}
    INCLUDES{"INCLUDES<br/>(M:N)"}
    SAVED_IN{"SAVED_IN<br/>(M:N / 1:N)"}
    FAV{"FAVOURITES<br/>(M:N)"}
    RATES{"RATES (M:N)<br/>[Attr: Rating]"}

    USER -- "Follower (0,N)" --> FOLLOWS
    FOLLOWS -- "Followed (0,N)" --> USER

    USER -- "(0,N)" --> PINS
    PINS === "(1,1)" === ITEM

    USER -- "(0,N)" --> HAS_W
    HAS_W === "(1,1)" === WARDROBE

    WARDROBE -- "(0,N)" --> STORES
    STORES -- "(0,N)" --> ITEM

    USER === "(1,N)" === OWNS_LB
    OWNS_LB === "(1,1)" === LOOKBOOK

    USER -- "(0,N)" --> CREATES_C
    CREATES_C === "(1,1)" === COMB

    COMB === "(1,5)" === INCLUDES
    INCLUDES -- "(0,N)" --> ITEM

    LOOKBOOK -- "(0,N)" --> SAVED_IN
    SAVED_IN === "(1,N)" === COMB

    LOOKBOOK -- "(0,N)" --> FAV
    FAV -- "(0,N)" --> COMB

    USER -- "(0,N)" --> RATES
    RATES -- "(0,N)" --> COMB
```

### 📸 Official Instructor Solution Diagram (Part 3, Slide 14)

> 🔗 **See full slide diagram:** [ch03-disc_part3_p14.jpg](../slides/figures/ch03-disc_part3_p14.jpg)  
> 📖 **Deep-dive analysis:** [Case Study 1: Lookbook Design Application](../notes/ch03_er_discussion_examples.md#case-study-1-lookbook-design-application)

Key differences & nuances in Prof. Temizel's official solution:
* **`PINNED_ITEM`:** Handled as a strong entity pinned by 1 user (`USER (0,N) — <PIN> — (1,1) PINNED_ITEM`).
* **`WARDROBE`:** Formally modeled as a **Weak Entity** with partial key `<u>WID</u>` and title `WTitle`.
* **`STYLE_COMBINATION`:** Formally modeled as a **Strong Entity** (`<u>SID</u>`, `(1,1)` total participation in `CREATE`, cascade delete). It is **not** weak because its name may repeat or be null!
* **`LIKE` Relationship:** Connects `USER (0,N)` to `STYLE_COMBINATION (0,M)` with relationship attributes `Rate` and `Favorite`. `PUT` to `LOOKBOOK` merely records containment.

---

## 💸 Part 3: Step-by-Step Walkthrough of Question 2 (IntelligentSplit Application)

### Step 1 & Step 2: Identify Entities (and Avoid the Foreign Key Trap!)

Let's scan Question 2 for the core entities:

1. **`USER` (Strong Entity)**
   - **Evidence:** *"Users first create an account by entering their full name, email, phone and password. Then, they can enter the details of their friends including their email addresses, full names, and phone numbers."*
   - **Crucial Design Decision — Is `FRIEND` a separate entity or a `USER`?**
     - Notice that a "friend" has the exact same attributes (`Email`, `FullName`, `Phone`) and can be invited to groups and split bills just like any user!
     - Therefore, a friend is simply another **`USER`** in the system (connected via a recursive **`FRIENDS_WITH`** relationship), where `Password` may be null until they claim/register their account. *(If you instead model `FRIEND` as a subtype or separate entity, you would have to duplicate all group and bill relationships—so keeping a single `USER` entity with a recursive `FRIENDS_WITH` relationship is much cleaner!)*
2. **`GROUP` (Strong Entity)**
   - **Evidence:** *"Each group is saved with a unique group name, date of foundation, description and type (apartment, house, trip, other) information in the database."*
   - Key Attribute: `<u>GroupName</u>`.
3. **`BILL` (Strong Entity)**
   - **Evidence:** *"When a user pays for the bill, an ID is automatically generated for the bill. Users can enter the description, its amount, date, associated group name, the person who paid the bill and split type (“split equally” or ”split unequally”)."*
   - Key Attribute: `<u>BillID</u>`.
   - ⚠️ **EXAM TRAP WARNING:** The text says *"Users can enter... associated group name, the person who paid the bill"*.
     - In the application UI, the user selects a group name and payer from a dropdown.
     - In an **ER Diagram**, you **MUST NOT** put `AssociatedGroupName` or `PersonWhoPaid` as attributes inside `BILL`! Instead, those are represented by the relationships **`ASSIGNED_TO`** (between `BILL` and `GROUP`) and **`PAID_BY`** (between `BILL` and `USER`).

---

### Step 3: Classify Attributes & Spot the 3 Derived Balance Attributes!

Look at the last four sentences of Question 2:
- *"Each user can see her balance in each group: How much she paid and the remaining amount."*
- *"In addition, the application shows who is owed to whom in each group and its amount."*
- *"Each user can also see her balance: how much she owes in overall and the remaining amount."*

Why are all of these **Derived Attributes** (Dashed Ovals)?
Because every time a bill is added or split, these numbers are **mathematically computed** from the `BILL.Amount` and `SPLITS.ShareAmount` records!
- **On `USER` (Entity-level derived attributes):**
  - `OverallTotalOwed` (dashed oval)
  - `OverallRemainingBalance` (dashed oval)
- **On `MEMBER_OF` (`USER` — `GROUP` relationship-level derived attributes):**
  - `GroupTotalPaid` (dashed oval — how much she paid in that specific group)
  - `GroupRemainingBalance` (dashed oval — remaining amount in that specific group)

| Entity | Key Attribute | Simple / Composite Attributes | Derived Attributes (Dashed Oval) |
| :--- | :--- | :--- | :--- |
| **`USER`** | `<u>Email</u>` (or `<u>UserID</u>`) | `FullName(Name, Surname)`, `Phone`, `Password` | **`OverallOwed`**, **`OverallRemainingAmount`** |
| **`GROUP`** | `<u>GroupName</u>` | `DateOfFoundation`, `Description`, `Type` *(apartment, house, trip, other)* | — |
| **`BILL`** | `<u>BillID</u>` | `Description`, `Amount`, `Date`, `SplitType` *("split equally", "split unequally")* | — |

---

### Step 4, 5 & 6: Relationships, Relationship Attributes & `(min, max)` Constraints

1. **`FRIENDS_WITH` (`USER` — `USER`) — Recursive `M:N` Relationship**
   - *"enter the details of their friends"*
   - Roles: `User (0, N)` and `Friend (0, N)`.
2. **`CREATES_GROUP` (`USER` — `GROUP`) — `1:N`**
   - *"Users can create groups"*
   - A user can create 0 or many groups $\to$ `USER (0, N)`
   - Each group is created by 1 user $\to$ `GROUP (1, 1)`
3. **`MEMBER_OF` (`USER` — `GROUP`) — `M:N` with Derived Relationship Attributes**
   - *"share expenses with other group members... A user can invite her friends to a group."*
   - A user can be a member of 0 or many groups $\to$ `USER (0, N)`
   - A group has at least 1 (or 2) and many members $\to$ **`GROUP (1, N)`** (Total participation).
   - **Derived Relationship Attributes on `MEMBER_OF`:**
     - `TotalPaidInGroup` (dashed oval)
     - `RemainingBalanceInGroup` (dashed oval)
4. **`ASSIGNED_TO` (`BILL` ══ `GROUP`) — `N:1`**
   - *"A bill should always be assigned to a group and a group may include at least more than one bill."*
   - Every bill must belong to exactly 1 group $\to$ **`BILL (1, 1)`** (**Total participation / double line**).
   - A group can have 0 or many bills (or `(1, N)` if a group must have at least one bill; state your assumption!) $\to$ **`GROUP (0, N)`** (or `(1, N)`).
5. **`PAID_BY` (`BILL` ══ `USER`) — `N:1` (Who paid the bill upfront)**
   - *"When a user pays for the bill... the person who paid the bill"*
   - Each bill is paid by 1 user $\to$ **`BILL (1, 1)`** (Total participation).
   - A user can pay for 0 or many bills $\to$ **`USER (0, N)`**.
6. **`SPLITS` / `SHARES_BILL` (`BILL` ══ `USER`) — `M:N` with Stored Relationship Attribute (Who owes how much on the bill)**
   - *"The split information, more specifically whom is required to pay the bill and the amount a user is going to pay is also provided in the application."*
   - Every bill is split among 1 or more users $\to$ **`BILL (1, N)`** (Total participation).
   - A user can be included in the split of 0 or many bills $\to$ **`USER (0, N)`**.
   - **Stored Relationship Attribute on `SPLITS`:** **`ShareAmount`** (the amount that specific user is required to pay for that specific bill).
7. **`OWES_IN_GROUP` (Optional Ternary or Derived Relationship: `USER` — `USER` — `GROUP`)**
   - *"In addition, the application shows who is owed to whom in each group and its amount."*
   - Because "who owes whom in each group" is mathematically derived from `PAID_BY` and `SPLITS` for bills in that `GROUP`, you can either note it as a derived view/query from `BILL`, `PAID_BY`, and `SPLITS`, OR draw a ternary/derived relationship `OWES_IN_GROUP` between `Debtor (USER)`, `Creditor (USER)`, and `GROUP` with derived attribute `OwedAmount` (dashed oval).

---

### Visual Architecture Diagram — Question 2

```mermaid
flowchart TB
    USER["<b>USER</b><br/><u>Email</u>, FullName(Name, Surname),<br/>Phone, Password,<br/><i>/OverallOwed/ (derived)</i>,<br/><i>/OverallRemaining/ (derived)</i>"]
    GROUP["<b>GROUP</b><br/><u>GroupName</u>, DateOfFoundation,<br/>Description, Type"]
    BILL["<b>BILL</b><br/><u>BillID</u>, Description, Amount,<br/>Date, SplitType"]

    FRIENDS{"FRIENDS_WITH<br/>(Recursive M:N)"}
    CREATES_G{"CREATES_GROUP<br/>(1:N)"}
    MEMBER{"MEMBER_OF (M:N)<br/>[Derived: /GroupPaid/,<br/>/GroupRemaining/]"}
    ASSIGNED{"ASSIGNED_TO<br/>(N:1)"}
    PAID_BY{"PAID_BY<br/>(N:1)"}
    SPLITS{"SPLITS (M:N)<br/>[Attr: ShareAmount]"}

    USER -- "User (0,N)" --> FRIENDS
    FRIENDS -- "Friend (0,N)" --> USER

    USER -- "(0,N)" --> CREATES_G
    CREATES_G === "(1,1)" === GROUP

    USER -- "(0,N)" --> MEMBER
    MEMBER === "(1,N)" === GROUP

    BILL === "(1,1)" === ASSIGNED
    ASSIGNED -- "(0,N)" --> GROUP

    BILL === "(1,1)" === PAID_BY
    PAID_BY -- "(0,N)" --> USER

    BILL === "(1,N)" === SPLITS
    SPLITS -- "(0,N)" --> USER
```

### 📸 Official Instructor Solution Diagram (Part 3, Slide 25)

> 🔗 **See full slide diagram:** [ch03-disc_part3_p25.jpg](../slides/figures/ch03-disc_part3_p25.jpg)  
> 📖 **Deep-dive analysis:** [Case Study 2: IntelligentSplit Expense Application](../notes/ch03_er_discussion_examples.md#case-study-2-intelligentsplit-expense-application)

Key differences & nuances in Prof. Temizel's official solution:
* **`PERSON` Superclass & `USER` Subclass:** Rather than a simple recursive relationship on `USER`, the official design models `PERSON(<u>Email</u>, FullName, Phone, TotalOwed [derived], TotalRemaining [derived])` with a specialized subclass `USER(Password)`. This allows unregistered friends to participate in groups, splits, and payments.
* **`FRIEND_OF` Relationship:** Modeled as an M:N relationship between `USER` and `PERSON` (a user enters friends, who are persons).
* **`MEMBER_OF` Attributes:** `Paid` and `Remaining` are placed as **derived attributes (dashed ovals)** directly on the `MEMBER_OF` relationship between `PERSON` and `GROUP`.
* **`BILL` Constraints:** `BILL (1,1)` in `BELONGS_TO` with `GROUP (0,N)`, and `BILL (1,1)` in `PAYS` with `PERSON (0,N)`.

---

## 🏆 Checklist Before Submitting Any IS 503 ER Diagram

1. **Did you underline every Strong Entity's Primary Key (`<u>Key</u>`) and dashed-underline every Weak Entity's Partial Key?**
2. **Did you use Double Rectangles and Double Diamonds for every Weak Entity (`LOOKBOOK`, `WARDROBE`)?**
3. **Did you draw Derived Attributes (`TotalCost`, `AverageRating`, `Balances`) as Dashed Ovals?**
4. **Did you put Role Names on every Recursive Relationship (`FOLLOWS`: *Follower/Followed*; `FRIENDS_WITH`: *User/Friend*)?**
5. **Did you remove all "Foreign Key" attributes from entities (`GroupName` and `Payer` must NOT be ovals on `BILL`)?**
6. **Did you write a 3–4 bullet "Assumptions" list at the bottom of your page?** *(Prof. Temizel specifically grades whether your `(min, max)` constraints match your stated assumptions!)*
