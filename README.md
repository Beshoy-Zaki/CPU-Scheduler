# CPU Scheduler

A unified desktop application for simulating and visualizing CPU scheduling algorithms. This tool provides an interactive GUI for students, instructors, and enthusiasts to better understand how different scheduling strategies impact process execution, wait times, and performance.

## Features

- **Multiple Scheduling Algorithms**:
  - FCFS (First-Come First-Served)
  - SJF (Shortest Job First) – Preemptive & Non-Preemptive
  - Priority Scheduling – Preemptive & Non-Preemptive
  - Round Robin (with configurable time quantum)
- **Interactive Gantt Chart:** Watch process execution live.
- **Live Process Table:** Updates remaining, wait, and turnaround times in real-time.
- **Add, Pause, Reset:** Add new processes, pause/resume simulation, and reset all with a click.
- **Color-coded Visualization:** Each process is assigned its own color for clarity.
- **Statistics:** Automatic calculations for Average Waiting Time and Average Turnaround Time.

## Screenshots
<img width="1365" height="673" alt="Screenshot 2026-05-05 132113" src="https://github.com/user-attachments/assets/6bf8bcba-f2fa-4bbf-86b7-8eca725e3214" />


## Getting Started

### Prerequisites

- Python 3.7 or higher

### Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/Beshoy-Zaki/CPU-Scheduler.git
    cd CPU-Scheduler
    ```

2. **Install required packages (if any)**
    
    The app relies on Tkinter and only standard Python libraries, so no external dependencies are required by default.

    > If you’re on Linux, you might need to install Tkinter separately:
    > 
    > ```bash
    > sudo apt-get install python3-tk
    > ```

### Running the Application

```bash
python "OS Project.py"
```

or on some systems:

```bash
python3 "OS Project.py"
```

## Usage

1. **Add processes** with Arrival Time, Burst Time, and (if applicable) Priority.
2. **Select the scheduling algorithm** from the dropdown.
3. (If Round Robin) Set the time quantum.
4. Click **Start** to run the simulation.
5. Use **Pause/Resume** or **Reset** as needed.

## Project Structure

```
OS Project.py        # Main application file
README.md            # Project documentation
/assets/             # (Add screenshots here)
```

## License

This project is open source and provided for educational purposes. Feel free to use, modify, and share!

---

_Developed by Beshoy Zaki
