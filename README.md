# Ask My Data

**Live app:** https://ganesh891928.github.io/ask-my-data/

Upload a CSV, Excel or JSON file, understand it, and ask questions in plain English.

- Plain-English data summary and suggested questions
- Answers with explanation, bar chart, table and CSV download
- ABAP code for the same query, in ECC or S/4HANA style, using your SE11 field list

## Use

Open the app and paste your own free [Groq API key](https://console.groq.com/keys). The key is saved only in your browser.

Your file is read in the browser. Column names, sample values, your questions and any SAP field list are sent to Groq.

The ABAP code is written by AI and is not tested in SAP. Check it before running it.

## Run locally

```
python -m http.server 8765 --bind 127.0.0.1
```

Then open http://localhost:8765
