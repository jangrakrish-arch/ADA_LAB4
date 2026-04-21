# Crew Scheduling & String Matching – ADA Lab Assignment

## 📌 Project Overview

This project demonstrates the application of advanced algorithmic techniques such as Backtracking, Branch and Bound, and String Matching. The goal is to solve constraint-based scheduling problems and analyze algorithm performance using practical implementations.

---

## ⚙️ Setup Instructions

1. Clone the repository

```
git clone <your-repo-link>
cd crew-scheduling-mini-project
```

2. Create virtual environment

```
python -m venv .venv
```

3. Activate environment
   Windows:

```
.venv\Scripts\activate
```

Mac/Linux:

```
source .venv/bin/activate
```

4. Install dependencies

```
pip install matplotlib memory_profiler
```

5. Run the program

```
python main.py
```

---

## 🧠 Problem Description

The project focuses on assigning flights to crew members such that:

* No overlapping flights are assigned to the same crew
* Constraints are satisfied efficiently
* Search space is minimized using optimization techniques

Additionally, string matching algorithms are implemented and compared to evaluate performance differences.

---

## 🚀 Task 1: Backtracking

### Description

A recursive approach is used to assign flights to crew members. The algorithm explores all possible combinations and checks constraints at each step.

### Observation

* Works correctly for small inputs
* Time complexity increases exponentially
* Becomes slow when number of flights increases beyond 8–10
* High number of recursive calls leads to performance issues

---

## 🚀 Task 2: Branch and Bound

### Description

An optimized version of backtracking where unnecessary paths are pruned early using bounding conditions.

### Observation

* Faster than basic backtracking
* Reduces unnecessary computations
* Performance improvement depends on pruning condition
* Still exponential but more efficient in practice

---

## 🚀 Task 3: String Matching (Naive)

### Description

A simple pattern matching algorithm that checks for pattern at every position in the text.

### Observation

* Easy to implement
* Works well for small inputs
* High number of comparisons
* Inefficient for large text sizes

---

## 🚀 Task 4: String Matching Comparison (Naive vs KMP)

### Description

Comparison between Naive and KMP algorithms using execution time for increasing input sizes.

### Observation

* Naive algorithm shows significant increase in time
* KMP performs better due to preprocessing (LPS array)
* KMP avoids redundant comparisons
* Graph clearly shows KMP is more scalable

---

## 🚀 Task 5: Profiling (Time & Memory)

### Description

Execution time and memory usage are measured using built-in and external libraries.

### Observation

* Time increases with input size
* Memory usage remains relatively stable
* Backtracking consumes more time than memory
* Profiling helps identify bottlenecks

---

## 📊 Results & Insights

* Backtracking is not scalable for large problems due to exponential complexity
* Branch and Bound improves performance using pruning
* KMP is significantly faster than Naive for large inputs
* Visualization helps in understanding performance trends

---

## 📈 Conclusion

This project demonstrates how theoretical concepts like NP-hard problems and algorithm optimization are applied in real-world scenarios. Efficient algorithms and pruning techniques are essential for handling large-scale problems.

---

## 📎 Requirements

* Python 3.x
* matplotlib
* memory_profiler

---

## 📁 Project Structure

```
crew-scheduling-mini-project/
│── main.py
│── README.md
│── requirements.txt
│── images/
```

---

## 🔗 Submission

* Push code to GitHub
* Add tag:

```
git tag v1.0-submission
git push origin v1.0-submission
```

* Submit repository link

---

## 📚 References

* CLRS – Introduction to Algorithms
* GeeksforGeeks
* MIT OpenCourseWare

---
