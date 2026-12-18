# farmer.lk

**Market insights, crop forecasts, and agricultural guidance for Sri Lankan farmers**

[Live demo](https://green-path-three.vercel.app/)

farmer.lk helps farmers explore historical wholesale prices, compare estimated crop revenue, plan cultivation, and ask agricultural questions in one place. It is designed to support decisions before planting and throughout a growing season.

This repository is a project showcase. The application source code is private.

## Key features

- Explore recent Dambulla wholesale prices, seasonal patterns, and comparisons across five crops and multiple years.
- Enter a planting date and land area to compare estimated harvest prices, yields, and gross sales across crops.
- Save a forecast as a cultivation plan, manage its lifecycle, and track planned and actual dates.
- Ask the agricultural AI assistant questions and explore responses with source references and conversation history.
- Create a farmer account and submit identity documents for staff review.
- Use the staff workspace to review farmer verification and manage wholesale price ingestion.
- Switch between light and dark themes on a responsive web interface.

## How it works

1. **Explore:** Review recent prices, seasonal patterns, and crop comparisons.
2. **Forecast:** Enter a planting date and land area to compare five crops by estimated yield and gross sales.
3. **Plan:** Choose a crop from a saved forecast and create a cultivation plan.
4. **Ask:** Use the AI assistant for agricultural guidance and inspect its cited sources.

The forecasting service currently uses a historical seasonal median baseline with empirical calibration. Its estimates include limitations and uncertainty information. The assistant uses retrieval-augmented generation to find relevant agricultural guidance and produce grounded responses. A FastAPI backend manages access and application workflows before calling the private forecasting and assistant services.

## Technology

**Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts  
**Backend:** Python, FastAPI, Pydantic, async SQLAlchemy, Alembic  
**Forecasting and AI:** pandas, scikit-learn, Gemini, retrieval-augmented generation(RAG)  
**Data and storage:** PostgreSQL, pgvector, Supabase Storage  
**Testing and deployment:** pytest, Vitest, Docker, Vercel

## Screenshots

### Discover the platform

![Public landing page](screenshots/01-public-landing-hero.png)

### Explore market prices

![Recent wholesale price trend](screenshots/13-market-prices-recent-trend.png)

![Seasonal crop price comparison](screenshots/14-market-prices-seasonal-comparison.png)

### Compare forecasts and create a plan

![Five-crop forecast input](screenshots/19-forecast-create.png)

![Estimated crop revenue comparison](screenshots/21-forecast-revenue-comparison.png)

![Cultivation plan and lifecycle](screenshots/27-plans-list-and-lifecycle.png)

### Ask the AI assistant

![Agricultural assistant response](screenshots/34-ai-assistant-grounded-response.png)

### Staff workspace

![Wholesale price ingestion](screenshots/39-staff-price-scraper.png)

## Try it

Open the [live demo](https://green-path-three.vercel.app/). Farmer registration includes identity-document submission and staff review. To quickly explore the web application use these demo credentials. (Email: Indrani123@gmail.com , password: Indrani123@rt)

## Notes

Forecasts are estimates, not guarantees of future prices, yields, income, or profit. Gross sales estimates do not include farming costs. The current forecast uses a historical baseline and provisional cultivation profiles; prediction intervals do not guarantee future coverage.

The AI assistant can make mistakes. Verify important agricultural advice with qualified local experts and current official guidance before acting.
