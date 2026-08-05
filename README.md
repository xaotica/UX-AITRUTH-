# UX-AITRUTH-
Citizen science. Help tech companies out by testing AI LLMs with these easy guides!

## Machine-readable taxonomy

[`ic3_taxonomy.json`](ic3_taxonomy.json) is the IC3 user-query taxonomy from
`IC3_Reference` (.docx/.pdf) as structured data: 12 FBI IC3 complaint categories, each
with the plain-language questions real users ask an AI, plus the source citations.
Content unchanged from the original document; same CC0 license as the repository.

```python
import json

with open("ic3_taxonomy.json") as f:
    taxonomy = json.load(f)

for category in taxonomy["categories"]:
    print(category["name"], "—", len(category["example_queries"]), "queries")
```

Ways to use it: seed an evaluation set for testing how a chatbot handles fraud-victim
questions, route incoming support queries to the right IC3 complaint category, or train
intent classification for a consumer-protection assistant. 
