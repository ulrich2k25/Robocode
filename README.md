\# 🤖 Robocode Team Battle Project



Custom Robocode robots developed in Java using Eclipse.



This project contains two custom robots:



\- 🛰️ ScoutBot – responsible for scouting, movement, and enemy detection.

\- 🎯 SniperBot – responsible for targeting and attacking enemy robots.



The project also includes an enemy team used for testing and battles.



\---



\# 📋 Requirements



Before running the project, make sure you have:



\- Java 17

\- Eclipse IDE (Java Developer Edition)

\- Robocode 1.10+



\---



\# 🚀 Getting Started



\## 1. Clone the repository



```bash

git clone https://github.com/ulrich2k25/Robocode.git

```



\---



\## 2. Open the project in Eclipse



1\. Start Eclipse

2\. Click:



```

File → Import

```



3\. Select:



```

Existing Projects into Workspace

```



4\. Choose the cloned `Robocode` folder

5\. Finish the import



\---



\## 3. Verify the Java version



The project was developed with:



```

Java 17

```



If Eclipse reports build errors, configure the project to use Java 17.



\---



\## 4. Project Structure



```

Robocode/

│

├── src/

│   ├── myteam/

│   │   ├── ScoutBot.java

│   │   └── SniperBot.java

│   │

│   └── enemyteam/

│       ├── EnemyScoutBot.java

│       └── EnemySniperBot.java

│

├── robots/

│   ├── myteam/

│   └── enemyteam/

│

├── libs/

│   └── robocode.jar

│

├── config/

│

└── .classpath

```



\---



\# 🤖 Robots



\## ScoutBot



Responsibilities:



\- Search for enemies

\- Scan the battlefield

\- Share enemy information

\- Avoid collisions

\- Support the team



\## SniperBot



Responsibilities:



\- Lock targets

\- Predict enemy movement

\- Fire accurately

\- Eliminate opponents



\---



\# ⚔️ Running a Battle



1\. Start Robocode

2\. Create a new battle

3\. Add:



```

myteam.ScoutBot

myteam.SniperBot

```



4\. Add enemy robots

5\. Start the battle



\---



\# 🛠 Development



After modifying the source code:



```bash

git add .

git commit -m "Describe your changes"

git push

```



\---



\# 👨‍💻 Author



Djomeni Pouke



GitHub:

https://github.com/ulrich2k25

