# spotify-pipeline-gcp

Jupyter notebook that starts a data pipeline from the Spotify Web API toward Google Cloud (Cloud Storage and BigQuery).

The notebook, `spotify_to_gcp_project.ipynb`, currently covers:

1. Installing `spotipy`, `gcloud`, `google-cloud-storage`, and `google-cloud-bigquery`.
2. Loading a Spotify app `client_id` and `client_secret` from a local `credentials.json` file (not committed).
3. Authenticating with Client Credentials and fetching tracks from the public playlist [All Out 2000s](https://open.spotify.com/playlist/37i9dQZF1DX4o1oenSJRJd).
4. Exploring album metadata (id, name, release date, total tracks, and Spotify URL).

The Google Cloud load steps are not implemented yet. The last cell is empty, and the same `pip install spotipy` command appears twice.

## Requirements

- Python 3.11 or later (the notebook was last run with 3.11.5)
- A Spotify Developer app ([developer.spotify.com/dashboard](https://developer.spotify.com/dashboard))
- Optional: a Google Cloud project if you extend the notebook to write to GCS or BigQuery

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook spotify_to_gcp_project.ipynb
```

## Credentials

Create a `credentials.json` file in the repository root (the file is ignored by git):

```json
{
  "client_id": "your-spotify-client-id",
  "client_secret": "your-spotify-client-secret"
}
```

Do not commit this file or print the secrets in notebook output.
