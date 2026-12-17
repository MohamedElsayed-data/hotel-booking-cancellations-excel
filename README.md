# Hotel Booking Cancellation Analysis (Excel)

An Excel analysis of 119,388 hotel bookings that identifies where
cancellations concentrate: by hotel type, market segment, lead time,
deposit type, and arrival year. Built with a Power Pivot data model, DAX measures,
PivotTables, and an interactive dashboard with slicers, it also
documents an important data-quality issue in the source data instead
of reporting it as a business finding.

![Dashboard](images/dashboard.png)

## Questions

1. How often are bookings cancelled overall, and does it differ by hotel type?
2. Which market segments cancel the most?
3. Does booking further in advance change the cancellation rate?
4. What does the deposit type actually tell us — and where is the data misleading?
5. How does average daily rate (ADR) compare between the two hotels?
6. Has the cancellation rate changed across arrival years?

## Tools and method

- Microsoft Excel with Power Pivot (data model + DAX measures), PivotTables,
  and slicers for hotel, market segment, deposit type, and year
- Measures: Total Bookings, Cancellation Rate, Average ADR
- Five KPI cards (total bookings, cancellations, cancellation rate, average
  ADR, and the cancellation rate excluding "Non Refund" records) and six
  charts: cancellation rate vs volume by hotel type, cancellation rate by
  deposit type, cancellation rate by lead time, share of bookings by market
  segment, cancellation rate by market segment, and cancellation rate by
  arrival year
- Lead time grouped into five bands (0–30, 31–90, 91–180, 181–365, 365+ days)
  using a calculated column with an explicit sort-order column
- Dashboard KPIs and charts are linked to the PivotTables by category name
  (INDEX/MATCH), so filtering with the slicers updates every visual correctly
  even as pivot rows move
- Every rate is shown next to its booking count, so small groups are not
  mistaken for strong signals. The 2-booking "Undefined" segment is excluded
  from the headline totals and is not interpreted as a segment finding

## Key findings

- **37.0% of all bookings were cancelled** (44,222 of 119,388), at an
  average ADR of 101.83.
- **City Hotel cancels far more than Resort Hotel:** 41.7% vs 27.8% —
  even though City Hotel has the higher average ADR
  (105.30 vs 94.95). Price alone does not protect against cancellation.
- **Group bookings are the riskiest segment:** 61.1% cancelled, about four
  times the Direct rate of 15.3%. Online TA (36.7%, and the largest segment
  by volume) and Offline TA/TO (34.3%) sit in between; Corporate (18.7%)
  and Complementary (13.1%) cancel least.
- **The earlier the booking, the likelier the cancellation:** the rate rises
  steadily with lead time, from 18.6% for bookings made within 30 days of
  arrival to 67.7% for bookings made more than a year ahead.
- **No clear year trend:** cancellation was 37.0% for 2015 arrivals, 35.9%
  for 2016, and 38.7% for 2017. The dataset only covers arrivals from July
  2015 to August 2017, so 2015 and 2017 are partial years and the year
  comparison should not be over-interpreted.
- **Deposit type needs care:** see the data-quality note below. The
  "Refundable" rate (22.2%) rests on only 162 bookings, so it is far less
  stable than the "No Deposit" rate (28.4% on 104,639 bookings).

## Data-quality note: "Non Refund" bookings

99.4% of "Non Refund" bookings (14,494 of 14,587) were cancelled. In the
source data this label is derived from payments recorded before
arrival/cancellation, and the dataset authors link many of these records to
invalid-card bookings made to support visa applications. I therefore treat
it as a data-quality issue, not evidence that non-refundable deposits cause
cancellations. Excluding this group, the overall cancellation rate falls
from 37.0% to 28.4%.

## Recommendations

- Prioritise confirmation and reminder flows for group bookings and for
  bookings made more than 180 days ahead, where cancellation risk is highest.
- Treat City Hotel and travel-agent channels as the main cancellation
  exposure when forecasting occupancy.
- Investigate invalid-card / speculative bookings at the point of booking
  rather than relying on the deposit label after the fact.

## Files

- `hotel-booking-cancellations.xlsx` — Power Pivot data model, `Analysis`
  sheet with the PivotTables, and the interactive `Dashboard` sheet.
- `images/dashboard.png` — dashboard screenshot (all bookings, filters cleared).

## Data

Hotel Booking Demand dataset (Antonio, de Almeida & Nunes, 2019,
*Data in Brief*): bookings for a city hotel and a resort hotel in Portugal,
arrivals from July 2015 to August 2017, including cancelled bookings.
No personally identifying information is included.
