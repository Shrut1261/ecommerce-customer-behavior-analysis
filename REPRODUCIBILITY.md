# Reproduce and validate this project

Run `python scripts/check_source.py` from the repository root. CI validates Python syntax, XML structure, committed input headers, and R syntax where applicable. These checks do not certify analytical results, fit models, or call paid APIs.

Install `pip install -r requirements.txt`. Supply the original `data/Week 5 Assignment.xlsx` or set `ECOMMERCE_DATA`. Required columns include `Time (min)`, `Pages Viewed`, `Amount Spent ($)`, `Day`, and `Customer`. No verified public equivalent has been found, so full reproduction requires that original coursework input. Run `python p3.py`.
