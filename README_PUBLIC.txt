================================================================================
BIPRO PharmaOne — Official Stable Production Release
Version: 1.0.16 (v1.0.16-r2)
Platform: Windows 10 / Windows 11 (64-bit x64)
Architecture: Self-contained .NET 10 WinForms + Bundled PostgreSQL 17.11-5
================================================================================

ABOUT BIPRO PHARMAONE
---------------------
BIPRO PharmaOne is a single-PC, offline retail pharmacy management and
double-entry accounting ERP built for pharmacies in Nepal.

All pharmacy records (medicines, batches, sales, purchases, ledgers, and backups)
live locally on your PC inside PostgreSQL 17.11. Daily pharmacy operations work
completely offline; no separate .NET Runtime, SDK, or SQL Server is required for
regular pharmacy use.

CORE FEATURES
-------------
- Cash & Credit Sales (F2 / F3) with FEFO batch allocation
- Cash & Credit Purchases (F7) with batch, expiry, MRP, and supplier payables
- Sales & Purchase Returns (F10) with exact batch cost and stock reversal
- Universal Stock Explorer (F6), expiry alerts, physical stock counts, adjustments
- Double-Entry Accounting: Journals, General Ledger, Trial Balance, P&L, Balance Sheet
- Customer Receipts (F4), Supplier Payments, Expenses, Cash/Bank Transfers
- A4, 80 mm thermal, and 58 mm thermal CHALLAN printing with ORIGINAL/COPY tracking
- Automated daily & pre-upgrade PostgreSQL backups (.pgdump) and verified restore
- Optional one-click MediPro .trn / .bak opening-balance migration (Settings -> Import from MediPro)
- 30-day free trial followed by offline RSA-2048 device-bound activation

DOWNLOAD & INSTALLATION
-----------------------
1. Download the unified installer:
   BIPRO_PharmaOne_Setup.exe (445,950,833 bytes / 425.29 MiB)
   SHA-256: e6d4a4156ac3af7e34c862e8ecb63aac73d9af5c176ef77d6c507900ea786b67
   GitHub Release: https://github.com/bimal-lamichhane/BIPRO_PHARMAONE_RELEASES/releases/tag/v1.0.16-r2
   Official Page: https://www.bimalpharmacy.com.np/bipro-pharmaone

2. Right-click BIPRO_PharmaOne_Setup.exe -> Run as administrator.
   - Fresh PC: Silently installs & configures PostgreSQL 17.11-5 automatically.
   - Existing installation: Preserves your PostgreSQL database, users, license,
     and settings, and automatically recovers legacy bundled configuration metadata.

REGULATORY NOTE
---------------
Sales documents are labelled CHALLAN. BIPRO PharmaOne is not IRD-approved,
CBMS-certified, or DDA-approved.

SUPPORT & DOCUMENTATION
-----------------------
Website & Nepali User Manual: https://www.bimalpharmacy.com.np/bipro-pharmaone
Email: admin@bimalpharmacy.com.np | Landline: 056-593288
================================================================================
