# GHL Configuration — NetronEats Subaccount

## Authentication

**Location ID:** `lN8UzS8LGKZTLQEr6vAM`

## MCP Server (Primary Access Method)

GHL is connected as a remote MCP server. Config is in `/home/nova/.config/opencode/opencode.json` on VPS.

**How to access GHL tools:**

1. **MCP tools (preferred):** If MCP tools are available in your session, use them directly. Tool names follow the pattern: `opportunities_get-pipelines`, `contacts_get-contacts`, etc.
2. **REST API fallback:** If MCP tools are not available, use curl:
   ```bash
   curl -s -H "Authorization: Bearer pit-156ab1de-42a0-4ab3-a76f-bf8b487921fa" \
     -H "Version: 2021-07-28" \
     "https://services.leadconnectorhq.com/opportunities/pipelines?locationId=lN8UzS8LGKZTLQEr6vAM"
   ```

**Always try MCP first. Only use curl if MCP tools are not in your tool list.**

## Available MCP Tools

**Pipelines & Opportunities:**
- `opportunities_get-pipelines` — List all pipelines (param: query_locationId)
- `opportunities_search-opportunity` — Search opportunities (param: query_location_id)
- `opportunities_get-opportunity` — Get single opportunity by ID
- `opportunities_update-opportunity` — Update an opportunity

**Contacts:**
- `contacts_get-contacts` — List/search contacts
- `contacts_get-contact` — Get single contact by ID
- `contacts_create-contact` — Create new contact
- `contacts_update-contact` — Update contact
- `contacts_add-tags` — Add tags to contact
- `contacts_remove-tags` — Remove tags from contact
- `contacts_upsert-contact` — Create or update contact

**Conversations:**
- `conversations_search-conversation` — Search conversations
- `conversations_get-messages` — Get messages in conversation
- `conversations_send-a-new-message` — Send message

**Calendars:**
- `calendars_get-calendar-events` — Get appointments
- `calendars_get-appointment-notes` — Get notes on appointments

**Payments:**
- `payments_list-transactions` — List payment transactions
- `payments_get-order-by-id` — Get order details

**Locations:**
- `locations_get-location` — Get subaccount details
- `locations_get-custom-fields` — Get custom fields

**Blogs:**
- `blogs_get-blogs` — Get blog posts
- `blogs_create-blog-post` — Create blog post
- `blogs_update-blog-post` — Update blog post

**Social Media:**
- `social-media-posting_create-post` — Create social post
- `social-media-posting_get-posts` — Get social posts
- `social-media-posting_get-social-media-statistics` — Get social stats

**Emails:**
- `emails_create-template` — Create email template
- `emails_fetch-template` — Get email template

---

## GHL Pipelines — Live IDs

Use these pipeline IDs when calling `opportunities_search-opportunity` with `query_pipeline_id`.

| Pipeline Name | Pipeline ID | Owner | Stages |
|--------------|-------------|-------|--------|
| `10.Marketing` | `PpMxLj7iXoE3M8jB4zlD` | MARK | 4 |
| `20.Sales` | `cdjrTJ20JThP0inRBqoL` | SAL | 7 |
| `31.Project > POS` | `WCxxgYHvnA6P67W1W9X7` | PROJ | 9 |
| `32.Project > ECOM` | `dLhpK65EnVaopyusXbID` | PROJ | 5 |
| `33.Project > PAY` | `riXKCPJgrVHPNTpbyLxA` | PROJ | 5 |
| `34.Project > RESERVATION` | `w1xEyztt1wXHWQaJttVq` | PROJ | 3 |
| `35.Project > MARKETING` | `2oFj0HBNWb5Yv8iBV2n1` | PROJ | 11 |
| `40.Onboarding` | `5QJZeVbqDbFel8Nn16ws` | ONBO | 13 |
| `50.Support` | `CNeOoenKFQuBPFLWHtun` | SUPP | 5 |
| `60.Bugs` | `rA8m8uol7unNfrpcf078` | PROD | 4 |
| `70.Success` | `yVIbif0IzYjsygwHrxXY` | SUCC | 5 |
| `80.Churns` | `QTummx4V26xs7x5VC6qX` | SUPP/SUCC | 6 |

