# Introduction to Data Science: course notebooks

Jupyter notebooks that accompany the lessons of the Introduction to Data Science course on [dvirross.com](https://dvirross.com/courses/intro-data-science). Each notebook is written by Dvir Ross and runs top to bottom in Google Colab without an account key.

## The minimum Python for working with SQLite

Lesson: [The minimum Python for working with SQLite](https://dvirross.com/courses/intro-data-science/python-sqlite-minimum). The notebooks are generated from the lesson page, so the tasks have the same numbers, wording and expected output on the page and in the notebook.

| Language | Tasks | Solutions |
|---|---|---|
| English | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare.ipynb) | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare-solutions.ipynb) |
| Hebrew | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare.he.ipynb) | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare-solutions.he.ipynb) |

Files: `sql-python-sqlite-bikeshare.ipynb`, `sql-python-sqlite-bikeshare-solutions.ipynb` and the same two with `.he` before `.ipynb` for Hebrew.

## Tables as Python objects: a first look at Pony ORM

Lessons: [Tables as Python Objects: A First Look at Pony ORM](https://dvirross.com/courses/intro-data-science/python-orm-pony) (part 1, tasks 1 to 8) and [Pony ORM Relations: A Table That Points to Another Table](https://dvirross.com/courses/intro-data-science/python-orm-pony-relations) (part 2, tasks 9 to 13). One notebook covers both lessons, and a heading marks where each part starts. The first cell installs Pony (`pip install pony`) if needed, and a setup cell downloads one small CSV file from dvirross.com. The notebooks are generated from the lesson pages, so the tasks have the same numbers and wording on the pages and in the notebook.

| Language | Tasks | Solutions |
|---|---|---|
| English | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank.ipynb) | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank-solutions.ipynb) |
| Hebrew | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank.he.ipynb) | [Open in Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank-solutions.he.ipynb) |

Files: `orm-pony-bikeshare-worldbank.ipynb`, `orm-pony-bikeshare-worldbank-solutions.ipynb` and the same two with `.he` before `.ipynb` for Hebrew.

Data: the bike-share days above and an extract of the World Bank World Development Indicators (CC BY 4.0).

## Reading web pages with requests and Beautiful Soup (arXiv hardware papers)

