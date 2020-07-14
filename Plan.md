# Step 1
Rewrite anydex-core code to use product IDs rather than coin identifiers

# Step 2
If trustchain is suitable for indexing and searching through 100m+ semantic entries AND average response time < 1s
- Yes => develop functionality to return a list of all products matching the search query based on their relevance
- No => develop complementary "Google" service that anyone can host (a Google for transactions)

# Step 3
If trustchain is suitable for storing massive quantities of data (e.g. videos) AND average response time < 1s
- Yes => check for every ask/bid if the product ID exists in the trustchain
- No => develop complementary "Wikipedia" service that anyone can host to store and send product information (a Wikipedia for transactions)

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

Questions:
- How to handle anonymity
- How to handle partial availability (Airbnb, ticket for tour guide)?
- How to handle duplicates (voting/moderators?)
- Types of matching (e.g. Uber, Airbnb, first-in-first-out, pro-rata, ...)