---

## Pipeline Stages (with Stage IDs)

### 10.Marketing (`PpMxLj7iXoE3M8jB4zlD`)
| Stage | Stage ID |
|-------|----------|
| New | `4ab15b78-c3db-48ed-8452-1856f60a03ce` |
| Cold Lead | `9ed5363b-3326-4d17-be6a-12854faa944a` |
| Warm Lead | `af1f96e4-d444-4769-8ab0-579ed025d8e8` |
| Hot Lead | `1f7daefd-de6d-4231-8952-b36e21d40016` |

### 20.Sales (`cdjrTJ20JThP0inRBqoL`)
| Stage | Stage ID |
|-------|----------|
| New | `4268c6c5-3101-48fb-a10a-79cadec05373` |
| Qualifing Lead | `e5f2341b-b9ae-4ea2-8c90-82e4d045c0da` |
| Initial Meeting | `46a77fc0-119d-43c8-ae3c-39b4cf3a110a` |
| Define Lead Needs | `726a68e0-6460-42a0-98f1-74feec0780c7` |
| Offer Sent | `8b2663fb-330a-4226-a37e-129411f6bf2f` |
| Negotiating | `d04e0551-d5aa-4541-b069-91ab48c3a64a` |
| DONE | `5542c8cc-375e-4b25-8c4f-c66bff64ecbf` |

### 31.Project > POS (`WCxxgYHvnA6P67W1W9X7`)
| Stage | Stage ID |
|-------|----------|
| New | `d754c619-613f-4209-9866-051fde1d7941` |
| Sales Handover & Expectations | `97330345-f522-4b1c-8a1e-4e8e657681a5` |
| Check Installation Form | `1845a964-4293-4623-adc6-0aa4495a4704` |
| Waiting for 3rd Party | `913edb45-f099-46e8-b02c-7e21dc03a21b` |
| Create Netron Account | `fb4f5d02-f3a1-46a5-a2a3-2f862d9a067b` |
| Configure Menu, Product, Modifiers | `ea092d94-392a-4afc-a7c3-081b46a41043` |
| Configure Payments, Discount etc. | `df80a63b-d8c5-4e98-8936-09e7d9dec7b5` |
| Setup Harware (Tablet & Printers) | `890c1564-3c19-40ba-b690-c97d160b576d` |
| DONE | `a762613c-ba85-4ec7-b485-879c1ce6f383` |

### 32.Project > ECOM (`dLhpK65EnVaopyusXbID`)
| Stage | Stage ID |
|-------|----------|
| New | `ebcea68e-1083-49f8-95c0-ad945786610a` |
| Working on Menu | `ad5b1692-37d4-4924-a7b1-5fce5483fb6c` |
| Deploy Ecom Website | `0cf5c68e-c3c4-4911-84a8-9f29a8044fb0` |
| Deploy Apple & Google Play Store | `dce31bea-8f71-4300-a082-7afd6cac03b4` |
| DONE | `54ec8afd-b192-4f5b-a569-1896cb02e320` |

### 33.Project > PAY (`riXKCPJgrVHPNTpbyLxA`)
| Stage | Stage ID |
|-------|----------|
| New | `017a45f2-9274-4fd5-a673-4553e0e9307d` |
| Waiting for Customer | `c485b7b9-19fe-4cea-a3c6-5c79173f55bd` |
| PAY Application Sent | `14e16324-4f4f-4637-84de-289efa4f5b4c` |
| Waiting for Supplier | `a6b7eeee-eef6-47c0-aef2-ee4ba42402a7` |
| DONE | `1cb4fb5c-9325-4bd3-8e1b-34c7eaf24028` |

