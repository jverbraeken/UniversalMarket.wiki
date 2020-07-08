Unique contributions:
- Bunq bank API integration to support euros
- Semantic system to manage markets (=> every asset ID is a database query)

Class <<Asset>>
- Asset ID elements should be matched against the entire subset (e.g. placenames, see https://simplemaps.com/data/world-cities)
- No amount, but digital/analog, number/unlimited

Class <<Transaction>>
- 2 types of asset transfer: digital / analog
    - Digital: stream to stream (I give you a coin, you give me a coin, iterate; OR; I give you a coin, you give me part of the file, iterate)
    - Analog: pre-agreed oracle confirms the transaction

Class <<WatchlistManager>>
- Gives entities a notification when a matching ask/bid order is entered

Points for consideration:
- Right to be forgotten (e.g. the owner of an Airbnb posts a description that is racist, how can this be forgotten?)
- Censoring repugnant content/illegal goods (child pornography, sale of weapons, assassination services, slaves, etc.)
- Quality control (CE marking)
- Refund when seller is bankrupt

Terminology things:
- Differ between oracle vs guardian vs custodian vs escrow