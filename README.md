# 🎬 IMDb Data Analysis: The Math Behind the Movies

## 📌 Project Overview
This project is an end-to-end exploratory data analysis (EDA) of the official IMDb dataset. The goal of this project is to uncover historical trends in cinema and television, analyze the concept of "Star Power," and map the evolution of audience tastes from the 1920s to the 2020s. 

Beyond uncovering fun cinematic facts, this project was built to demonstrate proficiency in handling massive, real-world datasets using advanced data manipulation, relational database logic, and memory optimization techniques in Python.

---

## 🗄️ The Data Architecture & Schema

To perform this analysis, we used the official [IMDb Non-Commercial Datasets](https://datasets.imdbws.com/). Because the data is massive, it is split into multiple relational tables.

![IMDb Database Schema](imdb-database-schema.png)

Here is the breakdown of the 4 core datasets used in this project:

### 1. `title.basics.tsv` (The Movie's ID Card)
This is the foundational file that tells us what a title is.
* **`tconst`**: The Primary Key. A unique alphanumeric code (e.g., `tt0111161`). We use this to cross-reference with all other files.
* **`titleType`**: The content type (movie, short, tvSeries, etc.). *Analyst Tip: We heavily filter this to isolate true 'movies' or 'tvSeries'.*
* **`primaryTitle` / `originalTitle`**: The name of the production.
* **`startYear`**: The release year.
* **`runtimeMinutes`**: The duration of the film.
* **`genres`**: Up to 3 comma-separated genres.

### 2. `title.ratings.tsv` (The Thermometer)
This file tells us how the audience reacted to the production.
* **`tconst`**: The Movie ID (Foreign Key linking back to basics).
* **`averageRating`**: The audience score from 0.0 to 10.0.
* **`numVotes`**: How many people voted. *Analyst Tip: We implement a strict filter here (e.g., >50,000 votes) to prevent obscure movies with 5 votes from family members from skewing our global averages!*

### 3. `title.principals.tsv` (Who Did What)
The massive bridge table that links the productions to the people who made them.
* **`tconst`**: The Movie ID.
* **`nconst`**: The Person ID.
* **`category`**: The role they played (actor, actress, director, composer).
* **`ordering`**: The billing order (who appears first on the poster).

### 4. `name.basics.tsv` (The Person's ID Card)
If the previous file tells us `nm0000158` acted in a movie, this file tells us that ID belongs to Tom Hanks.
* **`nconst`**: The unique Person ID (Primary Key).
* **`primaryName`**: The person's actual name.
* **`birthYear` / `deathYear`**: Their lifespan.
* **`primaryProfession`**: Their standard industry roles.

---

## 🚀 The 3-Part Journey (Project Structure)

This project is divided into three Jupyter Notebooks, escalating in complexity:

### 📓 Notebook 1: Data Foundations & Cleaning
**Focus:** Handling raw, messy data.
Processed multi-gigabyte `.tsv` files containing millions of rows. Addressed missing values (represented as `\N`), corrected data types using `errors='coerce'`, and filtered the raw data to focus exclusively on globally recognized, high-quality productions. This notebook establishes the clean baseline used for all future analyses.

### 📓 Notebook 2: The "Lucky Charm" Analysis (Table Joins & Logic)
**Focus:** Relational merging and memory optimization.
Calculated the highest-rated actors in history based on pure mathematical averages across multiple successful projects.
* **The Challenge:** Joining massive casting tables with title ratings without crashing system memory.
* **The Solution:** Implemented a "Turbo Mode" inner-join strategy, filtering the IDs *before* loading the heaviest datasets to reduce RAM usage by 99%.
* **The Insight:** Discovered that pure mathematical averages favor voice actors in universally acclaimed animated series, classic Golden Age legends, and regional superstars over traditional Hollywood leads.

### 📓 Notebook 3: The Evolution of Genres (Time Series & Visualization)
**Focus:** Complex transformations and interactive storytelling.
Mapped the historical landscape of Hollywood production to answer how audience tastes have shifted over a century.
* **The Method:** Used the pandas `explode()` function to split mixed genre strings (e.g., "Action,Sci-Fi") into individual trackable data points, then pivoted the data by decade.
* **The Visuals:** Built an interactive line chart using Plotly with custom hover templates to clearly display the market share of every genre across time.
* **The Insight:** Proved that while Drama remains the consistent backbone of cinema volume, studio investments and audience focus aggressively shifted toward Action and Sci-Fi starting in the 1980s, peaking in the 2010s blockbuster era.

---

## 🛠️ Tech Stack & Skills Demonstrated
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `plotly`
* **Key Skills:** Large-scale data processing (handling out-of-core RAM limits), advanced table joins (`merge`, `groupby`), data transformations (`explode`, `pivot`), and interactive data storytelling.

---

## ⚙️ How to Run This Project
1. **Download the Data:** Pull the 4 `.tsv` files listed in the Schema section from the [IMDb Datasets page](https://datasets.imdbws.com/). 
2. **Setup Environment:** Ensure you have Jupyter Notebook installed along with the required libraries (`pip install pandas numpy matplotlib plotly`).
3. **Run the Notebooks:** Open the notebooks in numbered order and run the cells sequentially. Ensure the massive dataset files are placed in the same directory as the notebooks.