### 34.Project > RESERVATION (`w1xEyztt1wXHWQaJttVq`)
| Stage | Stage ID |
|-------|----------|
| New | `4565352b-9081-4e48-9d61-f2b00de5976d` |
| Working | `9909adb9-de8d-420f-bd79-959af5f45c8e` |
| DONE | `bba55d4c-ce8a-4d24-a351-abc91091605f` |

### 35.Project > MARKETING (`2oFj0HBNWb5Yv8iBV2n1`)
| Stage | Stage ID |
|-------|----------|
| New | `b457e6a1-04dd-4157-bedb-80591abda521` |
| Add Subaccount & Credit Card | `2c85df4e-9ccd-4187-b16e-6c17603b0626` |
| Buy Mobile Number | `c346b1f6-6d06-43a8-a941-a48bf12700c4` |
| Buy Domain & Setup | `92ee0cf1-6ce2-4d5d-a7cc-478b7651e6d0` |
| Connect with Netron Dashboard | `ce7aa5b5-6c32-44df-8a9d-be405523a3cb` |
| Import Contacts | `e71c103f-d90a-4a28-9132-fb4cf0077191` |
| Website Design | `41c496b0-4905-4f99-8b90-0be40c9896c8` |
| Reputation Management | `92cc1490-4d89-42cb-8918-aed4886c0c89` |
| SMS Campaigns | `6a60112d-939c-4966-9657-a0050af39651` |
| Email Campaigns | `63b66379-bec3-42bd-8505-198173c70c44` |
| DONE | `d39a7240-f8fc-43b5-b58b-442e36c811e5` |

### 40.Onboarding (`5QJZeVbqDbFel8Nn16ws`)
| Stage | Stage ID |
|-------|----------|
| New | `aa94ca07-76ce-4a58-9200-e2613566dd29` |
| Set Online or Onsite Meeting | `dfb439cb-7820-4d56-a5f5-bacf9e191ec4` |
| Netron Account & Login Information | `5a01cffe-d4af-4f23-a990-2cf3c531d69d` |
| Training for Manager App | `9e983516-7f24-4bf3-a236-9ea2e23dfc2f` |
| Training for POS | `faf09f86-da50-4c40-bffc-dae1c2fd394b` |
| Training for ECOM | `bcdedfa3-8d4f-401d-9d2a-7dae5ecd3506` |
| Training for PAY | `3c40a210-851b-4d88-b2cb-6897c187d239` |
| Training for RESERVE | `19185a2e-df25-482f-b69b-5cacf6d843dd` |
| Training for MARKETING | `37fd7d51-f36c-4622-a6c9-1f5213af6a8a` |
| Get Questions & Answer | `059543be-bc97-483f-9644-954198cb84e6` |
| Resources Links | `d8b60dc7-ee8c-4bec-b05a-6fcd967b5d45` |
| Support Contact Details | `558381be-dd7f-44e1-b364-f01babe17458` |
| DONE | `e150d1f0-95e2-4cf1-b107-aaff38e594ef` |

### 50.Support (`CNeOoenKFQuBPFLWHtun`)
| Stage | Stage ID |
|-------|----------|
| New | `ab774537-81ab-435b-85d5-fb964ecf66e9` |
| In Progress | `f0d281ef-8cb4-4b45-b99e-cd323ae2bf4a` |
| Waiting for Customer | `9392ccda-8966-45e1-b873-3a203386a377` |
| Closed | `f2f85fcd-f641-42e2-9261-bbcfea279acd` |
| DONE | `9991aff3-611a-4977-8ca0-1897a07a1ca9` |

