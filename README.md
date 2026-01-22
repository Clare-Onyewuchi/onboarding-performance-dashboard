Onboarding Performance Dashboard
Overview
This Power BI dashboard analyzes service onboarding performance data across a 9-month period (April–December 2025). The analysis covers 3,994 onboarding attempts from 1,487 unique referrals submitted by 1,400+ referrers (social workers, teachers, and other professionals).
The dashboard was built to identify performance gaps in the onboarding process and provide actionable recommendations to improve family engagement and service delivery.

Key Metrics
MetricValueInsightSuccess Rate68.46%2,735 families successfully onboardedSLA1 Compliance59.05%Only 59% received contact within 1 working dayAverage First Contact1.98 daysDelays miss critical engagement windowSLA3 Compliance3.56%Minimal compliance with 3-day targetsTotal Referrals1,487Unique referral entries processed

Main Finding
The Problem: Families expect immediate contact after being referred. When outreach is delayed beyond 1 working day, they lose interest and trust in the service, directly contributing to the 32% failure rate.
Current State: Average first contact occurs at 1.98 days, nearly double the 1-working-day target.
Recommendation: Implement same-day contact protocols with automated alerts triggered upon referral arrival in the system.

Dashboard Components
1. KPI Cards (Top Row)

Total Referrals: 1,487
Success Rate: 68.46%
SLA1 Compliance: 59.05%
SLA3 Compliance: 3.56%

2. Success vs. Unsuccessful (Donut Chart)
Visual breakdown showing:

68.46% successful onboardings
31.54% unsuccessful attempts

3. SLA1 Compliance Over Time (Line Chart)
Trend analysis across April–December 2025, showing monthly compliance patterns and identifying seasonal dips.
4. SLA Compliance by Mentor (Column Charts)

SLA1 Compliance by individual mentors
SLA3 Compliance by individual mentors
Identifies top performers and areas needing support

5. Referrals Over Time (Line Chart)
Monthly referral volume trends, revealing seasonality peaks and troughs for resource planning.

Data Source
Data Period: April 1 – December 31, 2025
Fields Included:

Onboarding attempt ID
Referral date
First contact date
Success/failure status
Mentor assignment
Referrer information (profession, organization)
Contact method and timeline

Data Quality:

3,994 total onboarding records
1,487 unique referrals
No missing critical fields
Validated against SLA requirements


Technical Details
Power BI Features Used

DAX Measures: Calculated fields for SLA1/SLA3 compliance, success rates, average contact days
Relationships: Onboarding Attempts table linked to Date table for time-based analysis
Conditional Formatting: Visual indicators for compliance thresholds
Slicers: Filter by date range, mentor, referrer type (optional enhancement)

Key Calculations
SLA1 Compliance % = DIVIDE(
  CALCULATE(COUNTA([Onboarding ID]), [First Contact Days] <= 1),
  COUNTA([Onboarding ID]),
  0
) * 100

Success Rate % = DIVIDE(
  CALCULATE(COUNTA([Onboarding ID]), [Status] = "Successful"),
  COUNTA([Onboarding ID]),
  0
) * 100

Average First Contact Days = AVERAGE([First Contact Days])

Key Insights for Stakeholders
Why Same-Day Contact Matters

Recency Effect: Fresh referrals have higher engagement potential
Expectation Management: Families expect immediate follow-up when referred
Trust Building: Quick response demonstrates organizational responsiveness
Reduction in Abandonment: Prevents families from losing interest mid-process

Performance by Mentor
The dashboard reveals performance variance across mentors, suggesting:

Opportunity for best-practice sharing
Potential staffing or process bottlenecks
Training needs identification

Seasonal Trends
Referral volume peaks indicate when additional resources are needed and when SLA compliance may naturally decline due to volume.

Recommendations
Immediate Actions

Implement Automated Alerts: Set up notifications when referrals arrive to trigger same-day contact
Mentor Coaching: Share best practices from top-performing mentors
Process Audit: Identify bottlenecks preventing same-day contact

Medium-Term Goals

Achieve 90%+ SLA1 compliance within 3 months
Reduce average first contact to <1 working day
Improve overall success rate to 75%+

Long-Term Strategy

Establish KPI monitoring dashboard for ongoing oversight
Integrate feedback loops from families on contact experience
Develop predictive analytics to identify high-risk referrals early


Files in This Repository

README.md – This documentation
OnboardingDashboard.pbix – Power BI desktop file
Data_Dictionary.md – Field definitions and data structure
Dashboard_Screenshots/ – Visual previews of dashboard pages


How to Use

Download the .pbix file
Open in Power BI Desktop (Power BI 2024+)
Connect to your data source (update connection strings as needed)
Refresh data to pull latest onboarding records
Share via Power BI Service for team access


Contact & Questions
For questions about this dashboard or the analysis:

Review the Key Metrics and Findings sections above
Check the Data Dictionary for field definitions
Contact the dashboard owner for data updates or modifications


Version History
v1.0 – Initial dashboard release (January 2026)

Core KPI cards and compliance metrics
Time-based trend analysis
Mentor performance comparisons
Actionable recommendation included


License
This dashboard and accompanying documentation are for internal organizational use.

Last Updated: January 22, 2026
