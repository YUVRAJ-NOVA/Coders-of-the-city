# 📊 Data Documentation

This directory contains all datasets used in the CodeBook Social Network Analysis project.

## 📁 Files Overview

| File | Description | Users | Pages | Purpose |
|------|-------------|-------|-------|---------|
| `sample_data.json` | Clean baseline dataset | 4 | 4 | Learning data structure |
| `messy_data.json` | Dataset with quality issues | 5 | 5 | Data cleaning practice |
| `large_dataset.json` | Extended network | 30 | 27 | Algorithm testing |
| `cleaned_output.json` | Example cleaned data | 3 | 4 | Reference output |

---

## 🔍 Data Structure

### Main Structure
```json
{
  "users": [ /* array of user objects */ ],
  "pages": [ /* array of page objects */ ]
}
```

### User Object Schema
```json
{
  "id": integer,           // Unique user identifier
  "name": string,          // User's full name
  "friends": [integers],   // Array of friend user IDs
  "liked_pages": [integers] // Array of liked page IDs
}
```

**Example:**
```json
{
  "id": 1,
  "name": "Amit",
  "friends": [2, 3],
  "liked_pages": [101]
}
```

### Page Object Schema
```json
{
  "id": integer,    // Unique page identifier
  "name": string    // Page name/title
}
```

**Example:**
```json
{
  "id": 101,
  "name": "Python Developers"
}
```

---

## 📝 Dataset Details

### 1. `sample_data.json` - Clean Sample
- **Purpose**: Introduction to data structure
- **Users**: 4 (Amit, Priya, Rahul, Sara)
- **Pages**: 4 (Python Developers, Data Science Enthusiasts, AI & ML Community, Web Dev Hub)
- **Characteristics**: 
  - No missing values
  - No duplicates
  - All users are active
  - Clean and well-structured

### 2. `messy_data.json` - Data Quality Issues
- **Purpose**: Data cleaning exercise
- **Users**: 5 (includes problematic entries)
- **Pages**: 5 (includes duplicate ID)
- **Issues to Handle**:
  - ❌ User ID 3: Empty name
  - ❌ User ID 4: Duplicate friend entries `[2, 2]`
  - ❌ User ID 5: Inactive user (no friends, no liked pages)
  - ❌ Duplicate page ID 104 with different names

### 3. `large_dataset.json` - Extended Network
- **Purpose**: Test algorithms at scale
- **Users**: 30 (diverse network)
- **Pages**: 27 (various tech communities)
- **Characteristics**:
  - Complex friendship network
  - Multiple mutual connections
  - Rich page interaction data
  - Realistic social network structure

### 4. `cleaned_output.json` - Reference Result
- **Purpose**: Example of properly cleaned data
- **Shows**: Result after applying data cleaning pipeline
- **Use Case**: Validate your cleaning algorithm output

---

## 🔄 Data Relationships

### Friendship Network
- **Bidirectional**: If user A has B in friends list, B should have A
- **No self-loops**: Users cannot be friends with themselves
- **Multiple connections**: Users can have multiple friends

### Page Interactions
- **One-to-many**: One user can like multiple pages
- **Many-to-many**: Multiple users can like the same page
- **No duplicates**: Each user should have unique page IDs in their liked_pages

---

## ⚠️ Data Constraints

### Valid Data Rules
1. **User IDs**: Must be unique positive integers
2. **Names**: Cannot be empty strings
3. **Friends**: List of valid user IDs (no self-references)
4. **Liked Pages**: List of valid page IDs
5. **Page IDs**: Must be unique positive integers
6. **Page Names**: Cannot be empty strings

### Data Quality Checks
- ✅ No null/None values
- ✅ All IDs are integers
- ✅ Friend lists don't contain invalid user IDs
- ✅ Liked pages contain valid page IDs
- ✅ No duplicate entries within lists

---

## 🛠️ Loading Data

### Python Code
```python
import json

def load_data(filename):
    with open(filename, 'r') as f:
        return json.load(f)

# Usage
data = load_data('data/sample_data.json')
print(f"Users: {len(data['users'])}")
print(f"Pages: {len(data['pages'])}")
```

---

## 📈 Dataset Statistics

### Sample Data
- Total friendships: 6 (bidirectional)
- Total page likes: 5
- Average friends per user: 1.5
- Average pages liked per user: 1.25

### Large Dataset
- Total friendships: 150 (bidirectional)
- Total page likes: 30
- Average friends per user: 5.0
- Average pages liked per user: 1.0
- Network density: ~16.7%

---

## 🎯 Usage in Notebooks

1. **Notebook 01**: Uses `sample_data.json` for learning
2. **Notebook 02**: Uses `messy_data.json` for cleaning practice
3. **Notebook 03**: Uses `large_dataset.json` for friend recommendations
4. **Notebook 04**: Uses `large_dataset.json` for page recommendations

---

## 📌 Notes

- All data is **fictional** and created for educational purposes
- Datasets designed to demonstrate real-world data challenges
- Feel free to create your own datasets following the same schema!

---

**Need help?** Open an issue or check the main README.md
