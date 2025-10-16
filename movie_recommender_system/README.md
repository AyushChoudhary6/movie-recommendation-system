# Movie Recommender System

A content-based movie recommendation system built with Python and Streamlit that suggests similar movies based on user selection.

## Features

- Interactive web interface built with Streamlit
- Movie poster display using TMDb API
- Content-based filtering using similarity matrix
- Recommends 5 similar movies for any selected movie

## Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/AyushChoudhary6/movie-recommendation-system.git
cd movie-recommendation-system/movie_recommender_system
```

2. Create a virtual environment:
```bash
python -m venv venv
```

3. Activate the virtual environment:
   - Windows:
     ```bash
     .\venv\Scripts\Activate.ps1
     ```
   - macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. Install required packages:
```bash
pip install streamlit pandas requests
```

## Required Files

The following pickle files are required to run the application (not included in the repository due to size):
- `movie_dict.pkl` - Contains movie data (titles, IDs, etc.)
- `similarity.pkl` - Contains the similarity matrix for recommendations

**Note:** You need to generate these files using your own movie dataset preprocessing script.

## Usage

1. Make sure you have the required `.pkl` files in the project directory
2. Run the Streamlit app:
```bash
python -m streamlit run app.py
```

3. Open your browser and navigate to `http://localhost:8501`
4. Select a movie from the dropdown
5. Click "Show Recommendation" to see 5 similar movies

## API Key

The app uses TMDb API for fetching movie posters. The API key is included in the code. For production use, consider:
- Using environment variables to store the API key
- Getting your own API key from [TMDb](https://www.themoviedb.org/settings/api)

## Project Structure

```
movie_recommender_system/
│
├── app.py                 # Main Streamlit application
├── movie_dict.pkl        # Movie data (not in repo)
├── similarity.pkl        # Similarity matrix (not in repo)
├── .gitignore           # Git ignore file
└── README.md            # This file
```

## Technologies Used

- **Python** - Programming language
- **Streamlit** - Web framework for the UI
- **Pandas** - Data manipulation
- **Requests** - API calls for movie posters
- **Pickle** - Data serialization

## Contributing

Feel free to fork this repository and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.
