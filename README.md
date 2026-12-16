from collections import Counter
shapes = {}
for p in plan.values():
    cols = [(t, k) for _, t, k, _ in p["common"] if k not in ("text", "other")]
    rows = spark.table(target_of(p["schema"], p["table"])).select(*[F.col(bq(t)) for t, _ in cols]).limit(200).collect()
    for r in rows:
        for (_, k), v in zip(cols, r):
            if v is not None: shapes.setdefault(k, Counter())[v if k == "bool" else re.sub(r"\d+", lambda m: "9" * min(len(m[0]), 4), v)] += 1
for k, c in shapes.items(): print(k, dict(c.most_common(8)))
