# Allot debit card (Angular + Web API)

Goal: change the status of a debit card application when the admin clicks Allot. Below are the model, module, component, service, controller and DAL as they were at that point, followed by the updated Angular component, service and module.

## debit-card-model.ts

```typescript
export interface DebitCardApplication {
  dcapplicationId: number;
  dateOfApplication?: Date;
  accountNo: number | null;
  customerId: number | null;
  status?: string;
  debitCardDetails?: DebitCardDetail[];
}

export interface DebitCardDetail {
  debitCardNo: number;
  dcapplicationId: number;
  accountNo: number;
  cvv: number;
  expiryDate?: number;
}
```

## app.module.ts (before)

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { ApplyDebitCardComponent } from './apply-debit-card/apply-debit-card.component';
import { AllotDebitCardComponent } from './allot-debit-card/allot-debit-card.component';
import { DebitCardDetailsComponent } from './debit-card-details/debit-card-details.component';
import { ListDebitCardsComponent } from './list-debit-cards/list-debit-cards.component';

@NgModule({
  declarations: [
    AppComponent,
    ApplyDebitCardComponent,
    AllotDebitCardComponent,
    DebitCardDetailsComponent,
    ListDebitCardsComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## allot-debit-card.component.ts (before)

```typescript
import { Component, OnInit } from '@angular/core';
import { DebitCardService } from '../debit-card.service';

@Component({
  selector: 'app-allot-debit-card',
  templateUrl: './allot-debit-card.component.html',
  styleUrl: './allot-debit-card.component.css'
})
export class AllotDebitCardComponent implements OnInit {
  debitCardDetails: any[] = [];
  accountNumber: number | undefined;

  constructor(private debitCradService: DebitCardService) { }

  ngOnInit(): void {
  }

  getDebitCardDetails(): void {
    this.debitCradService.getDebitCardDetails(this.accountNumber).subscribe(
      (data) => this.debitCardDetails = data,
      (error) => console.error(error)
    );
  }
}
```

## debit-card.service.ts (before)

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Observable } from 'rxjs';
import { DebitCardDetail } from './models/debit-card.models';
// import { Account } from './models/debit-card.models';

interface debitCardApplication {
  dcapplicationId: number;
  dataOfApplication: Date;
  accounNo: Number;
  customerId: number;
  status: string;
}

@Injectable({
  providedIn: 'root'
})
export class DebitCardService {
  private baseUrl = 'https://localhost:44346/api/DebitCard';

  constructor(private http: HttpClient) { }

  // getAccount(): Observable<Account[]> {
  //   return this.http.get<Account[]>(`${this.baseUrl}/accounts`);
  // }

  applyDebitCard(debitCardApplication: any): Observable<any> {
    return this.http.post(`${this.baseUrl}/ApplyDebitCard`, debitCardApplication);
  }

  //WORKING
  allotDebitCard(dcApplicationId: number, dcDetail: any): Observable<any> {
    return this.http.put(`${this.baseUrl}/AllotDebitCard/${dcApplicationId}`, dcDetail);
  }

  getDebitCardDetails(accountNo: number): Observable<any[]> {
    return this.http.get<any[]>(`${this.baseUrl}/GetDebitCardDetails/${accountNo}`);
  }

  listDebitCards(customerId: number): Observable<any> {
    return this.http.get(`${this.baseUrl}/ListDebitCards/${customerId}`);
  }
}
```

## DebitCardController.cs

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

        //Get: api/DebitCard/GetDebitCardDetails/{accountNumber}
        [HttpGet("GetDebitCardDetails/{accountNumber}")]
        public async Task<IActionResult> GetDebitCardDetails(long accountNumber)
        {
            DebitCardBL dcBL = new DebitCardBL();
            //chckng Account Number exists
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
        //Get : api/DebitCard/ApplyDebitCard
        [HttpPost("ApplyDebitCard")]
        public async Task<IActionResult> ApplyDebitCard([FromForm] DebitCardApplication debitCard)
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
        public async Task<IActionResult> AllotDebitCard(long dcApplicationId, [FromForm] DebitCardDetail dcDetail)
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
            //chckng Customer ID exists
            var customerExists = await dcBL.CustomerIdExists(customerId);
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

## DebitCardDAL.cs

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

        //chckng Account number exists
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
                //Check if a debit Card application already exists for this account number
                var existingApplication = await _context.DebitCardApplications.FirstOrDefaultAsync(a => a.AccountNo == debitCard.AccountNo);
                if (existingApplication != null)
                {
                    //if an application already exists, return a conflict response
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
                    return (false, "Debit Card Application not found."); //application not found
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
                return (true, "Debit card Alloted successfully"); //successfully added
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

        //chckng Customer ID exists
        public async Task<bool> CustomerIdExistsDALi(int customerId)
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

## Updated Angular files

### allot-debit-card.component.html

```html
<div>
  <h2>Allot Debit Card</h2>
  <form (ngSubmit)="allotDebitCard()">
    <div>
      <label for="dcApplicationId">Application ID:</label>
      <input type="number" id="dcApplicationId" [(ngModel)]="dcApplicationId" name="dcApplicationId" required />
    </div>
    <button type="submit">Allot</button>
  </form>
</div>
```

### allot-debit-card.component.ts

```typescript
import { Component } from '@angular/core';
import { DebitCardService } from '../debit-card.service';

@Component({
  selector: 'app-allot-debit-card',
  templateUrl: './allot-debit-card.component.html',
  styleUrls: ['./allot-debit-card.component.css']
})
export class AllotDebitCardComponent {
  dcApplicationId: number | undefined;

  constructor(private debitCardService: DebitCardService) { }

  allotDebitCard(): void {
    if (this.dcApplicationId) {
      const dcDetail = {
        debitCardNo: 0, // Assuming this will be generated server-side
        dcapplicationId: this.dcApplicationId,
        accountNo: 0, // Set appropriate account number or fetch from context
        cvv: 0, // Assuming this will be generated server-side
        expiryDate: new Date().setFullYear(new Date().getFullYear() + 3) // Example expiry date 3 years from now
      };

      this.debitCardService.allotDebitCard(this.dcApplicationId, dcDetail).subscribe(
        response => {
          console.log('Debit card allotted successfully', response);
        },
        error => {
          console.error('Error allotting debit card', error);
        }
      );
    }
  }
}
```

### debit-card.service.ts

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class DebitCardService {
  private baseUrl = 'https://localhost:44346/api/DebitCard';

  constructor(private http: HttpClient) { }

  allotDebitCard(dcApplicationId: number, dcDetail: any): Observable<any> {
    return this.http.put(`${this.baseUrl}/AllotDebitCard/${dcApplicationId}`, dcDetail);
  }
}
```

### app.module.ts

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { ApplyDebitCardComponent } from './apply-debit-card/apply-debit-card.component';
import { AllotDebitCardComponent } from './allot-debit-card/allot-debit-card.component';
import { DebitCardDetailsComponent } from './debit-card-details/debit-card-details.component';
import { ListDebitCardsComponent } from './list-debit-cards/list-debit-cards.component';

@NgModule({
  declarations: [
    AppComponent,
    ApplyDebitCardComponent,
    AllotDebitCardComponent,
    DebitCardDetailsComponent,
    ListDebitCardsComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
