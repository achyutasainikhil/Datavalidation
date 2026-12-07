SELECT TOP 20 STATE, ZIP_CODE
FROM mpi_bronze.iris_customer
WHERE STATE IN ('AB','BC','MB','NB','NL','NS','NT','NU','ON','PE','QC','SK','YT');
