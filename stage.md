# 🎯 STAGE 1 — Server + Database (Foundation)

**Outcome:** Your server runs and talks to MySQL.

You should end this stage able to:

* Start server
* Hit a test route
* Run a SQL query from backend

If this isn’t working, nothing else matters.

---

# 🎯 STAGE 2 — Users System

**Outcome:** Users exist in your system.

Build:

* Create user
* Get all users
* Get user by ID

You just learned CRUD + DB relations.

---

# 🎯 STAGE 3 — Authentication

**Outcome:** System knows who a user is.

Build:

* Register
* Login
* Password hashing
* JWT creation
* Middleware to protect routes

Now your backend has identity.

---

# 🎯 STAGE 4 — Restaurants

**Outcome:** The app has businesses.

Build:

* Create restaurant
* List restaurants

This introduces relationships.

---

# 🎯 STAGE 5 — Menu Items

**Outcome:** Restaurants now have food.

Build:

* Add menu item to restaurant
* Get menu by restaurant

You just handled foreign keys.

---

# 🎯 STAGE 6 — Cart System

**Outcome:** Users can prepare an order.

Build:

* Add item to cart
* View cart
* Remove item

Add rule:
A cart can only contain items from one restaurant.

Now you’re doing business logic.

---

# 🎯 STAGE 7 — Orders (Core Backend Skill)

**Outcome:** Real system behavior.

When user checks out:

1. Read cart
2. Calculate total
3. Create order
4. Move cart items into order items table
5. Clear cart

Add order statuses:
Pending → Accepted → Cooking → Delivering → Delivered

This stage proves you can build real systems.

---

# 🎯 STAGE 8 — Drivers

**Outcome:** Delivery system works.

Build:

* Mark driver available/unavailable
* Assign driver to order

Now you built a multi-role system.

---

# 🧠 THIS IS YOUR TASK

You are not “learning backend”.

You are executing:

```
Users → Auth → Restaurants → Menu → Cart → Orders → Drivers
```

That is the project.

No more confusion. Start at **Stage 1** and move forward only when each stage works.
