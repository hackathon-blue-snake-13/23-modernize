# COBOL Student Account Management System - Documentation

## Overview

This documentation provides a comprehensive guide to the COBOL-based Student Account Management System. The system manages student account operations including balance inquiries, credit transactions, and debit transactions.

---

## COBOL Program Files

### 1. **main.cob** (MainProgram)
**Location:** `/src/cobol/main.cob`

#### Purpose
The main entry point for the Account Management System. This program presents an interactive menu-driven interface that allows users to perform various account operations.

#### Key Functions
- **Menu Display:** Presents a user-friendly menu with four options
- **User Input Processing:** Accepts user choices (1-4) for different operations
- **Operation Routing:** Routes user selections to the appropriate operation handler via the Operations program

#### Business Logic Flow
1. Displays account management menu in a loop
2. Accepts user choice (1-4):
   - **Choice 1:** View current account balance
   - **Choice 2:** Credit (add funds) to account
   - **Choice 3:** Debit (withdraw funds) from account
   - **Choice 4:** Exit the program
3. Calls the **Operations** program with appropriate operation type
4. Continues until user selects exit (Choice 4)

#### Data Variables
- `USER-CHOICE` (PIC 9): Stores the user's menu selection
- `CONTINUE-FLAG` (PIC X(3)): Controls the main loop execution ("YES" or "NO")

#### Business Rules
- Menu options are validated; invalid selections (outside 1-4) display an error message
- Program loops continuously until user chooses to exit
- All operations are delegated to the Operations program for processing

---

### 2. **operations.cob** (Operations)
**Location:** `/src/cobol/operations.cob`

#### Purpose
Handles the core business logic for all account operations. This program processes three types of transactions: balance inquiries, credits, and debits.

#### Key Functions
- **Balance Inquiry (TOTAL):** Retrieves and displays current account balance
- **Credit Operation (CREDIT):** Adds funds to the account after user input
- **Debit Operation (DEBIT):** Withdraws funds with validation for insufficient funds

#### Business Logic Flow

**Balance Inquiry (TOTAL):**
1. Calls DataProgram with 'READ' operation
2. Displays current balance to user

**Credit Operation (CREDIT):**
1. Prompts user to enter credit amount
2. Calls DataProgram to read current balance
3. Adds amount to current balance
4. Calls DataProgram to write updated balance
5. Displays confirmation with new balance

**Debit Operation (DEBIT):**
1. Prompts user to enter debit amount
2. Calls DataProgram to read current balance
3. **Validates:** Checks if balance is sufficient (balance >= amount)
   - If sufficient: Subtracts amount and updates storage
   - If insufficient: Displays "Insufficient funds" error message
4. Displays confirmation or error message

#### Data Variables
- `OPERATION-TYPE` (PIC X(6)): Stores the type of operation ('TOTAL ', 'CREDIT', 'DEBIT ')
- `AMOUNT` (PIC 9(6)V99): User-entered transaction amount
- `FINAL-BALANCE` (PIC 9(6)V99): Current account balance (initial value: 1000.00)
- `PASSED-OPERATION` (PIC X(6)): Linkage section variable for receiving operation type

#### Business Rules
- **Debit Validation:** Transactions cannot result in negative balance (insufficient funds protection)
- **Operation Types:** Exactly three operations supported: 'TOTAL ' (balance inquiry), 'CREDIT' (deposit), 'DEBIT ' (withdrawal)
- **Data Type:** Amounts use 6-digit integer with 2-digit decimal precision (XXX.XX format)
- **Funds Protection:** System prevents overdrafts by validating debit amounts before updating balance

---

### 3. **data.cob** (DataProgram)
**Location:** `/src/cobol/data.cob`

#### Purpose
Manages persistent data storage for student account balances. This program acts as a data abstraction layer, handling all read and write operations to the account balance.

#### Key Functions
- **Read Operation (READ):** Retrieves current balance from storage
- **Write Operation (WRITE):** Persists updated balance to storage

#### Business Logic Flow

**Read Operation:**
1. Receives 'READ' operation type
2. Retrieves `STORAGE-BALANCE` value
3. Returns balance to calling program via BALANCE parameter

**Write Operation:**
1. Receives 'WRITE' operation type with new balance value
2. Updates `STORAGE-BALANCE` with the provided balance
3. Returns control to calling program

#### Data Variables
- `STORAGE-BALANCE` (PIC 9(6)V99): The persistent account balance storage (initial value: 1000.00)
- `OPERATION-TYPE` (PIC X(6)): Local working storage for operation type
- `PASSED-OPERATION` (PIC X(6)): Linkage section - operation type from caller
- `BALANCE` (PIC 9(6)V99): Linkage section - balance value passed between programs

#### Business Rules
- **Initial Balance:** Default account balance is 1000.00
- **Data Persistence:** Balance persists for the duration of program execution (in-memory storage)
- **Operation Types:** Only supports 'READ' and 'WRITE' operations
- **Decimal Precision:** Maintains 2-digit decimal precision for all balance values
- **Storage Access:** Acts as single source of truth for account balance; all balance inquiries and updates route through this program

---

## System Architecture

### Call Hierarchy
```
MainProgram (main.cob)
    └─> Operations (operations.cob)
            └─> DataProgram (data.cob)
```

### Data Flow
1. **User Input** → MainProgram menu
2. **Operation Selection** → MainProgram routes to Operations
3. **Business Logic** → Operations processes transaction
4. **Data Access** → Operations calls DataProgram for read/write
5. **Result** → Operations returns control to MainProgram
6. **Display** → Operations displays result to user

