for _, _, table, _ in MAPPING:
    print(table, "->", dict(spark.table(q(table)).dtypes), "\n")
