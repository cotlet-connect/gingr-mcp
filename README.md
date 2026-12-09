# Gingr API integration and MCP server: connect Gingr to ChatGPT, Claude and any AI agent

**Gingr API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Gingr account.** Gingr has no official MCP server and no ChatGPT or Claude app; it has an API that an admin turns on with a key in the dashboard (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Gingr account to any AI agent, so you ask in plain words and the AI helps you check expiring vaccines, build today's arrivals list, find missing report cards and spot deposits that do not add up.

## What you can ask

> List dogs booked in the next 14 days whose rabies or other immunizations expire or are missing, with the owner and the reservation date, and draft a reminder for each.

> List today's expected arrivals and departures with each dog's feeding and medication notes and any alert, so the front desk has one list.

> Which dogs in daycare or boarding today have no report card or no photo yet? List them by name so staff can finish before pickup.

> List online reservation requests older than 4 hours that are not confirmed, with dates, dog and owner, so I can confirm or decline them.

> Prepare tomorrow's medication list by dog, dose and time, and the feeding changes for boarders. Change nothing.

## What owners and managers of dog boarding, daycare and grooming facilities ask their AI to do in Gingr

From owners and managers of dog boarding, daycare and grooming facilities' posts on Reddit, forums, review sites and the Gingr help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Vaccines expiring this month | "List dogs booked in the next 14 days whose rabies or other immunizations expire or are missing, with the owner and the reservation date, and draft a reminder for each." | Daily |
| Today's arrivals and check-ins | "List today's expected arrivals and departures with each dog's feeding and medication notes and any alert, so the front desk has one list." | Daily |
| Report cards and photos not done | "Which dogs in daycare or boarding today have no report card or no photo yet? List them by name so staff can finish before pickup." | Daily |
| Reservation requests waiting for an answer | "List online reservation requests older than 4 hours that are not confirmed, with dates, dog and owner, so I can confirm or decline them." | Daily |
| Medication and feeding list for tomorrow | "Prepare tomorrow's medication list by dog, dose and time, and the feeding changes for boarders. Change nothing." | When you ask |
| Deposits and payments that do not add up | "List reservations from this week where a deposit was charged and the balance is still open, or where a card was charged twice. Send nothing." | When you ask |
| Texts that clients did not receive | "List clients opted in to texts whose last reminder or message shows as failed or has no reply since the reservation started." | When you ask |
| Reservation data to my sheet or other tools | "Put every boarding and daycare reservation for next month in a sheet with dog, owner, dates, services and total." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Gingr API

Gingr has a REST API that reads and writes bookings, pets, owners, invoices and payments; an admin creates the key in the admin dashboard under Settings, Integrations, API Keys (checked 27 Nov 2026). Docs: https://docs.gingr.io/documentation . Cotlet.dev needs no API key: your AI agent works in your own signed-in Gingr account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Gingr tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"gingr":{"command":"uvx","args":["gingr-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t gingr-mcp .
docker run -i --rm -e COTLET_API_KEY gingr-mcp
```

Tools: `gingr_guide`, `gingr_status`, `gingr_open`, `gingr_read`, `gingr_click`, `gingr_type`, `gingr_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install gingr-mcp        # or run it once: uvx gingr-mcp connect
gingr-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 gingr_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 gingr_agent.py status    # is Gingr ready in your Cotlet.dev account
python3 gingr_agent.py guide     # Gingr screens and sign-in link
python3 gingr_agent.py read      # open Gingr, read the page, close the browser
python3 gingr_agent.py tools     # list Cotlet.dev tools
python3 gingr_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Gingr

These are real jobs Gingr users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Gingr account.

### Vaccines and report cards

#### Can ChatGPT or Claude check vaccines in Gingr and list dogs booked soon whose rabies or other immunizations expire or are missing?

Yes. Gingr has immunization reminders and an Expired Vaccinations report on its own. With Cotlet, ChatGPT or Claude reads immunization dates for dogs booked in the next 14 days, lists the owner and reservation date and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List dogs booked in the next 14 days whose rabies or other immunizations expire or are missing, with owner and reservation date, and draft a reminder for each."

As an API endpoint: Yes. Save the vaccine check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list of dogs to chase.

#### Which dogs in daycare or boarding today have no report card or photo yet in Gingr?

Yes. With Cotlet, ChatGPT or Claude opens the dogs in your signed-in Gingr account, checks which have no report card or no photo today and lists them by name, so staff can finish before pickup. It changes nothing in Gingr.

Ask your agent: "Which dogs in daycare or boarding today have no report card or no photo yet in Gingr? List them by name so staff can finish before pickup."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier to send the list to the front desk.

### Arrivals and requests

#### Can AI build one list of today's arrivals and departures in Gingr with feeding and medication notes and alerts?

Yes. Gingr has Quick Check-In for each reservation. With Cotlet, ChatGPT or Claude reads today's reservations in your signed-in Gingr account and gives the front desk one list of arrivals and departures with each dog's feeding notes, medication notes and alerts.

Ask your agent: "List today's expected arrivals and departures in Gingr with each dog's feeding and medication notes and any alert, so the front desk has one list."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it at 6 am from n8n, Make or Zapier to get it in your inbox.

#### Can AI list online reservation requests in Gingr that have waited more than a few hours so I can confirm or decline them?

Yes. With Cotlet, ChatGPT or Claude lists the online reservation requests in your Gingr account that are older than 4 hours and not confirmed, with dates, dog and owner. Confirming or declining a request waits until you say yes.

Ask your agent: "List online reservation requests in Gingr older than 4 hours that are not confirmed, with dates, dog and owner, so I can confirm or decline them."

As an API endpoint: Yes. Save the request list as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier to get an alert when one has waited too long.

#### Can AI prepare tomorrow's medication list and feeding changes for boarders in Gingr?

Yes. Gingr has a Medication report. With Cotlet, ChatGPT or Claude reads it for tomorrow in your signed-in Gingr account and gives you a list by dog, dose and time, plus the feeding changes for boarders. It changes nothing in Gingr.

Ask your agent: "Prepare tomorrow's medication list from Gingr by dog, dose and time, and the feeding changes for boarders. Change nothing."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to print or email it for the morning shift.

### Payments and messages

#### Can AI find reservations in Gingr where a deposit or payment does not add up?

Yes. With Cotlet, ChatGPT or Claude reads the transactions in your signed-in Gingr account and lists this week's reservations where a deposit was charged and the balance is still open, or a card was charged twice. It charges and sends nothing.

Ask your agent: "List Gingr reservations from this week where a deposit was charged and the balance is still open, or where a card was charged twice. Send nothing."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get the flagged reservations by email.

#### Can AI find clients in Gingr who did not receive our texts or reminders?

Partly. With Cotlet, ChatGPT or Claude reads the message history in your signed-in Gingr account and lists clients opted in to texts whose last reminder shows as failed or who have not replied since the reservation started. It cannot see whether a text reached the client's phone. What it can see is what Gingr's screens show.

Ask your agent: "List Gingr clients opted in to texts whose last reminder or message shows as failed or has no reply since the reservation started."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list of clients to call.

### Reports and sheets

#### How do I get next month's Gingr boarding and daycare reservations into a Google Sheet?

Yes. Gingr has an API you turn on yourself, but it needs a developer and has no Zapier app. With Cotlet, ChatGPT or Claude reads next month's reservations in your Gingr account and adds one row each with dog, owner, dates, services and total. Nothing is added until you say yes.

Ask your agent: "Put every Gingr boarding and daycare reservation for next month in my Google Sheet with dog, owner, dates, services and total."

As an API endpoint: Yes. Save the reservation read as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to keep the sheet up to date.

## Questions from Gingr users

**Does Gingr have an API?**

Yes. Gingr has a REST API that reads and writes bookings, pets, owners, invoices and payments; an admin creates the key in the admin dashboard under Settings, Integrations, API Keys; the developer docs are at https://docs.gingr.io/documentation (checked 27 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Gingr account.

**How do I connect Gingr to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Gingr once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Gingr API key.

**Is there a way to use Claude with Gingr?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Gingr account.

**Is there a Gingr MCP server?**

Gingr has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Gingr account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Gingr have an API or MCP server I can use for my daycare?**

Gingr has an API you can turn on yourself (keys in the admin dashboard) and no official MCP server (checked 27 Nov 2026). Cotlet.dev works in your Gingr account in a browser, with no key and no developer.

**Can ChatGPT or Claude check vaccines in Gingr?**

Yes, it can read immunization dates and the Expired Vaccinations view and list dogs to chase. Sending reminders waits for your approval.

## Find it on

- [Gingr on Cotlet.dev](https://cotlet.dev/integrations/mcp/gingr?utm_source=github&utm_medium=readme&utm_campaign=gingr&utm_content=find)
- [PyPI package gingr-mcp](https://pypi.org/project/gingr-mcp/)
- [Odel](https://odel.app/modules/cotlet/gingr)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/gingr/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/gingr?utm_source=github&utm_medium=readme&utm_campaign=gingr

Start free: https://cotlet.dev/signup?app=gingr&utm_source=github&utm_medium=readme&utm_campaign=gingr
