# USE CASES

## 1. Validate PIN code

### * Primary actor -> **_Customers_**

### * Preconditions
The card PIN code has not been validated.

### * Description
Help the customer access the account by entering a valid PIN code.

### * Base case
Starts when : 
- Step 1 : The customer enters his PIN code

### * Extention
- **Enter PIN code** : if the pin is not valid ,the system prompt the customer to try again.
The user enters his PIN code on the ATM interface.
If the code is correct, the acces to the account is authorized.
- **Card locked** : if the card is locked (after 3 incorrect attempts) , an error message is diplayed and the customer must contact support. 
- **Technical problem** : if a technical problem occurs (card reader malfunction) , yhe customer is invited to try another machine or contact suport.

## 2. Withdraw Money

### * Primary actor -> **_Customers_**

### * Preconditions
- The customer is authenticated with a valid PIN code.
- The distributor has sufficient funds.
- The customer has a sufficient balance on his account.

### * Description
Helps customers choose the amount to be withdrawn and select the device.

### * Base case
Starts when : 
- Step 1 : The customer selects the cash withdrawal option.
- Step 2 : The customer enters an amount to be withdrawn.
- Step 3 : The system checks that the amount is valid and that sufficient funds are available.
- Step 4 : The customer withdraws the money and the card is returned.

### * Extention
- **No enough local money** : If the ATM does not have enough money to make the requested withdrawal, the transaction will fail.
- **Not account balance** : If the account balance is insufficient to make the withdrawal, the transaction will be cancelled.
- **Not valid amount**: If the amount entered is invalid (for example, an incorrect amount or an amount not supported by the device), the transaction is rejected.
- **Cash jam***: If a technical problem prevents money from being dispensed (banknote blockage), the operation fails and assistance must be contacted.
- **Bank unavailable**: If the connection to the bank is unavailable (network failure, maintenance), the operation cannot be carried out.

## 3. View balance

### * Primary actor -> **_Customers_**

### * Preconditions
- The customer is authenticated with a valid PIN code.
- Connection with the bank is available.

### * Description
Helps customers know how much money they have in their account.

### * Base case
Starts when : 
- Step 1 : The customer selects the option to display his balance.
- Step 2 : The system queries the bank database to retrieve the balance information.
- Step 3 : The balance is displayed on the screen for the customer to consult.


### * Extention
- **Banking connection problem**: if the connection with the bank is temporarily unavailable (maintenance or network failure), the customer is informed and can try again later.







