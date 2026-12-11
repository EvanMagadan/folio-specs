# Feasibility Analysis

TITLE: Development of a Web-based Book Sharing, Swapping, and Donation Platform using Community-powered Exchanges for Book Enthusiasts throughout the Philippines
TEAM: Veltrix

## Items

```csv
# Assumptions: PHP; Y0=2026-12-12 upfront 12-month build budget at t0; launch Y1; Y1-10 cash flows at year-end; NPV=SUM(net[y]/1.10^y); no terminal value. Two assumed employed founders: Business Lead handles operations/moderation; Technical Lead builds Web/API and tests. No separate Android hire; responsive Web first. STAFF pay x12, plus 13th-month provision and employer contributions; no stacked pay for multiple duties. Default full salaries Y0-10; no honoraria. Zero revenue in all years.
# Conservative exploration: Default NPV PHP -12,626,919; Conventional NPV PHP -7,489,838; Accelerated NPV PHP -9,288,528; no payback. 5% variable-cost growth; two founders only.
# Balanced exploration: Default NPV PHP -14,677,919; Conventional NPV PHP -9,415,243; Accelerated NPV PHP -11,322,335; no payback. 8% growth; add Software Tester Y3.
# Growth-Oriented exploration: Default NPV PHP -17,129,877; Conventional NPV PHP -11,665,986; Accelerated NPV PHP -13,700,374; no payback. 14% growth; add Software Tester Y3 and Marketing Specialist Y2.
# Aggressive exploration: Default NPV PHP -25,890,852; Conventional NPV PHP -19,718,044; Accelerated NPV PHP -22,201,160; no payback. 20% growth; Growth-Oriented hires plus Operations Manager and Accounting Assistant Y2.
# Results: retained Conservative/Default NPV PHP -12,626,919; Y0 PHP 1,734,120; Y0-10 funding PHP 19,488,718. Best of 12 tolerance/benchmark cases: Conservative/Conventional; no case repays. What-ifs at Conservative/Default: users 25% below baseline (variable costs x0.75) NPV PHP -12,600,868; prices -20% unchanged at zero revenue; launch Y2 (shift advertising and cloud costs one year) PHP -12,589,843; one Technical Lead covering both duties PHP -6,001,141; add Software Tester Y1 PHP -15,467,162. Reduced-pay benchmarks use latest stated percentage until next milestone, founders/hires separately; benefits recomputed. These are sensitivity cases, not approved staffing.
# Assumptions: 100 active pilot users Y1, +5%/year; no subscriptions/ads/commissions/data sales/grants/funding counted as operating inflows. Sponsors/founders must fund deficits; social benefits not monetized. Free pilot tiers Y0-1 with manual encrypted backups; paid DB/API/backups allowance Y2; fixed prices stay nominal, only No rows compound from their From Year. Existing devices/remote space shared, no rent or outsourced development. All device, legal, accounting, LGU, domain, banking and hosting amounts are planning allowances, not vendor/LGU quotations. Taxable sales/profit zero assumed; tax filing and local fees remain. SEC corporation assumed; DTI not duplicated. Check actual registration, tax treatment, capacity and local permits before spending. Main dependency: zero revenue and paid staffing, not adoption.
# Sources checked 2026-12-12 (published before cutoff where dated): assigned STAFF salaries from LT3-Procedure3-FeasibilityAnalysis.md; SSS employer 10% capped MSC 35000 + EC 30/month https://www.sss.gov.ph/wp-content/uploads/2024/12/2025-SSS-Contribution-Table-rev.pdf ; PhilHealth 5% total, employer half https://www.philhealth.gov.ph/advisories/2025/PA2025-0002.pdf ; Pag-IBIG employer 200/month https://pagibigfund.gov.ph/Membership_RegularSavings.html ; 13th-month basis https://bwc.dole.gov.ph/wp-content/uploads/2024/06/FAQS-ON-13TH-MONTH-PAY.pdf ; BIR fee repeal https://bir-cdn.bir.gov.ph/BIR/pdf/RMC%20No.%2014-2024%20Final.pdf ; registration context https://www.boi.gov.ph/wp-content/uploads/2024/03/2024-Cost-of-Doing-Business.pdf ; service-tier context https://supabase.com/pricing (undated; allowance is not a quoted PHP price). Hold contribution rules fixed for projection; employee deductions already included in gross salary.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue,Assumption: free nationwide book exchanges; no paying users or approved subscriptions,0,1,10,Yes,
Outflow,Labor and Wages,Labor and wages,Assumption: two employed founders; full STAFF monthly salaries x 12; one paid role per person,,0,10,Yes,Business Lead;Technical Lead
Outflow,Personnel Services,Honoraria,None: Default benchmark uses full salaries starting Year 0,0,0,0,Yes,
Outflow,Operating Expenses,Others,Assumption: 13th-month provision for both founders = 66000 + 54000; budgeted even if not legally mandatory,120000,0,10,Yes,
Outflow,Operating Expenses,Others,Employer SSS 3530 x 2 x 12; PhilHealth 2.5% x 120000 x 12; Pag-IBIG 200 x 2 x 12,125520,0,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",Assumption: SEC registration and filing allowance; corporation; DTI sole-proprietor registration not duplicated,5000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",Assumption: initial barangay and mayor permits; location unconfirmed; obtain LGU assessment,5000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",Assumption: annual LGU permit renewals; no annual SEC incorporation fee,5000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",BIR annual registration fee abolished; assumed taxable income and taxable sales zero; filing still required,0,0,10,Yes,
Outflow,Materials and Supplies,Office supplies,Assumption: initial books of accounts and registration stationery,1000,0,0,Yes,
Outflow,Professional Services,Legal,Assumption: incorporation and initial privacy/community policy review; no software development outsourced,10000,0,0,Yes,
Outflow,Professional Services,Legal,Assumption: annual privacy and compliance review allowance,6000,1,10,Yes,
Outflow,Professional Services,Others,Assumption: outsourced bookkeeping and tax filing assistance; PHP 1000 per month,12000,0,10,Yes,
Outflow,Intangible Assets,Others,Assumption: domain renewal PHP 1800 yearly; free TLS; no third-party website development,1800,0,10,Yes,
Outflow,Operating Expenses,Others,Assumption: free hosting and Supabase pilot within quotas; founders build all software,0,0,1,Yes,
Outflow,Operating Expenses,Others,Assumption: paid DB/API/backups from Year 2 at PHP 2000/month; allowance including FX/tax; verify capacity,24000,2,10,Yes,
Outflow,Operating Expenses,Others,Assumption: metered storage/egress allowance PHP 2400 in Year 2; 5% yearly from Year 2,2400,2,10,No,
Outflow,Operating Expenses,Advertising,Assumption: community recruitment PHP 1000/month in Year 1; 5% yearly thereafter,12000,1,10,No,
Outflow,Communication Expenses,Internet subscription,Assumption: incremental remote-work connectivity PHP 600/month; existing household internet shared,7200,0,10,Yes,
Outflow,Utility Expenses,Electricity,Assumption: incremental remote-work power PHP 500/month; no rented office or dedicated utilities,6000,0,10,Yes,
Outflow,Financial Expenses,Bank charges,Assumption: administrative bank transfers PHP 50/month; no GCash/Maya customer payments or gateway fees,600,0,10,Yes,
Outflow,Equipment and Machinery,ICT equipment,Assumption: existing two laptops/devices used at no acquisition cost in Year 0,0,0,0,Yes,
Outflow,Equipment and Machinery,ICT equipment,Assumption: replace two laptops at PHP 30000 each in Year 4; shared existing Android test device,60000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,Assumption: replace same two laptops four years later at unchanged unit budget,60000,8,8,Yes,
```
