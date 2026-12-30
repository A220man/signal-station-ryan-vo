# Changelog

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint
## 1.11.1 — Compare node semantic change detection

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.1 — work-in-progress checkpoint

### Fixed
- Database connection handling for in-memory SQLite in tests - services no longer close shared in-memory connections
- Added `is_in_memory_db()` helper to `backend/app/core/database.py` for consistent connection lifecycle management
- Fixed `steal_work` in `fleet_service.py` to re-fetch and return updated work items with correct `assigned_worker_id`
- Fixed test fixture in `test_work_queue.py` to not close in-memory connections
- Fixed test capacity in `test_migrate_session_work` to match expected behavior

### Verified
- All 54 backend tests pass
- All 7 frontend tests pass

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Patch
- Enhanced `_compare_op_changes` in `backend/app/services/neural_patch_synthesizer/ast_diff.py` to detect semantic changes in Python `Compare` nodes (comparison operators: `>`, `>=`, `==`, `!=`, `<`, `<=`)
- Added operator type change detection (e.g., `Gt` to `GtE`, `Eq` to `NotEq`)
- Added comparator and operand change detection for comparison expressions
- Handles mismatched operator/comparator lengths between old and new code
