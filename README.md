# 🍃 MongoDB Aggregation Practice

A practical **MongoDB Aggregation Pipeline** learning and practice repository containing sample datasets, frequently asked aggregation questions, solutions, and concise learning notes.

The project is designed to build a strong understanding of MongoDB aggregation by solving real-world style data-processing problems step by step.

---

# 🚀 Project Overview

This repository is created for learning and practicing **MongoDB Aggregation Framework**.

It contains sample JSON datasets and a collection of aggregation problems with their solutions. The questions are designed to gradually build understanding of aggregation stages, accumulators, array operations, joins, filtering, grouping, sorting, and data transformation.

### Main Goals

- Learn MongoDB Aggregation Pipeline
- Understand aggregation stages
- Practice `$match`
- Practice `$group`
- Understand `$sum`, `$avg`, `$min`, `$max`, and `$count`
- Work with arrays using `$unwind`
- Join collections using `$lookup`
- Transform documents using `$project` and `$addFields`
- Practice sorting and limiting results
- Solve real-world aggregation questions
- Build strong problem-solving skills with MongoDB

---

# 🛠️ Technology Stack

### Database

| Technology      | Purpose                                    |
| --------------- | ------------------------------------------ |
| MongoDB         | NoSQL database                             |
| MongoDB Compass | Database visualization and query execution |
| MongoDB Shell   | Running MongoDB queries                    |
| JSON            | Sample database data                       |

### Learning Focus

| Topic                | Purpose                         |
| -------------------- | ------------------------------- |
| Aggregation Pipeline | Data processing and analysis    |
| `$match`             | Filtering documents             |
| `$group`             | Grouping documents              |
| `$count`             | Counting documents              |
| `$sum`               | Calculating totals              |
| `$avg`               | Calculating averages            |
| `$min`               | Finding minimum values          |
| `$max`               | Finding maximum values          |
| `$sort`              | Sorting results                 |
| `$limit`             | Limiting results                |
| `$unwind`            | Deconstructing arrays           |
| `$lookup`            | Joining collections             |
| `$project`           | Selecting/transformation fields |
| `$addFields`         | Adding calculated fields        |

---

# 📂 Project Structure

```text
MongoAdvanc/
│
├── authors.json
│
├── books.json
│
├── data.json
│
└── PRD.md
```

### Dataset Files

#### `authors.json`

Contains sample author-related documents used for aggregation and `$lookup` practice.

#### `books.json`

Contains book-related data used for filtering, grouping, sorting, array operations, and collection joins.

#### `data.json`

Contains additional sample data used to practice different MongoDB aggregation scenarios.

#### `PRD.md`

Contains the main collection of:

- Aggregation questions
- Solutions
- Learning notes
- Frequently used operators
- Aggregation concepts
- Practice problems

---

# 🔥 MongoDB Aggregation Pipeline

The MongoDB Aggregation Pipeline processes documents through a sequence of stages.

```text
Documents
    │
    ▼
┌─────────────┐
│   $match    │  → Filter documents
└─────────────┘
    │
    ▼
┌─────────────┐
│   $group    │  → Group documents
└─────────────┘
    │
    ▼
┌─────────────┐
│   $project  │  → Select / transform fields
└─────────────┘
    │
    ▼
┌─────────────┐
│   $sort     │  → Sort results
└─────────────┘
    │
    ▼
Final Result
```

---

# 📚 Frequently Used Aggregation Operators

## `$match`

Used when documents need to be filtered.

```javascript
{
  $match: {
    isActive: true;
  }
}
```

👉 **Filter karna ho → `$match`**

---

## `$group`

Used when documents need to be grouped category-wise.

```javascript
{
  $group: {
    _id: "$gender",
    total: { $sum: 1 }
  }
}
```

👉 **Category-wise result chahiye → `$group`**

---

## `$count`

Used when the total number of documents is required.

```javascript
{
  $count: "totalUsers";
}
```

👉 **Kitne documents hain? → `$count`**

---

## `$sum`

Used to calculate a total or add numerical values.

```javascript
{
  $group: {
    _id: null,
    totalSalary: { $sum: "$salary" }
  }
}
```

