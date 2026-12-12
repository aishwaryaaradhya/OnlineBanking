# Debit card service (Angular)

The Angular service that calls the debit card API, in the three versions written during the project, with an example of how a component uses it. The backend it calls is in `backend/debit-card-layers-and-angular-service.md`.

The API addresses are local development addresses (`localhost`). Change them to match where the API runs.

## Version 1: basic service

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class DebitCardService {
  private baseUrl = 'http://localhost:5000/api/DebitCard';

  constructor(private http: HttpClient) { }

  applyDebitCard(debitCardApplication: any): Observable<any> {
    return this.http.post(`${this.baseUrl}/ApplyDebitCard`, debitCardApplication);
  }

  allotDebitCard(dcApplicationId: number, dcDetail: any): Observable<any> {
    return this.http.put(`${this.baseUrl}/AllotDebitCard/${dcApplicationId}`, dcDetail);
  }

  getDebitCardDetails(accountNumber: number): Observable<any> {
    return this.http.get(`${this.baseUrl}/GetDebitCardDetails/${accountNumber}`);
  }

  listDebitCards(customerId: number): Observable<any> {
    return this.http.get(`${this.baseUrl}/ListDebitCards/${customerId}`);
  }
}
```

## Version 2: with error handling

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';

@Injectable({
  providedIn: 'root'
})
export class DebitCardService {
  private apiUrl = 'https://localhost:44346/api/DebitCard'; // Your API URL

  constructor(private http: HttpClient) { }

  getDebitCardDetails(accountNumber: number): Observable<any> {
    return this.http.get(`${this.apiUrl}/GetDebitCardDetails/${accountNumber}`)
      .pipe(
        catchError(this.handleError)
      );
  }

  applyDebitCard(debitCardApplication: any): Observable<any> {
    return this.http.post(`${this.apiUrl}/ApplyDebitCard`, debitCardApplication)
      .pipe(
        catchError(this.handleError)
      );
  }

  allotDebitCard(dcApplicationId: number, dcDetail: any): Observable<any> {
    return this.http.put(`${this.apiUrl}/AllotDebitCard/${dcApplicationId}`, dcDetail)
      .pipe(
        catchError(this.handleError)
      );
  }

  listDebitCards(customerId: number): Observable<any> {
    return this.http.get(`${this.apiUrl}/ListDebitCards/${customerId}`)
      .pipe(
        catchError(this.handleError)
      );
  }

  private handleError(error: any): Observable<never> {
    console.error('An error occurred:', error);
    return throwError('Something went wrong; please try again later.');
  }
}
```

### Example component usage

```typescript
import { Component, OnInit } from '@angular/core';
import { DebitCardService } from './debit-card.service';

@Component({
  selector: 'app-your-component',
  templateUrl: './your-component.component.html',
  styleUrls: ['./your-component.component.css']
})
export class YourComponent implements OnInit {

  constructor(private debitCardService: DebitCardService) { }

  ngOnInit(): void {
    // Example method calls
    this.getDebitCardDetails(123456789);
    // Add other method calls as needed
  }

  getDebitCardDetails(accountNumber: number) {
    this.debitCardService.getDebitCardDetails(accountNumber).subscribe(
      data => {
        console.log('Debit Card Details:', data);
      },
      error => {
        console.error('Error:', error);
      }
    );
  }

  applyDebitCard(debitCardApplication: any) {
    this.debitCardService.applyDebitCard(debitCardApplication).subscribe(
      data => {
        console.log('Application Successful:', data);
      },
      error => {
        console.error('Error:', error);
      }
    );
  }

  allotDebitCard(dcApplicationId: number, dcDetail: any) {
    this.debitCardService.allotDebitCard(dcApplicationId, dcDetail).subscribe(
      data => {
        console.log('Allotment Successful:', data);
      },
      error => {
        console.error('Error:', error);
      }
    );
  }

  listDebitCards(customerId: number) {
    this.debitCardService.listDebitCards(customerId).subscribe(
      data => {
        console.log('Debit Cards:', data);
      },
      error => {
        console.error('Error:', error);
      }
    );
  }
}
```

### App module

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { HttpClientModule } from '@angular/common/http';

import { AppComponent } from './app.component';
import { YourComponent } from './your-component/your-component.component'; // Adjust as necessary

@NgModule({
  declarations: [
    AppComponent,
    YourComponent // Add your component here
  ],
  imports: [
    BrowserModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## Version 3: typed with the debit card models

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Observable } from 'rxjs';
import { DebitCardApplication, DebitCardDetail } from '../../models/debit-card';

@Injectable({
  providedIn: 'root'
})
export class DebitCardService {
  private apiUrl = 'https://localhost:44346/api/DebitCard';

  constructor(private http: HttpClient) {}

  getDebitCardDetails(accountNumber: number): Observable<DebitCardDetail[]> {
    return this.http.get<DebitCardDetail[]>(`${this.apiUrl}/GetDebitCardDetails/${accountNumber}`);
  }

  applyDebitCard(debitCard: DebitCardApplication): Observable<any> {
    return this.http.post(`${this.apiUrl}/ApplyDebitCard`, debitCard);
  }

  allotDebitCard(dcApplicationId: number, dcDetail: DebitCardDetail): Observable<any> {
    return this.http.put(`${this.apiUrl}/AllotDebitCard/${dcApplicationId}`, dcDetail);
  }

  listDebitCards(customerId: number): Observable<DebitCardApplication[]> {
    return this.http.get<DebitCardApplication[]>(`${this.apiUrl}/ListDebitCards/${customerId}`);
  }
}
```

The components that use version 3 are in `debit-card-details.md` and `debit-card-components.md`.
