# Use cases description

## 1️⃣ VALIDATE PIN CODE  

### 👤 PRIMARY ACTOR
- **Customer** 

### ✅ PRECONDITIONS
- The card PIN code is not validated
 
### 📖 DESCRIPTION
- Help the user to access the account by entering a valid PIN code.

### 📌 BASE CASE
1. The customer enter his PIN code

### ⚠️ EXTENSIONS

1. **Enter the PIN code** :  if the pin is not valid ,the system prompt the customer to try again.
2. **Card locked** : if the card is locked (after 3 incorrect attempts) , an error message is diplayed and the customer must contact support.
3. **Technical problem** : if a technical problem (card reader malfunction) , the customer is invited to try another ATM or contact support.

---

## 2️⃣ WITHDRAW MONEY  

### 👤 PRIMARY ACTOR
- **Customer**

### ✅ PRECONDITIONS
- The customer is authenticated with a valid PIN ccode
- The ATM has sufficient funds
 
### 📖 DESCRIPTION
- Help customer choose the amount to be withdrawn.

### 📌 BASE CASE
1. The customer selects the cash withdrawal option
2. The customer enters an amount to be withdrawn
3. The system checks that the amount is valid and that sufficient funds are available
4. The customer withdraws the money and the card is returned


### ⚠️ EXTENSIONS

1. **No enough local money** : if the ATM does not have enough money to make the request withdrawal, the transaction will fail and an error message is diplayed. 
2. **No account balance** : if the account balance is insufficient to make the withdraw, the transaction will be cancelled and an error message is diplayed..
3. **Not valid amount** : if the amount entered is invalid(42€, 3€), the transaction is rejected and an error message is diplayed. .
4. **Cash jam** : if a technical problem prevents money from being dispensed(banknote blockage), the operation fails and assistance must be contacted and an error message is diplayed.
5. **Bank unavailable** : if the connection to the bank is unavailable(network failure, maintenance), the transaction cannot be carried out and an error message is diplayed..

---

## 3️⃣ REQUEST BALANCE 

### 👤 PRIMARY ACTOR
- **Customer** 

### ✅ PRECONDITIONS
- The customer is authenticated with a valid PIN code
- Connection with the bank is available
 
### 📖 DESCRIPTION
- Help customer know how much money he has in their account

### 📌 BASE CASE
1. The customer selects the option to display their balance
2. The system queries the bank files retrieve the balance information
3. The balance is displayed on the screen for the customer to consult

### ⚠️ EXTENSIONS

1. **Bank connection problem** : if the connection with the bank is temporarily unavailable, the customer is informed and can try again later.

---

## 📊 USE CASES DIAGRAM

<img width="763" alt="UC - ATM System " src="https://github.com/user-attachments/assets/d364a723-8585-4cc6-9bc0-67d8934aedd1" />

