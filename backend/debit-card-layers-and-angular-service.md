# Debit card layers, later version (DAL, BL, entities, DbContext)

The later version of the debit card backend that the Angular app calls: data access layer, business layer, updated entities and the DbContext changes. An earlier version is in `debit-card-api-bl-dal.md`. The Angular service that calls these endpoints is in `frontend/debit-card-service.md`.

The controller that goes with these layers is the same as "DebitCardController, version 3" in `entities-dbcontext-and-sql.md`, so it is not repeated here.

The database connection string is not stored here. `OnConfiguring` reads it from the `ONLINEBANKING_CONNECTION_STRING` environment variable (see the README).

## DebitCardDAL

```csharp
using Microsoft.EntityFrameworkCore;
using Online_Banking_Portal.DAL.Models;
using Online_Banking_Portal.Entities;
using System;
using System.Collections.Generic;
using System.Dynamic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Online_Banking_Portal.DAL
{
    public class DebitCardDAL
    {
        private readonly OnlineBankingPortalContext _context = new OnlineBankingPortalContext();

        public DebitCardDAL()
        {
        }

        public IEnumerable<DebitCardDetail> GetDebitCardDAL(long accountNumber)
        {
            try
            {
                List<DebitCardDetail> debitCardDetail = new List<DebitCardDetail>();
                debitCardDetail = _context.DebitCardDetails
                    .Where(d => d.AccountNo == accountNumber)
                    .Include(d => d.Dcapplication)
                    .ToList();
                return debitCardDetail;
            }
            catch (Exception ex)
            {
                throw new SystemException(ex.Message);
            }
        }

        // Checking the account number exists
        public async Task<bool> AccountNumberExistsDAL(long accountNumber)
        {
            try
            {
                return await _context.Accounts.AnyAsync(a => a.AccountNo == accountNumber);
            }
            catch (Exception ex)
            {
                throw new SystemException(ex.Message);
            }
        }

        public async Task<int> ApplyDebitCardDAL(DebitCardApplication debitCard)
        {
            //var added = 0;
            try
            {
                // Check if a debit card application already exists for this account number
                var existingApplication = await _context.DebitCardApplications.FirstOrDefaultAsync(a => a.AccountNo == debitCard.AccountNo);
                if (existingApplication != null)
                {
                    // If an application already exists, return a conflict response
                    return 0; // ($"A debit card application already exists for account number {debitCard.AccountNo}"));
                }

                debitCard.DateOfApplication = DateTime.Now;
                debitCard.Status = "Applied";
                /*debitCard.IsActive = true;*/
                _context.DebitCardApplications.Add(debitCard);
                await _context.SaveChangesAsync();
                return 1;
            }
            catch (Exception ex)
            {
                throw new SystemException(ex.Message);
            }
            //return added;
        }

        public async Task<(bool, string)> AllotDebitCardDAL(long dcApplicationId, DebitCardDetail dcDetail)
        {
            //bool added = false;
            try
            {
                var application = await _context.DebitCardApplications.FirstOrDefaultAsync(a => a.DcapplicationId == dcApplicationId);
                if (application == null)
                {
                    return (false, "Debit Card Application not found."); // application not found
                }
                if (application.Status == "Alloted")
                {
                    return (false, "Debit card is already Alloted");
                }

                dcDetail.DcapplicationId = dcApplicationId;
                //Random random = new Random();
                dcDetail.Cvv = new Random().Next(100, 999);
                //debitCard.IsActive = true;
                _context.DebitCardDetails.Add(dcDetail);

                application.Status = "Alloted";
                _context.DebitCardApplications.Update(application);

                await _context.SaveChangesAsync();
                return (true, "Debit card Alloted successfully"); // successfully added
            }
            catch (Exception ex)
            {
                throw new SystemException(ex.Message);
            }
            //return added;
        }

        public IEnumerable<DebitCardApplication> GetDebitCardbyCustomerIdDAL(long customerId)
        {
            try
            {
                var debitCardDetail = _context.DebitCardApplications
                    .Include(dc => dc.DebitCardDetails)
                    .Where(dc => dc.CustomerId == customerId)
                    .ToList();
                return debitCardDetail;
            }
            catch (Exception ex)
            {
                throw new SystemException(ex.Message);
            }
        }

        // Checking the customer ID exists
        public async Task<bool> CustomerIdExistsDAL(int customerId)
        {
            try
            {
                return await _context.Customers.AnyAsync(a => a.CustomerId == customerId);
            }
            catch (Exception ex)
            {
                throw new SystemException(ex.Message);
            }
        }
    }
}
```

## DebitCardBL

