# GlamStation

**A desktop salon manager that applies operating-system scheduling algorithms to customer appointments.**

A salon chair is a shared resource with a queue in front of it, much like a CPU. GlamStation uses that comparison to show how First Come First Served (FCFS) and priority scheduling order the same set of bookings.

**Status:** completed academic project for Operating Systems (SE-204L), 4th semester.

**Stack:** Python · PyQt5

| Home | Booking confirmation |
|---|---|
| ![Home screen with three sections](docs/screenshots/home.png) | ![Booking confirmation with the bill](docs/screenshots/booking-confirmed.png) |
| **Choosing an algorithm** | **Resulting schedule** |
| ![Algorithm selection dialog](docs/screenshots/choose-algorithm.png) | ![Schedule table](docs/screenshots/schedule-result.png) |

## Mapping the concepts

| Operating system | GlamStation |
|---|---|
| Process | Customer |
| CPU burst | Total duration of the chosen services |
| Priority | Most urgent service in the booking (1 is highest) |
| Ready queue | Confirmed bookings |
| Waiting time | Minutes before service begins |

## Features

- **Booking.** Add several services for a customer; the app totals cost and duration.
- **Scheduling.** Order the bookings with either algorithm and view start, end and waiting times.
- **Services.** Add, reprice or remove services.
- **Staff.** Manage staff by role and generate a day plan with staggered breaks, so colleagues in a role are not all away at once.

| Services | Staff plan |
|---|---|
| ![Services management](docs/screenshots/services.png) | ![Generated staff plan](docs/screenshots/staff-schedule.png) |

## Comparing the algorithms

Both functions are non-preemptive. These are results from the project's own functions for five bookings that arrive together:

| Customer | Services | Duration | Priority | Start (FCFS) | Start (priority) |
|---|---|:---:|:---:|:---:|:---:|
| A | Haircut | 6 | 2 | 0 | 18 |
| B | Bridal Makeup | 10 | 1 | 6 | 0 |
| C | Manicure, VIP Facial | 8 | 1 | 16 | 10 |
| D | Hair Wash | 4 | 3 | 24 | 30 |
| E | Haircut | 6 | 2 | 28 | 24 |

Priority scheduling starts the premium services first, and customer D pays for it by moving to the end. With a steady flow of priority-1 bookings, D could wait indefinitely. That is starvation, and ageing is the usual remedy.

## Design

```mermaid
flowchart LR
    H["Home"] --> B["Booking"]
    H --> S["Services"]
    H --> T["Staff"]
    B --> Q["Customer list"]
    Q --> F["fcfs()"]
    Q --> P["priority_scheduling()"]
    F --> R["Schedule table"]
    P --> R
    S --> SM["ServiceManager"]
    B --> SM
    T --> ST["StaffManager"]
```

The scheduling functions take a list of customers and have no link to the interface, so they can be run and tested alone. Screens sit in a `QStackedWidget`, and `ServiceManager` is the single source for services, so a new service appears in the booking form at once.

## Setup

```bash
git clone https://github.com/LaraibBashir/glamstation.git
cd glamstation
pip install PyQt5
python glamStation.py
```

Requires Python 3. The app was developed and demonstrated on Windows.

## Known limitations

- **Data is held in memory** and disappears when the app closes.
- **All bookings arrive at time 0**, because the form has no arrival field. The functions do support arrival times.
- **FCFS waiting times include an extra allowance** of 15 minutes or more that priority scheduling does not add. Compare start times, not the waiting column, between the two.
- **Shift start and shift duration are ignored** by the staff plan, which always begins at 9:00 AM and can run to 5:30 PM.
- **New services get a fixed duration and priority** of 5 and 3.
- **Round Robin is not implemented**, although an earlier description of this repository mentioned it.
- There are no automated tests.

## What I learned

<!-- CONFIRM: drafted from the code, not from your own words. Rewrite in your voice before publishing. -->

Priority scheduling looks better until you follow the lowest-priority customer. Working through the numbers also showed how a small modelling choice, such as the waiting allowance, can make two algorithms impossible to compare fairly.

## Team

University group project at Sir Syed University of Engineering & Technology, Karachi, supervised by Engr. Samrah Shafiq. Roles are as recorded in the project report.

| Member | Contribution |
|---|---|
| **Laraib Bashir** | Admin panel interface, navigation and responsiveness |
| Umme Habiba | FCFS and priority scheduling |
| Abiha Omer | User panel interface and booking flow |
| Kabsha Kashif | Database schema and backend |

The report also covers a web interface and a MySQL database. This repository contains only the desktop application.