The practice notebooks of three lessons that form one set: [From a Web Page to Data: Beautiful Soup](https://dvirross.com/courses/intro-data-science/data-collection-beautifulsoup) (part 1, tasks 1 to 3), [From One Element to All Entries](https://dvirross.com/courses/intro-data-science/data-collection-find-all) (part 2, tasks 4 to 6) and [From a List to Many Pages](https://dvirross.com/courses/intro-data-science/data-collection-linked-pages) (part 3, tasks 7 to 9). The code reads saved copies of arXiv pages that are kept on dvirross.com, so the checks give the same result for everyone; the cells marked "Live site" read arXiv itself, with a user agent of their own, and their numbers change from day to day.

| Notebook | Open in Colab |
|---|---|
| English, tasks | [data-collection-bs4.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4.ipynb) |
| English, solutions | [data-collection-bs4-solutions.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4-solutions.ipynb) |
| Hebrew, tasks | [data-collection-bs4.he.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4.he.ipynb) |
| Hebrew, solutions | [data-collection-bs4-solutions.he.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4-solutions.he.ipynb) |

Data: the list of the Hardware Architecture section (cs.AR) of arXiv for October 2026 and eight paper pages, retrieved on 2026-11-13 and saved unchanged; the papers belong to their authors. The code is generated from the lesson pages, so the pages and the notebooks stay the same.

## Patterns in text: regular expressions

Lesson: [Patterns in Text: Regular Expressions](https://dvirross.com/courses/intro-data-science/data-collection-regex). The code reads saved copies of arXiv pages kept on dvirross.com, so the checks give the same result for everyone.

| Notebook | Open in Colab |
|---|---|
| English, tasks | [data-collection-regex.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex.ipynb) |
| English, solutions | [data-collection-regex-solutions.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex-solutions.ipynb) |
| Hebrew, tasks | [data-collection-regex.he.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex.he.ipynb) |
| Hebrew, solutions | [data-collection-regex-solutions.he.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex-solutions.he.ipynb) |

## Calling an API: the Wikipedia API

Lesson: [Calling an API](https://dvirross.com/courses/intro-data-science/data-collection-api). The code reads saved copies of real answers of the English Wikipedia API (text under CC BY-SA 4.0, written by Wikipedia editors, retrieved 2026-11-16, unchanged); one cell that calls the live service is switched off by default (`RUN_LIVE = False`).

| Notebook | Open in Colab |
|---|---|
| English, tasks | [data-collection-api.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api.ipynb) |
| English, solutions | [data-collection-api-solutions.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api-solutions.ipynb) |
| Hebrew, tasks | [data-collection-api.he.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api.he.ipynb) |
| Hebrew, solutions | [data-collection-api-solutions.he.ipynb](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api-solutions.he.ipynb) |

## Tabular analysis with NumPy and pandas (unit 4)

Six lessons. Each notebook is generated from its lesson page, so the tasks have the same numbers, wording and expected output on the page and in the notebook. The first cell installs and imports what is needed and downloads the CSV files from the course site.

| Lesson | Tasks | Solutions |
|---|---|---|
| [NumPy Arrays: Calculating on a Whole Column of Numbers](https://dvirross.com/courses/intro-data-science/tabular-numpy-arrays) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays-solutions.he.ipynb) |
| [A Table in pandas: Reading, Selecting and Filtering](https://dvirross.com/courses/intro-data-science/tabular-pandas-tables) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables-solutions.he.ipynb) |
| [New Columns and Groups in pandas](https://dvirross.com/courses/intro-data-science/tabular-pandas-groupby) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby-solutions.he.ipynb) |
| [Groups by Two Columns and Pivot Tables in pandas](https://dvirross.com/courses/intro-data-science/tabular-pandas-pivot-tables) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables-solutions.he.ipynb) |
| [Merging Tables and Repeated Rows in pandas](https://dvirross.com/courses/intro-data-science/tabular-pandas-merge-duplicates) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates-solutions.he.ipynb) |
| [Missing Values and Checks Before Computing in pandas](https://dvirross.com/courses/intro-data-science/tabular-pandas-missing-data) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data-solutions.he.ipynb) |

## Visualization (unit 5)

Each notebook is generated from its lesson page, so the tasks have the same numbers, wording and expected output on the page and in the notebook. The first cells import what is needed (seaborn and matplotlib for the charts) and download the CSV files from the course site.

| Lesson | Tasks | Solutions |
|---|---|---|
| [How Values Are Distributed: Histograms and Density](https://dvirross.com/courses/intro-data-science/visualization-distributions) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions-solutions.he.ipynb) |
| [Change over Time and Rankings: Lines and Bars](https://dvirross.com/courses/intro-data-science/visualization-time-and-rankings) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings-solutions.he.ipynb) |
| [Comparing Groups: Box Plots and Violin Plots](https://dvirross.com/courses/intro-data-science/visualization-comparing-groups) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups-solutions.he.ipynb) |
| [Relationships: Scatter Plots, Correlation and Trend Lines](https://dvirross.com/courses/intro-data-science/visualization-relationships) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships-solutions.he.ipynb) |
| [Interactive Charts: What Pointing Reveals](https://dvirross.com/courses/intro-data-science/visualization-interactive) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive-solutions.he.ipynb) |

## Large data (unit 6)

Four lessons on data too large to handle in one piece: real NYC yellow taxi trips (Parquet files of the NYC Taxi and Limousine Commission) and real Binance BTCUSDT daily trades, downloaded from their publishers. Cells that read a whole month or a whole year are switched off by default (`RUN_MONTH`, `RUN_YEAR`); a whole year needs more memory than a free Colab session has.

| Lesson | Tasks | Solutions |
|---|---|---|
| [How Big Is Too Big: Memory](https://dvirross.com/courses/intro-data-science/large-data-memory) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory-solutions.he.ipynb) |
| [Never Load It All: Reading in Chunks](https://dvirross.com/courses/intro-data-science/large-data-chunks) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks-solutions.he.ipynb) |
| [Parquet and SQL on Files: DuckDB](https://dvirross.com/courses/intro-data-science/large-data-parquet-duckdb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb-solutions.he.ipynb) |
| [Polars, Dask and Choosing a Tool](https://dvirross.com/courses/intro-data-science/large-data-polars-dask) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask.he.ipynb) | [English](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask-solutions.ipynb) · [Hebrew](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask-solutions.he.ipynb) |

## Data

The notebooks download the course database from the public site: `https://dvirross.com/materials/courses/intro-data-science/sql-practice.sqlite`. The table `daily_ridership` holds 731 real days (2011 and 2012) of the Capital Bikeshare system, from the UCI Bike Sharing dataset (Fanaee-T and Gama, 2013), licensed CC BY 4.0.

The tabular and the visualization notebooks download CSV files from `https://dvirross.com/materials/courses/intro-data-science/`; each file has a text file with its source and license next to it on the site (for example `auto-mpg-README.txt`). The large-data notebooks download the original files from their publishers.

## Rights

The notebooks are by Dvir Ross, all rights reserved unless a license file says otherwise. The data keep their own licenses (CC BY 4.0 for the course database; the others are named next to each file on the site and by their publishers).

---

# מבוא למדעי הנתונים: מחברות הקורס

מחברות Jupyter שמלוות את השיעורים של הקורס מבוא למדעי הנתונים באתר [dvirross.com](https://dvirross.com/he/courses/intro-data-science). כל מחברת נכתבה על ידי דביר רוס, ורצה מההתחלה ועד הסוף ב-Google Colab בלי מפתח.

## Python מינימלי לעבודה עם SQLite

שיעור: [Python מינימלי לעבודה עם SQLite](https://dvirross.com/he/courses/intro-data-science/python-sqlite-minimum). המחברות נגזרות מדף השיעור, ולכן למשימות אותו מספר, ניסוח ופלט צפוי בדף ובמחברת.

| שפה | משימות | פתרונות |
|---|---|---|
| עברית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare.he.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare-solutions.he.ipynb) |
| אנגלית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/sql-python-sqlite-bikeshare-solutions.ipynb) |

## טבלאות כאובייקטים ב-Python: היכרות עם Pony ORM

שיעורים: [טבלאות כאובייקטים ב-Python: היכרות ראשונה עם Pony ORM](https://dvirross.com/he/courses/intro-data-science/python-orm-pony) (חלק 1, משימות 1 עד 8) ו[Pony ORM: טבלה שמצביעה על טבלה אחרת](https://dvirross.com/he/courses/intro-data-science/python-orm-pony-relations) (חלק 2, משימות 9 עד 13). מחברת אחת מכסה את שני השיעורים, וכותרת מסמנת איפה כל חלק מתחיל. התא הראשון מתקין את Pony אם צריך, ותא ההכנה מוריד קובץ CSV קטן מהאתר. המחברות נגזרות מדפי השיעורים, ולכן למשימות אותו מספר וניסוח בדפים ובמחברת.

| שפה | משימות | פתרונות |
|---|---|---|
| עברית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank.he.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank-solutions.he.ipynb) |
| אנגלית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/orm-pony-bikeshare-worldbank-solutions.ipynb) |

## קריאת דפי אינטרנט עם requests ו-Beautiful Soup (מאמרי חומרה מ-arXiv)

שיעורים: [מדף אינטרנט לנתונים: Beautiful Soup](https://dvirross.com/he/courses/intro-data-science/data-collection-beautifulsoup) (חלק 1, משימות 1 עד 3), [מאלמנט אחד לכל הערכים](https://dvirross.com/he/courses/intro-data-science/data-collection-find-all) (חלק 2, משימות 4 עד 6) ו[מרשימה לדפים רבים](https://dvirross.com/he/courses/intro-data-science/data-collection-linked-pages) (חלק 3, משימות 7 עד 9). הקוד קורא עותקים שמורים של דפי arXiv ששמורים באתר, ולכן הבדיקות נותנות לכולם אותה תוצאה. התאים שמסומנים "האתר החי" קוראים את arXiv עצמו, והמספרים בהם משתנים מיום ליום.

| שפה | משימות | פתרונות |
|---|---|---|
| עברית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4.he.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4-solutions.he.ipynb) |
| אנגלית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-bs4-solutions.ipynb) |

## תבניות בטקסט: ביטויים רגולריים

שיעור: [תבניות בטקסט: ביטויים רגולריים](https://dvirross.com/he/courses/intro-data-science/data-collection-regex). הקוד קורא עותקים שמורים של דפי arXiv ששמורים באתר, ולכן הבדיקות נותנות לכולם אותה תוצאה.

| שפה | משימות | פתרונות |
|---|---|---|
| עברית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex.he.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex-solutions.he.ipynb) |
| אנגלית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-regex-solutions.ipynb) |

## קריאה ל-API: ה-API של ויקיפדיה

שיעור: [קריאה ל־API](https://dvirross.com/he/courses/intro-data-science/data-collection-api). הקוד קורא עותקים שמורים של תשובות אמיתיות של ה-API של ויקיפדיה באנגלית (הטקסט תחת CC BY-SA 4.0, נכתב על ידי עורכי ויקיפדיה, נשלף ב-2026-11-16, ללא שינוי). תא אחד שקורא לשירות החי כבוי כברירת מחדל (`RUN_LIVE = False`).

| שפה | משימות | פתרונות |
|---|---|---|
| עברית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api.he.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api-solutions.he.ipynb) |
| אנגלית | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api.ipynb) | [פתיחה ב-Colab](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/data-collection-api-solutions.ipynb) |

## ניתוח טבלאי עם NumPy ו־pandas (יחידה 4)

שישה שיעורים. כל מחברת נגזרת מדף השיעור שלה, ולכן למשימות אותו מספר, ניסוח ופלט צפוי בדף ובמחברת. התא הראשון מתקין ומייבא את מה שצריך ומוריד את קובצי ה־CSV מאתר הקורס.

| שיעור | משימות | פתרונות |
|---|---|---|
| [מערכי NumPy: חישוב על עמודה שלמה של מספרים](https://dvirross.com/he/courses/intro-data-science/tabular-numpy-arrays) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-numpy-arrays-solutions.ipynb) |
| [טבלה ב־pandas: קריאה, בחירה וסינון](https://dvirross.com/he/courses/intro-data-science/tabular-pandas-tables) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-tables-solutions.ipynb) |
| [עמודות חדשות וקבוצות ב־pandas](https://dvirross.com/he/courses/intro-data-science/tabular-pandas-groupby) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-groupby-solutions.ipynb) |
| [קבוצות לפי שתי עמודות וטבלאות ציר ב־pandas](https://dvirross.com/he/courses/intro-data-science/tabular-pandas-pivot-tables) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-pivot-tables-solutions.ipynb) |
| [מיזוג טבלאות ושורות חוזרות ב־pandas](https://dvirross.com/he/courses/intro-data-science/tabular-pandas-merge-duplicates) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-merge-duplicates-solutions.ipynb) |
| [ערכים חסרים ובדיקות לפני חישוב ב־pandas](https://dvirross.com/he/courses/intro-data-science/tabular-pandas-missing-data) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/tabular-pandas-missing-data-solutions.ipynb) |

## ויזואליזציה (יחידה 5)

כל מחברת נגזרת מדף השיעור שלה, ולכן למשימות אותו מספר, ניסוח ופלט צפוי בדף ובמחברת. התאים הראשונים מייבאים את מה שצריך (הספריות seaborn ו־matplotlib לתרשימים) ומורידים את קובצי ה־CSV מאתר הקורס.

| שיעור | משימות | פתרונות |
|---|---|---|
| [איך ערכים מתפלגים: היסטוגרמה וצפיפות](https://dvirross.com/he/courses/intro-data-science/visualization-distributions) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-distributions-solutions.ipynb) |
| [שינוי לאורך זמן ודירוגים: קו ועמודות](https://dvirross.com/he/courses/intro-data-science/visualization-time-and-rankings) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-time-and-rankings-solutions.ipynb) |
| [השוואה בין קבוצות: תרשים קופסה ותרשים כינור](https://dvirross.com/he/courses/intro-data-science/visualization-comparing-groups) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-comparing-groups-solutions.ipynb) |
| [קשר בין משתנים: פיזור, מתאם וקו מגמה](https://dvirross.com/he/courses/intro-data-science/visualization-relationships) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-relationships-solutions.ipynb) |
| [תרשים אינטראקטיבי: מה מגלים כשמצביעים](https://dvirross.com/he/courses/intro-data-science/visualization-interactive) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/visualization-interactive-solutions.ipynb) |

## נתונים גדולים (יחידה 6)

ארבעה שיעורים על נתונים שגדולים מדי לטיפול בבת אחת: נסיעות אמיתיות של מוניות צהובות בניו יורק (קובצי Parquet של רשות המוניות של העיר) ועסקאות יומיות אמיתיות של BTCUSDT ב־Binance, שמורדים ישירות מהמפרסמים. תאים שקוראים חודש שלם או שנה שלמה כבויים כברירת מחדל (`RUN_MONTH`, `RUN_YEAR`); שנה שלמה דורשת יותר זיכרון ממה שיש ב־Colab בחינם.

| שיעור | משימות | פתרונות |
|---|---|---|
| [כמה גדול זה גדול מדי: זיכרון](https://dvirross.com/he/courses/intro-data-science/large-data-memory) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-memory-solutions.ipynb) |
| [לא טוענים הכול: קריאה במקטעים](https://dvirross.com/he/courses/intro-data-science/large-data-chunks) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-chunks-solutions.ipynb) |
| [פורמט Parquet ו־SQL על קבצים: DuckDB](https://dvirross.com/he/courses/intro-data-science/large-data-parquet-duckdb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-parquet-duckdb-solutions.ipynb) |
| [הספריות Polars ו־Dask ובחירת כלי](https://dvirross.com/he/courses/intro-data-science/large-data-polars-dask) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask.ipynb) | [עברית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask-solutions.he.ipynb) · [אנגלית](https://colab.research.google.com/github/dvirross/intro-data-science-notebooks/blob/main/large-data-polars-dask-solutions.ipynb) |