---

## Student Account Business Rules Summary

| Rule | Description |
|------|-------------|
| **Initial Balance** | All accounts start with 1000.00 |
| **Overdraft Protection** | System prevents negative balances (debit validation) |
| **Precision** | All amounts use 2-digit decimal precision |
| **Operation Types** | Three supported operations: Balance inquiry, Credit, Debit |
| **Data Persistence** | Balance persists during program execution (in-memory) |
| **User Validation** | Invalid menu selections display error; loop continues |
| **Debit Validation** | Only allows debit if funds are sufficient |

---

## Usage Example

1. Program starts and displays menu
2. User selects option 1 to view balance → Displays: "Current balance: 1000.00"
3. User selects option 2 to credit → Enters amount (e.g., 500) → Balance updates to 1500.00
4. User selects option 3 to debit → Enters amount (e.g., 2000) → Displays: "Insufficient funds for this debit."
5. User selects option 4 to exit → Program terminates

---

## Technical Specifications

- **Language:** COBOL (Common Business-Oriented Language)
- **Program Model:** Modular with separate programs for menu, operations, and data
- **Communication Method:** Inter-program calls via USING linkage
- **Data Format:** Numeric fields (COMP-1 or COMP-2 for decimals)
- **Storage Model:** In-memory persistence during execution

---

## Notes for Modernization

As this system is modernized, consider:
- **Database Integration:** Replace in-memory storage (DataProgram) with actual database calls
- **API Layer:** Wrap Operations logic with REST/GraphQL API endpoints
- **Validation Framework:** Enhance debit/credit validation with business rules engine
- **Audit Logging:** Add transaction logging for compliance and reporting
- **Multi-User Support:** Current system is single-user; modernization should support concurrent access

---

## System Sequence Diagram

The following diagram illustrates the complete data flow and interactions between system components for different operations:

```mermaid
sequenceDiagram
    actor User
    participant MainProgram as MainProgram<br/>(main.cob)
    participant Operations as Operations<br/>(operations.cob)
    participant DataProgram as DataProgram<br/>(data.cob)

    User->>MainProgram: Displays Menu
    User->>MainProgram: Selects Option (1-4)
    
    alt Option 1: View Balance
        MainProgram->>Operations: CALL 'Operations' USING 'TOTAL'
        Operations->>DataProgram: CALL 'DataProgram' USING 'READ'
        DataProgram-->>Operations: Returns STORAGE-BALANCE
        Operations->>User: Display "Current balance: 1000.00"
        Operations-->>MainProgram: GOBACK
    
    else Option 2: Credit Account
        MainProgram->>Operations: CALL 'Operations' USING 'CREDIT'
        Operations->>User: Prompt "Enter credit amount:"
        User->>Operations: Enters Amount (e.g., 500)
        Operations->>DataProgram: CALL 'DataProgram' USING 'READ'
        DataProgram-->>Operations: Returns STORAGE-BALANCE (1000.00)
        Operations->>Operations: ADD amount to balance (1500.00)
        Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE' + new balance
        DataProgram->>DataProgram: Updates STORAGE-BALANCE to 1500.00
        DataProgram-->>Operations: GOBACK
        Operations->>User: Display "Amount credited. New balance: 1500.00"
        Operations-->>MainProgram: GOBACK
    
    else Option 3: Debit Account
        MainProgram->>Operations: CALL 'Operations' USING 'DEBIT'
        Operations->>User: Prompt "Enter debit amount:"
        User->>Operations: Enters Amount (e.g., 300)
        Operations->>DataProgram: CALL 'DataProgram' USING 'READ'
        DataProgram-->>Operations: Returns STORAGE-BALANCE (1500.00)
        
        alt Sufficient Funds (1500.00 >= 300)
            Operations->>Operations: SUBTRACT amount from balance (1200.00)
            Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE' + new balance
            DataProgram->>DataProgram: Updates STORAGE-BALANCE to 1200.00
            DataProgram-->>Operations: GOBACK
            Operations->>User: Display "Amount debited. New balance: 1200.00"
        
        else Insufficient Funds
            Operations->>User: Display "Insufficient funds for this debit."
        end
        Operations-->>MainProgram: GOBACK
    
    else Option 4: Exit
        MainProgram->>User: Display "Exiting the program. Goodbye!"
        MainProgram->>MainProgram: STOP RUN
    end
    
    opt Continue Loop
        User->>MainProgram: Returns to Menu
    end
```

### Sequence Diagram Components

**Participants:**
- **User:** External actor interacting with the system
- **MainProgram:** Menu controller and operation router
- **Operations:** Transaction processor and business logic handler
- **DataProgram:** Data storage and retrieval layer

**Key Interactions:**

1. **Balance Inquiry Flow:**
   - User selects option 1
   - Operations reads current balance from DataProgram
   - Balance is displayed to user

2. **Credit Flow:**
   - User selects option 2 and enters credit amount
   - Operations reads current balance
   - Calculates new balance (current + credit)
   - Writes new balance back to DataProgram
   - Displays confirmation

3. **Debit Flow:**
   - User selects option 3 and enters debit amount
   - Operations reads current balance
   - **Validates:** Checks if balance >= amount
   - If valid: Subtracts amount and writes new balance
   - If invalid: Displays insufficient funds error
   - Displays result

4. **Exit Flow:**
   - User selects option 4
   - Program terminates cleanly

---
