# Diet-Optimization
# Diet Optimization for James's Trip

## 📌 Project Overview
This project applies **Linear Programming (LP)** to design an optimal 7-day meal plan for James, who is traveling to Costa Rica.  
James has **dietary restrictions due to diabetes**, as well as budget constraints.  
To simplify his food choices, he plans to eat exclusively at **Subway** during the trip.  

The optimization problem minimizes **total food cost** while meeting all **nutritional constraints** provided by his dietician.  
We modeled and solved this using **Excel Solver** and **AMPL**, obtaining the same optimal solution in both environments.  

---

## 🎯 Objectives
- Select meals from a **shortlisted set of 16 Subway items**.  
- Ensure **each item is chosen at least once** during the 7 days.  
- Include **tomatoes and spinach daily** as per dietician advice.  
- Ensure all nutrients fall within recommended **min/max ranges**:  
  - Total Fat: 40–350 g  
  - Protein: 500–1000 g  
  - Carbohydrates: 350–1800 g  
  - Saturated Fat: ≤ 160 g  
  - Sodium: ≤ 18,000 mg  
  - Sugars: ≤ 350 g  
  - Added Sugars: ≤ 180 g  

- Minimize **weekly cost** while keeping servings in **integer values** for practical feasibility.

---

## 🗃️ Dataset
We used Subway menu data for 16 items, including **calories, fat, saturated fat, sodium, carbs, sugars, protein, and cost**.  

Sample items include:  
- Grilled Chicken Bowl  
- Oven Roasted Turkey  
- Roast Beef  
- Black Forest Ham  
- Veggie Delite Salad  
- Multigrain & Italian Bread  
- Spinach and Tomatoes  

📄 Full dataset included in: [`Project_SUBWAY_DATASET.pdf`](./data/Project_SUBWAY_DATASET.pdf)  

---

## 🔧 Model Formulation
### Decision Variables
Let each variable represent the **number of times a food item is consumed during the week** (e.g., `GCB = servings of Grilled Chicken Bowl`).  

### Objective Function
Minimize weekly cost:  
\[
Z = 7*GCB + 6.5*OTB + 3.5*GC + 7.2*RSC + 7*RB + 3*OT + 6*BFH + ... + 1*SP + 1.2*TM
\]

### Constraints
- **Nutrient Minimums:**  
  - Protein ≥ 500 g, Carbohydrates ≥ 350 g, Fat ≥ 40 g  
- **Nutrient Maximums:**  
  - Protein ≤ 1000 g, Carbohydrates ≤ 1800 g, Fat ≤ 350 g, Sodium ≤ 18,000 mg, Sugars ≤ 350 g, Added Sugars ≤ 180 g  
- **Daily Veggies:** Spinach ≥ 7, Tomatoes ≥ 7  
- **Each Item ≥ 1**  

---

## ⚙️ Tools Used
- **Excel Solver** (primal LP with SUMPRODUCT)  
- **AMPL** (mod/dat/run files for the same formulation)  
- Validation: Both environments yielded identical results.  

---

## 📊 Results
### Optimal Cost
- **Total Weekly Cost:** \$115.3  

### Optimal Weekly Meal Plan
- Grilled Chicken Bowl: 1  
- Oven Roasted Turkey Bowl: 1  
- Grilled Chicken: 6  
- Rotisserie-Style Chicken: 1  
- Roast Beef: 1  
- Oven Roasted Turkey: 2  
- Black Forest Ham: 1  
- Grilled Chicken Salad: 1  
- Oven Roasted Turkey Salad: 1  
- Roast Beef Salad: 1  
- Black Forest Ham Salad: 1  
- Veggie Delite Salad: 1  
- Multigrain Bread: 1  
- Italian Bread: 3  
- Spinach: 7  
- Tomatoes: 7  

### Nutritional Intake (Weekly Totals)
- Total Fat: 76 g  
- Saturated Fat: 22 g  
- Sodium: 11,010 mg  
- Carbohydrates: 364 g  
- Sugars: 69 g  
- Added Sugars: 27 g  
- Protein: 505 g  
- Calories: 5,705 kcal (~815 kcal/day)  

✅ Meets all constraints and dietary requirements.  

---

## 📌 Key Insights
- James can maintain a diabetic-friendly, budget-conscious diet **entirely from Subway items**.  
- Cost-effective solution that balances protein intake with low sugar and controlled sodium.  
- Daily inclusion of spinach and tomatoes ensures compliance with dietician’s veggie requirement.  
- Both Excel and AMPL confirm the **same optimal solution**.  

---

## 🔮 Future Work
- Apply **dual LP** to gain shadow prices and deeper insights.  
- Test with **personalized calorie targets** for more realistic optimization.  
- Consider **menu variability** or external food sources for added flexibility.  
- Explore **multi-objective optimization** (e.g., minimizing cost + maximizing variety).  

---

## 📂 Repository Structure
```mermaid
flowchart TD
  A[optimization-trip] --> B[data]
  A --> C[notebooks]
  A --> D[reports]
  A --> E[README.md]
  A --> F[LICENSE]
  A --> G[.gitignore]

  B --> B1[Project_SUBWAY_DATASET.pdf]

  C --> C1[diet_optimization_formulation.R]

  D --> D1[Optimization_final_sheet.xlsx]
  D --> D2[OPTIMIZATION_TRIP-1.pptx]
```
---
## 📜 License
- This project is licensed under the **MIT License**.
