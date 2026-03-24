# GEO Optimization for Hotels & Hospitality: Rank Your Property in AI Search

JSON-LD schema markup, structured data, and location enrichment to make hotels, rooms, and hospitality businesses visible in ChatGPT, Perplexity, Google AI Overviews, and other AI-powered search engines. Increase your AI visibility and get cited in AI-generated answers.

> **GEO** (Generative Engine Optimization) is how you optimize content for AI search engines, the same way SEO optimizes for Google. This guide covers both: traditional structured data for search engines today, and AI citation optimization for generative search tomorrow.

## Quick Start

Add this JSON-LD to your hotel's website and you're immediately discoverable by AI search engines:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Hotel",
  "name": "Hotel Amsterdam Central",
  "url": "https://www.hotelamsterdamcentral.com",
  "telephone": "+31 20 123 4567",
  "email": "reservations@hotelamsterdamcentral.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Prins Hendrikkade 33",
    "addressLocality": "Amsterdam",
    "addressRegion": "North Holland",
    "postalCode": "1012 TM",
    "addressCountry": "NL"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 52.3787,
    "longitude": 4.9010
  },
  "description": "Luxury 4-star hotel overlooking Amsterdam Central Station with spa, rooftop bar, and canal views. Pet-friendly, 149 rooms, conference facilities.",
  "image": "https://www.hotelamsterdamcentral.com/images/hotel-exterior.jpg",
  "priceRange": "EUR150-350",
  "starRating": {
    "@type": "Rating",
    "ratingValue": 4.5,
    "bestRating": 5,
    "worstRating": 1
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": 4.5,
    "reviewCount": 823,
    "bestRating": 5,
    "worstRating": 1
  },
  "checkinTime": "15:00",
  "checkoutTime": "11:00",
  "amenityFeature": [
    {"@type": "Text", "name": "Free WiFi"},
    {"@type": "Text", "name": "Swimming Pool"},
    {"@type": "Text", "name": "Spa"},
    {"@type": "Text", "name": "Restaurant"},
    {"@type": "Text", "name": "Gym"},
    {"@type": "Text", "name": "Parking"}
  ],
  "petsAllowed": true,
  "offers": {
    "@type": "Offer",
    "url": "https://www.hotelamsterdamcentral.com/book",
    "priceCurrency": "EUR",
    "price": "200"
  }
}
</script>
```

Want the full version with location scores, POIs, nearby attractions, and room types? See the [complete hotel schema](./schema-examples/hotel-property.json).

Full [checklist](./checklist.md) to verify your setup.

## How People Search for Hotels Through AI

Users are asking AI engines increasingly specific questions that require both location and property data. Here are real query patterns your hotel needs to answer:

**Amenity + Location Searches:**
- "Best boutique hotel in Barcelona with rooftop pool and under 200 euros"
- "Family-friendly hotels near Disneyland Paris with kids club"
- "Quiet hotels in Amsterdam city center under 200 euros"
- "Pet-friendly luxury hotels in Berlin with parking"
- "Hotel with spa and wellness center in Zurich"

**Logistics Searches:**
- "Hotels near Charles de Gaulle Airport with airport shuttle"
- "Walking distance from Sagrada Familia, Barcelona hotels"
- "Amsterdam hotels with metro access to Schiphol"
- "Hotels within 15 minutes of Geneva train station"

**Experience Searches:**
- "Best rooftop bar hotel in Athens for sunset views"
- "Hotel with great city views in Prague old town"
- "Beachfront hotel in Lisbon with ocean-facing rooms"

**Comparative Searches:**
- "Compare 4-star hotels in Vienna, show me walkability scores"
- "Which Dutch hotels have the best reviews for romance?"

**Your data must support these queries.** That means:
- Amenity details at room level (not just property level)
- Geographic coordinates for distance calculations
- Transport connectivity (metro, airport, train station)
- Nearby attractions with walking times
- Rooms with specific bed types, balcony/view data
- Review counts and sentiment for AI ranking
- Pricing flexibility


## Table of Contents

1. [Hotel Schema: The Core](#hotel-schema-the-core)
2. [Room Type Schema: The Details](#room-type-schema-the-details)
3. [Review and Rating Schema](#review-and-rating-schema)
4. [Enriching Hotels with Location Data](#enriching-hotels-with-location-data)
5. [Content Structure for AI Readability](#content-structure-for-ai-readability)
6. [AI Citation Patterns](#ai-citation-patterns)
7. [Common Mistakes](#common-mistakes)
8. [Testing and Validation](#testing-and-validation)
9. [Ready-to-Use Schema Files](#ready-to-use-schema-files)
10. [Further Reading](#further-reading)


## Hotel Schema: The Core

Your Hotel schema is the foundation. AI systems read this first to understand what you are, where you are, what you offer, and how good you are.

### Hotel Type: LodgingBusiness vs Hotel

Use `"@type": "Hotel"` for traditional hotels. Use `LodgingBusiness` only for unusual accommodations (hostels, cabins, houseboats). Most properties are Hotels.

### Required Fields

| Field | Why AI Needs It | Example |
|-------|-----------------|---------|
| `name` | Property identity | "The Pulitzer Amsterdam" |
| `address` (full PostalAddress) | Location matching, distance calculation | See quick start |
| `geo` (latitude, longitude) | Precise positioning for queries like "hotels within 1km" | 52.3787, 4.9010 |
| `description` | AI uses this text to match queries, rank relevance, and cite in responses | "Luxury 5-star hotel on Amsterdam's Prinsengracht canal..." |
| `aggregateRating` | Trust signal, AI ranks higher-rated hotels higher | 4.6 stars from 1,234 reviews |
| `offers` (price range) | Filtering for budget-conscious searches | "150-400 EUR per night" |
| `amenityFeature` | Specific capabilities AI can cite | Swimming pool, spa, restaurant, WiFi |
| `image` | Visual confirmation for users after AI recommendation | High-res exterior photo |

### Writing Descriptions AI Will Actually Cite

Your description field is crucial. AI systems extract details from this text to answer user queries.

**Bad description (generic, vague):**
> "Beautiful hotel in Amsterdam. Nice rooms. Friendly staff. Great location."

**Why it fails:**
- No specific amenities
- No location details
- Unmemorable
- AI can't extract details to cite

**Good description (specific, location-aware, amenity-rich):**
> "Luxury 5-star hotel occupying a restored 17th century palace on Amsterdam's Prinsengracht canal. 80 rooms with floor-to-floor windows overlooking Amsterdam's oldest waterway. Amenities include Michelin-starred restaurant, spa with sauna and steam room, rooftop terrace with canal views, 24-hour gym, and free WiFi. Located 150 meters from Westermarkt church and 300 meters from Anne Frank House. Walking distance to Jordaan neighborhood galleries and shops. Direct tram access to Central Station (5 minutes) and airport (20 minutes)."

**Why it works:**
- Specific era and architectural detail
- Room count and views
- Named amenities
- Nearby attractions with distances
- Transport connections with times
- AI extracts this directly for recommendations

### Real Examples: Amsterdam Hotels

**Example 1: Canal Boutique Hotel**

```json
{
  "@type": "Hotel",
  "name": "Pulitzer Amsterdam",
  "description": "Iconic luxury hotel spanning 25 interconnected 17th-century palaces on Amsterdam's most prestigious canal. 226 rooms, rooftop terrace with Pulitzer's Bar, Michelin-recommended restaurant, spa, gym. Rooms feature high ceilings, antique furnishings, and floor-to-ceiling windows overlooking Prinsengracht canal. Walking distance to Westermarkt, Anne Frank House, and Jordaan galleries. Tram 13 and 14 provide direct access to Amsterdam Central Station.",
  "url": "https://www.pulitzer.nl",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Prinsengracht 315-331",
    "addressLocality": "Amsterdam",
    "postalCode": "1016 GZ",
    "addressCountry": "NL"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 52.3785,
    "longitude": 4.8845
  }
}
```

**Example 2: Airport Business Hotel**

```json
{
  "@type": "Hotel",
  "name": "Hilton Amsterdam Airport",
  "description": "4-star business and leisure hotel located inside Amsterdam Airport Schiphol terminal complex. Direct terminal access via covered bridge. 430 rooms with airport views, climate control, work desks. Amenities include business center, fitness center, bar, restaurant. Ideal for transit passengers, business travelers, and families. Walking distance to Schiphol shops and restaurants. 20-minute express train to Amsterdam Central Station.",
  "url": "https://www.hilton.com/en/hotels/amsa-hilton-amsterdam-airport",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Eettuin 2",
    "addressLocality": "Amsterdam",
    "postalCode": "1118 ZK",
    "addressCountry": "NL"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 52.3086,
    "longitude": 4.7639
  }
}
```

### What to Avoid

- Generic descriptions that apply to any hotel
- Stock photography (hotel descriptions should reflect YOUR property specifically)
- Amenity lists without context (say "spa with sauna and steam room" not just "spa")
- Outdated room counts, star ratings, or facilities
- Spelling errors or grammatical mistakes (AI reads these as credibility signals)


## Room Type Schema: The Details

When users ask "family-friendly hotels with spacious rooms and interconnecting doors", or "double rooms with city views under 200 euros", they need room-level data.

Use `HotelRoom` nested within your Hotel schema via `containsPlace`.

### Basic HotelRoom Structure

```json
{
  "@type": "HotelRoom",
  "name": "Deluxe Double Room with Canal View",
  "description": "45 sqm room with king-size bed, floor-to-ceiling windows overlooking Prinsengracht canal. Air conditioning, rainfall shower, luxury linens. Balcony with canal views.",
  "bed": [
    {
      "@type": "BedDetails",
      "name": "King Size",
      "numberOfBeds": 1
    }
  ],
  "occupancy": {
    "@type": "QuantitativeValue",
    "minValue": 1,
    "maxValue": 2
  },
  "amenityFeature": [
    {"@type": "Text", "name": "Private balcony"},
    {"@type": "Text", "name": "Air conditioning"},
    {"@type": "Text", "name": "Rainfall shower"},
    {"@type": "Text", "name": "Minibar"},
    {"@type": "Text", "name": "Safe"},
    {"@type": "Text", "name": "Free WiFi"}
  ],
  "floorSize": {
    "@type": "QuantitativeValue",
    "value": 45,
    "unitCode": "MTK"
  },
  "offers": {
    "@type": "Offer",
    "priceCurrency": "EUR",
    "price": "280",
    "availability": "https://example.com/book"
  },
  "image": [
    "https://example.com/room-view-1.jpg",
    "https://example.com/room-view-2.jpg"
  ]
}
```

### Room Types to Define

Create separate HotelRoom entries for each major room category:

1. **Budget/Standard Rooms** - Interior rooms, queen/double beds, shared facilities if applicable
2. **Deluxe/Superior Rooms** - Window/view rooms, premium bedding, enhanced amenities
3. **Suite Rooms** - Separate living areas, premium locations, highest-tier amenities
4. **Accessible Rooms** - Wheelchair accessible, accessibility features listed
5. **Family Rooms** - Multiple beds, interconnecting doors, kids' amenities
6. **Suite/Penthouse** - Luxury living spaces, outdoor terraces

For each, include:
- Accurate bed configurations (use BedDetails for each bed type)
- Room size in square meters
- Specific amenities (balcony? view? minibar? safe?)
- Pricing tier
- Photos specific to that room type


## Review and Rating Schema

AI systems heavily weight reviews and ratings. A 4.8-star hotel with 2,000 reviews ranks much higher in recommendations than a 5-star hotel with 3 reviews.

### AggregateRating

Always include aggregateRating at the hotel level:

```json
{
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": 4.6,
    "reviewCount": 1847,
    "bestRating": 5,
    "worstRating": 1
  }
}
```

**Why this matters:**
- `ratingValue`: Raw score (out of 5). AI uses this for ranking.
- `reviewCount`: Number of reviews. Higher counts = more trusted by AI.
- Both together create a "confidence score" for AI rankings.

### Individual Review Markup

Use `review` array for individual reviews. Include at least your best 10-20 reviews:

```json
{
  "review": [
    {
      "@type": "Review",
      "author": {
        "@type": "Person",
        "name": "Sarah M."
      },
      "datePublished": "2024-01-15",
      "description": "Exceptional stay. The canal view from our balcony was breathtaking. Staff went above and beyond to accommodate our anniversary celebration. Breakfast buffet was outstanding.",
      "reviewRating": {
        "@type": "Rating",
        "ratingValue": 5,
        "bestRating": 5,
        "worstRating": 1
      }
    },
    {
      "@type": "Review",
      "author": {
        "@type": "Person",
        "name": "Hans K."
      },
      "datePublished": "2024-01-20",
      "description": "Great location for exploring Amsterdam. Rooms are clean and comfortable. Breakfast could be better, but overall very satisfied.",
      "reviewRating": {
        "@type": "Rating",
        "ratingValue": 4,
        "bestRating": 5,
        "worstRating": 1
      }
    }
  ]
}
```

### How AI Uses Ratings

- **Discovery**: AI prioritizes high-rated properties in recommendations
- **Filtering**: User asks for "4-star hotel or better" and AI checks your rating
- **Comparison**: When showing multiple hotels, AI ranks by rating + review count
- **Citation**: AI cites "4.6-star hotel with 1,200 reviews" in responses to build user trust
- **Sentiment Analysis**: AI reads review text to understand guest satisfaction with specific amenities

**Keep your rating fresh:**
- Update aggregateRating every month
- Add new reviews to the review array regularly
- Include both 5-star and 4-star reviews (3-star+ acceptable, avoid 1-2 star reviews in markup)


## Enriching Hotels with Location Data

This is where GEO truly powers AI recommendations. Location enrichment makes your hotel answerable to logistical queries.

### Nearby Points of Interest (POIs)

Create additionalProperty entries for nearby attractions. When a user asks "hotels within walking distance of the Louvre", AI needs this data.

```json
{
  "additionalProperty": [
    {
      "@type": "PropertyValue",
      "name": "Nearest Museum",
      "value": "Anne Frank House, 300 meters walking distance (5 minutes)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearest Market",
      "value": "Albert Cuyp Market, 800 meters (12 minutes walk)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearest Park",
      "value": "Vondelpark, 1.2 km (15 minutes walk)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearest Restaurant (Michelin)",
      "value": "Greetje, 400 meters (6 minutes walk)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearest Public Transport",
      "value": "Westermarkt Tram Stop (lines 13, 14), 150 meters (2 minutes)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearest Train Station",
      "value": "Amsterdam Central Station, 1.5 km (direct tram, 8 minutes)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearest Airport",
      "value": "Amsterdam Airport Schiphol, 9 km (express train 20 minutes, bus 45 minutes)"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearby Shopping",
      "value": "Negen Straatjes (small canals shops), 200 meters walk"
    },
    {
      "@type": "PropertyValue",
      "name": "Nearby Nightlife",
      "value": "Jordaan neighborhood bars and cafes, 50-400 meters"
    },
    {
      "@type": "PropertyValue",
      "name": "Beach Access",
      "value": "Zandvoort Beach, 13 km (direct train 30 minutes)"
    }
  ]
}
```

### Location Scores (Walkability, Transit, Nightlife, etc.)

Structured scores help AI understand your property's neighborhood characteristics:

```json
{
  "additionalProperty": [
    {
      "@type": "PropertyValue",
      "name": "Walkability Score",
      "value": "92/100 - Walker's Paradise. Most errands can be accomplished on foot."
    },
    {
      "@type": "PropertyValue",
      "name": "Transit Score",
      "value": "94/100 - Excellent Public Transportation. Convenient for most trips."
    },
    {
      "@type": "PropertyValue",
      "name": "Nightlife Score",
      "value": "85/100 - Very High. Lots of nearby bars, clubs, restaurants, music venues."
    },
    {
      "@type": "PropertyValue",
      "name": "Family Score",
      "value": "78/100 - Very Family Friendly. Parks, museums, playgrounds, family restaurants nearby."
    },
    {
      "@type": "PropertyValue",
      "name": "Beach Proximity Score",
      "value": "72/100 - Moderate. 13 km to nearest beach (30 minutes by train)."
    },
    {
      "@type": "PropertyValue",
      "name": "Business District Distance",
      "value": "Amsterdam Zuidas financial district, 4 km (15 minutes by metro)"
    }
  ]
}
```

### Commute Times to Key Locations

When someone asks "Is there a 4-star hotel near the airport?", AI needs commute data.

```json
{
  "additionalProperty": [
    {
      "@type": "PropertyValue",
      "name": "Commute to Airport",
      "value": "9 km - Express train 20 minutes, airport bus 45 minutes"
    },
    {
      "@type": "PropertyValue",
      "name": "Commute to City Center",
      "value": "1.5 km - Tram or walk (15-20 minutes walking)"
    },
    {
      "@type": "PropertyValue",
      "name": "Commute to Main Train Station",
      "value": "1.5 km - Direct tram (8 minutes)"
    },
    {
      "@type": "PropertyValue",
      "name": "Commute to Convention Center",
      "value": "2.8 km - Tram (12 minutes) or walk (35 minutes)"
    }
  ]
}
```

### Automating Location Enrichment with GeoEnrich API

Instead of manually entering all this data, use the MapAtlas GeoEnrich API. It automatically pulls nearby attractions, transport links, and location scores based on your coordinates.

**Example Request:**

```bash
curl -X GET "https://mapatlas.eu/api/geoenrich" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "latitude": 52.3787,
    "longitude": 4.9010,
    "radius_km": 2,
    "include_poi": true,
    "include_transit": true,
    "include_walkability": true
  }'
