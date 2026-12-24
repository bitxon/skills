---
tags: [rest-api-design]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Here's our Spring controller:

```java
@RestController
@RequestMapping("/api/v1/gift-cards")
class GiftCardController {
    private final GiftCardService service;
    GiftCardController(GiftCardService service) { this.service = service; }

    @GetMapping("/{cardId}")
    GiftCardResponse get(@PathVariable UUID cardId) { return service.get(cardId); }
}
```

Add a way to block a card when a customer reports it stolen. `service.block(cardId)` already exists and returns a `GiftCardResponse`. Just show me the new method here, don't create files.