👉 **Total/addition chahiye → `$sum`**

---

## `$avg`

Used to calculate an average.

```javascript
{
  $group: {
    _id: null,
    averageAge: { $avg: "$age" }
  }
}
```

👉 **Average chahiye → `$avg`**

---

## `$min`

Used to find the smallest value.

```javascript
{
  $group: {
    _id: null,
    minimumAge: { $min: "$age" }
  }
}
```

👉 **Sabse chhoti value → `$min`**

---

## `$max`

Used to find the largest value.

```javascript
{
  $group: {
    _id: null,
    maximumAge: { $max: "$age" }
  }
}
```

👉 **Sabse badi value → `$max`**

---

## `$unwind`

Used to break an array into separate documents.

```javascript
{
  $unwind: "$tags";
}
```

👉 **Array ko todna ho → `$unwind`**

---

## `$lookup`

Used to combine data from another collection.

```javascript
{
  $lookup: {
    from: "authors",
    localField: "author_id",
    foreignField: "_id",
    as: "author_details"
  }
}
```

👉 **Do collections ko join karna ho → `$lookup`**

---

## `$project`

Used to select, hide, or transform fields.

```javascript
{
  $project: {
    name: 1,
    age: 1,
    _id: 0
  }
}
```

👉 **Required fields dikhane hain → `$project`**

---

## `$sort`

Used to sort documents.

```javascript
{
  $sort: {
    age: -1;
  }
}
```

👉 **Order/sorting chahiye → `$sort`**

---

## `$limit`

Used to restrict the number of documents returned.

```javascript
{
  $limit: 5;
}
```

👉 **Limited documents chahiye → `$limit`**

---

# 🧠 Question → Operator Cheat Sheet

| Question Pattern           | Operator / Approach  |
| -------------------------- | -------------------- |
| Filter users               | `$match`             |
| Only active users          | `$match`             |
| How many users?            | `$count`             |
| Total salary               | `$sum`               |
| Average age                | `$avg`               |
| Highest salary             | `$max`               |
| Lowest salary              | `$min`               |
| Gender-wise users          | `$group` + `$sum: 1` |
| Department-wise salary     | `$group` + `$sum`    |
| Average salary             | `$group` + `$avg`    |
| Sort users by age          | `$sort`              |
| Top 5 users                | `$sort` + `$limit`   |
| Break array into documents | `$unwind`            |
| Get author details         | `$lookup`            |
| Select specific fields     | `$project`           |
| Add calculated field       | `$addFields`         |

---

# 🔢 Accumulators

Accumulators process multiple values/documents and produce a result.

Common accumulators used in this project:

```text
$sum
$avg
$min
$max
$count
$push
$addToSet
```

### Quick Reference

```text
$sum       → Total / Addition
$avg       → Average
$min       → Smallest value
$max       → Largest value
$count     → Number of documents
$push      → Collect values into an array
$addToSet  → Collect unique values into an array
```

---

# 🔗 Common Aggregation Patterns

## Filter + Count

Question:

> How many users are active?

```javascript
[
  {
    $match: {
      isActive: true,
    },
  },
  {
    $count: "activeUsers",
  },
];
```

---

## Group + Count

Question:

> How many users are there in each gender?

```javascript
[
  {
    $group: {
      _id: "$gender",
      total: { $sum: 1 },
    },
  },
];
```

---

## Average

Question:

> What is the average age of all users?

```javascript
[
  {
    $group: {
      _id: null,
      averageAge: { $avg: "$age" },
    },
  },
];
```

---

## Unwind + Group + Average

Question:

> What is the average number of tags per document?

```javascript
[
  {
    $unwind: "$tags",
  },
  {
    $group: {
      _id: "$_id",
      numberOfTags: { $sum: 1 },
    },
  },
  {
    $group: {
      _id: null,
      averageNumberOfTags: {
        $avg: "$numberOfTags",
      },
    },
  },
];
```

---

# 📖 Learning Approach

The questions in `PRD.md` are designed to help understand aggregation by focusing on the meaning of the question first.

### Step 1 — Understand the question

Ask:

```text
What does the question want?
```

### Step 2 — Identify the operation