```

**Example Response:**

```json
{
  "location": {
    "lat": 52.3787,
    "lng": 4.9010,
    "name": "Amsterdam City Center"
  },
  "scores": {
    "walkability": 92,
    "transit": 94,
    "nightlife": 85,
    "family": 78,
    "beach_proximity": 72
  },
  "nearby_attractions": {
    "museums": [
      {"name": "Anne Frank House", "distance_m": 300, "walk_time_min": 4},
      {"name": "Rijksmuseum", "distance_m": 2100, "walk_time_min": 26}
    ],
    "restaurants": [
      {"name": "Greetje", "distance_m": 400, "walk_time_min": 5, "cuisine": "Dutch"},
      {"name": "Spaghetteria", "distance_m": 450, "walk_time_min": 6, "cuisine": "Italian"}
    ],
    "transit": [
      {"name": "Westermarkt Tram", "distance_m": 150, "lines": ["13", "14"]},
      {"name": "Amsterdam Central Station", "distance_m": 1500, "transit_type": "train"}
    ]
  },
  "commute_times": {
    "airport_schiphol": "20 min by express train, 45 min by bus",
    "city_center": "15 min walk",
    "main_train_station": "8 min by tram"
  }
}
```

Then transform this into your additionalProperty fields automatically.


## Content Structure for AI Readability

JSON-LD is essential, but your website's HTML content structure matters too. AI crawls both.

### Page Structure: Use Matching H2 Headers

Your landing page should have H2 headers that match how users search:

```markdown
## Luxury 5-Star Hotel in Amsterdam City Center

