# 🌍 NewsSphere — Personalized News Recommendation System

NewsSphere is an interactive **news recommendation system** built with Python and Streamlit. It learns a user's interests through simple **Like/Dislike interactions** and recommends articles from categories the user prefers.

The application provides an interactive news discovery experience where users initially rate five articles. Based on their liked categories, NewsSphere generates a personalized feed of recommended articles.

---

## 🚀 Features

* 📰 Interactive news browsing and recommendation
* 👍 Like / 👎 Dislike based preference collection
* 🎯 Personalized recommendations based on liked categories
* 🔄 Dynamic recommendation generation
* 🚫 Avoids previously rated articles
* 📊 Category-aware article sampling
* 🧠 TF-IDF vectorization for category text representation
* 💾 Streamlit session-state based user preference tracking
* 📱 Clean and responsive Streamlit interface
* 🌎 Supports multiple news categories with category-specific emojis

---

## 🛠️ Technologies Used

| Technology   | Purpose                                   |
| ------------ | ----------------------------------------- |
| Python       | Core application and recommendation logic |
| Pandas       | Dataset loading and manipulation          |
| NumPy        | Numerical operations                      |
| Scikit-learn | TF-IDF text vectorization                 |
| Streamlit    | Interactive web application               |
| Random       | Diverse article sampling                  |

---

## 📂 Project Structure

```text
NewsSphere/
│
├── app.py                 # Main Streamlit application
├── news.csv               # News article dataset
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

---

# 🔄 System Workflow

```text
                ┌─────────────────┐
                │   news.csv      │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │ Data Processing │
                │ & Cleaning      │
                └────────┬────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │ Category Sampling    │
              │ 5 Diverse Articles   │
              └──────────┬───────────┘
                         │
                         ▼
                ┌─────────────────┐
                │ User Interaction│
                │ 👍 Like         │
                │ 👎 Dislike      │
                └────────┬────────┘
                         │
                  ┌──────┴──────┐
                  │             │
                Like         Dislike
                  │             │
                  ▼             ▼
           Store Category   Store Category
                  │             │
                  └──────┬──────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Preference Analysis │
              │ Identify liked      │
              │ categories          │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Candidate Articles  │
              │ from liked          │
              │ categories          │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Filter Rated        │
              │ Articles            │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │ Personalized Feed  │
              │ Top 10 Articles     │
              └─────────────────────┘
```

---

# 🧠 How the Recommendation System Works

NewsSphere follows a **preference-based recommendation approach**.

### 1. Dataset Loading

The application loads `news.csv` using Pandas.

The dataset contains information such as:

* Article ID
* Category
* Subcategory
* Headline
* Summary
* Article Link

Missing headlines and summaries are replaced with empty strings, while missing categories are assigned to `OTHER`.

---

### 2. Initial Article Selection

The system randomly selects **5 articles from different categories**.

This is important because the user is initially exposed to diverse types of news instead of receiving five articles from the same category.

```text
Technology → Article 1
Sports     → Article 2
Business   → Article 3
Politics   → Article 4
Science    → Article 5
```

---

### 3. User Preference Collection

The user interacts with each article:

```text
👍 Like
👎 Dislike
```

When the user likes an article, its ID is stored in:

```python
session_likes
```

The corresponding category becomes a candidate preference.

For example:

```text
Liked:
Technology
Sports
Science
```

The system interprets these categories as the user's current interests.

---

### 4. Preference-Based Filtering

The recommendation function searches the dataset for articles belonging to the user's liked categories.

Conceptually:

```text
Liked Categories
       ↓
Technology, Sports, Science
       ↓
Find articles belonging to these categories
       ↓
Remove previously rated articles
       ↓
