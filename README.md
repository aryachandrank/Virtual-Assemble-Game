# Virtual Assembly Simulator

An interactive web-based assembly simulation platform designed to evaluate operator performance, assembly accuracy, completion time, errors, and perceived mental workload.

## About the Project

The **Virtual Assembly Simulator** is a browser-based application developed to simulate industrial assembly tasks in a virtual environment. It allows participants to perform a sequence of assembly levels while collecting performance data and operator feedback.

The project aims to understand how operators perform assembly tasks under different conditions and how task complexity influences their performance and mental workload.

## Key Features

- **Operator Registration:** Enter operator ID/name and age before starting.
- **Five Assembly Levels:** Complete five progressive assembly challenges.
- **Interactive 3D Environment:** Perform assembly tasks in a virtual workspace.
- **Performance Tracking:** Records assembly time, errors, accuracy, and score.
- **Timed Challenge:** Level 5 includes a 90-second time limit.
- **Operator Feedback:** A feedback questionnaire appears after every level.
- **NASA-TLX Assessment:** A single NASA-TLX mental workload assessment is conducted after all five levels.
- **Leaderboard:** View participant performance.
- **Data Collection:** Assessment results are submitted to a connected Google Sheet.
- **Report Export:** Export collected performance reports.

## Assessment Workflow

1. Operator enters their ID/name and age.
2. Operator completes Level 1.
3. Operator feedback questionnaire appears.
4. Feedback is saved and the next level starts.
5. The same process continues through Levels 2–4.
6. Level 5 is completed within the 90-second time limit.
7. Final operator feedback is collected.
8. NASA-TLX assessment is conducted once after all five levels.
9. Assessment data is stored for further analysis.

## Performance Parameters

| Parameter | Description |
|---|---|
| Assembly Time | Time taken to complete an assembly level |
| Assembly Errors | Number of incorrect assembly actions |
| Accuracy | Percentage of correct assembly actions |
| Score | Performance score for the level |
| NASA-TLX | Perceived mental workload assessment |
| Operator Feedback | Feedback collected after each level |

## Technologies Used

- HTML
- CSS
- JavaScript
- Three.js
- Google Apps Script
- Google Sheets

## How to Run

1. Open the hosted simulator using the GitHub Pages link.
2. Enter the operator ID/name and age.
3. Start the assembly simulation.
4. Complete all five levels.
5. Submit the feedback questionnaire after each level.
6. Complete the final NASA-TLX assessment.

## Project Purpose

This project explores the use of virtual assembly simulation for industrial operator performance assessment. The collected data can support the analysis of assembly efficiency, accuracy, errors, and perceived mental workload.

## Project Information

**Project:** Virtual Assembly Simulator  
**Domain:** Virtual Manufacturing and Human Performance Assessment  
**Platform:** Web Application  
**Assessment Method:** Assembly Performance Evaluation and NASA-TLX

---

*Developed as part of an academic minor project.*