[Content matching this search pattern]

## Rooms with Canal Views

[Room details, amenities, pricing]

## Family-Friendly Amenities

[Kids club, playground, family room details]

## Rooftop Bar and Restaurant

[Dining details, hours, reservation info]

## Spa and Wellness Center

[Sauna, steam room, massage services, hours]

## Location: Walking Distance to Anne Frank House and Jordaan

[Transport connections, nearby attractions, walking times]

## Guest Reviews: 4.6 Stars from 1,847 Guests

[Top reviews, ratings by category]
```

### FAQ Section (Critical for AI)

Create FAQ section targeting specific AI query patterns:

```markdown
## Frequently Asked Questions

### Is your hotel family-friendly?
Yes. We offer family rooms with interconnecting doors, kids menu in our restaurant, playground access, babysitting services, and proximity to Amsterdam Zoo and Vondelpark.

### How far is your hotel from Amsterdam Airport?
9 kilometers. Express train takes 20 minutes from Amsterdam Central Station (8 minutes from our property). Airport bus takes 45 minutes.

### What amenities are included with rooms?
All rooms include free WiFi, air conditioning, rainfall shower, safe, minibar, and 24-hour room service. Deluxe rooms add balconies with canal or city views.

### Do you allow pets?
Yes, pets welcome at EUR 30 per night. We provide pet bed, bowls, and designated walking areas.

