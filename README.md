# Hi, I'm Mohamed Farah 👋

Computer Science student at **Bard College** (Class of 2028) with a minor in Mathematics.
I'm interested in **machine learning**, **software engineering**, **data analysis** and **embedded systems**: building things that sense, learn and help people.

## 🔭 What I'm working on
- **ML gesture recognizer**: building a motion sensor system on an ESP32 and training a machine learning model to recognize hand gestures, with the goal of running it on the chip itself (TinyML)
- **Solar monitoring server**: running the server that collects and serves data from my ESP32 solar monitor
- **Accelerometer project**: building a sensor system to capture and analyze motion data
- **Wave data analysis**: analyzing wave data from Physical Computing experiments with a CS professor

## 🛠️ Projects

### Embedded systems
- **[Solar Monitoring System (ESP32 + Python)](https://github.com/mohamedfarah-cs/Solar-Monitoring-System)**: built during my summer 2026 research internship in the Bard College Physics Lab with Kornelis Poort.
  - Designed and built the ESP32-S3 breadboard circuit from scratch, with an ADS1015 ADC over I2C reading four solar panels
  - Designed the voltage dividers so the panel voltage is safe for the ADC
  - Wrote the C++ firmware (PlatformIO): averages 16 samples, detects invalid readings, and serves the data over Wi-Fi via TCP, HTTP and JSON
  - Connects to a Raspberry Pi dashboard that records the readings to CSV

### Data analysis
- **[Remittances and Household Welfare in Somalia (R)](https://github.com/mohamedfarah-cs/Somalia-Remittances-Regression)**: an econometrics research paper using survey data from 6,824 Somali households.
  - Cleaned and merged three survey files in R (tidyverse) and ran OLS regressions with robust standard errors
  - Showed that a 4% consumption gap for remittance households disappears once location is controlled for (omitted variable bias)
- **[Weather and Climate Data Analysis (R)](https://github.com/mohamedfarah-cs/Weather-Climate-R)**: combined NOAA hourly weather, Mauna Loa CO₂ and atmospheric sounding data.
  - Aggregated, joined and reshaped the data with the tidyverse, and visualized seasonal patterns with ggplot2
  - Built a linear regression showing that dew point explains about 83% of the variation in daily temperature

### Software engineering
- **[Asteroids Game (Java)](https://github.com/mohamedfarah-cs/Asteroids-Game)**: a two-person team version of the classic arcade game, built for Software Design and Development (CMSC 375).
  - Designed the core object hierarchy (`GameObject`, `Asteroid`, `Bullet`) and used the **Strategy design pattern** for movement
  - Added sound effects, a saved high score, a Play button, a quit menu, and waves that get faster
  - Wrote **JUnit** tests (73 passing), kept the UML diagrams up to date, and reviewed code through pull requests

## 💻 Skills
**Languages:** Python · R · Java · C/C++ (Arduino/ESP32) · JavaScript · HTML/CSS  
**Data Analysis:** tidyverse · ggplot2 · pandas · NumPy · Matplotlib · OLS regression · data cleaning · visualization  
**Areas:** Machine Learning · Software Engineering · Embedded Systems · Econometrics · Web Development  
**Tools:** Git · GitHub · JUnit · UML · PlatformIO · Quarto · LaTeX · VS Code

## 🎓 At Bard
- Teaching Assistant, Physical Computing
- Quantitative Lab Tutor, Computer Science
- Web Developer, Center for Experimental Humanities
- Undergraduate Research Assistant, CS education in carceral settings
- Research Intern, Physics Lab
