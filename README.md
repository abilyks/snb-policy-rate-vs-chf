# SNB policy rate vs. CHF exchange rates
*Leitzins und Wechselkurs*

## Question
Is there a relationship between the interest rate spread (*Zinsdifferenz*)
of the Swiss National Bank (SNB) versus the ECB and the Fed, and the CHF
exchange rate against the EUR and the USD (2000-2026)?

## Data
Source: Swiss National Bank, data portal (https://data.snb.ch).
- **Official interest rates**: policy rates of the SNB, ECB, Fed, Bank of England
  and Bank of Japan, end-of-month values, from 2000-01.
- **Foreign exchange rates, monthly**: CHF per 1 EUR and per 1 USD,
  monthly averages.

Period used in the analysis: 2000-01 to 2026-10 (322 months).
This is a non-commercial portfolio project.

## Method
1. **Load** the raw CSV files with pandas (*Daten laden*).
2. **Clean** the data (*Daten bereinigen*): rename SNB codes, convert text to
   dates, reshape from long to wide format, merge both tables by month.
3. **Build one SNB rate**: the SNB policy rate exists only since June 2019.
   Before that, the midpoint of the 3-month Libor target range is used.
4. **Analyse** (*Analyse*): rate spread = SNB rate minus ECB / Fed rate;
   correlations of levels, of monthly changes and of lagged changes (0-12 months),
   also split into 2000-2014 and 2015-2026.

## Key findings
- The franc became much stronger: EUR/CHF fell from about 1.6 to about 0.93,
  USD/CHF from about 1.6 to about 0.83.
- Monthly changes of the spread and of the exchange rates are **not correlated**
  (all values between -0.10 and 0.15), also with lags of up to 12 months.
- Correlations of **levels** change sign between periods: negative before 2015
  (EUR -0.59, USD -0.47), positive after 2015 (EUR 0.84, USD 0.55). The positive
  values after 2015 mostly reflect two separate regimes and two trending series,
  not a smooth relationship.
- Conclusion: in this data there is no stable relationship between the rate
  spread and the CHF exchange rate.

## Limitations (*Einschränkungen*)
- Interest rates are end-of-month values, exchange rates are monthly averages.
- Before June 2019 the SNB rate is an approximation (midpoint of the Libor range).
- The split at January 2015 was chosen because of a known event (the end of the
  SNB minimum exchange rate). I tested several variants, so some results may be
  due to chance.
- Correlation is not causation. Other factors (SNB currency interventions,
  financial crises, safe-haven demand for the franc) are not in this data.
- Only simple linear correlations were used; no statistical tests or models.
- Rates of foreign central banks and the underlying exchange rates are third-party
  data republished by the SNB.

## Files
- `snb_policy_rate_vs_chf.ipynb`: the full analysis (open it directly on GitHub)
- `snb_interest_rates.csv`, `snb_exchange_rates.csv`: raw data from data.snb.ch
- `clean_data.csv`: cleaned monthly table used for the analysis

## Tools
Python, pandas, matplotlib, Google Colab.
