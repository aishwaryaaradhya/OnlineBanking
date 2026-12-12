# Transaction history (backend)

Entities, data access layer, business layer and Web API endpoint that return all transactions for a customer's accounts. The Angular side is `frontend/account-transactions.md`.

## Transaction entity

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Online_Banking_Portal.Entities
{
    public class Transaction
    {
        public int TransactionId { get; set; }

        public long AccountNo { get; set; }

        public string TransactionType { get; set; } = null!;

        public decimal Amount { get; set; }

        public DateTime TransactionDate { get; set; }

        public virtual Account AccountNoNavigation { get; set; } = null!;
    }
}
```

## Account entity

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Transactions;

namespace Online_Banking_Portal.Entities
{
    public class Account
    {
        public long AccountNo { get; set; }

        public int? CustomerId { get; set; }

        public int? AccountTypeId { get; set; }

        public decimal Balance { get; set; }

        public DateOnly? DateOfOpening { get; set; }

        public virtual AccountType? AccountType { get; set; }

        public virtual Customer? Customer { get; set; }

        public virtual ICollection<DebitCardApplication> DebitCardApplications { get; set; } = new List<DebitCardApplication>();

        public virtual ICollection<DebitCardDetail> DebitCardDetails { get; set; } = new List<DebitCardDetail>();

        public virtual ICollection<Transaction> Transactions { get; set; } = new List<Transaction>();
    }
}
```

## TransferFunds data access layer (DAL)

```csharp
public IEnumerable<AccountTransactionsViewModel> GetAccountTransactionByCustomerIdDAL(int customerId)
{
    try
    {
        var transaction = (from accounts in _context.Accounts
                           //where i.CustomerId == customerId
                           join transactions in _context.Transactions
                           on accounts.AccountNo equals transactions.AccountNo
                           where accounts.CustomerId == customerId && accounts.AccountNo == accounts.AccountNo
                           select new AccountTransactionsViewModel
                           {
                               AccountNo = accounts.AccountNo,
                               TransactionId = transactions.TransactionId,
                               TransactionType = transactions.TransactionType,
                               Amount = transactions.Amount,
                               TransactionDate = transactions.TransactionDate,
                           }).ToList();
        return transaction.ToList();
    }
    catch (Exception ex)
    {
        throw new OnlineBankExceptions(ex.Message);
    }
}
```

## TransferFunds business layer (BL)

```csharp
public IEnumerable<AccountTransactionsViewModel> GetAccountTransactionByCustomerIdBL(int customerId)
{
    TransferFundsDAL tf = new TransferFundsDAL();
    return tf.GetAccountTransactionByCustomerIdDAL(customerId);
}
```

## TransferFunds Web API endpoint

```csharp
[HttpGet("TransactionHistory")]
public async Task<IEnumerable<AccountTransactionsViewModel>> GetAccountTransactionByCustomerId(int cutomerID)
{
    TransferFundsBL objBL = new TransferFundsBL();
    var transaction = objBL.GetAccountTransactionByCustomerIdBL(cutomerID);
    //if (!ModelState.IsValid)
    //{
    //    return BadRequest(ModelState);
    //}
    //HttpStatusCode objCode;
    return transaction.ToList();
}
```

## Next steps noted at the time

- Angular view: a text box for the customer ID. After it is entered, fetch that customer's account numbers and show them in a dropdown. When the user picks an account and clicks Show Transactions, list that account's transactions.
- Web API: one endpoint that returns all account numbers for a customer ID, and one that returns the transactions for a chosen account number. See `backend/Controllers/AccountsController.cs`.
