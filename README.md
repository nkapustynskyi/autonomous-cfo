# Autonomous CFO

A cash-flow forecasting workspace for small businesses, built by **Team Beetroots** for the Red Hat challenge at Commerzbank Collabothon 2026.

Pizzeria Amalfi closes the year with **€33,266.35** in the bank. Six weeks later, a **€65,000 supplier invoice** falls due. Autonomous CFO combines bank bookings, outstanding invoices and expected payments to show the first day cash goes below zero, the size of the funding gap and the effect of getting paid late.

![Dashboard showing the pizzeria’s year-end balance, the first February deficit and the daily cash forecast](docs/screenshots/dashboard.png)

[Run locally](#local-setup) · [Reproduce the example](#reproduce-the-pizzeria-forecast) · [Explore the screens](#inside-the-workspace) · [Deploy on OpenShift](docs/deployment.md)

## Bonus challenges 
- Run the model using vLLM on Red Hat OpenShift AI.
- Use Jupyter Notebooks on Red Hat OpenShift AI.

## Local setup

Install Git and Docker with the Compose v2 plugin. On Windows or macOS, start Docker Desktop and wait for its engine to be ready. Docker builds the React frontend and Python API, starts PostgreSQL and provides a local inbox for account verification. The first build needs internet access to download images and packages.

From a terminal, run:

```sh
git clone https://github.com/nazarkapusta228/autonomous-cfo.git
cd autonomous-cfo
docker compose up --build -d
```

If you already have the repository, run only the last command from the folder containing `compose.yaml`.

1. Open **[Autonomous CFO](http://localhost:8080)** and select **Create account**. For a local walkthrough you can use an address such as `owner@example.test`.
2. Open the **[local mail inbox](http://localhost:8025)** in a second tab. Copy the six-digit verification code from the newest message and enter it in the app. Local Compose captures outgoing mail in this inbox.
3. After verification, the app opens your own empty workspace. Follow the sample import below to populate it.

Use `docker compose down` to stop the stack. PostgreSQL keeps accounts and workspace data in a named volume. To reopen the same workspace, run `docker compose up -d` and sign in.

## Reproduce the pizzeria forecast

The repository includes one year of bank activity and the forward-looking records for the same business. In **Data**, select each file in its matching panel, review the preview and click **Import dataset**.

| Panel | File from the cloned repository | What it contributes |
| --- | --- | --- |
| Bank statement | [pizzeria-amalfi-2025.csv](data/sample/pizzeria-amalfi-2025.csv) | 1,125 bookings used to reconstruct balances and estimate recurring activity |
| Cash flow plan | [cash-flow-plan.csv](data/sample/cash-flow-plan.csv) | Expected receipts and scheduled expenses |
| Invoices | [invoices.csv](data/sample/invoices.csv) | Supplier amounts, due dates and references for reconciliation |

In **Data**, set **Opening balance before first booking** to `2500.00` and click **Save**. In **Liquidity Agent**, set **Cut-off date** to `2025-12-31`, **Safety reserve** to `0` and **Forecast days** to `90`. Click **Run forecast**, then return to **Dashboard**.

| Checkpoint | Expected result in EUR |
| --- | ---: |
| Balance on 31 December 2025 | €33,266.35 |
| First forecast day below zero | 14 February 2026 |
| Lowest forecast balance, on 18 February | −€6,268.27 |
| Funding needed to stay at or above the reserve | €6,268.27 |

These figures use all three sample files and the settings above. The opening balance is cash held **before the first booking**. Entering the December closing balance there would count the year's movements twice.

## Inside the workspace

New owners can take a guided tour, look up financial terms in the glossary and ask the assistant about their own payments in English, Polish or German. A shop owner deciding whether to pay a supplier today and still cover Friday's payroll can inspect both dates in the forecast. For background on demand for automated cash-flow forecasting, see the [Bluevine small-business banking survey](https://www.bluevine.com/blog/small-business-banking-gap-survey).

### Liquidity Agent

Change the cut-off date, forecast horizon or safety reserve to see when cash runs short. Under **Operating cash scenario**, try delaying catering receipts by seven days and compare the result with the baseline. With a model endpoint connected, run the agent to explain a funding decision. For a proposed credit facility, compare the interest cost, peak borrowing and repayment timing.

![Liquidity Agent showing forecast inputs and the daily balance crossing the reserve in February](docs/screenshots/liquidity.png)

### Transactions

Trace the forecast back to the bank statement. Filter by period, category or payment reference, inspect a booking and correct its category. The example below shows December activity for the sample account.

![December transactions with category filters, value dates and booked amounts](docs/screenshots/transactions.png)

## How it works

The **React** dashboard calls a **FastAPI** backend. **PostgreSQL** stores account-owned workspaces, imported records and decision history. Python reconciles invoices with bookings and planned payments, tests forecasting methods against earlier daily balances and calculates the projected cash position. The **Finance assistant** uses workspace figures to answer questions in plain language. Credit comparisons are simulations.

The local dashboard, imports, historical views and numerical forecast run without a model. For AI chat and agent explanations, configure an OpenAI-compatible inference endpoint reachable from the app container. Set `CFO_COMPOSE_LLM_BASE_URL` (including `/v1`), `LLM_MODEL` and, if required, `LLM_API_KEY` in a local `.env` file, then run `docker compose up -d app`. Inside the container, `localhost` refers to the app container itself. The hackathon deployment used Qwen2.5-7B-Instruct served by vLLM on Red Hat OpenShift AI.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Docker reports it cannot connect to the daemon | Start Docker Desktop or the Docker Engine, then rerun the Compose command. |
| The browser cannot open the app | Run `docker compose ps` and `docker compose logs --tail=80 app db`. The app serves the built UI on port 8080. [Database readiness](http://localhost:8080/api/ready) should return `{"db":"ready"}`. |
| A port is already in use | The local stack binds 8080 (app), 8025 (inbox), 1025 (SMTP) and 5432 (database). Stop the conflicting local service or change the host port in `compose.yaml`. |
| The sign-up code hasn't appeared | Open [Mailpit](http://localhost:8025), check the recipient and use the newest code. Codes expire after 20 minutes. Inspect `docker compose logs cfo-mail-preview app` if delivery fails. |
| A new account has an empty dashboard | Import the three files above and set the cut-off to the end of the sample statement. |
| Charts work but the assistant is unavailable | Check the model URL, model name and connectivity from the app container. The default local stack starts without a model server. |

## Development and deployment

### Hackathon results

The team used vLLM to serve Qwen on Red Hat OpenShift AI and Jupyter Notebooks on the same platform to evaluate the forecast. The [June cash backtest](notebooks/june-cash-backtest.ipynb) compares projections with bank records: the business stayed below zero longer than its payment history suggested. The next evaluation will measure how much upcoming invoices improve accuracy and whether a first-time user can trace a shortfall without coaching.

For development on the host, use Python 3.12–3.14 and Node.js 22. Start the supporting services with `docker compose up -d db cfo-mail-preview`. Copy `.env.example` to `.env`, create and activate a Python virtual environment, then run the following from the repository root:

```sh
python -m pip install -e ".[dev]"
npm ci --prefix view
npm run build --prefix view
python -m uvicorn cfo.web:app --port 8080
```

For frontend hot reload, keep FastAPI running and start `npm run dev --prefix view` in a second terminal. Open [Vite on port 5173](http://localhost:5173). To run checks, use `python -m pytest -q` and `ruff check .`. Set `TEST_DATABASE_URL` to a PostgreSQL test database to include database integration tests.

- [Data formats, invoice matching and forecast assumptions](docs/data-notes.md)
- [Agent decisions and storage](docs/architecture.md)
- [CLI and API reference](docs/agent-backend.md)
- [OpenShift deployment, migration and email delivery](docs/deployment.md)
