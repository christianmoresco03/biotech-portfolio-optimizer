# BioPortfolio

### Smarter capital allocation for pharmaceutical innovation

**[Explore the Live Demo →](https://christianmoresco03.github.io/biotech-portfolio-optimizer/)**

[![BioPortfolio Preview](bioportfolio-preview.png)](https://christianmoresco03.github.io/biotech-portfolio-optimizer/)

---

## About BioPortfolio

BioPortfolio is an interactive financial decision-support platform designed to help biotechnology and pharmaceutical companies evaluate drug development programs, prioritize R&D investments and allocate limited capital under uncertainty.

The project combines financial valuation, clinical development risk and portfolio optimization to support more informed strategic investment decisions.

## The Problem

Biotechnology and pharmaceutical companies face significant challenges when allocating capital across their development pipelines:

- Limited financial resources and competing investment opportunities.
- High uncertainty throughout clinical development.
- Long development timelines and substantial capital requirements.
- Difficulty comparing programs with different risk-return profiles.

BioPortfolio addresses these challenges by bringing financial analysis and strategic capital allocation into a single, intuitive platform.

## How It Works

### 01 — Drug Pipeline

- Explore a fictional pharmaceutical pipeline through the interactive demo.
- Import your own pipeline using Excel or CSV files.
- Add and edit drug development programs manually.
- Evaluate each program through risk-adjusted net present value (rNPV).

### 02 — Capital Allocation

- Define the available R&D budget.
- Select the investment horizon.
- Choose between Conservative, Balanced and Growth strategies.
- Identify the portfolio that maximizes risk-adjusted value within the selected constraints.
- Visualize capital allocation and future funding requirements.

### 03 — Recommendations

- Identify which development programs to fund, defer or reconsider.
- Understand the financial rationale behind each recommendation.
- Explore alternative budget scenarios.
- Assess the impact of different capital allocation decisions.

## Financial Methodology

### Risk-Adjusted Net Present Value (rNPV)

Each development program is evaluated by considering:

- Probability of reaching regulatory approval.
- Estimated commercial value at launch.
- Remaining development costs.
- Expected time to commercialization.
- Discount rate.

The model calculates the present value of probability-weighted commercial value and subtracts the present value of expected remaining development costs.

Development costs are assumed to be distributed evenly over the remaining years to launch and adjusted for the probability that development is still ongoing.

### Portfolio Optimization

BioPortfolio identifies the combination of eligible development programs that maximizes total risk-adjusted NPV within the available investment budget and selected funding horizon.

The model considers capital constraints, clinical development risk and strategic reserve requirements.

Programs are funded on an all-or-nothing basis within the selected funding horizon. Capital may remain unallocated when additional investments do not improve the portfolio.

### Investment Strategies

| Strategy | Minimum Approval Probability | Capital Reserve |
|---|---:|---:|
| Conservative | 25% | 10% |
| Balanced | 10% | 5% |
| Growth | No minimum | 0% |

These thresholds represent illustrative modelling assumptions rather than established industry standards.

## Project Origin

BioPortfolio originated as an entrepreneurial project developed by two Bocconi University students with a shared interest in finance, innovation and the pharmaceutical industry.

The initial objective was to explore how financial decision-support tools could help emerging biotechnology companies evaluate investment opportunities and allocate scarce resources more effectively.

Originally developed using Python and Streamlit, BioPortfolio subsequently evolved into a more comprehensive and interactive web-based platform, combining financial modelling with an intuitive user experience.

The project remains an independent entrepreneurial prototype.

## Technology

- React
- JavaScript
- HTML & CSS
- Client-side financial modelling
- Portfolio optimization
- Excel and CSV data processing
- GitHub Pages

The platform runs directly in the browser without requiring a backend or software installation.

### Repository Structure

- `index.html` — Current interactive web platform.
- `app/`, `src/`, `data/` — Original Python and Streamlit prototype.
- `requirements.txt` — Dependencies for the original prototype.

The original implementation has been preserved to document
the evolution of BioPortfolio.

## Co-founders

### Christian Moresco

MSc in Finance student at Bocconi University, with previous professional experience in M&A at Broletto Corporate Advisory and Audit at KPMG.

### Andrea Guglielmini

MSc in Economics and Social Sciences student at Bocconi University, with previous experience as an Economic Research Analyst at Unipol.

## Disclaimer

BioPortfolio is an independent financial decision-support prototype. Its methodology has not been clinically or commercially validated.

Results are intended to support, not replace, clinical, scientific and strategic judgment and do not constitute investment advice.

---

**BioPortfolio — Where financial strategy meets pharmaceutical innovation.**
