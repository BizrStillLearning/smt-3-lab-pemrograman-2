# Prediction & Proposal (Lab 1 - Module 5)

## 1.3 Proposed Original DAO Query
- C++: `std::vector<domain::Loan> findOverdue(int minDays);`
- Python: `def find_overdue(self, min_days: int) -> list[Loan]:`
- SQL: `SELECT loan_id, tag, member_id, days FROM loans WHERE days >= ? ORDER BY days DESC`
- Parameter: `minDays` / `min_days` (bound parameter `?`)

## 1.4 Bring-Your-Own-Input Tests (>=3)
1. `min_days = 7` dengan data days [3, 7, 14] -> diharapkan mengembalikan **2 baris** (14 dan 7).
2. `min_days = 30` dengan data days [3, 7, 14] -> diharapkan mengembalikan **0 baris** (empty).
3. `min_days = 1` dengan data days [1, 5] -> diharapkan mengembalikan **2 baris** (5 dan 1).

## 1.5 Predictions
- (a) Buggy `active_loan_count`: test `test_returned_loans_do_not_count_against_quota` akan **GAGAL**, karena fungsi menghitung seluruh baris `find_by_member()` termasuk yang sudah dikembalikan.
- (b) Rekayasa `memberId = "M-101' OR '1'='1"`: sebelum perbaikan mengembalikan **30 baris** (seluruh tabel); sesudah perbaikan dengan bound parameter mengembalikan **0 baris**.
- (c) `minirunner.py` vs `pytest`: keduanya akan **SEPAKAT** pada file test tanpa fixture (`test_runner_compat.py` -> 3 passed, 0 failed), dan akan **BERBEDA/GAGAL** pertama kali pada file test yang memakai `@pytest.fixture` (`test_dao.py`, `test_injection.py`, `test_service_rules.py`) karena `minirunner.py` tidak memiliki injeksi fixture.