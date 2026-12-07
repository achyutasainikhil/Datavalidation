SELECT TOP 25
       SUFFIX_NAME,
       LEN(SUFFIX_NAME) AS len_value,
       COUNT(*) AS n,
       CAST(100.0 * COUNT(*) / SUM(COUNT(*)) OVER () AS DECIMAL(6,3)) AS pct_of_rows
FROM mpi_bronze.rtmi_individual
GROUP BY SUFFIX_NAME
ORDER BY n DESC;

SELECT TOP 40
       SUFFIX_NAME,
       COUNT(*) AS n
FROM mpi_bronze.rtmi_individual
GROUP BY SUFFIX_NAME
ORDER BY n ASC, SUFFIX_NAME;
