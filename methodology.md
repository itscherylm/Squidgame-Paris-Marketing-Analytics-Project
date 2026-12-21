# Methodology and KPI interpretation

## Scope
This case study covers publicly reported metrics for the Netflix *Squid Game 2* Red Light, Green Light activation on the Champs-Élysées in Paris. It is a descriptive analysis of published campaign evidence, not an independently audited measurement study.

## Approach
1. Collect campaign figures from publisher and campaign-owner pages.
2. Record each metric with its publisher, category, unit, definition and source URL.
3. Preserve differing publisher figures rather than silently reconciling them.
4. Calculate only transparent derived metrics supported by the evidence.
5. Present limitations alongside the dashboard to avoid overstating performance.

## KPI calculations

### Participant selection rate
Netflix reported 909 selected participants and more than 50,000 applicants. Using 50,000 as a lower-bound denominator gives:

`909 / 50,000 × 100 = 1.818%`

Because the actual applicant denominator is greater than 50,000, the actual selection rate is **less than 1.82%**.

## Data-quality decisions
- **Attendance:** 10,000, 20,000 and 24,000 are retained as separate publisher estimates. They are not averaged because the sources may use different counting methods or definitions.
- **Video views:** 4.0M, 4.3M and 5.0M are kept separate because the reported scopes and wording differ.
- **Impressions:** 128M campaign-wide, 23.5M media and 32M influencer impressions are not added together because their scopes may overlap.
- **Participants:** Netflix's 909 selected participants and Ubi Bene's 912 players are distinct reported figures and should not be treated as identical measures.
- **Applicants:** The reported value is `>50,000`; the CSV stores 50,000 only as the threshold, with the lower-bound meaning documented.

## Metrics not calculated
No verified campaign spend, attributable subscription conversions, revenue attribution or customer acquisition cost was available in the source set. Therefore ROI, ROAS, CPA and subscription conversion rate are not calculated. No daily time series is available, so trends and forecasts are not fabricated.
