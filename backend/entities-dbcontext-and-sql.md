# Entities, DbContext, SQL and debit card controller versions

SQL tables, the debit card entities, the EF Core `DbContext`, and several versions of `DebitCardController` written while building the debit card feature. Also covers one runtime error and how the POST endpoints evolved.

The database connection string is not stored here. `OnConfiguring` reads it from the `ONLINEBANKING_CONNECTION_STRING` environment variable (see the README).

## SQL tables

```sql
CREATE TABLE Payee (
    PayeeId INT NOT NULL CHECK (PayeeId >= 100 AND PayeeId <= 999) PRIMARY KEY,
    UserId INT NOT NULL,
    PayeeAccountNo CHAR(12) NOT NULL CHECK (PayeeAccountNo LIKE '[0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9][0-9]'),
    PayeeIfsc CHAR(8) NOT NULL CHECK (PayeeIfsc LIKE '[A-Z][A-Z][A-Z][A-Z][0-9][0-9][0-9][0-9]'),
    FOREIGN KEY (UserId) REFERENCES Customer(Id)
);

CREATE TABLE Transaction (
    TransactionId INT IDENTITY(11,1) PRIMARY KEY,
    AccountNo CHAR(12) NOT NULL,
    TransactionType NVARCHAR(10) CHECK (TransactionType IN ('Withdrawal', 'Deposit')) NOT NULL,
    Amount DECIMAL(18, 2) NOT NULL,
    TransactionDate DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL,
    FOREIGN KEY (AccountNo) REFERENCES Account(AccountNo)
);
```

(The original notes listed the `Transaction` table twice with the same definition; it appears once here.)

## DebitCardDetail entity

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

        public virtual Account AccountNoNavigation { get; set; } = null!;

        public virtual DebitCardApplication Dcapplication { get; set; } = null!;

        public bool IsActive { get; set; } // Created new property: Aishwarya
    }
}
```

## DebitCardApplication entity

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

        public virtual Account AccountNoNavigation { get; set; } = null!;

        public virtual ICollection<DebitCardDetail> DebitCardDetails { get; set; } = new List<DebitCardDetail>();

        public bool IsActive { get; set; } // Created new property: Aishwarya
    }
}
```

## DebitCardController, version 1

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Online_Banking_Portal.DAL.Models;
using Online_Banking_Portal.Entities;

