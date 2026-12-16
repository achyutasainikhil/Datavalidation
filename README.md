shape = lambda v: "(empty)" if pd.isna(v) else re.sub("[A-Za-z]", "A", re.sub("[0-9]", "9", str(v)))
for c in columns:
    t, k = c["table"], col_key(c["column"])
    if t[:5] in ("sales", "terr.") and c["source_values_not_in_target"]:
        print("\n", t, "|", c["column"], "|", c["target_type"], "| different:", c["source_values_not_in_target"], "| nulls:", c["source_nulls"], c["target_nulls"])
        for issue, g in samples[t].groupby("issue"):
            print("  ", issue, g[k].map(shape).value_counts().head(5).to_dict())
