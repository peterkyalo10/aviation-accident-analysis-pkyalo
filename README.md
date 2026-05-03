# Aviation Accident Analysis

##  Project Overview
This project analyzes aviation accident data to identify safer aircraft options for clients.  
The goal is to evaluate safety based on injury severity and aircraft damage.

---

## Objectives
- Clean and prepare aviation accident data
- Analyze injury severity across aircraft types and manufacturers
- Compare small vs large aircraft safety
- Provide data-driven recommendations

---

##  Project Structure
Moringa/
│
├── data/
│ └── cleaned_aviation_data.csv
│
├── notebooks/
│ ├── Aviation_Accident_Cleaning.ipynb
│ └── Aviation_Accident_Analysis.ipynb
│
└── README.md


---

##  Data Cleaning
Performed in `Aviation_Accident_Cleaning.ipynb`:
- Handled missing values
- Filtered relevant aircraft (airplanes only, non-amateur built)
- Created key features:
  - `total_passengers`
  - `injury_fraction`
  - `destroyed_flag`

---

##  Data Analysis
Performed in `Aviation_Accident_Analysis.ipynb`:

### Key Analyses:
- Small vs Large aircraft comparison (threshold = 20 passengers)
- Safest aircraft makes (lowest injury rates)
- Distribution of injury severity (violin & strip plots)
- Aircraft destruction rates
- Impact of:
  - Weather conditions
  - Engine type
  - Flight phase

---

## Key Findings
- Large aircraft generally have lower injury rates per passenger
- Certain aircraft manufacturers consistently show safer outcomes
- Poor weather significantly increases injury severity
- Takeoff and landing phases are the most dangerous

---

## Recommendations
- Prefer aircraft with low injury_fraction and low destruction rates
- Large aircraft are generally safer for passenger travel
- Avoid operations in poor weather conditions
- Focus safety improvements on takeoff and landing phases

---

##  How to Run
1. Open notebooks in Jupyter Notebook
2. Run all cells in:
   - Cleaning notebook first
   - Then analysis notebook

---

##  Submission
This repository includes:
- Cleaning Notebook
- Analysis Notebook
- Cleaned dataset

---
Student
Peter Kyalo
