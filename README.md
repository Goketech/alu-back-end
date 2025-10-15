
# ALU Back-end Utilities

This repository contains small Python utilities that demonstrate fetching data from a public REST API and exporting user TODO data in several formats (console, CSV and JSON). The scripts target the JSONPlaceholder demo API (https://jsonplaceholder.typicode.com) and are intended as learning examples or small tooling for exercises.

## Contents

- `api/0-gather_data_from_an_API.py` — fetches a single user's TODOs and prints completed tasks to the console.
- `api/1-export_to_CSV.py` — fetches a user's TODOs and writes them to a CSV file named `<EMP_ID>.csv`.
- `api/2-export_to_JSON.py` — fetches a user's TODOs and writes them to a JSON file named `<EMP_ID>.json`.
- `api/3-dictionary_of_list_of_dictionaries.py` — fetches TODOs for all users and writes a combined `todo_all_employees.json` file keyed by user id.

## Requirements

- Python 3.8+ recommended
- `requests` (used by all scripts)

You can install the single dependency with pip:

```bash
python3 -m pip install -r api/requirements.txt
```

## Usage examples

Run any script from the repository root. Examples:

```bash
python3 api/0-gather_data_from_an_API.py 1
python3 api/1-export_to_CSV.py 2
python3 api/2-export_to_JSON.py 3
python3 api/3-dictionary_of_list_of_dictionaries.py
```

Each script prints progress or writes an output file in the current directory.

## Notes

- These scripts use the JSONPlaceholder demo API; they are safe to run without authentication.
- The code is intentionally simple and focused on illustrating HTTP requests and basic data serialization. Feel free to open issues or submit improvements (formatting, CLI args, tests).

## License

This repository does not include a license file. If you intend to reuse the code in other projects, consider adding a license. 
