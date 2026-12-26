# Ali Mohamad Chaanani

I’m a computer science student at Saint Joseph University in Beirut, Lebanon. I’m looking for a software development internship with a focus on backend systems and databases.

## Team projects

### [SnapPick](https://github.com/alich770/SnapPick)

**Final-year project · PostgreSQL and Entity Framework Core**

SnapPick lets customers send and collect parcels through local pickup points. I designed the entity–relationship diagram and PostgreSQL schema, wrote the EF Core migrations and prepared sample data.

Two database decisions helped keep parcel records reliable.

- **Pickup codes.** I added a unique index on unused PINs so two parcels awaiting collection can’t share a code.
- **Audit trail.** I recorded who changed a parcel, when it changed and the values before and after the edit. I excluded pickup codes and password hashes from the audit log.

### [Appointment Organizer](https://github.com/alich770/AppointmentOrganizer)

**Android · Kotlin and WorkManager**

I built the [reminder feature](https://github.com/alich770/AppointmentOrganizer/tree/main/app/src/main/java/com/example/appointmentorganizer/reminder). When someone changes an appointment time, WorkManager replaces the old reminder. Before sending a notification, the app checks that the appointment is still scheduled.

## Selected projects

| Project | My contribution |
| --- | --- |
| [SprintLab](https://github.com/alich770/SprintLab) | Built a JavaScript tool to compare interval workouts. Its coach classified 50 of 56 test prompts correctly, compared with 29 for keyword matching. |
| [OPA Pay](https://github.com/alich770/OPA-Pay) | Implemented authentication, beneficiary management and transfers between USD, EUR and LBP wallets in an ASP.NET Core MVC simulation. |
| [ARS · Social network analysis](https://github.com/alich770/ARS) | Used Python and NetworkX to compare degree centrality and PageRank on a Facebook graph with 4,039 nodes. The node with the highest PageRank had the fourth most connections. |
| [AI · Grid pathfinding](https://github.com/alich770/AI-Grid-Pathfinding) | Used breadth-first search to find a shortest route around obstacles on a grid and plotted it with Matplotlib. |

## Why I built SprintLab

As a sprinter, I wanted to know why two workouts with the same average split could feel so different. I built [SprintLab](https://github.com/alich770/SprintLab) to compare them one rep at a time. Both workouts below average 60 seconds per 300 m. In the second workout, the last two reps take seven seconds longer on average than the first two.

![SprintLab comparison of two six-rep workouts](https://raw.githubusercontent.com/alich770/SprintLab/main/docs/comparison.png)

## Technical skills

- **Languages** — C#, C++, Python, JavaScript, SQL and basic Kotlin
- **Backend and databases** — ASP.NET Core MVC, Entity Framework Core, PostgreSQL and SQL Server
- **Data analysis** — NetworkX, Matplotlib and Gephi