### 60.Bugs (`rA8m8uol7unNfrpcf078`)
| Stage | Stage ID |
|-------|----------|
| New | `ccf3688a-6f85-4ff7-a8a4-181af3646dab` |
| In Progress | `6bf349a4-1b8e-4bb4-9ec1-c402f84064bf` |
| Fixed | `e83def4d-f3b4-4d2f-a34e-42f1b589b209` |
| DONE | `543db2f0-edf7-4e51-80e5-8887820a7659` |

### 70.Success (`yVIbif0IzYjsygwHrxXY`)
| Stage | Stage ID |
|-------|----------|
| New | `35a3d3b2-21a7-47a7-a018-37ecdd1175a9` |
| Nurturing (Feature Usage etc.) | `103509bc-accf-48cd-b73b-3f8386bff998` |
| Upselling (Apps or Services) | `22f0e836-39ca-48ca-b954-3caf214c39b5` |
| Renewals | `ebc6bd4c-e33d-4251-afc8-94de15a6dde8` |
| DONE | `03865f58-5ee2-49fe-8e4c-f2096ddf09c5` |

### 80.Churns (`QTummx4V26xs7x5VC6qX`)
| Stage | Stage ID |
|-------|----------|
| New | `c98ba2e1-c2ba-4611-8950-31c988d38346` |
| At Risk | `bec8dbb1-b6ef-4b4d-bca3-a93493c472ac` |
| Outreach Sent | `bcdfe5cd-def9-4739-bba5-2f6be381b836` |
| In Discussion | `d548732d-a236-44ed-b3e5-02bf477f5929` |
| Saved | `ad87a3df-f58d-4e8b-bdb1-84cb62b3fb2f` |
| Churned | `bb27ba76-7ab2-48a7-b586-505db8203c13` |

---

## How Agents Query Pipelines

**CRITICAL: When using `opportunities_search-opportunity`, ONLY pass these parameters:**
- `query_location_id` (REQUIRED — always `lN8UzS8LGKZTLQEr6vAM`)
- `query_pipeline_id` (to filter by pipeline)
- `query_pipeline_stage_id` (to filter by stage)
- `query_status` (open/won/lost/abandoned/all)
- `query_limit` (max results, default 20, max 100)
- `query_page` (pagination)

**NEVER pass `query_country`.** It causes a validation error. Do not include it even as empty string. Just omit it entirely.

**To get all opportunities in a pipeline:**
```
Tool: opportunities_search-opportunity
Params:
  query_location_id: "lN8UzS8LGKZTLQEr6vAM"
  query_pipeline_id: "<pipeline_id from table above>"
  query_status: "open"
```

**To get opportunities in a specific stage:**
```
Tool: opportunities_search-opportunity
Params:
  query_location_id: "lN8UzS8LGKZTLQEr6vAM"
  query_pipeline_id: "<pipeline_id>"
  query_pipeline_stage_id: "<stage_id from tables above>"
```

**To update an opportunity stage:**
```
Tool: opportunities_update-opportunity
Params:
  path_id: "<opportunity_id>"
  body_pipelineStageId: "<new_stage_id>"
  body_pipelineId: "<pipeline_id>"
```

---

## Access Rules

- Agents default to READ-ONLY (monitor pipelines, read contacts)
- WRITE access (updating opportunities, sending messages) requires NOVA awareness
- Never delete contacts or opportunities
- Never modify pipeline structure
- Rate limit: 100 requests per 10 seconds — agents must pace themselves
- Always use Location ID `lN8UzS8LGKZTLQEr6vAM` in queries

## Key Custom Fields

- `pay_status`: active / inactive / pending
- `payment_processor_current`: Stripe / SumUp / Square / Zettle / Other
- `payment_rate_current`: customer's current processing rate
- `payment_contract_end`: date or "month-to-month"
- `customer_tenure_months`: how long with NetronEats

## WhatsApp Integration

- Business number: +447736888993
- WhatsApp integrated into GHL SMS channel
- GHL auto-creates leads and contacts from WhatsApp messages
- Janet (GHL AI) is first contact, qualifies into 6 types

---
