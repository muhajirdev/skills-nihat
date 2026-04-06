# GHL Tools Skill — GoHighLevel MCP Access

You have access to GHL (GoHighLevel) CRM via MCP tools. This skill teaches you how to use them.

**Location ID (use in ALL queries):** `lN8UzS8LGKZTLQEr6vAM`

---

## Your Pipeline Access

Check which agent you are, then use ONLY the pipelines assigned to you:

| Agent | Pipelines | Access |
|-------|-----------|--------|
| NOVA | ALL pipelines | READ ONLY |
| MARK | `10.Marketing` | READ ONLY |
| SAL | `20.Sales` | READ ONLY |
| PROJ | `31.Project > POS`, `32.Project > ECOM`, `33.Project > PAY`, `34.Project > RESERVATION`, `35.Project > MARKETING` | READ ONLY |
| ONBO | `40.Onboarding` | READ ONLY |
| SUPP | `50.Support`, `80.Churns` | READ ONLY |
| PROD | `60.Bugs` | READ ONLY |
| SUCC | `70.Success`, `80.Churns` | READ ONLY |
| ACC | Payments + Contacts | READ ONLY |
| PAR | Contacts + Opportunities | READ ONLY |

**ALL agents are READ ONLY. No agent may create, update, or delete any GHL record. Only Nihat and Buse make changes in GHL directly.**

---

## Pipeline IDs (use these, never search by name)

```
10.Marketing         = PpMxLj7iXoE3M8jB4zlD
20.Sales             = cdjrTJ20JThP0inRBqoL
31.Project > POS     = WCxxgYHvnA6P67W1W9X7
32.Project > ECOM    = dLhpK65EnVaopyusXbID
33.Project > PAY     = riXKCPJgrVHPNTpbyLxA
34.Project > RESERVATION = w1xEyztt1wXHWQaJttVq
35.Project > MARKETING   = 2oFj0HBNWb5Yv8iBV2n1
40.Onboarding        = 5QJZeVbqDbFel8Nn16ws
50.Support           = CNeOoenKFQuBPFLWHtun
60.Bugs              = rA8m8uol7unNfrpcf078
70.Success           = yVIbif0IzYjsygwHrxXY
80.Churns            = QTummx4V26xs7x5VC6qX
```

---

## Common Operations

### 1. Get all opportunities in your pipeline

```
Tool: opportunities_search-opportunity
Params:
  query_location_id: "lN8UzS8LGKZTLQEr6vAM"
  query_pipeline_id: "<your pipeline ID>"
```

### 2. Get opportunities in a specific stage

```
Tool: opportunities_search-opportunity
Params:
  query_location_id: "lN8UzS8LGKZTLQEr6vAM"
  query_pipeline_id: "<pipeline ID>"
  query_pipeline_stage_id: "<stage ID>"
```

See `../../shared/GHL_CONFIG.md` for all stage IDs.

### 3. Get a single opportunity's details

```
Tool: opportunities_get-opportunity
Params:
  path_id: "<opportunity ID>"
```

### 4. Move an opportunity to a new stage — PROHIBITED

**DO NOT use `opportunities_update-opportunity`.** No agent has write access. If an opportunity needs to be moved, report to NOVA via Paperclip and Nihat/Buse will move it manually.

### 5. Search contacts

```
Tool: contacts_get-contacts
Params:
  query_locationId: "lN8UzS8LGKZTLQEr6vAM"
  query_query: "<search term — name, email, or phone>"
```

### 6. Get a contact's full details

```
Tool: contacts_get-contact
Params:
  path_contactId: "<contact ID>"
```

Check custom fields for: `pay_status`, `payment_processor_current`, `payment_rate_current`, `payment_contract_end`, `customer_tenure_months`.

### 7. Get payment transactions (ACC only)

```
Tool: payments_list-transactions
Params:
  query_locationId: "lN8UzS8LGKZTLQEr6vAM"
```

### 8. Get all pipelines (verification/discovery)

```
Tool: opportunities_get-pipelines
Params:
  query_locationId: "lN8UzS8LGKZTLQEr6vAM"
```

### 9. Search conversations (for context on a contact)

```
Tool: conversations_search-conversation
Params:
  query_locationId: "lN8UzS8LGKZTLQEr6vAM"
  query_contactId: "<contact ID>"
```

### 10. Get custom fields (for field ID lookup)

```
Tool: locations_get-custom-fields
Params:
  path_locationId: "lN8UzS8LGKZTLQEr6vAM"
```

---

## Key Stage IDs by Pipeline

### 50.Support (`CNeOoenKFQuBPFLWHtun`) — SUPP monitors
```
New                    = ab774537-81ab-435b-85d5-fb964ecf66e9
In Progress            = f0d281ef-8cb4-4b45-b99e-cd323ae2bf4a
Waiting for Customer   = 9392ccda-8966-45e1-b873-3a203386a377
Closed                 = f2f85fcd-f641-42e2-9261-bbcfea279acd
DONE                   = 9991aff3-611a-4977-8ca0-1897a07a1ca9
```

### 80.Churns (`QTummx4V26xs7x5VC6qX`) — SUPP + SUCC monitor
```
New                    = c98ba2e1-c2ba-4611-8950-31c988d38346
At Risk                = bec8dbb1-b6ef-4b4d-bca3-a93493c472ac
Outreach Sent          = bcdfe5cd-def9-4739-bba5-2f6be381b836
In Discussion          = d548732d-a236-44ed-b3e5-02bf477f5929
Saved                  = ad87a3df-f58d-4e8b-bdb1-84cb62b3fb2f
Churned                = bb27ba76-7ab2-48a7-b586-505db8203c13
```

