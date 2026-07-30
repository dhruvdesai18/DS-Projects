
# 🛒 Online Retail Recommendation System

## 👋 About Me

I'm **Dhruv Atul Desai**, a Computer Engineering student passionate about using **Data Science** and **Machine Learning** to build systems that personalize user experiences. This project demonstrates my ability to analyze consumer behavior and build a real-world **recommendation engine** for e-commerce platforms.

---

## 📌 Project Description

This project is an **Online Retail Recommendation System** that leverages **customer transaction data** to recommend products based on purchasing patterns, product frequency, and user preferences. It focuses on **improving the shopping experience** by helping customers discover relevant products, thereby boosting engagement and sales.

---

## 🧠 Key Features

- **Customer Segmentation** using purchase frequency and recency
- **Product Popularity Analysis**
- **Item-based Collaborative Filtering**
- **Product Recommendation** using cosine similarity
- **Visualizations** to explore product trends, top purchases, and customer clusters

---

## 📊 Dataset

- Source: [UCI Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/online+retail)
- Contains ~500,000 transactions from a UK-based online retail store
- Includes: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`

---

## 🔧 Tech Stack

- **Python**
- **Pandas & NumPy** — Data manipulation
- **Matplotlib & Seaborn** — Data visualization
- **Scikit-learn** — Vectorization and similarity
- **Jupyter Notebook** — Interactive analysis and prototyping

---

## 💡 How It Works

1. **Clean and preprocess** the transaction data
2. **Analyze trends** like top-selling products and seasonal spikes
3. **Vectorize** product descriptions
4. **Build a similarity matrix** using cosine distance
5. **Recommend products** similar to a user’s interest or past purchase

---

## ❌ Challenges Faced

### 1. **Missing & Duplicate Data**
- The dataset had many missing customer IDs and duplicate transactions.
- ✅ **Solution**: Dropped duplicates, filtered out invalid rows, and filled nulls with placeholders or removed them for cleaner analysis.

### 2. **Sparse Customer Behavior**
- Many customers made very few purchases, making it hard to personalize recommendations.
- ✅ **Solution**: Focused on **active customers** and used collaborative filtering based on available item co-occurrence.

### 3. **Encoding Text Data**
- Required converting product descriptions to numerical form for similarity search.
- ✅ **Solution**: Used `CountVectorizer` and `cosine_similarity` to build the product-product recommendation matrix.

---


## 📈 Results

- Successfully identified and visualized top-selling products
- Generated relevant product recommendations based on product description similarity
- Demonstrated how retailers can use purchase data to upsell or cross-sell effectively


---

## ▶️ How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/Online-Retail-Recommendation-System

cd Online-Retail-Recommendation-System

# (Optional) Create virtual environment
python -m venv .venv
source .venv/bin/activate  # or .venv\Scriptsctivate on Windows

# Install required libraries
pip install -r requirements.txt

# Open the notebook
jupyter notebook online-retail-recommendation-system.ipynb
```

---

## 🚀 Future Improvements

- Include **user-based collaborative filtering**
- Deploy as a **streamlit web app**
- Add **real-time recommendations** with dynamic input
- Use **deep learning embeddings** for product text

---

## 📫 Contact

- 📧 Email: desaidhruv82002@gmail.com  
- 🔗 LinkedIn: [Dhruv Atul Desai](https://www.linkedin.com/in/dhruv-atul-desai)

---