namespace Online_Banking_Portal.API.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class DebitCardController : Controller
    {
        private readonly OnlineBankingPortalContext _context;

        public DebitCardController(OnlineBankingPortalContext context)
        {
            _context = context;
        }

        // Add Debit Card
        [HttpPost("AddDebitCard")]
        public async Task<IActionResult> AddDebitCard([FromBody] DebitCardApplication debitCard)
        {
            if (ModelState.IsValid)
            {
                debitCard.DateOfApplication = DateTime.Now;
                debitCard.IsActive = true;
                _context.DebitCardApplication.Add(debitCard);
                await _context.SaveChangesAsync();
                return Ok(debitCard);
            }
            return BadRequest(ModelState);
        }

        // Activate Debit Card
        [HttpPut("ActivateDebitCard/{cardNumber}")]
        public async Task<IActionResult> ActivateDebitCard(long cardNumber)
        {
            var debitCard = await _context.DebitCardApplication.FindAsync(cardNumber);
            if (debitCard == null)
            {
                return NotFound("Debit card not found.");
            }

            debitCard.IsActive = true;
            _context.Entry(debitCard).State = EntityState.Modified;
            await _context.SaveChangesAsync();

            return Ok("Debit card activated successfully.");
        }

        // Deactivate Debit Card
        [HttpPut("DeactivateDebitCard/{cardNumber}")]
        public async Task<IActionResult> DeactivateDebitCard(long cardNumber)
        {
            var debitCard = await _context.DebitCardApplication.FindAsync(cardNumber);
            if (debitCard == null)
            {
                return NotFound("Debit card not found.");
            }

            debitCard.IsActive = false;
            _context.Entry(debitCard).State = EntityState.Modified;
            await _context.SaveChangesAsync();

            return Ok("Debit card deactivated successfully.");
        }

        // List Debit Cards for a Customer
        [HttpGet("ListDebitCards/{customerId}")]
        public async Task<IActionResult> ListDebitCards(int customerId)
        {
            var debitCards = await _context.DebitCardApplication
                .Where(dc => dc.CustomerId == customerId)
                .ToListAsync();

            if (debitCards == null || !debitCards.Any())
            {
                return NotFound("No debit cards found for this customer.");
            }

            return Ok(debitCards);
        }
    }
}
```

## DebitCardController, version 2 (adds GetDebitCardDetails)

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Online_Banking_Portal.DAL.Models;
using Online_Banking_Portal.Entities;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Online_Banking_Portal.API.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class DebitCardController : ControllerBase
    {
        private readonly OnlineBankingPortalContext _context;

        public DebitCardController(OnlineBankingPortalContext context)
        {
            _context = context;
        }

        // Get Debit Card Details by Account Number
        [HttpGet("GetDebitCardDetails/{accountNumber}")]
        public async Task<IActionResult> GetDebitCardDetails(long accountNumber)
        {
            var debitCardDetails = await _context.DebitCardDetail
                .Where(d => d.AccountNo == accountNumber)
                .Include(d => d.Dcapplication)
                .ToListAsync();

            if (debitCardDetails == null || !debitCardDetails.Any())
            {
                return NotFound("No debit cards found for this account number. You can apply for a new debit card.");
            }

            return Ok(debitCardDetails);
        }

        // Add Debit Card
        [HttpPost("AddDebitCard")]
        public async Task<IActionResult> AddDebitCard([FromBody] DebitCardApplication debitCard)
        {
            if (ModelState.IsValid)
            {
                debitCard.DateOfApplication = DateTime.Now;
                debitCard.IsActive = true;
                _context.DebitCardApplication.Add(debitCard);
                await _context.SaveChangesAsync();
                return Ok(debitCard);
            }
            return BadRequest(ModelState);
        }

        // Activate Debit Card
        [HttpPut("ActivateDebitCard/{applicationId}")]
        public async Task<IActionResult> ActivateDebitCard(long applicationId)
        {
            var debitCard = await _context.DebitCardApplication.FindAsync(applicationId);
            if (debitCard == null)
            {
                return NotFound("Debit card not found.");
            }

            debitCard.IsActive = true;
            _context.Entry(debitCard).State = EntityState.Modified;
            await _context.SaveChangesAsync();

            return Ok("Debit card activated successfully.");
        }

        // Deactivate Debit Card
        [HttpPut("DeactivateDebitCard/{applicationId}")]
        public async Task<IActionResult> DeactivateDebitCard(long applicationId)
        {
            var debitCard = await _context.DebitCardApplication.FindAsync(applicationId);
            if (debitCard == null)
            {
                return NotFound("Debit card not found.");
            }

            debitCard.IsActive = false;
            _context.Entry(debitCard).State = EntityState.Modified;
            await _context.SaveChangesAsync();

            return Ok("Debit card deactivated successfully.");
        }

        // List Debit Cards for a Customer
        [HttpGet("ListDebitCards/{customerId}")]
        public async Task<IActionResult> ListDebitCards(int customerId)
        {
            var debitCardApplications = await _context.DebitCardApplication
                .Where(dc => dc.CustomerId == customerId)
                .Include(dc => dc.DebitCardDetails)
                .ToListAsync();

            if (debitCardApplications == null || !debitCardApplications.Any())
            {
                return NotFound("No debit cards found for this customer.");
            }

            return Ok(debitCardApplications);
        }
    }
}
```

## DbContext

