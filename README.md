from pyspark.sql import functions as F
for _, _, table, _ in MAPPING:
    d = spark.table(q(table)); n = d.count(); cols = d.columns
    empty = d.select([F.sum((F.col(f"`{c}`").isNull() | (F.trim(F.col(f"`{c}`").cast("string")) == "")).cast("int")).alias(str(i)) for i, c in enumerate(cols)]).first()
    uniq = d.select([F.countDistinct(F.col(f"`{c}`")).alias(str(i)) for i, c in enumerate(cols)]).first()
    keys = [c for i, c in enumerate(cols) if empty[i] == 0 and uniq[i] == n]
    print(f"{table}: {n} rows | possible single-column keys: {keys or 'none'}")
