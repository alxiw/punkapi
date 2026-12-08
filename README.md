# PunkAPI

A [FastAPI](https://github.com/fastapi/fastapi)-based **REST API** serving as a digital archive of BrewDog's DIY Dog beers. It provides a paginated catalog of all beers, with detailed information about each one, including its name, description, recipe, and image.

<img src="artwork.webp" alt="drawing" width="360"/>

## Explore

- **Web Interface (live frontend showcasing the API):** [https://punkapi.dev](https://punkapi.dev)
- **Interactive API Docs (Swagger UI):** [https://punkapi.dev/docs](https://punkapi.dev/docs)
- **OpenAPI Specification:** [https://punkapi.dev/api/v3/openapi.json](https://punkapi.dev/api/v3/openapi.json)
- **MCP Server (built on this API):** [https://github.com/alxiw/punkmcp](https://github.com/alxiw/punkmcp)

## Usage

### `https://punkapi.dev/api/v3/`

All endpoints below are relative to the base URL above.

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `beers?page={pagenumber}` | List all beers (paginated) |
| GET | `beers/{id}` | Get a single beer by its numeric id |
| GET | `beers/random` | Get a random beer |
| GET | `images/{filename}` | Get a beer's image |

#### `GET /beers`

Returns a paginated list of beers. 

**Required:** `page` (integer) – page number (e.g. `?page=1`). 

Supports the following optional query parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `per_page` | integer | Items per page, from `10` to `80` (default: `30`) |
| `beer_name` | string | Filter by name, use `_` instead of spaces (e.g. `punk_ipa`) |
| `ids` | string | Filter by ids, comma-separated (e.g. `1,5,42`) |
| `brewed_before` | string | Filter beers brewed earlier than the given date (`MM-YYYY` or `YYYY`) |
| `brewed_after` | string | Filter beers brewed later than the given date (`MM-YYYY` or `YYYY`) |
| `abv_gt` / `abv_lt` | number | Filter by ABV greater / less than the given value |
| `ibu_gt` / `ibu_lt` | number | Filter by IBU greater / less than the given value |
| `ebc_gt` / `ebc_lt` | number | Filter by EBC greater / less than the given value |
| `food` | string | Filter beers by food pairing |

#### `GET /beers/{id}`

Returns a single beer by its numeric id. Use the `id` field from the beer object.

#### `GET /beers/random`

Returns a randomly selected beer from the catalog.

#### `GET /images/{filename}`

Returns the image for a beer. The filename is **not** always a numeric id – use the value from the `image` field of the beer object as-is.

**Examples:** `images/001.png`, `images/336.png`, `images/keg.png`

> Use the exact filename from the response's `image` field when querying `/images/{filename}`. Keep in mind that filenames are not strictly numeric and may include names like `keg.png`.

### Example Response

`GET /beers/366` → `https://punkapi.dev/api/v3/beers/366`

<details>
<summary>Show JSON response</summary>
<br>

```json
{
	"id": 366,
	"name": "Lost Lager",
	"tagline": "Dry-Hopped Pilsner.",
	"first_brewed": "2018",
	"description": "A pilsner that combines the light, crisp and clean lager profile provided by Weihenstephan's house yeast, with the vibrant citrus and stonefruit aromas associated with new German hop Saphir. This lager is easy-going but has subtle depths; toast, hints of spice and a zesty lime marmalade character.",
	"image": "366.png",
	"abv": 4.7,
	"ibu": 37,
	"target_fg": 1006,
	"target_og": 1042,
	"ebc": 5,
	"srm": 3,
	"ph": 4.4,
	"attenuation_level": 86,
	"volume": {
		"value": 20,
		"unit": "litres"
	},
	"boil_volume": {
		"value": 25,
		"unit": "litres"
	},
	"method": {
		"mash_temp": [
			{
				"temp": {
					"value": 65,
					"unit": "celsius"
				},
				"duration": 65
			}
		],
		"fermentation": {
			"temp": {
				"value": 11,
				"unit": "celsius"
			}
		},
		"twist": "Amyloglucosidase: 1g"
	},
	"ingredients": {
		"malt": [
			{
				"name": "Pilsner Malt",
				"amount": {
					"value": 3.36,
					"unit": "kilograms"
				}
			},
			{
				"name": "Carapils Malt",
				"amount": {
					"value": 0.24,
					"unit": "kilograms"
				}
			}
		],
		"hops": [
			{
				"name": "Hallertauer Taurus",
				"amount": {
					"value": 8,
					"unit": "grams"
				},
				"add": "60",
				"attribute": "Bitter"
			},
			{
				"name": "Select Spalter",
				"amount": {
					"value": 15,
					"unit": "grams"
				},
				"add": "20",
				"attribute": "Flavour"
			},
			{
				"name": "Select Spalter",
				"amount": {
					"value": 15,
					"unit": "grams"
				},
				"add": "10",
				"attribute": "Aroma"
			},
			{
				"name": "Saphir",
				"amount": {
					"value": 30,
					"unit": "grams"
				},
				"add": "0",
				"attribute": "Aroma"
			},
			{
				"name": "Saphir",
				"amount": {
					"value": 30,
					"unit": "grams"
				},
				"add": "Dry Hop",
				"attribute": "Aroma"
			}
		],
		"yeast": "W34/70"
	},
	"food_pairing": [
		"Vietnamese Pho",
		"Buffalo Chicken Wings",
		"Sashimi"
	],
	"brewers_tips": "Temperature control is extremely important for Lager, fermentation temperature around 10-12°C and a maturation period of 3-4 weeks at 1.5-2°C is ideal.",
	"contributed_by": "Alexander Ivanovsky <alxiw>"
}
```

</details>

## How It Works

The catalog data is parsed directly from BrewDog's [DIY Dog](https://brewdogmedia.s3.eu-west-2.amazonaws.com/docs/2019+DIY+DOG+-+V8.pdf) PDF and structured as localized JSON records and PNG assets. The service runs on [FastAPI](https://github.com/fastapi/fastapi), providing fast, asynchronous access and filtering over this static dataset.

## Architecture

PunkAPI is a stateless, read-only REST API built with [FastAPI](https://github.com/fastapi/fastapi), [Pydantic](https://docs.pydantic.dev/), and [Uvicorn](https://www.uvicorn.org/). Instead of an external database, the entire catalog is loaded from static JSON files into memory at startup, enabling low-latency filtering and pagination with minimal infrastructure overhead.

### Request Flow

```mermaid
flowchart LR
    Client["Client"] --> App["FastAPI App<br/>(main.py)"]
    App --> Router["API Router<br/>(service/router.py)"]
    Router --> Handlers["Endpoint Handlers<br/>(service/api/)"]
    Handlers -->|"/beers/*"| Repo["Repository<br/>(repository/repository.py)"]
    Handlers -->|"/images/*"| Img["PNG Assets<br/>(img/)"]
    Repo --> DAO["DAO & Filter Pipeline<br/>(repository/dao/)"]
    DAO --> Utils["Match & Date Utils<br/>(repository/utils/)"]
    Repo -.->|"loaded at startup"| Loader["JSON Loader<br/>(db/database.py)"]
    Loader -.-> Data["JSON Catalog<br/>(data/)"]
```

### Project Structure

```text
.
├── main.py                  # FastAPI app, CORS, exception handlers, /api/v3 root
├── service/
│   ├── router.py            # Route registration under /api/v3
│   └── api/
│       ├── beers.py         # Query validation (BeersSchema), filtering & pagination
│       ├── beer.py          # Single beer lookup by ID
│       ├── random.py        # Random beer selection
│       └── image.py         # Static PNG serving with extension validation
├── repository/
│   ├── repository.py        # In-memory dataset access (full_db & sorted_db)
│   ├── dao/
│   │   ├── dao.py           # ID lookup and composable filter pipeline
│   │   └── filters.py       # Curried filter predicates (ABV, IBU, EBC, dates, etc.)
│   └── utils/
│       ├── curry.py         # Currying decorator for filter composition
│       ├── date.py          # Date parsing (MM/YYYY, MM-YYYY, YYYY) & comparisons
│       └── string.py        # Substring and regex-based fuzzy string matching
├── db/
│   ├── database.py          # Startup loader reading JSON records from data/
│   └── schema.json          # JSON Schema describing a beer record
├── data/                    # 415 beer records (001.json – 415.json)
├── img/                     # 327 PNG bottle, can, keg, and cask images
├── Dockerfile               # python:3.13-slim container image
└── docker-compose.yml       # Local & VPS container configuration
```

### Key Layers

- **Application Entrypoint (`main.py`)** – Configures the FastAPI instance, OpenAPI schema (`/api/v3/openapi.json`), Swagger UI (`/docs`), read-only CORS middleware (`GET` only), unified JSON error handlers, and the `/api/v3` health/metadata endpoint.
- **Service Layer (`service/`)** – Maps HTTP routes and validates incoming parameters. Query parameters for `/beers` are validated through Pydantic's `BeersSchema` (bounds on `page`/`per_page` and regex patterns for `ids` and date filters), while `/images/{filename}` validates the `.png` extension and streams files directly via `FileResponse`.
- **Repository & DAO Layer (`repository/`)** – Loads all beer records into memory on module import (including a copy pre-sorted by `id`). Multi-parameter filtering in `dao.py` composes curried filter functions from `filters.py` via `functools.reduce`; unused filters (`None`) act as pass-through no-ops.
- **Data Layer (`db/`, `data/`, `img/`)** – Stores each beer as a standalone JSON file conforming to `db/schema.json`. `db/database.py` loads the directory once using `OrderedDict` to preserve field ordering, while `img/` stores static PNG assets served directly on demand.

## Docker

You can run PunkAPI locally from source or using the prebuilt image published to GitHub Container Registry (`ghcr.io/alxiw/punkapi`).

### Local Setup

Create the shared Docker network once (required by `docker-compose.yml`), then build and start the container:

```bash
docker network create punknet
docker compose up -d --build
```

Once running, the API is available at `http://127.0.0.1:8000/api/v3` and interactive Swagger docs at `http://127.0.0.1:8000/docs`.

### Shared Network (`punknet`)

The service joins an external bridge network named `punknet` with the container and service name `punkapi`. Other containers connected to `punknet` (e.g. [`punkvue`](https://github.com/alxiw/punkvue) and [`punkmcp`](https://github.com/alxiw/punkmcp)) can reach the API directly inside Docker at `http://punkapi:8000`.

To connect another Compose project to the same network, add `punknet` to its `docker-compose.yml`:

```yaml
services:
  app:
    networks:
      - punknet

networks:
  punknet:
    external: true
```

## Background

Following the deprecation of [PunkAPI v2](https://github.com/sammdec/punkapi) in 2024, this project picked up the torch to carry the initiative forward. [PunkAPI v3](https://github.com/alxiw/punkapi) is the direct continuation and modernization of the concept, rebuilt from scratch with modern tooling.

It incorporates the latest data from the [DIY Dog v8](https://brewdogmedia.s3.eu-west-2.amazonaws.com/docs/2019+DIY+DOG+-+V8.pdf) catalog – featuring all 415 beers with thoroughly reorganized JSON schemas, enhanced metadata, and complete imagery. Version 3 honors its predecessor's legacy while marking a new, actively maintained era.

<details>
<summary>List of all 415 beers</summary>
<br>

* [x] 001 – Punk IPA 2007 – 2010
* [x] 002 – Punk IPA 2010 – current
* [x] 003 – The Physics
* [x] 004 – Riptide
* [x] 005 – Hop Rocker  
* [x] 006 – Paradox Islay
* [x] 007 – Paradox Jura
* [x] 008 – Peroxide Punk
* [x] 009 – Hype
* [x] 010 – Buzz
* [x] 011 – Edge
* [x] 012 – Storm
* [x] 013 – Cult Lager
* [x] 014 – Trashy Blonde
* [x] 015 – Original Dogma (Née Speedball)
* [x] 016 – AB:03
* [x] 017 – Zeitgeist
* [x] 018 – Bad Pixie
* [x] 019 – Chaos Theory
* [x] 020 – Zephyr
* [x] 021 – Coffee Imperial Stout
* [x] 022 – Devine Rebel
* [x] 023 – 77 Lager
* [x] 024 – Atlantic IPA
* [x] 025 – How To Disappear Completely
* [x] 026 – 5AM Saint
* [x] 027 – Tokyo Rising Sun Highland
* [x] 028 – Tokyo Rising Sun Lowland
* [x] 029 – Tokyo*
* [x] 030 – Punk Monk
* [x] 031 – Bashah
* [x] 032 – Nanny State
* [x] 033 – Tactical Nuclear Penguin
* [x] 034 – Eurotrash
* [x] 035 – Movember
* [x] 036 – Black Dog
* [x] 037 – Hardcore IPA
* [x] 038 – Sink The Bismarck!
* [x] 039 – Alpha Dog
* [x] 040 – Skull Candy
* [x] 041 – AB:01
* [x] 042 – AB:07
* [x] 043 – Prototype 27
* [x] 044 – TM10
* [x] 045 – AB:02
* [x] 046 – Hardkogt IPA
* [x] 047 – AB:04
* [x] 048 – Alice Porter
* [x] 049 – Santa Paws
* [x] 050 – AB:09
* [x] 051 – Black Tokyo Horizon
* [x] 052 – AB:05
* [x] 053 – Hello My Name Is Ingrid
* [x] 054 – IPA Is Dead: Bramling X
* [x] 055 – IPA Is Dead: Citra
* [x] 056 – IPA Is Dead: Nelson Sauvin
* [x] 057 – IPA Is Dead: Sorachi Ace
* [x] 058 – Avery Brown Dredge
* [x] 059 – Growler
* [x] 060 – Rabiator
* [x] 061 – AB:06
* [x] 062 – Juniper Wheat Beer
* [x] 063 – The End Of History
* [x] 064 – Hops Kill Nazis
* [x] 065 – Mr. Miyagi's Wasabi Stout
* [x] 066 – Sunk Punk
* [x] 067 – AB:10
* [x] 068 – AB:18
* [x] 069 – Old World India Pale Ale
* [x] 070 – Old World Russian Imperial Stout
* [x] 071 – Lost Dog
* [x] 072 – AB:08
* [x] 073 – Sunmaid Stout
* [x] 074 – Shareholder Brew: Black IPA
* [x] 075 – AB:13
* [x] 076 – IPA Is Dead: Simcoe
* [x] 077 – Libertine Porter
* [x] 078 – Mixtape 8
* [x] 079 – Bitch Please
* [x] 080 – IPA Is Dead: Challenger
* [x] 081 – IPA Is Dead: Galaxy
* [x] 082 – IPA Is Dead: HBC 369
* [x] 083 – IPA Is Dead: Motueka
* [x] 084 – Dead Pony Club
* [x] 085 – Libertine Black Ale
* [x] 086 – Anarchist Alchemist
* [x] 087 – Dog A
* [x] 088 – Hunter Foundation Pale Ale
* [x] 089 – AB:19
* [x] 090 – Jack Hammer
* [x] 091 – Never Mind The Anabolics
* [x] 092 – San Diego Scotch Ale
* [x] 093 – AB:12
* [x] 094 – White Noise
* [x] 095 – International Arms Race
* [x] 096 – AB:11
* [x] 097 – Hello My Name Is Beastie
* [x] 098 – Dog Fight
* [x] 099 – Hoppy Christmas
* [x] 100 – Black Eyed King Imp
* [x] 101 – Cocoa Psycho
* [x] 102 – Nuns With Guns
* [x] 103 – Catherine's Pony
* [x] 104 – IPA Is Dead: Amarillo
* [x] 105 – Lichtenstein Pale Ale
* [x] 106 – AB:14
* [x] 107 – IPA Is Dead: Dana
* [x] 108 – IPA Is Dead: El Dorado
* [x] 109 – IPA Is Dead: Goldings
* [x] 110 – IPA Is Dead: Waimea
* [x] 111 – Vagabond Pilsner
* [x] 112 – AB:15
* [x] 113 – Bracken's Porter
* [x] 114 – Fake Lager
* [x] 115 – 10 Heads High
* [x] 116 – Vice Bier
* [x] 117 – Misspent Youth
* [x] 118 – #Mashtag 2013
* [x] 119 – Dog B
* [x] 120 – Electric India
* [x] 121 – Dog Wired
* [x] 122 – Hello My Name Is Mette-Marit
* [x] 123 – Everyday Anarchy
* [x] 124 – Black Jacques
* [x] 125 – Blitz Berliner Weisse
* [x] 126 – Dogma
* [x] 127 – Hello My Name Is Sonja
* [x] 128 – Shipwrecker Circus
* [x] 129 – Dead Metaphor
* [x] 130 – Baby Dogma
* [x] 131 – Unleash The Yeast: American Ale
* [x] 132 – Unleash The Yeast: Bavarian Weizen
* [x] 133 – Unleash The Yeast: Belgian Trappist
* [x] 134 – Unleash The Yeast: Pilsen Lager
* [x] 135 – IPA Is Dead: Vic Secret
* [x] 136 – Brixton Porter
* [x] 137 – Prototype Challenge: Hobo Pop
* [x] 138 – Prototype Challenge: Interstellar
* [x] 139 – Prototype Challenge: Moshi Moshi 15
* [x] 140 – Black Eye Joe
* [x] 141 – Lumberjack Stout
* [x] 142 – Clown King
* [x] 143 – Hello My Name Is Vladimir
* [x] 144 – Bourbon Baby
* [x] 145 – AB:16
* [x] 146 – Comet
* [x] 147 – HBC 366 IPA
* [x] 148 – Kohatu
* [x] 149 – Hello My Name Is Zé
* [x] 150 – Alpha Pop
* [x] 151 – Jasmine IPA
* [x] 152 – #Mashtag 2014
* [x] 153 – Dog C
* [x] 154 – Hello My Name Is Päivi
* [x] 155 – Vote Sepp
* [x] 156 – Magic Stone Dog
* [x] 157 – Russian Doll: Barley Wine
* [x] 158 – Sub Hop
* [x] 159 – U-Boat
* [x] 160 – American Wheat
* [x] 161 – Cap Dog
* [x] 162 – Russian Doll: Double IPA
* [x] 163 – Russian Doll: India Pale Ale
* [x] 164 – Russian Doll: Pale
* [x] 165 – This.Is.Lager.
* [x] 166 – India Pale Weizen
* [x] 167 – AB:17
* [x] 168 – Konnichiwa Kitsune
* [x] 169 – Prototype Challenge: All Day Long
* [x] 170 – Prototype Challenge: Hop Fiction
* [x] 171 – Prototype Challenge: Vagabond Pale Ale
* [x] 172 – Black Eyed King Imp Vietnamese Coffee Edition
* [x] 173 – Shareholder Brew: Bounty Hunter
* [x] 174 – Restorative Beverage For Invalids And Convalescents
* [x] 175 – Prototype Challenge: Stereo Wolf Stout
* [x] 176 – B-Sides: Sunshine On Rye
* [x] 177 – B-Sides: Bowman’s Beard
* [x] 178 – Hello My Name Is Little Ingrid
* [x] 179 – IPA Is Dead: Chinook
* [x] 180 – IPA Is Dead: Ella
* [x] 181 – IPA Is Dead: Mandarina Bavaria
* [x] 182 – IPA Is Dead: Pioneer
* [x] 183 – Born To Die
* [x] 184 – B-Sides: Melon And Cucumber IPA
* [x] 185 – B-Sides: Sorachi Bitter
* [x] 186 – B-Sides: Truffle And Chocolate Stout
* [x] 187 – B-Sides: Hoppy Saison
* [x] 188 – B-Sides: Whisky Sour
* [x] 189 – B-Sides: Spiced Cherry Sour
* [x] 190 – B-Sides: Deaf Mermaid
* [x] 191 – #Mashtag 2015
* [x] 192 – Dog D
* [x] 193 – Hinterland
* [x] 194 – Peach Therapy
* [x] 195 – Hello My Name Is Holy Moose
* [x] 196 – Lizard Bride
* [x] 197 – B-Sides: Mango Gose
* [x] 198 – Candy Kaiser
* [x] 199 – Pumpkin King
* [x] 200 – B-Sides: Baby Saison
* [x] 201 – B-Sides: Morag's Mojito
* [x] 202 – B-Sides: Orange Blossom
* [x] 203 – Doodlebug
* [x] 204 – No Label
* [x] 205 – B-Sides: Rhubarb Saison
* [x] 206 – Prototype Challenge: India Session Lager
* [x] 207 – Prototype Challenge: Hopped-Up Brown Ale
* [x] 208 – Albino Squid Assassin
* [x] 209 – B-Sides: Berliner Weisse With Raspberries And Rhubarb
* [x] 210 – Arcade Nation
* [x] 211 – Elvis Juice V2.0
* [x] 212 – B-Sides: Berliner Weisse With Hunter Yuzu
* [x] 213 – B-Sides: Cascade, Centennial & Willamette IPA
* [x] 214 – B-Sides: Single Hop Enigma IPA
* [x] 215 – Jet Black Heart
* [x] 216 – Ace Of Simcoe
* [x] 217 – Ship Wreck
* [x] 218 – Monk Hammer
* [x] 219 – Prototype Pils 2.0
* [x] 220 – Blitz Series
* [x] 221 – Dog E
* [x] 222 – Barrel Aged Hinterland
* [x] 223 – AB:20
* [x] 224 – Barrel Aged Albino Squid Assassin
* [x] 225 – Kingpin
* [x] 226 – Paradox Islay
* [x] 227 – Ace Of Chinook
* [x] 228 – #Mashtag 2016
* [x] 229 – Neon Overlord
* [x] 230 – Black Hammer
* [x] 231 – Ace Of Citra
* [x] 232 – Chili Hammer
* [x] 233 – Ace Of Equinox
* [x] 234 – Rye Hammer
* [x] 235 – BrewDog Vs Beavertown
* [x] 236 – Prototype Helles
* [x] 237 – Mango And Chili Barley Wine
* [x] 238 – Science IPA
* [x] 239 – Honey And Lemon Blitz
* [x] 240 – Blitz Saison
* [x] 241 – Hello My Name Is Ingrid 2016
* [x] 242 – Crew Brew
* [x] 243 – Gin Blitz
* [x] 244 – AB:21
* [x] 245 – Beatnik
* [x] 246 – Casino Rye Ale
* [x] 247 – Self Assembly Pope
* [x] 248 – Twin Atlantic
* [x] 249 – Hop Shot
* [x] 250 – Small Batch: Rye IPA
* [x] 251 – Small Batch: Sorachi Ace Session
* [x] 252 – Small Batch: Dortmunder
* [x] 253 – Small Batch: 90 Shilling
* [x] 254 – Small Batch: Kellerbier
* [x] 255 – Small Batch: Tripel
* [x] 256 – Small Batch: Vermont IPA
* [x] 257 – Semi Skimmed Occultist
* [x] 258 – Paradox Rye
* [x] 259 – Tropic Thunder
* [x] 260 – New England IPA
* [x] 261 – Small Batch: Nitro Breakfast Stout
* [x] 262 – Small Batch: Vermont IPA V2.0
* [x] 263 – Small Batch: Mandarina Lager 
* [x] 264 – Small Batch: East Coast Crush
* [x] 265 – Pump Action Poet
* [x] 266 – Small Batch: Lemon Meringue Pie 
* [x] 267 – AB:22
* [x] 268 – Hazy Jane
* [x] 269 – Small Batch: Imperial Pale Weizen
* [x] 270 – Blonde Export Stout
* [x] 271 – Small Batch: Cranachan Cream Ale
* [x] 272 – Small Batch: Spelt & Honey Saison
* [x] 273 – Prototype Double IPA
* [x] 274 – Prototype Black Rye IPA
* [x] 275 – Sidewalk Shark
* [x] 276 – Nine To Five Wizard
* [x] 277 – Prototype Blonde Ale
* [x] 278 – AB:23
* [x] 279 – Slot Machine
* [x] 280 – Make Earth Great Again
* [x] 281 – Homicidal Puppet Help Desk
* [x] 282 – Pina Colada Sidewalk Shark
* [x] 283 – AB:24
* [x] 284 – Hello My Name Is Helga
* [x] 285 – Hello My Name Is Sari
* [x] 286 – Hello My Name Is Aune
* [x] 287 – Hello My Name Is Marianne
* [x] 288 – Hello My Name Is Agnetha
* [x] 289 – Hello My Name Is Lieke
* [x] 290 – Hello My Name Is Niamh
* [x] 291 – Hello My Name Is Sofia
* [x] 292 – Hello My Name Is Maria
* [x] 293 – I Wanna Be Your Dog
* [x] 294 – Opaque Jake
* [x] 295 – Choco Libre
* [x] 296 – Off-Duty Alien
* [x] 297 – East Of Vermont
* [x] 298 – Declassified Demi-God
* [x] 299 – Raspberry Popsicle Parade
* [x] 300 – Indie Pale Ale
* [x] 301 – Small Batch: Dry-Hopped Pilsner
* [x] 302 – Hazy Jane (Bourbon Barrel-Aged)
* [x] 303 – Hazy Jane (Rye Barrel-Aged)
* [x] 304 – Karma Cloud
* [x] 305 – Native Son
* [x] 306 – AB:25
* [x] 307 – Kamikaze Knitting Club
* [x] 308 – Very Big Moose
* [x] 309 – Paradox Grain 2018
* [x] 310 – Clockwork Tangerine
* [x] 311 – Sonic Boom
* [x] 312 – Dog G
* [x] 313 – Mallow Mafia BrewDog Vs Amundsen
* [x] 314 – Manic Mango BrewDog Vs Brewski
* [x] 315 – Baltic Fleet BrewDog Vs Bevog
* [x] 316 – SOS (May Day!) BrewDog Vs Brlo
* [x] 317 – Al Adjore! BrewDog Vs Lapir Ata
* [x] 318 – Neverland BrewDog Vs Oedipus
* [x] 319 – Grano Giusto BrewDog Vs Birrificio Italiano
* [x] 320 – King Of Eights
* [x] 321 – Jinx Pale Ale
* [x] 322 – Jet Trash
* [x] 323 – Interstate Vienna Lager
* [x] 324 – Fools Gold Dortmunder Lager
* [x] 325 – Zipcode
* [x] 326 – The Emperors Blue Clothes (BD vs People Like Us)
* [x] 327 – Fanzine: Zephyr Citrus Tart
* [x] 328 – Small Batch: Tangerine Zephyr
* [x] 329 – Cybernaut
* [x] 330 – BA ASA Barrel #132
* [x] 331 – Fanzine: Lime Zephyr V2
* [x] 332 – Eight Bit (AGM Guest Collab)
* [x] 333 – Fanzine: Nebula
* [x] 334 – Small Batch: Lemon Zephyr
* [x] 335 – Fanzine: Pulp Patriot
* [x] 336 – Fanzine: Ten Ton Truck Espresso
* [x] 337 – Small Batch: Blueberry Zephyr
* [x] 338 – Fanzine: Hopshop
* [x] 339 – Zulu Time (BD vs La Goutte d'Or)
* [x] 340 – Fanzine: Origami Orangutan
* [x] 341 – Fanzine: King of Eights V2
* [x] 342 – Sonic Boom V2
* [x] 343 – Fanzine: Raspberry Rivet
* [x] 344 – Fanzine: Zephyr Piña Colada
* [x] 345 – Fanzine: Vinyl Vigilante
* [x] 346 – Fanzine: Jet Trash V2
* [x] 347 – Fanzine: Technicolour Black
* [x] 348 – Fanzine: King of Eights V3
* [x] 349 – Fanzine: Pulp Patriot V2 Double Dry-Hop
* [x] 350 – Radio Zombie Phone In
* [x] 351 – Mashtag 2018
* [x] 352 – Beatnik
* [x] 353 – Fanzine: Lime Zephyr V2
* [x] 354 – Fanzine: Ten Ton Truck Vietnamese Coffee
* [x] 355 – Born To Die 13/09/18
* [x] 356 – Small Screen Hero
* [x] 357 – Quench Quake
* [x] 358 – Hop Fiction
* [x] 359 – Fanzine: Coin-Op Kaiser
* [x] 360 – Fanzine: Heist Monkey
* [x] 361 – King Of Eights V4 (German Hop Edition)
* [x] 362 – Alter Ego
* [x] 363 – Fanzine: Ten Ton Truck Black Forest
* [x] 364 – Raspberry Blitz
* [x] 365 – Sonic Boom V3
* [x] 366 – Lost Lager
* [x] 367 – Fanzine: Opaque Jake V2
* [x] 368 – Fanzine: Scarlet Fever
* [x] 369 – Fanzine: Mind Game
* [x] 370 – Fanzine: Brutalist
* [x] 371 – Fanzine: Flux Factory
* [x] 372 – Fanzine: Totem
* [x] 373 – Fanzine: Dogtoberfest
* [x] 374 – Straight Up
* [x] 375 – Paradox Uncle Duke's (Barrel Aged)
* [x] 376 – Fanzine: Red & Dead
* [x] 377 – Fanzine: Vermont Vampire
* [x] 378 – Rogue Element
* [x] 379 – Fanzine: Closed Circuit
* [x] 380 – Fanzine: Sea Weasel Shanty
* [x] 381 – Get Out Claus
* [x] 382 – Mistletoe Mafia
* [x] 383 – Fanzine: Caramel Carousel
* [x] 384 – Fanzine: Clouded Clarity
* [x] 385 – Fanzine: Double Agent
* [x] 386 – Ten Ton Truck (Christmas Edition)
* [x] 387 – Radio Zombie Phone In (Barrel Aged)
* [x] 388 – Fanzine: Passionista
* [x] 389 – Fanzine: Mallow Martian
* [x] 390 – Tokyo Death (vs Northern Monk)
* [x] 391 – Fanzine: Sticky Black
* [x] 392 – Fanzine: Porridge Head
* [x] 393 – Pulp Patriot V3
* [x] 394 – Half Eagle 2.7%
* [x] 395 – Two Way Street (BD vs Brygghuset Finn)
* [x] 396 – Fight Club
* [x] 397 – Paradox Islay
* [x] 398 – Deep Slumber (BrewDog vs Buxton)
* [x] 399 – Zombie Cake
* [x] 400 – Dog H
* [x] 401 – Mangopolis
* [x] 402 – Baltic Bandit
* [x] 403 – Transatlantic Telegram
* [x] 404 – Fanzine: Bounty Hunter
* [x] 405 – Prime Time
* [x] 406 – Cosmic Crush Cherry
* [x] 407 – Cosmic Crush Quince
* [x] 408 – Cosmic Crush Peach
* [x] 409 – Cosmic Crush Tropical
* [x] 410 – Cosmic Crush Raspberry
* [x] 411 – Funk X Punk
* [x] 412 – Moru
* [x] 413 – Electric Blue
* [x] 414 – Gooseberry Fool
* [x] 415 – Aplomb Bomb

</details>

## License

[MIT](LICENSE) © [alxiw](https://github.com/alxiw)
