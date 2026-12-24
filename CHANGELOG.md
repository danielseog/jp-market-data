# Changelog

- 2026-10-17: macro scorecard series defined (`data/macro/SERIES.md`), empty `housing_scorecard.csv` created.
- 2026-10-25: added 193 rows for 2026-09 (first run; backfilled 2025-09 to 2026-08 where sources still show them)
- 2026-10-31: J-REIT pipeline v1 (`data/jreit/`): reits.csv (4), operations.csv (99 rows, fiscal periods only), acquisitions.csv (50), dispositions.csv (34) for ADR 3269, Comforia 3282, MFAF 3226 (ex-Nippon Accommodations Fund), Daiwa Securities Living 8986; no monthly series yet, see `data/jreit/README.md` gaps
- 2026-11-25: added 40 rows for 2026-10 (incl. backfill: tse_reit_index 2025-11 to 2026-08, jreit_comforia_px 2025-11 to 2026-09, reins_23k_resale_contract_n 2026-08; flat35_min_rate 2026-11)
- 2026-12-25: added 27 rows for 2026-11 (incl. backfill: athome_23k_ask 2026-06/07/09/10, jreit_adr_px 2026-09; first jrei_jonan_1r_cap and jrei_jonan_family_cap rows (2026-10 survey); flat35_min_rate 2026-12; boj_policy_rate 2026-11 and 2026-12)
