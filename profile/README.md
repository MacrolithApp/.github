# ⚡ Macrolith ⚡

> **Macro** calculations meets **Modular Monolith** architecture.

Macrolith is an AI-powered weekly meal planning application. Instead of tracking what you eat, Macrolith generates a complete, personalized 7-day meal plan based on your body metrics and goal — so you always know exactly what to eat, when, and how much.

---

## 🎯 What It Does?

You tell Macrolith your age, weight, height, gender, activity level, and goal.
It generates a full week of meals — breakfast, lunch, dinner, and snacks — with calories and macros calculated for every meal, every day, and the entire week!

> *No food diary. No calorie logging. Just a clear plan to follow.*

**Goal types supported:**
- 🥗 Cutting — caloric deficit to lose weight and keep muscle
- ⚖️ Maintaining — sustain current weight
- 📈 Bulking — caloric surplus to build muscle

---

## 🧩 Architecture

Macrolith is built as a **modular monolith**, following **Clean Architecture** principles — one deployable unit, cleanly separated into independent modules with strict boundaries. Each module owns its domain, its persistence, its business logic and its API surface.

![Architecture](./architecture.png)

Each module (except PlanGenerator) follows a 4-layer structure:

```
Module/
├── Api/           # Controllers, routes
├── Persistence/   # Repositories, database access
├── Application/   # Use cases, services
└── Domain/        # Entities, business rules
```

`PlanGenerator` is application-only — it owns no data, it just builds the plan.

---

## 💡 Data Model

```
User → Goal → WeeklyPlan → DailyPlan → Meal → FoodItem → Food
```

- **User** — profile and body metrics
- **Goal** — goal type, start/end date, target weight
- **WeeklyPlan** — the generated plan, total and daily calorie summary
- **DailyPlan** — one day in the week, with pre-computed macro totals
- **Meal** — a meal slot (breakfast/lunch/snack/dinner), marked optional if skippable
- **FoodItem** — a food + grams quantity within a meal
- **Food** — the nutritional database (calories, protein, carbs, fats, fiber, sodium per 100g)