```csharp
using Online_Banking_Portal.DAL;
using Online_Banking_Portal.Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Online_Banking_Portal.BL
{
    public class DebitCardBL
    {
        public IEnumerable<DebitCardDetail> GetDebitCardBL(long accountNumber)
        {
            DebitCardDAL debitCardDetails = new DebitCardDAL();
            return debitCardDetails.GetDebitCardDAL(accountNumber);
        }

        // Checking if the account number exists
        public async Task<bool> AccountNumberExists(long accountNumber)
        {
            DebitCardDAL debitCardDAL = new DebitCardDAL();
            return await debitCardDAL.AccountNumberExistsDAL(accountNumber);
        }

        public Task<int> ApplyDebitCardBL(DebitCardApplication debitCard)
        {
            DebitCardDAL debitCardDetails = new DebitCardDAL();
            //var added = debitCardDetails.ApplyDebitCardDAL(debitCard);
            return debitCardDetails.ApplyDebitCardDAL(debitCard);
        }

        public async Task<(bool, string)> AllotDebitCardBL(long dcApplicationId, DebitCardDetail dcDetail)
        {
            DebitCardDAL debitCardDetails = new DebitCardDAL();
            //string message;
            //bool added = await debitCardDetails.AllotDebitCardDAL(dcApplicationId, dcDetail, out message);
            return await debitCardDetails.AllotDebitCardDAL(dcApplicationId, dcDetail);
            //return (added, message);
        }

        public IEnumerable<DebitCardApplication> GetDebitCardbyCustomerIdBL(long customerId)
        {
            DebitCardDAL debitCardDetails = new DebitCardDAL();
            return debitCardDetails.GetDebitCardbyCustomerIdDAL(customerId);
        }

        // To check the customer exists
        public async Task<bool> CustomerIdExists(int customerId)
        {
            DebitCardDAL debitCardDAL = new DebitCardDAL();
            return await debitCardDAL.CustomerIdExistsDAL(customerId);
        }
    }
}
```

## DebitCardApplication entity (later version)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Online_Banking_Portal.Entities
{
    public class DebitCardApplication
    {
        public long DcapplicationId { get; set; }

        public DateTime? DateOfApplication { get; set; }

        public long AccountNo { get; set; }

        public int CustomerId { get; set; }

        public string? Status { get; set; }

        public virtual Account? AccountNoNavigation { get; set; } = null!;

        public virtual ICollection<DebitCardDetail> DebitCardDetails { get; set; } = new List<DebitCardDetail>();
    }
}
```

## DebitCardDetail entity (later version)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Online_Banking_Portal.Entities
{
    public class DebitCardDetail
    {
        public long DebitCardNo { get; set; }

        public long DcapplicationId { get; set; }

        public long AccountNo { get; set; }

        public int Cvv { get; set; }

        public DateTime? ExpiryDate { get; set; }

        public virtual Account? AccountNoNavigation { get; set; } = null!;

        public virtual DebitCardApplication? Dcapplication { get; set; } = null!;
    }
}
```

## DbContext changes (later version)

The model configuration is the same as the DbContext in `entities-dbcontext-and-sql.md`, with these changes: the debit card details set is named `DebitCardDetails`, and a `LoanEMI` entity was added.

```csharp
public virtual DbSet<Account> Accounts { get; set; }

public virtual DbSet<AccountType> AccountTypes { get; set; }

public virtual DbSet<Customer> Customers { get; set; }

public virtual DbSet<DebitCardApplication> DebitCardApplications { get; set; }

public virtual DbSet<DebitCardDetail> DebitCardDetails { get; set; }

public virtual DbSet<LoanApplication> LoanApplications { get; set; }

public virtual DbSet<LoanPayment> LoanPayments { get; set; }

public virtual DbSet<LoanType> LoanTypes { get; set; }

public virtual DbSet<Payee> Payees { get; set; }

public virtual DbSet<Transaction> Transactions { get; set; }

public virtual DbSet<LoanEMI> LoanEMIs { get; set; }

protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    // The connection string is not kept in source code.
    // Set the ONLINEBANKING_CONNECTION_STRING environment variable before running (see the README).
    if (!optionsBuilder.IsConfigured)
    {
        optionsBuilder.UseSqlServer(Environment.GetEnvironmentVariable("ONLINEBANKING_CONNECTION_STRING"));
    }
}

// Added inside OnModelCreating:
modelBuilder.Entity<LoanEMI>(entity =>
{
    entity.HasKey(e => e.EMIId).HasName("PK__LoanEMI__140A88B0FE432B39");

    entity.ToTable("LoanEMI");

    entity.Property(e => e.LoanApplicationId).ValueGeneratedNever();
    entity.Property(e => e.EMI)
        .HasMaxLength(50)
        .IsUnicode(false);
});
```
