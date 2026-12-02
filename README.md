# 🎵 TuneFinder – Music Recommendation Dashboard

TuneFinder is a **Music Recommendation System** built using Python, scikit-learn, and Streamlit. It uses K-Means clustering and cosine similarity to recommend songs based on selected genres or similar songs.

The project also provides an interactive dashboard with visualizations to explore music clusters and genre distributions.

## 🚀 Features

- **Song-based recommendations:** Find songs similar to a selected song.
- **Genre-based recommendations:** Discover songs from a selected genre.
- **K-Means clustering:** Group songs based on their audio features.
- **Similarity scores:** View how similar recommended songs are.
- **PCA visualization:** Explore song clusters in a 2D scatter plot.
- **Cluster distribution:** View the number of songs in each cluster, categorized by dominant genre.
- **Interactive dashboard:** Explore recommendations and visualizations using Streamlit.

## 🛠️ Tech Stack

- Python 3.11
- Streamlit
- scikit-learn
- NumPy
- Pandas
- Librosa
- Joblib
- Plotly

## 📊 Dashboard Visualizations

- **Scatter Plot:** Displays song clusters using Principal Component Analysis (PCA), reduced to two dimensions.
- **Bar Chart:** Displays the number of songs in each cluster, with dominant genre labels.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/TuneFinder.git
cd TuneFinder
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The dashboard will open in your browser at `http://localhost:8501`.

## 📂 Project Structure

```text
TuneFinder/
│
├── app.py
├── src/
├── saved_assets/
├── dataset/
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

**Note:** The `saved_assets/` directory contains the trained models and supporting files required by the dashboard. Ensure these required assets and datasets are available in the repository or provide instructions for obtaining them.

## 🔮 Future Improvements

- Add audio playback inside the dashboard.
- Experiment with deep learning embeddings for improved recommendations.
- Deploy the application using Streamlit Community Cloud or Hugging Face Spaces.

## 🙏 Acknowledgement

This project is based on the original [Music Recommendation Dashboard](https://github.com/mvnikhitha/Music-Recommendation-Dashboard) by **mvnikhitha**.

This repository includes modifications, including the TuneFinder rebranding and dependency/environment updates. The original project is credited to its author.

## 📄 License

This project retains the original MIT License. See the `LICENSE` file for details.