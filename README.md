# Covid-19 API

This is a quick guide for using the provided code to run a data query API backed by an SQLite database.

## Requirements

Make sure you have the following requirements installed:

- Python 3.x
- Flask (install with `pip install Flask`)
- SQLite3 (built into Python)

## Usage

**Initial Setup**:
- Make sure you have an SQLite database named `latest.db` in the same folder as this code. This database must contain the `location` and `timeseries` tables.
- Configure the `gz_file` and `db_file` variables according to your filenames and paths.

**Running the Server**:
- Start the Flask server with the following command:

```bash
$ python api.py
```

**Downloading and Extracting Data**:
- When you visit the root (`/`) in your browser, the code checks whether a download is in progress. If so, you will see `"Download em andamento..."`. Otherwise, it will start downloading the file, extract the database, and return `"Download concluído!"` or `"Falha no download!"`.

**Querying Data**:
- To query data, access `/api/consultar` with the following URL query parameters:
  - `level`: Administrative level (1, 2, or 3).
  - `location`: Location name.
  - `start_date`: Start date in `YYYY-MM-DD` format.
  - `end_date`: End date in `YYYY-MM-DD` format.
  - `campos[]`: A list of fields you want returned in the query.

Example query:

```
yoururl.com/api/consultar?level=1&location=Brasil&start_date=2023-01-01&end_date=2023-12-31&campos[]=confirmed&campos[]=deaths
```

This returns JSON with the query results:

```json
[
    {
    "confirmed": 1,
    "date": "2020-02-25",
    "id": "59d3b85f",
    "people_fully_vaccinated": null,
    "school_closing": 0
    },
    ...
]
```

**Important Notes**:
- The code supports asynchronous downloads so other clients see a download-in-progress message while the download is running.

## Credits

API developed for the final project of the Time Series course. The full project can be found at [time-series](https://github.com/heitortanoue/time-series).

👤 **Heitor Tanoue de Mello**