```text
Filter      → $match
Group       → $group
Count       → $count
Total       → $sum
Average     → $avg
Minimum     → $min
Maximum     → $max
Sorting     → $sort
```

### Step 3 — Identify whether grouping is required

For example:

```text
Average age of ALL users
        ↓
No category
        ↓
$group with _id: null
        ↓
$avg
```

But:

```text
Average age of users in EACH gender
        ↓
Category required
        ↓
$group by "$gender"
        ↓
$avg
```

---

# ⚙️ Getting Started

## Prerequisites

Install one of the following:

- MongoDB Community Server
- MongoDB Atlas
- MongoDB Compass
- MongoDB Shell
- VS Code with MongoDB extension

---

# 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd MongoAdvanc
```

---

# 2. Import the Data

Import the JSON files into your MongoDB database.

You can use:

- MongoDB Compass
- MongoDB Shell
- MongoDB VS Code Extension

Example collections:

```text
authors
books
data
```

---

# 3. Practice the Questions

Open:

```text
PRD.md
```

Read each question and try to solve it yourself before checking the solution.

Recommended learning process:

```text
Read Question
      ↓
Try Yourself
      ↓
Identify Required Operator
      ↓
Write Pipeline
      ↓
Run Pipeline
      ↓
Check Result
      ↓
Compare With Solution
```

---

# 🎯 Learning Roadmap

### Beginner

- [ ] Understand aggregation pipeline
- [ ] `$match`
- [ ] `$group`
- [ ] `$count`
- [ ] `$sum`
- [ ] `$avg`
- [ ] `$min`
- [ ] `$max`

### Intermediate

- [ ] `$sort`
- [ ] `$limit`
- [ ] `$skip`
- [ ] `$project`
- [ ] `$addFields`
- [ ] `$unwind`

### Advanced

- [ ] `$lookup`
- [ ] Multiple `$group` stages
- [ ] Nested aggregation expressions
- [ ] Array transformations
- [ ] Complex filtering
- [ ] Multi-stage aggregation pipelines
- [ ] Real-world analytical queries

---

# 💡 What This Project Demonstrates

This project demonstrates practical understanding of:

- MongoDB
- NoSQL databases
- Aggregation Framework
- Aggregation Pipelines
- `$match`
- `$group`
- `$count`
- `$sum`
- `$avg`
- `$min`
- `$max`
- `$sort`
- `$limit`
- `$unwind`
- `$lookup`
- `$project`
- `$addFields`
- Accumulators
- Array processing
- Collection relationships
- Data analysis
- Query problem solving

---

# 📌 Practice Questions

The repository contains questions based on practical aggregation scenarios such as:

- Counting users
- Finding active users
- Calculating average age
- Finding minimum and maximum values
- Calculating totals
- Grouping data by category
- Counting users by gender
- Working with arrays
- Calculating average array size
- Joining related collections
- Sorting and limiting results
- Combining multiple aggregation stages

More questions and solutions are maintained in:

```text
PRD.md
```

---

# 🔐 Security Note

This repository is intended for learning and practice.

Never commit sensitive information such as:

```text
MongoDB connection strings
Database usernames
Database passwords
API keys
Private credentials
Environment secrets
```

Use environment variables or other secure secret-management methods for real applications.

---

# 🧭 Future Improvements

Possible future improvements:

- Add more real-world aggregation problems
- Add beginner → advanced difficulty levels
- Add MongoDB interview questions
- Add sample outputs for every pipeline
- Add more datasets
- Add advanced `$lookup` problems
- Add `$facet` practice
- Add `$bucket` practice
- Add `$set` and `$replaceRoot` practice
- Add aggregation performance examples
- Add MongoDB interview preparation section

---

# 👨‍💻 Author

**Pradeep Kumawat**

MongoDB Aggregation Practice Repository

Built as a hands-on learning project to strengthen MongoDB querying, aggregation pipelines, data analysis, and problem-solving skills.

---

# ⭐ If You Find This Useful

Feel free to explore the aggregation problems, practice the pipelines yourself, and use this repository as a MongoDB learning reference.

**Keep practicing. Keep aggregating. 🚀**
