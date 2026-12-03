# Prexvo Open Statutory Schedules & Benchmarks

Canonical Source: [Prexvo](https://prexvo.com/)
Live Benchmarks Hub: [Prexvo 2026 Benchmarks](https://prexvo.com/benchmarks/)

This repository publishes versioned, deterministic statutory thresholds, verified 2026 benchmarks, and a zero-dependency read-only MCP server used by Prexvo calculators.

## Included Datasets

- `datasets/statutory_schedules.json` (25 verified rows)
- `datasets/statutory_schedules.csv` (tabular export of the same schedule)
- `datasets/benchmarks.json` (26 verified benchmark rows)
- `datasets/benchmarks.csv` (tabular benchmark export)
- `mcp_server.py` (standalone pure-stdlib JSON-RPC 2.0 MCP server over stdio)
- `pyproject.toml` (PEP 621 package metadata with zero external dependencies)

## Local MCP Server Configuration (Claude Desktop / Cursor)

Add this snippet to `claude_desktop_config.json` or `.cursor/mcp.json` (set `cwd` to this bundle folder):

```json
{
  "mcpServers": {
    "prexvo-statutory": {
      "command": "python3",
      "args": [
        "mcp_server.py"
      ]
    }
  }
}
```

## Official Primary-Source Citations

- **91 FR 1797 (2026 HHS Poverty Guidelines, 48 Contiguous States and D.C.)** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **91 FR 1797 (2026 HHS Poverty Guidelines, Per Additional Person)** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **34 CFR 685.219 (Public Service Loan Forgiveness)** ([Primary Source](https://studentaid.gov/manage-loans/forgiveness-cancellation/public-service))
- **P.L. 119-21 Section 82001 (Repayment Assistance Plan)** ([Primary Source](https://studentaid.gov/idr/))
- **P.L. 119-21 Section 82001 (RAP Principal Match)** ([Primary Source](https://studentaid.gov/idr/))
- **P.L. 119-21 Section 82001 (RAP Unpaid Interest Subsidy)** ([Primary Source](https://studentaid.gov/idr/))
- **34 CFR 685.209(f) (88 FR 43820, 2024 SAVE Plan Rule - subject to federal litigation)** ([Primary Source](https://www.federalregister.gov/d/2023-13112))
- **34 CFR 685.209(f) (88 FR 43820, 2024 SAVE Plan Undergraduate Rate - subject to federal litigation)** ([Primary Source](https://www.federalregister.gov/d/2023-13112))
- **Higher Education Act Title IV (20 U.S.C. 1070 et seq.); 34 CFR Part 685; P.L. 119-21 Section 82001** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Title IV (20 U.S.C. 1070 et seq.); 34 CFR Part 685; One Big Beautiful Bill Act (P.L. 119-21 Section 82001)** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Section 455 (20 U.S.C. 1087e); 34 CFR 685.208** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Section 455 (20 U.S.C. 1087e); 34 CFR 685.209; 42 U.S.C. 9902(2); 91 FR 1797** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Section 455 (20 U.S.C. 1087e); 34 CFR 685.209(b); 42 U.S.C. 9902(2); 91 FR 1797** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **34 CFR 685.219 Public Service Loan Forgiveness Rules; 26 U.S.C. Section 108(f)(1)** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Title IV Higher Education Act (34 CFR Part 685)** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Section 455(a) (20 U.S.C. 1087e); 34 CFR 685.203** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Public Health Service Act Section 338B (42 U.S.C. 254l-1 NHSC LRP) & Title VII Section 723 (42 U.S.C. 292s HPSL)** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Section 455 (20 U.S.C. 1087e); 34 CFR 685.209; 26 U.S.C. Section 1; 91 FR 1797** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **34 CFR 685.220; 34 CFR Part 685 statutory consolidation provisions; P.L. 119-21 Section 82001** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Higher Education Act Section 455 (20 U.S.C. 1087e); 34 CFR Part 685; P.L. 119-21 Section 82001** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **26 U.S.C. Section 108(f)(5); 34 CFR 685.209** ([Primary Source](https://www.federalregister.gov/d/2026-00690))
- **Truth in Lending Act (TILA) Regulation Z (12 CFR Part 1026); Title IV Federal Benefit Forfeiture Rules** ([Primary Source](https://www.federalregister.gov/d/2026-00690))

## Statutory Notice

Refinancing federal student loans into a private loan permanently forfeits federal protections.

## Deterministic Verification

Run the included self-test script to verify row counts, benchmark datasets, MCP round-trips, and schema validity:

```bash
python3 verify_schedules.py
```
