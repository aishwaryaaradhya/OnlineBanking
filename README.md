# Online Banking Portal

Code from the Online Banking Portal, a group project built with an ASP.NET Core Web API (C#, Entity Framework Core, SQL Server) and an Angular front end. It covers accounts, transactions and fund transfers, debit card applications and allotment, and loan payments.

The code was written as working notes during the project, so most files are Markdown with the code in fenced blocks, often in more than one version as the feature grew. Indentation was reformatted for readability; the code itself is unchanged apart from the connection string (see below).

## Files

### Backend (C#)

| File | What it holds |
| --- | --- |
| [backend/Controllers/AccountsController.cs](backend/Controllers/AccountsController.cs) | Account and transaction API endpoints |
| [backend/entities-dbcontext-and-sql.md](backend/entities-dbcontext-and-sql.md) | SQL tables, entities, the DbContext and the debit card controller versions |
| [backend/debit-card-api-bl-dal.md](backend/debit-card-api-bl-dal.md) | First version of the debit card API, business layer and data access layer |
| [backend/debit-card-layers-and-angular-service.md](backend/debit-card-layers-and-angular-service.md) | Later debit card DAL and BL, updated entities and DbContext changes |
| [backend/transaction-history.md](backend/transaction-history.md) | Transaction and account entities and the fund transfer flow |

### Frontend (Angular)

| File | What it holds |
| --- | --- |
| [frontend/debit-card-service.md](frontend/debit-card-service.md) | The debit card service in three versions, with example usage |
| [frontend/debit-card-details.md](frontend/debit-card-details.md) | The debit card details screen in two versions |
| [frontend/debit-card-components.md](frontend/debit-card-components.md) | Apply, allot, view and list debit card components and routing |
| [frontend/allot-debit-card.md](frontend/allot-debit-card.md) | The allot debit card screen |
| [frontend/account-transactions.md](frontend/account-transactions.md) | Account service and transactions screen |
| [frontend/loan-payments.md](frontend/loan-payments.md) | Loan payments screen, service and model |

## Configuration

The database connection string is not stored in this repository. Before running the API, set it in an environment variable:

```bash
export ONLINEBANKING_CONNECTION_STRING="<your SQL Server connection string>"
```

On Windows PowerShell:

```powershell
$env:ONLINEBANKING_CONNECTION_STRING = "<your SQL Server connection string>"
```

The Angular services call the API at local development addresses (`localhost`). Change them to match where the API runs.

## Not included

The project presentations, demo videos, diagrams and screenshots are not in this repository.
