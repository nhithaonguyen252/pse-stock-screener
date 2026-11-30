# Stock Screener by Investment Style – Philippine Stock Exchange (PSE)

Group project (team of 10)

Live demo: https://pse-stock-screener.vercel.app/

## Overview
An interactive stock screener covering 267 PSE-listed stocks. Users filter stocks by 6 investment styles:
Value, Growth, Dividend, Quality, Defensive and GARP, and can adjust thresholds
(P/E, P/B, ROE, current ratio, EPS growth...) to match their risk appetite.

## Data
- Source: Refinitiv Eikon, annual data 2015–2024
- 2020–2024 figures cross-checked against published financial statements (Investing.com)
- Cleaning in R: linear interpolation (na.approx), LOCF (na.locf),
  winsorization at the 1st/99th percentiles

## Files
- `report.pdf` – project report (Vietnamese)

## Tools
R, Refinitiv Eikon, web dashboard (Vercel)
