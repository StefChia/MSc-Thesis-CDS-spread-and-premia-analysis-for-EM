RECAP EMERGING MARKET CDS


DATA:
1) from REUTERS (VAUDO) 1-5-10 years CDS MID of Mexico, Turkey, Korea (daily term structure & cross-sectional) --> 2015-2025
2) 5-years CDS data 2005-2015 for many countries + many other information/classification



DATASETS: 
(From dataset_extraction)
1) cds_mid_3countries_1_5_10_yrs: daily mid cds for countries at 1-5-10 years
2) cds_all_countries: daily mid cds for all countries at 1-5-10 years
3) panel data (date,country,term) for all countries
(From covariates_downloader)
4) Datasets covariates (risk-free US:  ^IRX i.e. 6 months, ^TNX i.e. 10 Y, daily vix, industrial bonds yield)
(From cds_prem_extractor)
1) Results_cds_prem (.json)


Files:
1) dataset_extraction : data preprocessing to get the csv datasets
2) covariates_downloader: download and compute covariates from Yahoo Finance free request API
3) descriptive_analysis_dev : descriptive and PC1 computation for DEVELOPED COUNTRIES (US, JAPAN, GB) CDS SPREAD
4) descriptive_analysis : descriptive and PC1 computation for EM COUNTRIES (MEXICO, TURKEY, KOREA) CDS SPREAD
5) replica_paper: replica fedele del paper (a parte il sample)
    
