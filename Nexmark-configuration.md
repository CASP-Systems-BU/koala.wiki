

## Q4

Auction, Bid -> ClosedAuction (CustomWindowJoin) -> AveragePrice (StatefulMap) -> Sink

- "NumInFlightEvents": Auction will expire after # of events (includes 1:3:46 all types)
- "NumActiveAuctions": past # of Auctions a Bid will consider for its target

To make Q4 never generate Bid after Auction's expiration, we should enforce NumActiveAuctions * (50/3) <= NumInFlightEvents

```json
"NexmarkLogicalSourceConfigs": [
    {
        "EventType": "Auction",
        "NexmarkSourceConfig": {
            "NumInFlightEvents": 500000,
        }
    },
    {
        "EventType": "Bid",
        "NexmarkSourceConfig": {
            "NumActiveAuctions": 30000
        }
    }
]
```