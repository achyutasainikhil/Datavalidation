late, sqls = ["SALESFORCE_B2B_ACCOUNT", "SALESFORCE_B2B_OPPORTUNITY", "SALESFORCE_B2B_USER"], []
for tid, p in plan.items():
    if p["table"] in late:
        when = str(loaded_at(target_of(p["schema"], p["table"])))[:19]
        ref = ".".join(sq(x) for x in src_names[tid].split(".", 2))
        sqls.append(step2(tid).replace(f"FROM {ref})", f"FROM {ref} AT(TIMESTAMP => '{when} +0000'::TIMESTAMP_TZ))"))
        print(p["table"], "as of", when, "UTC")
save_sql("step3_as_of_load", B2B, ["\nUNION ALL\n".join(sqls)])
