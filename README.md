# 🚀 CodeBook: Social Network Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

> **A beginner-friendly data science project that simulates a social media platform analysis using pure Python (no pandas, NumPy, or external libraries!)**

## 📖 About The Project

**CodeBook** is an educational data science project that simulates a 1-month internship at a Delhi-based social media platform for coders. This hands-on project teaches fundamental data analysis concepts through real-world scenarios like friend recommendations and content suggestions.

### 🎯 Project Objectives

- Load and explore JSON-based social network data
- Clean and structure messy real-world datasets
- Build a **"People You May Know"** recommendation system
- Create a **"Pages You Might Like"** content discovery feature
- Master pure Python data manipulation without external libraries

---

## ✨ Features

### 1️⃣ **Data Loading & Exploration**
- Parse JSON data representing users and pages
- Understand social network graph structure
- Display user connections and interactions

### 2️⃣ **Data Cleaning Pipeline**
- Handle missing values (empty names)
- Remove duplicate entries (friends, pages)
- Filter inactive users
- Deduplicate resources by ID

### 3️⃣ **Friend Recommendation Engine**
- Analyze mutual connections between users
- Rank suggestions by number of mutual friends
- Implement "People You May Know" algorithm

### 4️⃣ **Content Recommendation System**
- Collaborative filtering based on page likes
- Identify users with similar interests
- Suggest pages based on shared preferences

---

## 📂 Project Structure

```
codebook-social-network-analysis/
│
├── README.md                          # Project documentation
├── LICENSE                            # MIT License
├── .gitignore                         # Git ignore rules
│
├── notebooks/                         # Jupyter notebooks (step-by-step tutorials)
│   ├── 01_data_loading.ipynb         # Load and explore data
│   ├── 02_data_cleaning.ipynb        # Clean and validate data
│   ├── 03_friend_recommendations.ipynb # People You May Know
│   └── 04_page_recommendations.ipynb  # Pages You Might Like
│
├── data/                              # Dataset files
│   ├── README.md                      # Data documentation
│   ├── sample_data.json              # Clean sample dataset (4 users)
│   ├── messy_data.json               # Dataset with quality issues
│   ├── large_dataset.json            # Extended dataset (30 users)
│   └── cleaned_output.json           # Example cleaned output
│
└── docs/                              # Additional documentation
    └── project_guide.pdf              # Complete project guide
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.12+ (should work with Python 3.7+)
- Jupyter Notebook or JupyterLab (optional, for interactive experience)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/codebook-social-network-analysis.git
   cd codebook-social-network-analysis
   ```

2. **No external dependencies required!**
   This project uses only Python standard library (`json` module)

3. **Launch Jupyter Notebook** (optional)
   ```bash
   jupyter notebook
   ```

4. **Start with the notebooks**
   - Open `notebooks/01_data_loading.ipynb` to begin your journey!

---

## 💡 Usage

### Running the Notebooks

Navigate through the notebooks in order:

```bash
01_data_loading.ipynb          → Learn data structure
02_data_cleaning.ipynb         → Clean messy data
03_friend_recommendations.ipynb → Build recommendation engine
04_page_recommendations.ipynb   → Create content suggestions
```

### Example: Friend Recommendations

```python
import json

def load_data(filename):
    with open(filename, "r") as f:
        return json.load(f)

def find_people_you_may_know(user_id, data):
    user_friends = {}
    for user in data['users']:
        user_friends[user['id']] = set(user['friends'])
    
    if user_id not in user_friends:
        return []
    
    direct_friends = user_friends[user_id]
    suggestions = {}
    
    for friend in direct_friends:
        for mutual in user_friends[friend]:
            if mutual != user_id and mutual not in direct_friends:
                suggestions[mutual] = suggestions.get(mutual, 0) + 1
    
    sorted_suggestions = sorted(suggestions.items(), key=lambda x: x[1], reverse=True)
    return [user_id for user_id, _ in sorted_suggestions]

# Usage
data = load_data("data/sample_data.json")
recommendations = find_people_you_may_know(user_id=1, data=data)
print(f"People You May Know: {recommendations}")
```

---

## 📊 Data Structure

### User Object
```json
{
  "id": 1,
  "name": "Amit",
  "friends": [2, 3],
  "liked_pages": [101]
}
```

### Page Object
```json
{
  "id": 101,
  "name": "Python Developers"
}
```

See [`data/README.md`](data/README.md) for detailed data documentation.

---

## 🧠 Learning Outcomes

By completing this project, you'll learn:

- ✅ JSON data parsing and manipulation
- ✅ Data cleaning techniques
- ✅ Graph theory fundamentals (social networks)
- ✅ Recommendation system algorithms
- ✅ Pure Python data structures (lists, dictionaries, sets)
- ✅ Algorithm design and optimization
- ✅ Real-world data science problem-solving

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Yuvraj**
- GitHub: [@yourusername](https://github.com/YUVRAJ-NOVA)
- LinkedIn: [Your LinkedIn](https://www.linkedin.com/in/yuvraj-singh-kushwah-2b88b8366/)

---

## 🙏 Acknowledgments

- Inspired by real-world social media platforms like Facebook, LinkedIn
- Created as part of a Data Science learning curriculum
- Special thanks to Puneet Kumar (fictional mentor in the project narrative)

---

## 📈 Project Stats

- **Language:** Pure Python (Standard Library Only)
- **Algorithms Implemented:** 4
- **Datasets:** 3 (Small, Messy, Large)
- **Educational Level:** Beginner to Intermediate
- **Estimated Completion Time:** 4-6 hours

---

## 🎓 Certification

Successfully completing this project simulates a 1-month Data Science internship experience, covering:
- Data exploration and visualization
- Data cleaning and preprocessing
- Algorithm development
- Recommendation systems
- Real-world problem-solving

---

<p align="center">
  <b>⭐ Star this repo if you find it helpful!</b><br>
  Made by Yuvraj Singh Kushwah
</p>
