from itertools import combinations
for table in ["goalfile_spc", "goalfile_se", "compensation_rules_summary"]:
    d = read_target(table).apply(lambda c: c.map(canon)).drop_duplicates()
    full = [c for c in d.columns if d[c].notna().all()]
    found = []
    for size in (2, 3):
        if not found: found = [k for k in combinations(full, size) if not d.duplicated(list(k)).any()]
    print(f"{table}: {len(found)} combinations work, e.g. {found[:6]}")
    print("   never empty:", full)
