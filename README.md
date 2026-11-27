# coffee-shop-sales-dashboard
Interactive Microsoft Excel dashboard analyzing H1 Coffee Shop sales ($698.8K revenue, 214.5K units sold) across 3 NYC locations, product categories, monthly growth trends, and shift time slots using PivotTables, PivotCharts, and dynamic slicers.
# ☕ Coffee Shop Sales Performance Dashboard (Excel)

## 📌 Project Overview

This interactive **Microsoft Excel** dashboard analyzes six months (**January – June**) of retail transaction performance across three New York City coffee shop locations (**Astoria**, **Hell's Kitchen**, and **Lower Manhattan**). Built with PivotTables, PivotCharts, and dynamic slicers, it tracks **$698,812 in total revenue** and **214,470 units sold**, uncovering product category drivers, monthly revenue momentum, shift-based demand patterns, and branch-level comparisons.

## 🖼️ Dashboard Preview

![Coffee Shop Sales Dashboard](./coffee_shop_sales_dashboard.png)

> *Note: Make sure your dashboard screenshot is named `coffee_shop_sales_dashboard.png` in the repository root, or replace the link above with a GitHub-hosted image URL.*

## 🎯 Key Performance Indicators (KPIs)

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Sales** | **$698,812** | Cumulative retail sales revenue generated across all three stores (Jan–Jun). |
| **Total Quantity Sold** | **214,470** | Total number of items sold across all product categories. |
| **Total Shifts (Time Slots)** | **3** | Operating shifts tracked daily (`Morning`, `Afternoon`, and `Evening`). |
| **Average Price per Unit** | **~$3.26** | Implied average revenue per unit sold (`Total Sales / Total Quantity`). |

## 🎛️ Interactive Features & Slicers

The left-hand control panel enables dynamic cross-filtering across all KPI cards and PivotCharts:

* **Time Slot Slicer (`Time_Slot`):** Slice performance by `Morning`, `Afternoon`, and `Evening` shifts.
* **Store Location Slicer (`store_location`):** Filter metrics across `Astoria`, `Hell's Kitchen`, and `Lower Manhattan`.

## 📈 Visual Breakdown & Key Insights

### 1. Total Sales by Product Category *(Column Chart)*
* **Core Beverage Dominance:** **Coffee** (`~$270K`) and **Tea** (`~$196K`) are the primary revenue pillars, together generating roughly two-thirds of total shop sales.
* **Secondary Performers:** **Bakery** (`~$82K`) and **Drinking Chocolate** (`~$72K`) provide strong complementary revenue, followed by **Coffee Beans** (`~$40K`).
* **Niche Categories:** **Branded items**, **Loose Tea**, **Flavours**, and **Packaged Chocolate** contribute minimal revenue individually and represent potential upsell or SKU-optimization candidates.

### 2. Monthly Sales Trend — Jan to Jun *(Line Chart)*
* **Strong H1 Growth Trajectory:** After a slight seasonal dip in **February** (`~$76K` vs. `~$82K` in January, largely driven by fewer calendar days), revenue climbs consistently every single month—rising through **March** (`~$99K`), **April** (`~$119K`), and **May** (`~$157K`), before peaking in **June** (`~$166K`).
* **Growth Momentum:** Monthly sales more than **doubled** between February and June, indicating strong customer acquisition and repeat demand heading into summer.

### 3. Total Sales by Time Slot *(Pie Chart)*
* **Morning Rush Peak:** The **Morning** shift drives over half of total sales (`~54%`), reflecting heavy commuter coffee and breakfast demand.
* **Midday & Evening Drop-Off:** **Afternoon** accounts for roughly `~30%` of revenue, while **Evening** contributes only `~16%`, highlighting an opportunity to grow off-peak traffic.

### 4. Total Sales by Store Location *(Column Chart)*
| Store Location | Approx. Total Sales | Share of Revenue |
| :--- | :--- | :--- |
| **Hell's Kitchen** | **~$236.5K** | **~33.8%** *(Top Branch)* |
| **Astoria** | **~$232.2K** | **~33.2%** |
| **Lower Manhattan** | **~$230.0K** | **~32.9%** |

* **Balanced Branch Performance:** All three NYC locations perform at a remarkably consistent level (within ~3% of each other), led marginally by **Hell's Kitchen**.

## 💡 Business Recommendations

1. **Bundle Morning Coffee & Bakery Items:** Capitalize on the dominant **Morning** shift (`>50%` of revenue) by introducing breakfast combos pairing **Coffee/Tea** with **Bakery** items to lift average ticket size.
2. **Drive Evening Shift Traffic:** Introduce targeted **Evening** promotions (e.g., happy-hour discounts on **Drinking Chocolate**, decaf drinks, or **Bakery** clearance bundles) to improve store utilization during the lowest-performing shift.
3. **Prepare Inventory & Staffing for Continued Growth:** With sales doubling from February (`~$76K`) to June (`~$166K`), align summer inventory replenishment and barista scheduling—especially for high-velocity **Coffee** and **Tea** SKUs.
4. **Replicate Hell's Kitchen Best Practices:** Audit product mix and peak-hour throughput at **Hell's Kitchen** (`~$236.5K`) to see what minor operational adjustments can lift **Lower Manhattan** (`~$230.0K`) to match top-branch performance.

## 🛠️ Tools & Techniques Used

* **Tool:** Microsoft Excel
* **Workbook Architecture:** Structured multi-sheet workflow (`Detail1–Detail4`, `analysis`, `KPI PIVOT`, and interactive `dashboard` sheet).
* **Excel Features:** PivotTables, PivotCharts (Column, Line, and Pie), Linked KPI Cards, Interactive Slicers, and Custom Coffee-Themed Palette.

## 🚀 How to Use

1. Clone this repository:
```bash
git clone https://github.com/me4094163-code/coffee-shop-sales-dashboard.git
```
2. Open the `.xlsx` workbook in **Microsoft Excel**.
3. Navigate to the `dashboard` sheet and use the **Time Slot** and **Store Location** slicers on the left to explore sales interactively.

## 📬 Contact

Created by **Mohamed Essam** – feel free to connect!

* **LinkedIn:** [Mohamed Essam](https://www.linkedin.com/in/mohamed-essam-009a2132a)
* **GitHub:** [me4094163-code](https://github.com/me4094163-code)
* **Email:** [Me4094163@gmail.com](mailto:Me4094163@gmail.com)
