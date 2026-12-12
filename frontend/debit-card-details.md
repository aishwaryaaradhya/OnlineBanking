# Debit card details component (Angular)

The screen where a user enters an account number and sees the debit cards for it. Two versions were written: one with a reactive form and one with a simple bound input, which also shows the Bootstrap-era app module. Both use the service in `debit-card-service.md`.

## Version 1: reactive form

### debit-card.component.ts

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { DebitCardService } from '../debit-card.service';

@Component({
  selector: 'app-debit-card',
  templateUrl: './debit-card.component.html',
  styleUrls: ['./debit-card.component.css']
})
export class DebitCardComponent implements OnInit {
  debitCardDetails: any[] = [];
  accountNumberForm: FormGroup;

  constructor(private fb: FormBuilder, private debitCardService: DebitCardService) {
    this.accountNumberForm = this.fb.group({
      accountNumber: ['', Validators.required]
    });
  }

  ngOnInit(): void { }

  // Method to fetch debit card details based on input account number
  getDebitCardDetails(): void {
    const accountNumber = this.accountNumberForm.get('accountNumber')?.value;
    if (accountNumber) {
      this.debitCardService.getDebitCardDetails(accountNumber).subscribe(
        (data: any[]) => {
          this.debitCardDetails = data;
        },
        (error) => {
          console.error('Error fetching debit card details:', error);
          // Handle error as needed, e.g., show error message to user
        }
      );
    }
  }
}
```

### debit-card.component.html

```html
<div class="container">
  <h2>Debit Card Details</h2>
  <form [formGroup]="accountNumberForm" (ngSubmit)="getDebitCardDetails()">
    <label for="accountNumber">Account Number:</label>
    <input type="number" id="accountNumber" formControlName="accountNumber" placeholder="Enter account number">
    <button type="submit" [disabled]="accountNumberForm.invalid">Fetch Details</button>
  </form>

  <div *ngIf="debitCardDetails.length > 0">
    <h3>Debit Card Details</h3>
    <ul>
      <li *ngFor="let card of debitCardDetails">
        <p>Debit Card Number: {{ card.debitCardNo }}</p>
        <p>CVV: {{ card.cvv }}</p>
        <p>Expiry Date: {{ card.expiryDate }}</p>
      </li>
    </ul>
  </div>

  <div *ngIf="debitCardDetails.length === 0 && accountNumberForm.valid">
    <p>No debit card details found for account number {{ accountNumberForm.get('accountNumber')?.value }}</p>
  </div>
</div>
```

## Version 2: bound input

### debit-card-details.component.html

```html
<div>
  <h2>Get Debit Card Details</h2>
  <input type="number" [(ngModel)]="accountNumber" placeholder="Enter Account Number" />
  <button (click)="getDebitCardDetails()">Get Details</button>

  <div *ngIf="debitCardDetails.length > 0">
    <h3>Debit Card Details</h3>
    <ul>
      <li *ngFor="let card of debitCardDetails">
        Debit Card No: {{ card.debitCardNo }} | CVV: {{ card.cvv }} | Expiry Date: {{ card.expiryDate | date }}
      </li>
    </ul>
  </div>
</div>
```

### debit-card-details.component.ts

```typescript
import { Component, OnInit } from '@angular/core';
import { DebitCardDetail } from '../../../models/debit-card';
import { DebitCardService } from '../../services/debit-card.service';

@Component({
  selector: 'app-debit-card-details',
  templateUrl: './debit-card-details.component.html',
  styleUrls: ['./debit-card-details.component.css']
})
export class DebitCardDetailsComponent implements OnInit {
  accountNumber: number = 0;
  debitCardDetails: DebitCardDetail[] = [];

  constructor(private debitCardService: DebitCardService) { }

  ngOnInit(): void {
    this.getDebitCardDetails();
  }

  getDebitCardDetails() {
    this.debitCardService.getDebitCardDetails(this.accountNumber).subscribe(
      data => this.debitCardDetails = data,
      error => console.error(error)
    );
  }
}
```

### app.module.ts

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { HttpClientModule } from '@angular/common/http';
import { FormsModule } from '@angular/forms';
import { DebitCardDetailsComponent } from './components/debit-card-details/debit-card-details.component';
import { ApplyDebitCardComponent } from './components/apply-debit-card/apply-debit-card.component';
import { AllotDebitCardComponent } from './components/allot-debit-card/allot-debit-card.component';
import { ListDebitCardComponent } from './components/list-debit-card/list-debit-card.component';

@NgModule({
  declarations: [
    AppComponent,
    DebitCardDetailsComponent,
    ApplyDebitCardComponent,
    AllotDebitCardComponent,
    ListDebitCardComponent,
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,
    FormsModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
