# src

## Overview
Production DDL and PL/SQL source for the Automated Testing with utPLSQL demo (`2026-01-27-automated-testing-utplsql`), defining the `discounts` table (`schema_discounts.sql`) and deterministic order discount calculation (`pkg_orders.sql`).

## Interface
- `[schema_discounts.sql:discounts]` — Table `(discount_code VARCHAR2(50) PRIMARY KEY, discount_factor NUMBER NOT NULL)` seeded with `('WELCOME10', 0.10)`.
- `[pkg_orders.sql:pkg_orders]` — PL/SQL package specification and body (`create or replace package pkg_orders` / `package body pkg_orders`).
- `[pkg_orders.sql:calculate_total]` — Public function `calculate_total(p_amount in number, p_discount_code in varchar2 default null) return number`.

## Invariants
- `[schema_discounts.sql:discounts]` — Enforces `discount_factor > 0 and discount_factor < 1` via check constraint, rejecting `0` and `1` boundary values.
- `[pkg_orders.sql:calculate_total]` — Raises application error `-20001` (`'Order amount cannot be negative'`) whenever `p_amount < 0`.
- `[pkg_orders.sql:calculate_total]` — Looks up `discount_factor` from `discounts` using an exact, case-sensitive match (`where discount_code = p_discount_code`); `no_data_found` or `null` returns `p_amount` unchanged, while unexpected errors are re-raised.

## Side Effects
- `[schema_discounts.sql:discounts]` — Drops any prior `discounts` table (`purge`, ignoring `ORA-00942`), recreates `discounts`, seeds `'WELCOME10'`, and executes `commit`.
- `[pkg_orders.sql:pkg_orders]` — Compiling the DDL script creates or replaces `pkg_orders` in the connected schema; calling `calculate_total` at runtime performs a read-only `SELECT` against `discounts` with no DML, commits, or package-state mutation.

## Verification
- Run: `CD scripts/` then `@install.sql` and `@run_tests.sql` in SQLcl or SQL*Plus.
