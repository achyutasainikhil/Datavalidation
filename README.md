print("User columns that differ:", [r["column"] for r in col_rows if r["table"] == "SALESFORCE_B2B_USER" and (r["values_match"] == "NO" or r["source_nulls"] != r["target_nulls"])])
parts = []
for tid, p in plan.items():
    if p["table"] in ("SALESFORCE_B2B_ACCOUNT", "SALESFORCE_B2B_OPPORTUNITY"):
        c, t, kind = next((c, t, k) for c, t, k, _ in p["common"] if name_key(c) == "createddate")
        last = spark.table(target_of(p["schema"], p["table"])).selectExpr(f"DATE_FORMAT(MAX(CAST({bq(t)} AS TIMESTAMP)), 'yyyy-MM-dd HH:mm:ss')").first()[0]
        limit = f"'{last} +0000'::TIMESTAMP_TZ" if kind == "tstz" else f"'{last}'::TIMESTAMP_NTZ"
        parts.append(f"SELECT '{p['table']}' AS T, COUNT(*) AS NEW_RECORDS FROM {src_names[tid]} WHERE {sq(c)} > DATEADD(second, 1, {limit})")
print("\nRun in Snowflake with the B2B role:\n\n" + "\nUNION ALL\n".join(parts) + ";")
