
# API scripts

This folder contains four small Python scripts that interact with the JSONPlaceholder demo REST API (https://jsonplaceholder.typicode.com) to fetch user and TODO data and export it in different formats.

Files

- `0-gather_data_from_an_API.py`
	- Purpose: Fetch a single user's TODOs and print a summary of completed tasks to the console.
	- Usage: `python3 0-gather_data_from_an_API.py <EMPLOYEE_ID>`
	- Output: Console text listing completed tasks and a summary line.

- `1-export_to_CSV.py`
	- Purpose: Fetch a single user's TODOs and save them in a CSV file named `<EMPLOYEE_ID>.csv`.
	- Usage: `python3 1-export_to_CSV.py <EMPLOYEE_ID>`
	- Output: CSV file containing rows with user id, username, completed flag and task title.

- `2-export_to_JSON.py`
	- Purpose: Fetch a single user's TODOs and save them in a JSON file named `<EMPLOYEE_ID>.json`.
	- Usage: `python3 2-export_to_JSON.py <EMPLOYEE_ID>`
	- Output: JSON file where the key is the employee id and the value is a list of task dictionaries (task, completed, username).

- `3-dictionary_of_list_of_dictionaries.py`
	- Purpose: Fetch TODOs for all users and create a combined `todo_all_employees.json` file keyed by user id.
	- Usage: `python3 3-dictionary_of_list_of_dictionaries.py`
	- Output: `todo_all_employees.json` with the structure {"<user_id>": [{username, task, completed}, ...], ...}.

Dependencies

- `requests` is required. A minimal `requirements.txt` is provided in this folder.

Installation

```bash
python3 -m pip install -r requirements.txt
```

Notes & suggestions

- The scripts are small and intended as examples. They assume the API responses are available and well-formed.
- Improvements you might consider:
	- Add CLI argument parsing with `argparse`.
	- Add error handling for HTTP failures and missing users.
	- Add unit tests and type hints.
