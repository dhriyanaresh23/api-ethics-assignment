# API Ethics Assignment

## Task 1: PII Classification and Handling

- full_name → Direct PII → Drop (identifies individual directly)
- email → Direct PII → Drop (unique personal identifier)
- date_of_birth → Indirect PII → Mask (keep only year)
- zip_code → Indirect PII → Mask (keep first 3 digits)
- job_title → Indirect PII → Keep (not identifying alone)
- diagnosis_notes → Sensitive → Pseudonymize (remove names/identifiers)

## Task 2: Ethical Issues and Fixes

### 1. API Key Exposure
Problem: API key is hardcoded in script.

Fix:
```python
import os
API_KEY = os.getenv("API_KEY")
```

### 2. Excessive Data Collection
Problem: Fetching too many pages without limits.

Fix:
```python
import time

for page in range(1, 11):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    time.sleep(1)
```

### 3. Storing Raw Sensitive Data
Problem: Saving uncleaned PII data.

Fix:
```python
def clean_data(records):
    cleaned = []
    for r in records:
        cleaned.append({
            "job_title": r["job_title"],
            "zip_code": r["zip_code"][:3],
            "birth_year": r["date_of_birth"][:4]
        })
    return cleaned

cleaned_records = clean_data(records)
save_to_database(cleaned_records)
```
