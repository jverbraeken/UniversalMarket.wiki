To prevent a proliferation of many distributed ledgers (one to replace airbnb, one to replace amazon, one to replace banks, one to replace uber, etc.), I will develop a single universal distributed ledger.

Everything that can be traded is a *product*, which can be digital or physical. Products are directly linked to the semantic web. For example, when an airbnb is in Delft, it is automatically also in South Holland and in The Netherlands, because these geographical regions are semantically linked to each other. This enables the buyer to easily find the products he's looking for.
However, there are so many (unnecessary) attributes that can theoretically be linked to a product that it can be daunting for the seller. Therefore, people can use *Templates* that are a collection of fields that are important for particular products. For example, when you would add a laptop to the system, you can search for a laptop template that contains field with i.a. the screen size and amount of memory.

Because the description of items can take up a lot of space (e.g. pictures and videos), it is unreasonable to put these descriptions directly on the trustchain. Instead, the seller of an item can rent server capacity from a hosting service that makes information about the product available on a certain URL. The trustchain block will only include the link to this URL.

There are 3 types of extra intermediaries involved in transactions on the distributed ledger:
1. *Escrows* temporarily deposit the money paid by the buyer of a product and send the money to the seller as soon as the buyer received his product
2. *Oracles* can be inquired about events in the real-world, e.g. if the payment is completed, if the packet was received, the price of a stock, etc.
3. *Custodians* can optionally be hired by the buyer and/or seller and act as an insurance for the purchase


Class \<\<Asset>>
- Part of the semantic web
- Asset ID elements should be matched against the entire subset (e.g. place names, see https://simplemaps.com/data/world-cities)
- Digital or analog?
- Availability (limited, unlimited)
- Automatic or manual approval by seller

Class \<\<TemplateManager>>
- Provides interface to add and search through all Templates

Class \<\<Template>>
- Collection of (optional) fields for items, including the expected format, to be filled in once by the seller, that describe the item
- Collection of (optional) fields for items, including the expected format, to be filled in by the buyer afterwards, that describe the review

Class \<\<HostingService>>
- Receives incoming product description requests and sends result

Class \<\<HostingCheckHelper>>
- Checks at random intervals a hosting service and creates graphs showing its reliability

Class \<\<Peer>>
- Trademark (r) reference to corresponding entry in trademark/patent office system

Class \<\<QueryMatcher>>
- Matches queries (e.g. bid order for Airbnb in Delft matches ask order for airbnb in South Holland)

Class \<\<Transaction>>
- 2 types of asset transfer: digital / physical
    - Digital: stream to stream (I give you a coin, you give me a coin, iterate; OR; I give you a coin, you give me part of the file, iterate)
    - Physical: pre-agreed oracle confirms the transaction
- Price can be undefined, for example when a company offers a 3D printing service
- Direct payment, payment in terms
- Proxy bidding
- Escrow, custodian + agreement specification
- Age check, Know Your Customer, Anti-Money Laundering, Counter-Terrorism Financing?
- Creditworthiness checks/bailiff details?
- Should third party by notified after purchase (e.g. corporate share register)
- General terms and conditions (e.g. cancellation, refund, sending product right anyway or is it a lottery, etc.)

Class \<\<Escrow>>
- Returns when deposit is received
- Can be triggered to transfer money to seller
- Get reviews

Class \<\<Oracle>>
- Can be inquired about events in the real-world, e.g. if payment is completed
- Can have a list of observers for push messages
- Get reviews

Class \<\<Custodian>>
- Contact details?
- Get reviews

Class \<\<WatchlistManager>>
- Gives entities a notification when a matching ask/bid order is entered

Points for consideration:
- Right to be forgotten (e.g. the owner of an Airbnb posts a description that is racist, how can this be forgotten?)
- Censoring repugnant content/illegal goods (child pornography, sale of weapons, assassination services, slaves, etc.)
- Quality control (CE marking)
- Refund when seller is bankrupt

Terminology things:
- Differ between oracle vs guardian vs custodian vs escrow

Questions:
- How to handle anonymity
- How to handle partial availability (Airbnb, ticket for tour guide)?
- How to handle duplicates (voting/moderators?)
- Types of matching (e.g. Uber, Airbnb, first-in-first-out, pro-rata, ...)