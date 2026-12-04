# Student Performance Dashboard

## Project Overview
This project is a **Power BI Desktop** analytical dashboard built around student academic scores, attendance, and behavior data. Instead of looking through separate tables or raw records one by one, the dashboard brings key figures and visual breakdowns together on a single canvas so trends can be explored by **Subject**, **Gender**, and **Behavior Type**.

At its current stage, **Page 1** holds the main overview layout and visuals, while **Page 2** is still in progress with no detailed visuals added yet.

## Tools, Panes, and Features Used

### 1. Power BI Desktop (Report & Data Modeling Environment)
Power BI Desktop is the main application used to load datasets, model relationships, build visuals, and save the report as a `.pbix` file.
- **Data Pane (`Data`):** Displays the loaded tables and fields—specifically `Students`, `Scores`, `Attendance`, and `Behavior`—used as inputs for cards, slicers, and charts.
- **Report Canvas:** The main workspace where visuals, cards, slicers, titles, icons, and navigation buttons are placed and arranged.
- **Page Tabs (Bottom Bar):** Used to switch between `Page 1` and `Page 2` during design and review.

### 2. Visuals, Cards, and Slicers (`Build` / Visual Creation)
Different visual types are used depending on whether the goal is showing a single headline number, filtering data, or comparing categories:
- **KPI / Summary Cards:** Highlight single key metrics at a glance, such as **Average Score**, **Attendance %**, and **Behavior Count**, making overall performance easy to read immediately.
- **Slicers:** Interactive on-canvas filters (`Subject`, `Gender`, and `BehaviorType`) that let users narrow down the rest of the visuals dynamically.
- **Charts (Bar/Column and Donut Visuals):** Used to compare values across categories or show proportional breakdowns, such as **Average Score by Subject**, **Students by Performance**, and **Behavior Breakdown**.

### 3. Formatting and Action Controls (`Format button` & `Insert`)
- **Format Pane (`Format button`):** Used to adjust visual appearance, labels, titles, styling, and interactivity settings.
- **Button Action (`Page navigation`):** Configured on navigation buttons with `Action` turned **On**, `Type` set to **Page navigation**, and **Destination** pointing to the target page (`Page 2` or `Page 1`). In Power BI Desktop's editing view, holding **`Ctrl` + clicking** triggers the page navigation action.
- **Images & Icons (`Insert → Image`):** Used to place downloaded icons/logos next to KPI cards or headers to give visual cues and improve readability.
- **Filters Pane (`Filters`):** Shows page-level and report-level filter slots (`Filters on this page` and `Filters on all pages`) for controlling filter scope.

## Current Dashboard Structure
- **Page 1 (Main Overview):** Contains the dashboard title (`Student Performance Dashboard`), slicers (`Subject`, `Gender`, `BehaviorType`), KPI cards (`Average Score`, `Attendance %`, `Behavior Count`), main charts (`Average Score by Subject`, `Students by Performance`), and a navigation control toward `Page 2`.
- **Page 2 (Pending Detailed View):** Currently has no detailed visuals or charts placed on it yet; further breakdown visuals are planned for a later stage.

## How to Open and Use the Report
1. Open the `.pbix` file in **Power BI Desktop**.
2. Select options in the **Slicers** (`Subject`, `Gender`, `BehaviorType`) to filter the displayed metrics and charts.
3. Hold **`Ctrl` and click** a configured navigation button to move between pages while editing/reviewing in Power BI Desktop.
4. Press **`Ctrl + S`** to save any layout, formatting, or visual changes to the `.pbix` file.

## Notes
- This report is a coursework/learning dashboard in active development.
- Layout polish, label cleanup, icon placement, and **Page 2** visual additions can be updated directly inside the `.pbix` file as work continues.
-