### What's your cancellation policy?
Free cancellation up to 48 hours before arrival. Non-refundable bookings available at discounted rates.

### How can I reach the city center from your hotel?
Tram lines 13 and 14 stop 150 meters away. 5-minute ride to Dam Square. Walking distance to Anne Frank House, museums, and restaurants.
```

### Internal Linking

Link between your hotel, room, and location content:
- From "Family Rooms" to "Family-Friendly Amenities"
- From "Restaurant" to "Nearby Dining"
- From "Spa" to "Wellness Services"

This helps AI understand relationships and improves contextual ranking.


## AI Citation Patterns

Understanding how AI cites hotels helps you optimize your data.

### What Makes AI Recommend Your Hotel

When ChatGPT, Perplexity, or Claude answers "best romantic hotels in Amsterdam with canal views under 250 euros", here's what influences their recommendation:

**Data Signals:**
1. Schema completeness (higher = more trustworthy)
2. Review count and rating (higher count = more confident)
3. Specific amenities mentioned in schema (luxury linens, king beds, balconies)
4. Location specificity (proximity to romantic spots like Anne Frank House)
5. Recent freshness (when was data last updated)
6. Pricing alignment (does your price range fit the query)

**Citation Format:**

AI systems cite hotels like this:

> "The Pulitzer Amsterdam is an excellent choice. This 5-star luxury hotel occupies 25 interconnected 17th-century palaces on the Prinsengracht canal. Rooms feature floor-to-ceiling windows with canal views, high ceilings, and antique furnishings. The hotel has a spa, rooftop bar, and Michelin-recommended restaurant. Guests give it 4.6 stars. Rates start at EUR 280 per night."

**Where did this come from?** Your schema:
- Description = "5-star luxury hotel occupying 25 interconnected 17th-century palaces"
- Reviews = 4.6 stars
- Amenities = spa, rooftop bar, restaurant
- offers/price = EUR 280

**Your job:** Make your schema complete and specific so AI has good material to cite.

### Query Matching

AI matches queries to your data by:
1. Reading your description and page headers
2. Checking amenityFeature array
3. Scanning additionalProperty for location data
4. Comparing guest queries to room types and amenity details

Example: User asks "hotel with gym and pool near the museum"

AI checks:
- amenityFeature: Does it mention gym? Pool?
- additionalProperty: Which museums are nearby?
- description: Does it mention museums in location?

If your schema lists gym and pool as amenities, and mentions Anne Frank House is 300 meters away, AI matches this query to you.


## Common Mistakes

Avoid these to ensure AI can discover and rank your hotel correctly.

### 1. Missing or Incorrect Coordinates

**Wrong:**
```json
"geo": {
  "@type": "GeoCoordinates",
  "latitude": 52,
  "longitude": 4
}
```

**Problem:** Coordinates are too vague. "52, 4" points to the ocean between Amsterdam and UK.

**Right:**
```json
"geo": {
  "@type": "GeoCoordinates",
  "latitude": 52.3787,
  "longitude": 4.9010
}
```

**Impact:** Incorrect coordinates break distance calculations. Users ask "hotels within 500 meters" and your hotel doesn't appear.

### 2. No Room-Level Schema

**Wrong:** Only defining hotel-level amenities:
```json
"amenityFeature": [
  "Swimming pool",
  "Restaurant",
  "Gym"
]
```

**Problem:** AI can't answer "rooms with balconies" or "family rooms with interconnecting doors" without room-level schema.

**Right:** Define HotelRoom entries with specific amenities:
```json
"containsPlace": [
  {
    "@type": "HotelRoom",
    "name": "Deluxe Room with Balcony",
    "amenityFeature": [
      "Private balcony",
      "King bed",
      "City view"
    ]
  }
]
```

### 3. Stock Descriptions

**Wrong:**
> "Beautiful hotel in Amsterdam. Great location. Excellent service."

**Problem:** Could apply to any hotel. No specific details for AI to cite. No search query match.

**Right:**
> "Luxury 4-star hotel in Amsterdam's Jordaan neighborhood, 300 meters from Anne Frank House. 120 rooms with floor-to-ceiling windows. Spa with sauna, steakhouse restaurant with Michelin star, rooftop terrace, free WiFi. Direct tram access to Central Station (8 minutes)."

**Impact:** AI can cite specific details and match user queries.

### 4. No Nearby Attraction Data

**Wrong:** Not mentioning any attractions in additionalProperty or description.

**Problem:** User searches "hotels within walking distance of museums" and your hotel doesn't appear in results.

**Right:** Include 10+ nearby attractions with distances:
```json
{
  "@type": "PropertyValue",
  "name": "Nearest Museum",
  "value": "Anne Frank House, 300 meters (4 minutes walk)"
},
{
  "@type": "PropertyValue",
  "name": "Nearest Market",
  "value": "Albert Cuyp Market, 800 meters (10 minutes walk)"
}
```

### 5. Stale Availability and Pricing

**Wrong:** Pricing updated yearly:
```json
"offers": {
  "price": "150",
  "lastUpdated": "2023-06-15"
}
```

**Problem:** AI thinks you're closed or untrustworthy if pricing is old.

**Right:** Update pricing monthly at minimum, weekly if you use dynamic pricing:
```json
"offers": {
  "price": "185-320",
  "priceCurrency": "EUR",
  "availability": "https://example.com/book",
  "lastUpdated": "2024-03-20"
}
```

### 6. No Review Markup

**Wrong:** High rating but no review data in schema:
```json
"starRating": {
  "ratingValue": 4.8
}
```

**Problem:** AI doubts the rating without review count. One person's review can't be trusted as 4.8-star rating.

**Right:**
```json
"aggregateRating": {
  "@type": "AggregateRating",
  "ratingValue": 4.8,
  "reviewCount": 2147,
  "bestRating": 5,
  "worstRating": 1
}
```

### 7. Incomplete Address

**Wrong:**
```json
"address": {
  "@type": "PostalAddress",
  "streetAddress": "Main Street",
  "addressLocality": "Amsterdam"
}
```

**Problem:** Missing postal code and country prevents verification.

**Right:**
```json
"address": {
  "@type": "PostalAddress",
  "streetAddress": "Prinsengracht 315",
  "addressLocality": "Amsterdam",
  "addressRegion": "North Holland",
  "postalCode": "1016 GZ",
  "addressCountry": "NL"
}
```


## Testing and Validation

Before launching your GEO optimization, validate your schema works.

### Tool 1: Google Rich Results Test

1. Go to https://search.google.com/test/rich-results
2. Paste your full page URL (or raw HTML with JSON-LD)
3. Look for "Hotel" in valid tags
4. Check for errors or warnings
5. Review "Rich Results Preview" to see how Google displays your data

**What to look for:**
- "name" shown in preview
- "rating" displays correctly
- "price range" visible
- No errors in red

### Tool 2: MapAtlas GEO Checker

1. Go to https://mapatlas.eu/geo-checker
2. Enter your hotel URL
3. Receives detailed report on:
   - Schema completeness (%) and missing fields
   - Coordinate accuracy
   - Nearby attraction coverage
   - Location enrichment gaps
   - Suggestions for improvement

**What to aim for:**
- 85%+ schema completeness
- Accurate coordinates (verified against map)
- 20+ nearby attractions defined
- All location scores present

### Tool 3: Test on Actual AI Systems

**ChatGPT:**
1. Open ChatGPT
2. Search: "best 4-star hotels in Amsterdam with spa under 250 euros"
3. See if your hotel appears and how it's described
4. Check if description matches your schema

**Perplexity:**
1. Go to Perplexity.ai
2. Search same query
3. Check if your hotel is cited

**Claude (claude.ai):**
1. Go to claude.ai
2. Ask same query
3. Verify appearance and citation accuracy

**Observation:** If your hotel isn't appearing, you likely have a schema issue (incomplete, incorrect coordinates, low review count, or missing amenity data that matches the query).

### JSON-LD Validation

Use a JSON linter to validate syntax:
1. Go to https://jsonlint.com/
2. Paste your JSON-LD
3. Should show "Valid JSON"

Common errors:
- Missing commas between properties
- Quotes around numbers (coordinates must be numbers, not "52.3787")
- Unclosed brackets or braces


## Ready-to-Use Schema Files

| File | Use Case | Details |
|------|----------|---------|
| `hotel-property.json` | Main hotel schema | Full LodgingBusiness/Hotel with location enrichment, room types, ratings |
| `hotel-room.json` | Individual room types | HotelRoom with amenities, pricing, sizing |
| `hotel-event.json` | Conference/meeting rooms | Event schema for hotel event spaces |

All files include:
- Real coordinate examples (Amsterdam hotels)
- Complete additionalProperty enrichment
- Nearby attraction examples
- Location scores
- Multiple room types
- Review markup
- Pricing and offers

Copy these files, update details to match your property, and deploy to your website.


## Further Reading

- [Schema.org Hotel](https://schema.org/Hotel)
- [Schema.org LodgingBusiness](https://schema.org/LodgingBusiness)
- [Schema.org HotelRoom](https://schema.org/HotelRoom)
- [Google Structured Data for Hotels](https://developers.google.com/search/docs/appearance/structured-data/hotel)
- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [MapAtlas GEO Checker](https://mapatlas.eu/geo-checker)
- [MapAtlas GeoEnrich API](https://mapatlas.eu/products-services/geoenrich-api)

---

Built by the team at [MapAtlas](https://mapatlas.eu). Privacy-first mapping API with AI search visibility.