Select recommendation candidates
```

Previously rated articles are tracked using:

```python
rated_ids
```

This prevents the same article from being repeatedly recommended during the session.

---

### 5. Recommendation Generation

After filtering, the candidate articles are shuffled and up to **10 articles** are displayed.

The final recommendation contains:

```text
Article ID
Category
Headline
Summary
```

The result is presented as a personalized news feed.

---

# 🤖 TF-IDF Component

NewsSphere also initializes a `TfidfVectorizer` from Scikit-learn:

```python
TfidfVectorizer(stop_words='english')
```

The vectorizer is fitted on the article categories to convert category text into numerical TF-IDF representations.

TF-IDF generally represents the importance of words within a collection of documents.

However, in the **current implementation**, the generated TF-IDF matrix is not used to calculate similarity between articles.

Therefore, the current recommendation engine primarily works through:

> **User Preference → Liked Categories → Category Filtering → Recommendations**

rather than cosine-similarity-based content recommendation.

---

Display personalized recommendations
```

# 🛡️ Edge Cases

NewsSphere handles several user scenarios.

### User dislikes all articles

If no article is liked, the application excludes the disliked categories and generates a new set of articles from other categories.

```text
All articles disliked
        ↓
Identify disliked categories
        ↓
Exclude those categories
        ↓
Select new diverse articles
        ↓
Start rating again
```

### No recommendations available

If no articles are available from liked categories, the application displays an appropriate warning and provides a restart option.

---

# 🎨 User Interface

The application is developed using **Streamlit** and provides:

* Centered application layout
* Category-specific emojis
* Article cards
* Like/Dislike buttons
* Progress indicator
* Personalized recommendation section
* Responsive styling using custom CSS


```

### User Profile

Derived liked categories:

```text
SPORTS
TECHNOLOGY
SCIENCE
```

### Candidate Generation

Articles matching those categories are selected.

### Filtering

Previously rated articles are removed.

### Output

Up to 10 recommended articles.

---

# 📁 Dataset Requirements

The application expects a CSV dataset containing columns corresponding to:

```text
id
category
subcategory
headline
summary
link
```

The application automatically renames the first six columns to these expected names.

---

# 🔮 Future Improvements

The recommendation engine can be further enhanced by implementing:

* 🔹 TF-IDF similarity between article summaries
* 🔹 Cosine similarity-based recommendations
* 🔹 User preference scoring
* 🔹 Weighted Like/Dislike preferences
* 🔹 Collaborative filtering
* 🔹 Hybrid recommendation algorithms
* 🔹 Machine-learning-based ranking
* 🔹 Persistent user profiles
* 🔹 Recommendation evaluation metrics
* 🔹 Article popularity and engagement scores

A stronger ML-based version could represent each article using its **headline + summary**, calculate TF-IDF vectors, and recommend articles using **cosine similarity** to the user's liked articles.

---

# 🎯 Project Highlights

* Built an interactive **personalized news recommendation system** using Python and Streamlit.
* Implemented **user preference tracking** through Like/Dislike interactions and Streamlit session state.
* Developed a **category-based recommendation pipeline** with article filtering, diversity-aware sampling, and duplicate prevention.
* Integrated **Scikit-learn TF-IDF vectorization** as a foundation for future content-similarity recommendations.
* Designed an intuitive interactive UI for real-time news discovery.

---

## 👨‍💻 Technologies

```text
Python
│
├── Pandas
├── NumPy
├── Scikit-learn
│   └── TF-IDF Vectorizer
│
└── Streamlit
    └── Interactive Web UI
```

---

## 📌 Note

NewsSphere's current recommendation engine is **not a supervised machine-learning classifier**. It is primarily a **rule-based/category-based recommendation system with TF-IDF preprocessing infrastructure**.

This distinction is important when presenting the project in an interview. If asked *"What ML algorithm did you use?"*, the technically accurate answer is:

> **"The current version uses TF-IDF vectorization, but the actual recommendation logic is category-based. I used user Like/Dislike interactions to identify preferred categories and filtered the news dataset accordingly. TF-IDF was implemented as a foundation for extending the system toward content-similarity-based recommendations."**