```csharp
using System;
using System.Collections.Generic;
using Microsoft.EntityFrameworkCore;
using Online_Banking_Portal.Entities;

namespace Online_Banking_Portal.DAL.Models;

public partial class OnlineBankingPortalContext : DbContext
{
    public OnlineBankingPortalContext()
    {
    }

    public OnlineBankingPortalContext(DbContextOptions<OnlineBankingPortalContext> options)
        : base(options)
    {
    }

    public virtual DbSet<Account> Accounts { get; set; }

    public virtual DbSet<AccountType> AccountTypes { get; set; }

    public virtual DbSet<Customer> Customers { get; set; }

    public virtual DbSet<DebitCardApplication> DebitCardApplications { get; set; }

    public virtual DbSet<DebitCardDetail> DebitCardApplication { get; set; }

    public virtual DbSet<LoanApplication> LoanApplications { get; set; }

    public virtual DbSet<LoanPayment> LoanPayments { get; set; }

    public virtual DbSet<LoanType> LoanTypes { get; set; }

    public virtual DbSet<Payee> Payees { get; set; }

    public virtual DbSet<Transaction> Transactions { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // The connection string is not kept in source code.
        // Set the ONLINEBANKING_CONNECTION_STRING environment variable before running (see the README).
        if (!optionsBuilder.IsConfigured)
        {
            optionsBuilder.UseSqlServer(Environment.GetEnvironmentVariable("ONLINEBANKING_CONNECTION_STRING"));
        }
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Account>(entity =>
        {
            entity.HasKey(e => e.AccountNo).HasName("PK__Accounts__349D9DFDFAB00810");

            entity.Property(e => e.Balance).HasColumnType("decimal(15, 2)");
            entity.Property(e => e.DateOfOpening).HasDefaultValueSql("(getdate())");

            entity.HasOne(d => d.AccountType).WithMany(p => p.Accounts)
                .HasForeignKey(d => d.AccountTypeId)
                .HasConstraintName("FK__Accounts__Accoun__2B3F6F97");

            entity.HasOne(d => d.Customer).WithMany(p => p.Accounts)
                .HasForeignKey(d => d.CustomerId)
                .HasConstraintName("FK__Accounts__Custom__2A4B4B5E");
        });

        modelBuilder.Entity<AccountType>(entity =>
        {
            entity.HasKey(e => e.AccountTypeId).HasName("PK__AccountT__8F9585AFDAB30091");

            entity.ToTable("AccountType");

            entity.Property(e => e.AccountTypeId).ValueGeneratedNever();
            entity.Property(e => e.Type)
                .HasMaxLength(50)
                .IsUnicode(false);
        });

        modelBuilder.Entity<Customer>(entity =>
        {
            entity.HasKey(e => e.CustomerId).HasName("PK__Customer__A4AE64B8079F69AE");

            entity.ToTable("Customer");

            entity.HasIndex(e => e.EmailId, "UQ__Customer__7ED91ACEDE0A0D7C").IsUnique();

            entity.Property(e => e.CustomerId).HasColumnName("CustomerID");
            entity.Property(e => e.Address)
                .HasMaxLength(255)
                .IsUnicode(false);
            entity.Property(e => e.ContactNo)
                .HasMaxLength(15)
                .IsUnicode(false);
            entity.Property(e => e.Dob).HasColumnName("DOB");
            entity.Property(e => e.EmailId)
                .HasMaxLength(100)
                .IsUnicode(false);
            entity.Property(e => e.Gender)
                .HasMaxLength(1)
                .IsUnicode(false)
                .IsFixedLength();
            entity.Property(e => e.Name)
                .HasMaxLength(100)
                .IsUnicode(false);
        });

        modelBuilder.Entity<DebitCardApplication>(entity =>
        {
            entity.HasKey(e => e.DcapplicationId).HasName("PK__DebitCar__0F8506FDF68D3E42");

            entity.ToTable("DebitCardApplication");

            entity.Property(e => e.DcapplicationId).HasColumnName("DCApplicationId");
            entity.Property(e => e.CustomerId).HasColumnName("CustomerID");
            entity.Property(e => e.DateOfApplication).HasDefaultValueSql("(getdate())");
            entity.Property(e => e.Status)
                .HasMaxLength(20)
                .IsUnicode(false)
                .HasDefaultValue("Applied");

            entity.HasOne(d => d.AccountNoNavigation).WithMany(p => p.DebitCardApplications)
                .HasForeignKey(d => d.AccountNo)
                .OnDelete(DeleteBehavior.ClientSetNull)
                .HasConstraintName("FK__DebitCard__Accou__300424B4");
        });

        modelBuilder.Entity<DebitCardDetail>(entity =>
        {
            entity.HasKey(e => e.DebitCardNo).HasName("PK__DebitCar__E52516E4A5206EF3");

            entity.Property(e => e.Cvv).HasColumnName("CVV");
            entity.Property(e => e.DcapplicationId).HasColumnName("DCApplicationId");
            entity.Property(e => e.ExpiryDate).HasDefaultValueSql("(dateadd(year,(3),getdate()))");

            entity.HasOne(d => d.AccountNoNavigation).WithMany(p => p.DebitCardDetails)
                .HasForeignKey(d => d.AccountNo)
                .OnDelete(DeleteBehavior.ClientSetNull)
                .HasConstraintName("FK__DebitCard__Accou__33D4B598");

            entity.HasOne(d => d.Dcapplication).WithMany(p => p.DebitCardDetails)
                .HasForeignKey(d => d.DcapplicationId)
                .OnDelete(DeleteBehavior.ClientSetNull)
                .HasConstraintName("FK__DebitCard__DCApp__34C8D9D1");
        });

        modelBuilder.Entity<LoanApplication>(entity =>
        {
            entity.HasKey(e => e.LoanApplicationId).HasName("PK__LoanAppl__F60027BDB1D6171C");

            entity.ToTable("LoanApplication");

            entity.Property(e => e.DateOfApplication).HasDefaultValueSql("(getdate())");
            entity.Property(e => e.LoanStatus)
                .HasMaxLength(50)
                .IsUnicode(false)
                .HasDefaultValue("In Process");

            entity.HasOne(d => d.Customer).WithMany(p => p.LoanApplications)
                .HasForeignKey(d => d.CustomerId)
                .HasConstraintName("FK__LoanAppli__Custo__619B8048");

            entity.HasOne(d => d.LoanType).WithMany(p => p.LoanApplications)
                .HasForeignKey(d => d.LoanTypeId)
                .HasConstraintName("FK__LoanAppli__LoanT__60A75C0F");
        });

        modelBuilder.Entity<LoanPayment>(entity =>
        {
            entity.HasKey(e => e.PaymentId).HasName("PK__LoanPaym__9B556A38C1C4EA26");

            entity.ToTable("LoanPayment");

            entity.Property(e => e.TransactionDate).HasDefaultValueSql("(getdate())");

            entity.HasOne(d => d.LoanApplication).WithMany(p => p.LoanPayments)
                .HasForeignKey(d => d.LoanApplicationId)
                .OnDelete(DeleteBehavior.ClientSetNull)
                .HasConstraintName("FK__LoanPayme__LoanA__6477ECF3");
        });

        modelBuilder.Entity<LoanType>(entity =>
        {
            entity.HasKey(e => e.LoanTypeId).HasName("PK__LoanType__19466BAF974E6E8F");

            entity.ToTable("LoanType");

            entity.Property(e => e.LoanTypeName)
                .HasMaxLength(50)
                .IsUnicode(false);
            entity.Property(e => e.Roi).HasColumnName("ROI");
        });

        modelBuilder.Entity<Payee>(entity =>
        {
            entity.HasKey(e => e.PayeeId).HasName("PK__Payee__0BC3E4D97EF84105");

            entity.ToTable("Payee");

            entity.Property(e => e.PayeeAccountNo)
                .HasMaxLength(12)
                .IsUnicode(false)
                .IsFixedLength();
            entity.Property(e => e.PayeeIfsccode)
                .HasMaxLength(8)
                .IsUnicode(false)
                .IsFixedLength()
                .HasColumnName("PayeeIFSCCode");
            entity.Property(e => e.PayeeName)
                .HasMaxLength(100)
                .IsUnicode(false);

            entity.HasOne(d => d.Customer).WithMany(p => p.Payees)
                .HasForeignKey(d => d.CustomerId)
                .OnDelete(DeleteBehavior.ClientSetNull)
                .HasConstraintName("FK__Payee__CustomerI__3E52440B");
        });

        modelBuilder.Entity<Transaction>(entity =>
        {
            entity.HasKey(e => e.TransactionId).HasName("PK__Transact__55433A6BBB0306DA");

            entity.Property(e => e.AccountNo).HasColumnName("AccountNO");
            entity.Property(e => e.Amount).HasColumnType("decimal(18, 2)");
            entity.Property(e => e.TransactionDate).HasDefaultValueSql("(getdate())");
            entity.Property(e => e.TransactionType).HasMaxLength(10);

            entity.HasOne(d => d.AccountNoNavigation).WithMany(p => p.Transactions)
                .HasForeignKey(d => d.AccountNo)
                .OnDelete(DeleteBehavior.ClientSetNull)
                .HasConstraintName("FK__Transacti__Accou__398D8EEE");
        });

        OnModelCreatingPartial(modelBuilder);
    }

    partial void OnModelCreatingPartial(ModelBuilder modelBuilder);
}
```