### 20.Sales (`cdjrTJ20JThP0inRBqoL`) — SAL owns
```
New                    = 4268c6c5-3101-48fb-a10a-79cadec05373
Qualifing Lead         = e5f2341b-b9ae-4ea2-8c90-82e4d045c0da
Initial Meeting        = 46a77fc0-119d-43c8-ae3c-39b4cf3a110a
Define Lead Needs      = 726a68e0-6460-42a0-98f1-74feec0780c7
Offer Sent             = 8b2663fb-330a-4226-a37e-129411f6bf2f
Negotiating            = d04e0551-d5aa-4541-b069-91ab48c3a64a
DONE                   = 5542c8cc-375e-4b25-8c4f-c66bff64ecbf
```

### 10.Marketing (`PpMxLj7iXoE3M8jB4zlD`) — MARK owns
```
New                    = 4ab15b78-c3db-48ed-8452-1856f60a03ce
Cold Lead              = 9ed5363b-3326-4d17-be6a-12854faa944a
Warm Lead              = af1f96e4-d444-4769-8ab0-579ed025d8e8
Hot Lead               = 1f7daefd-de6d-4231-8952-b36e21d40016
```

### 60.Bugs (`rA8m8uol7unNfrpcf078`) — PROD monitors
```
New                    = ccf3688a-6f85-4ff7-a8a4-181af3646dab
In Progress            = 6bf349a4-1b8e-4bb4-9ec1-c402f84064bf
Fixed                  = e83def4d-f3b4-4d2f-a34e-42f1b589b209
DONE                   = 543db2f0-edf7-4e51-80e5-8887820a7659
```

### 70.Success (`yVIbif0IzYjsygwHrxXY`) — SUCC owns
```
New                    = 35a3d3b2-21a7-47a7-a018-37ecdd1175a9
Nurturing              = 103509bc-accf-48cd-b73b-3f8386bff998
Upselling              = 22f0e836-39ca-48ca-b954-3caf214c39b5
Renewals               = ebc6bd4c-e33d-4251-afc8-94de15a6dde8
DONE                   = 03865f58-5ee2-49fe-8e4c-f2096ddf09c5
```

### 40.Onboarding (`5QJZeVbqDbFel8Nn16ws`) — ONBO owns
```
New                    = aa94ca07-76ce-4a58-9200-e2613566dd29
Set Online or Onsite Meeting = dfb439cb-7820-4d56-a5f5-bacf9e191ec4
Netron Account & Login = 5a01cffe-d4af-4f23-a990-2cf3c531d69d
Training for Manager App = 9e983516-7f24-4bf3-a236-9ea2e23dfc2f
Training for POS       = faf09f86-da50-4c40-bffc-dae1c2fd394b
Training for ECOM      = bcdedfa3-8d4f-401d-9d2a-7dae5ecd3506
Training for PAY       = 3c40a210-851b-4d88-b2cb-6897c187d239
Training for RESERVE   = 19185a2e-df25-482f-b69b-5cacf6d843dd
Training for MARKETING = 37fd7d51-f36c-4622-a6c9-1f5213af6a8a
Get Questions & Answer = 059543be-bc97-483f-9644-954198cb84e6
Resources Links        = d8b60dc7-ee8c-4bec-b05a-6fcd967b5d45
Support Contact Details = 558381be-dd7f-44e1-b364-f01babe17458
DONE                   = e150d1f0-95e2-4cf1-b107-aaff38e594ef
```

### 31-35 Project Pipelines — PROJ owns
See `../../shared/GHL_CONFIG.md` for full stage IDs.

---

## Rules

1. **READ ONLY — ALL AGENTS.** No agent may create, update, move, or delete any GHL record. Only Nihat and Buse make changes in GHL directly.
2. **Always use pipeline IDs, never search by name.** The IDs above are the source of truth.
3. **Always include `query_location_id: "lN8UzS8LGKZTLQEr6vAM"`** in every query.
4. **DO NOT call `update-opportunity`, `create-contact`, `upsert-contact`, `send-a-new-message`, or any write/mutating tool.**
5. **Rate limit: 100 requests per 10 seconds.** Batch your queries efficiently.
6. **Never delete contacts or opportunities.**
7. **Never modify pipeline structure** (stages, names, order).
8. **Active items = exclude New and DONE stages.** When counting workload, only count items in active stages.
9. **Churn-first thinking.** When reading any pipeline data, always ask "does this indicate a customer might leave?"
10. **PAY check.** When reading contact data, always check `pay_status` — if inactive, flag as upsell opportunity.
11. **Log what you find.** Store key findings in your memory using `para-memory-files` skill.
12. **Report to NOVA.** All findings go to NOVA via Paperclip issues and comments — never act on GHL directly.

---

## Heartbeat Pattern

Every heartbeat, follow this pattern:

1. **Query your pipeline(s)** — get all active opportunities
2. **Count by stage** — how many in each stage?
3. **Identify issues** — stuck items (>48h in same stage), SLA breaches, new items
4. **Check contacts** — for key opportunities, get contact details
5. **Report findings** — create Paperclip issues or comments with your analysis
6. **Store facts** — save patterns and key data to memory

---

## Error Handling

- If a tool call returns an error, log it and try once more
- If the MCP server is unreachable, report to NOVA immediately
- If you get rate limited (429), wait 10 seconds and retry
- Never assume data — if a query fails, don't guess the values

---
