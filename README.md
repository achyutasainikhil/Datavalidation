import glob, shutil, pandas as pd
path = max(glob.glob(notebookutils.nbResPath + "/builtin/snowflake_validation_*.xlsx"))
s, c = pd.read_excel(path, sheet_name="Summary"), pd.read_excel(path, sheet_name="Columns")
bad = c[(c["values_match"] == "NO") | (c["source_nulls"] != c["target_nulls"])]
rows = []
for r in s[s["status"] == "FAIL"].to_dict("records"):
    cols = bad.loc[bad["table"] == r["table"], "column"].tolist()
    if r["row_difference"]: cols = ["(not known until row counts match)"]
    rows += [dict(table=r["table"], source_rows=r["source_rows"], target_rows=r["target_rows"], row_difference=r["row_difference"], column=x, comments=r["comments"]) for x in cols]
failures = pd.DataFrame(rows); display(failures)
shutil.copy(path, "/tmp/report.xlsx")
with pd.ExcelWriter("/tmp/report.xlsx", engine="openpyxl", mode="a", if_sheet_exists="replace") as xw:
    failures.to_excel(xw, sheet_name="Failures", index=False)
shutil.copy("/tmp/report.xlsx", path); print("Added the Failures tab to", path)