## Runtime error: JSON object cycle (stack trace shortened)

Calling `GetDebitCardDetails` from Swagger returned a 500 error:

```
System.Text.Json.JsonException: A possible object cycle was detected. This can either be due to a cycle or if the object depth is larger than the maximum allowed depth of 32. Consider using ReferenceHandler.Preserve on JsonSerializerOptions to support cycles.
Path: $.Dcapplication.DebitCardDetails.Dcapplication.DebitCardDetails.Dcapplication.DebitCardDetails ... .DebitCardNo.
   at System.Text.Json.ThrowHelper.ThrowJsonException_SerializerCycleDetected(Int32 maxDepth)
   at System.Text.Json.Serialization.JsonConverter`1.TryWrite(...)
   ... (repeated serializer frames removed)
   at Microsoft.AspNetCore.Mvc.Formatters.SystemTextJsonOutputFormatter.WriteResponseBodyAsync(OutputFormatterWriteContext context, Encoding selectedEncoding)
   ... (ASP.NET Core middleware frames removed)
```

Cause: `DebitCardDetail.Dcapplication` points back to `DebitCardApplication.DebitCardDetails`, so `.Include(d => d.Dcapplication)` produces a loop when serialized. Typical fixes are `ReferenceHandler.IgnoreCycles` in the JSON options, or returning a view model without the back reference.

## POST AddDebitCard (later version)

```csharp
// Add Debit Card
[HttpPost("AddDebitCard")]
public async Task<IActionResult> AddDebitCard([FromBody] DebitCardApplication debitCard)
{
    if (ModelState.IsValid)
    {
        debitCard.DateOfApplication = DateTime.Now;
        //debitCard.IsActive = true;
        _context.DebitCardApplications.Add(debitCard);
        await _context.SaveChangesAsync();
        return Ok(debitCard);
    }
    return BadRequest(ModelState);
}
```

Goal at the time: accept the customer ID, a timestamp and the account number from the user, and pass them to the admin, who changes the status of the debit card application.

## POST ApplyForDebitCard

```csharp
// POST: api/DebitCard/ApplyForDebitCard
[HttpPost("ApplyForDebitCard")]
public async Task<IActionResult> ApplyForDebitCard([FromBody] DebitCardApplication debitCardApplication)
{
    if (debitCardApplication == null)
    {
        return BadRequest("DebitCardApplication is null.");
    }

    try
    {
        debitCardApplication.Status = "Applied";
        debitCardApplication.DateOfApplication = DateTime.Now;

        _context.DebitCardApplications.Add(debitCardApplication);
        await _context.SaveChangesAsync();

        return Ok(debitCardApplication);
    }
    catch (Exception ex)
    {
        // Log the exception (use your preferred logging method)
        Console.WriteLine($"Error: {ex.Message}");
        return StatusCode(500, "Internal server error");
    }
}
```

## DebitCardController, version 3 (uses DebitCardBL, used by the Angular app)

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Online_Banking_Portal.BL;
using Online_Banking_Portal.DAL.Models;
using Online_Banking_Portal.Entities;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Online_Banking_Portal.API.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class DebitCardController : Controller
    {
        private readonly OnlineBankingPortalContext _context = new OnlineBankingPortalContext();

        public DebitCardController()
        {
        }

        // GET: api/DebitCard/GetDebitCardDetails/{accountNumber}
        [HttpGet("GetDebitCardDetails/{accountNumber}")]
        public async Task<IActionResult> GetDebitCardDetails(long accountNumber)
        {
            DebitCardBL dcBL = new DebitCardBL();
            // Checking the account number exists
            bool accountExists = await dcBL.AccountNumberExists(accountNumber);
            if (!accountExists)
            {
                return BadRequest("Account number is not valid");
            }

            var debitCardDetails = dcBL.GetDebitCardBL(accountNumber).ToList();
            if (debitCardDetails == null || !debitCardDetails.Any())
            {
                return NotFound("No debit cards found for this account number. You can apply for a new debit card.");
            }
            return Ok(debitCardDetails);
        }

        // Apply for Debit Card
        // POST: api/DebitCard/ApplyDebitCard
        [HttpPost("ApplyDebitCard")]
        public async Task<IActionResult> ApplyDebitCard([FromBody] DebitCardApplication debitCard)
        {
            if (ModelState.IsValid)
            {
                DebitCardBL dcBL = new DebitCardBL();
                var result = await dcBL.ApplyDebitCardBL(debitCard);
                if (result > 0)
                {
                    return Ok(debitCard);
                }
                else
                {
                    return Conflict($"A debit Card application already exists for account number {debitCard.AccountNo}");
                }
            }
            return BadRequest(ModelState);
        }

        // Allot Debit Cards
        [HttpPut("AllotDebitCard/{dcApplicationId}")]
        public async Task<IActionResult> AllotDebitCard(long dcApplicationId, [FromBody] DebitCardDetail dcDetail)
        {
            DebitCardBL dcBL = new DebitCardBL();
            if (dcApplicationId == 0 || dcDetail == null)
            {
                return BadRequest("Invalid application ID or debit Card Details.");
                //return NotFound("Debit card Application not found.");
            }

            var (added, message) = await dcBL.AllotDebitCardBL(dcApplicationId, dcDetail);
            if (!added)
            {
                return NotFound(message);
            }
            return Ok(message);
        }

        // List Debit Cards for a Customer
        [HttpGet("ListDebitCards/{customerId}")]
        public async Task<IActionResult> ListDebitCards(int customerId)
        {
            DebitCardBL dcBL = new DebitCardBL();
            // Checking the customer ID exists
            bool customerExists = await dcBL.CustomerIdExists(customerId);
            if (!customerExists)
            {
                return BadRequest("Customer ID is not valid");
            }

            var debitCardDetails = dcBL.GetDebitCardbyCustomerIdBL(customerId).ToList();
            if (debitCardDetails == null || !debitCardDetails.Any())
            {
                return NotFound("No debit cards found for this customer.");
            }
            return Ok(debitCardDetails);
        }
    }
}
```

Next step noted at the time: create an Angular service that connects to these Web API methods (see `frontend/debit-card-service.md`).
