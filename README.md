print(schema_df.groupby(["source_type", "target_type"]).size().to_string())
