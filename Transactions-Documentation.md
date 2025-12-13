# Honey (Hour Credit) System – Requirements
## 1. Definitions
Honey: A virtual credit representing one hour of time.
Total Honey Balance: The user’s full balance, including provisioned (reserved) honey.
Usable Honey Balance: The portion of honey that is immediately available for new transactions, excluding provisioned amounts.
Provisioned Honey: Honey temporarily reserved after a handshake but before the transaction is finalized.
## 2. Initial Balance
Every user starts with 3 honey credits upon first signup.
## 3. Offer and Need Roles
Offer: A user offers a service for a specified duration (in hours).
Need: A user requests a service for a specified duration (in hours).
## 4. Honey Earning and Spending Rules
### 4.1 When an Offer Is Fulfilled
Offer creator
Earns honey equal to the offer duration.
Offer acceptor
Spends honey equal to the offer duration.
### 4.2 When a Need Is Fulfilled
Need creator
Spends honey equal to the need duration.
Need responder
Earns honey equal to the need duration.
## 5. Transaction Lifecycle
### 5.1 Handshake Phase
When both parties agree to proceed (handshake):
The required honey amount is provisioned (reserved) from the spending user.
Provisioned honey:
Is included in the total honey balance
Is excluded from the usable honey balance
The user cannot spend provisioned honey on other transactions.
### 5.2 Completion Phase
After both parties confirm that the interaction has taken place and is completed:
The transaction is finalized.
Provisioned honey is:
Deducted from the spender
Credited to the earner
The provisioned amount is removed from reservation status.
## 6. Balance Rules
A user may have:
Total Honey = Usable Honey + Provisioned Honey
Only usable honey can be used to initiate new offers or needs.
If usable honey is insufficient, the user cannot enter a new handshake.
## 7. Consistency Guarantees
Honey transfers are atomic (no partial completion).
A transaction is executed only once, after both parties confirm completion.
Provisioned honey prevents double-spending during ongoing interactions.