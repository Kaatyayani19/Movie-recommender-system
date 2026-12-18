# HeyFlix - Movie Recommender System

A content-based movie recommendation web app built with Python and Streamlit. Pick a movie you like, and HeyFlix suggests five similar movies, complete with posters.

## Features

- Search and select from a large list of movies using a dropdown
- Get five similar movie recommendations with one click
- Movie posters fetched live from the TMDB API
- Handles missing posters gracefully
- Custom dark theme with a full-screen background, animated title, and hover effects on posters

## How It Works

1. Each movie is compared with every other movie using a precomputed **similarity matrix** (`similarity.pkl`).
2. When you choose a movie and click **Recommend**, the app looks up that movie's row in the matrix and picks the five most similar movies (excluding the movie itself).
3. For each recommendation, the app calls the [TMDB API](https://www.themoviedb.org/documentation/api) with the movie's ID to fetch its poster.
4. The titles and posters are displayed in a five-column layout.

## Tech Stack

| Category | Technology |
| --- | --- |
| Language | Python |
| Web App Framework | [Streamlit](https://streamlit.io/) |
| Data Handling | pandas, NumPy |
| Recommendation Approach | Content-based filtering with a similarity matrix |
| Posters and Metadata | [TMDB API](https://www.themoviedb.org/documentation/api) |
| HTTP Requests | requests |

## Project Structure

```
Movie-recommender-system/
├── app.py            # Streamlit application
├── movie_dict.pkl    # Movie data (titles and TMDB IDs)
├── movie_dictN.pkl   # Alternate movie data
├── movies.pkl        # Movie dataframe
├── moviesN.pkl       # Alternate movie dataframe
├── yes.jpg           # Background image
├── similarity.pkl    # Similarity matrix (see the note below)
└── .gitignore
```

> **Note:** `similarity.pkl` is required to run the app but is not included in the repository. Generate it from your data and place it in the project root next to `app.py`. See the Getting Started section below.

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip
- A free [TMDB API key](https://www.themoviedb.org/settings/api)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Kaatyayani19/Movie-recommender-system.git
   cd Movie-recommender-system
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate      # macOS/Linux
   venv\Scripts\activate         # Windows
   ```

3. Install the dependencies:

   ```bash
   pip install streamlit pandas numpy requests
   ```

4. Make sure `similarity.pkl` is in the project folder, alongside `app.py` and `movie_dict.pkl`.

5. Set your TMDB API key as an environment variable:

   ```bash
   export TMDB_API_KEY="your-tmdb-api-key"      # macOS/Linux
   ```

   On Windows (PowerShell):

   ```powershell
   $env:TMDB_API_KEY="your-tmdb-api-key"
   ```

   Never commit your API key to GitHub.

6. Run the app:

   ```bash
   streamlit run app.py
   ```

   The app opens in your browser at `http://localhost:8501`.

## Usage

1. Open the app in your browser.
2. Choose a movie from the **Select a movie you like** dropdown. You can type to search.
3. Click **Recommend**.
4. Browse the five recommended movies and their posters.

## Future Improvements

- Show movie details such as genre, rating, and overview
- Add filters by genre, language, or release year
- Add a "Recommend by mood" option
- Deploy the app online with Streamlit Community Cloud

## Acknowledgements

- Movie posters and data provided by [The Movie Database (TMDB)](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.

## Author

**Kaatyayani**
GitHub: [@Kaatyayani19](https://github.com/Kaatyayani19)

## License

This project is for educational purposes.
