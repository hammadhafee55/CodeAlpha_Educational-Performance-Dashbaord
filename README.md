# Student Performance & Academic Resource Analytics Dashboard

An interactive, multi-page Power BI dashboard designed to evaluate student academic performance, campus resource utilization, and institutional faculty distribution across academic departments.

## Dashboard Overview & Key Insights

### 1. Student Performance Overview
Focuses on core academic outcomes, scholarship distribution, and the correlation between class attendance and exam scores.
* **Key Metrics:**
  * **Total Students:** 200
  * **Average Exam Score:** 74.00
  * **Average Assignment Score:** 74.90
  * **Average Attendance Rate:** 79.65%
* **Key Insights:**
  * **Exam Performance:** Data Science leads in average exam scores, followed closely by CS, SE, Business, and IT.
  * **Assignment Performance:** Business and IT departments lead in average assignment scores.
  * **Scholarship Distribution:** 52.5% (105 students) do not hold scholarships, while 47.5% (95 students) receive scholarship support.
  * **Attendance Impact:** A strong positive trend indicates higher total exam scores concentrated among students with attendance rates between 80% and 100%.


### 2. Resource Utilization Analysis
Tracks academic expenditure, computer lab usage hours, and library engagement across departments.
* **Key Metrics:**
  * **Total Resource Cost:** 15M PKR
  * **Average Library Usage:** 15.69 hours
  * **Average Lab Usage:** 21.22 hours
* **Key Insights:**
  * **Lab Utilization:** Software Engineering (SE) demonstrates the highest average lab usage, followed by Data Science, IT, CS, and Business.
  * **Resource Expenditure:** Resource costs are fairly distributed across departments, led by Computer Science (21.35%) and Data Science (21.12%).

---

### 3. Educational Management Insights
Evaluates faculty distribution and classroom capacities across academic departments to support operational decision-making.
* **Key Metrics:**
  * **Average Faculty Count:** 12.06 per department
* **Key Insights:**
  * **Faculty Allocation:** Business holds the highest average faculty count, followed by SE, CS, Data Science, and IT.
  * **Classroom Capacity:** Software Engineering and Computer Science feature the largest average classroom capacities, aligning with their higher practical lab requirements.
<img width="888" height="504" alt="Screenshot 2026-07-21 231700" src="https://github.com/user-attachments/assets/a7c18276-1198-4744-99a9-4d2269e4689c" />
<img width="877" height="498" alt="Screenshot 2026-07-21 231723" src="https://github.com/user-attachments/assets/15190363-62ac-4a22-a289-6482367597af" />



## Tools & Technologies Used
* **Business Intelligence:** Microsoft Power BI Desktop
* **Data Transformation:** Power Query Editor
* **Calculations & Data Modeling:** Custom DAX Measures
* **Visualizations:** Card Visuals, Clustered Bar/Column Charts, Donut Charts, Area Charts

---

## Technical Details

```dax
// Average Attendance Percentage
Avg Attendance = AVERAGE(Student_Data[Attendance_Percent])

// Average Exam Score
Avg Exam Score = AVERAGE(Student_Data[ExamScore])

// Average Assignment Score
Avg Assignment Score = AVERAGE(Student_Data[AssignmentScore])

// Total Resource Cost (PKR)
Total Resource Cost = SUM(Resource_Data[ResourceCost_PKR])
