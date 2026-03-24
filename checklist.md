# GEO Optimization Checklist for Hotels & Hospitality

Use this 50+ item checklist to ensure your hotel is fully optimized for AI search. Check off each item as you complete it.

---

## Schema Markup Basics

- [ ] Hotel schema added to website `<head>` tag
- [ ] JSON-LD format used (not RDFa or Microdata)
- [ ] `@context` set to "https://schema.org"
- [ ] `@type` set to "Hotel" (not LodgingBusiness unless special circumstance)
- [ ] Schema validated with JSON linter (https://jsonlint.com/)
- [ ] No syntax errors in Google Rich Results Test
- [ ] Hotel schema passes Google Rich Results Test validation
- [ ] Schema minified or properly formatted (use formatter for readability during dev)

---

## Hotel Property Details

- [ ] Property name matches official registration (no typos, exact name)
- [ ] Full postal address included (street, locality, postal code, country)
- [ ] Latitude and longitude accurate to 4+ decimal places (52.3787, 4.9010)
- [ ] Coordinates verified against actual property location on map
- [ ] Website URL correct and accessible
- [ ] Telephone number with country code (+31 for Netherlands, etc.)
- [ ] Email address for reservations valid and monitored
- [ ] Star rating present (1-5 stars)
- [ ] Star rating matches official classification (Michelin, national tourism board, etc.)

---

## Hotel Descriptions

- [ ] Description is 150-300 words (long enough for AI to cite, short enough to read)
- [ ] Description includes specific architectural details or era (17th century palace, modern)
- [ ] Description mentions room count (e.g., "120 rooms")
- [ ] Description includes at least 3-5 key amenities by name (restaurant, spa, gym)
- [ ] Description mentions exact location benefits (e.g., "300 meters from Anne Frank House")
- [ ] Description includes public transport details (e.g., "Tram lines 13 and 14 stop 150 meters away")
- [ ] Description avoids generic language ("beautiful", "great") and uses specifics
- [ ] Description mentions views if applicable (canal, city, garden, water)
- [ ] No spelling errors or grammatical mistakes in description
- [ ] Description is hospitality-specific (reflects actual property, not template)

---

## Hotel Images

- [ ] Hotel exterior photo (1200+ pixels wide, high quality)
- [ ] Lobby or common area photo
- [ ] Guest room photo
- [ ] Restaurant or dining area photo
- [ ] Amenity showcase photo (spa, pool, gym, etc.)
- [ ] All images have descriptive alt text
- [ ] Images compressed (under 1MB each) for web performance
- [ ] Image URLs are permanent (not temporary links)

---

## Room Type Definitions

- [ ] At least 3-5 distinct room types defined (Standard, Deluxe, Suite, Family, etc.)
- [ ] Each room type has HotelRoom schema with @type specified
- [ ] Room type names are descriptive ("Deluxe Double with Balcony" not just "Room B")
- [ ] Room size in square meters specified for each type
- [ ] Bed type and count specified per room (King, Double, Twin, Interconnecting)
- [ ] Occupancy range specified (min/max guests per room)
- [ ] Room-level amenities list is specific (not just copying hotel-level)
- [ ] Each room type has at least one photo
- [ ] Price range specified per room type
- [ ] Room descriptions mention unique features (balcony, view, location within hotel)

---

## Amenities and Features

- [ ] Amenity list includes 10+ features at property level
- [ ] Amenities specified at room level (balcony, safe, minibar, etc.)
- [ ] Amenities formatted as array of objects (not comma-separated text)
- [ ] Amenities include accessible options (wheelchair accessible rooms, elevator)
- [ ] WiFi speed/type mentioned if relevant (free, paid, gigabit)
- [ ] Parking details clear (free, paid, covered, valet, garage)
- [ ] Pet policy clearly stated (allowed/not allowed, any fee)
- [ ] Kids amenities listed separately (cribs, high chairs, kids menu, kids club)
- [ ] Accessibility features listed (elevator, accessible rooms, mobility assistance)
- [ ] Dining options specified (restaurant, bar, cafe, room service hours)

---

## Pricing and Offers

- [ ] Price range specified in offers (e.g., EUR 150-300)
- [ ] Price currency specified (EUR, GBP, USD, etc.)
- [ ] Price is current (checked within last 30 days)
- [ ] Booking URL provided in offers
- [ ] Booking URL is direct to hotel (not OTA if possible)
- [ ] Multiple offer types if applicable (room booking, package deal)
- [ ] Cancellation policy linked or described
- [ ] Peak vs off-season pricing noted if significant difference
- [ ] Group rates or corporate rates available documented
- [ ] Early bird or advance purchase discounts noted

---

## Reviews and Ratings

- [ ] AggregateRating present with ratingValue (e.g., 4.6)
- [ ] Review count in AggregateRating (should be 100+, ideally 500+)
- [ ] Individual review examples included (at least 10-20 top reviews)
- [ ] Reviews are recent (updated within last 3 months)
- [ ] Review authors have names (Person.name specified)
- [ ] Review ratings specified (5, 4, 4, 5, etc.)
- [ ] Review text is genuine (not marketing copy, sounds like real guest)
- [ ] Mix of 5-star and 4-star reviews (not 100% perfection)
- [ ] Review dates spread over time (not all from same month)
- [ ] No 1-2 star reviews in schema (focus on positive reviews only)

---

## Location Data: Nearby Attractions

- [ ] Nearest museum/cultural site documented with distance and walk time
- [ ] Nearest restaurant documented (prefer Michelin-starred if applicable)
- [ ] Nearest park or outdoor space documented
- [ ] Nearest shopping area documented
- [ ] Nearest historic landmark documented
- [ ] Nearest beach or water activity (if applicable) documented
- [ ] Nearest nightlife/entertainment documented
- [ ] At least 10 distinct attractions documented
- [ ] Attractions listed with actual distances (measured, not estimated)
- [ ] Walk times calculated accurately (use ~1.3m per second average walking speed)
- [ ] Attractions use specific names (not "Shopping mall" but "Albert Cuyp Market")

---

## Location Data: Transport and Access

- [ ] Nearest metro/subway stop documented with distance
- [ ] Nearest tram stop documented with distance and line numbers
- [ ] Nearest bus stop documented with line numbers
- [ ] Nearest train station documented with distance and travel time
- [ ] Airport connection documented (distance, travel time, transport method)
- [ ] City center distance and travel time documented
- [ ] Main business district distance documented
- [ ] Convention center distance documented (if applicable)
- [ ] Taxi availability mentioned
- [ ] Ride-sharing service availability mentioned (Uber, etc.)

---

## Location Data: Enrichment

- [ ] Walkability score present (0-100 scale)
- [ ] Transit score present (0-100 scale)
- [ ] Nightlife score present (0-100 scale)
- [ ] Family-friendliness score present
- [ ] Beach proximity score present (if applicable)
- [ ] Business district proximity score present (if applicable)
- [ ] Safety/crime rate indicator present
- [ ] Air quality information present (if applicable)
- [ ] Noise level information present
- [ ] Average rent/cost of living in area mentioned

---

## Commute Times

- [ ] Commute time to airport documented
- [ ] Commute time to city center documented
- [ ] Commute time to main train station documented
- [ ] Commute time to major attractions documented
- [ ] Commute time to business districts documented
- [ ] Multiple transport methods listed (train, taxi, bus, walk)
- [ ] Travel times realistic and accurate (use actual transit schedules)
- [ ] Peak vs off-peak times noted if significantly different

---

## Content Structure (Website HTML)

- [ ] Hotel property page uses H1 for main property name
- [ ] H2 headers match likely search queries
- [ ] "About Our Hotel" section with description
- [ ] "Rooms and Rates" section with room details
- [ ] "Amenities" section with full list
- [ ] "Location and Transportation" section with nearby attractions
- [ ] "Reviews" section showing guest ratings and feedback
- [ ] "Book Now" or "Reserve" call-to-action buttons present
- [ ] FAQ section with 10+ hotel-specific questions answered
- [ ] Internal links between related pages (rooms to amenities, location to attractions)

---

## FAQ Section (AI Targeting)

- [ ] "Is the hotel family-friendly?" answered with specific details
- [ ] "How far is the airport?" answered with distance and travel time
- [ ] "What's included in the room?" answered with amenity list
- [ ] "Do you accept pets?" answered with policy and fees
- [ ] "What's the cancellation policy?" answered clearly
- [ ] "How do I get to the city center?" answered with transport options
- [ ] "What restaurants are nearby?" answered with specific names
- [ ] "Is WiFi free?" answered with speed/quality details
- [ ] "Is parking available?" answered with cost and type
- [ ] "What's your check-in time?" answered with exact time
- [ ] "Can I request a high floor?" answered with process
- [ ] "Is breakfast included?" answered with details

---

## Schema Validation

- [ ] JSON-LD syntax is valid (no missing commas or brackets)
- [ ] All numeric values are numbers (not quoted strings)
- [ ] Coordinates are accurate to property location
- [ ] All URLs start with http:// or https://
- [ ] No broken links in schema
- [ ] bestRating and worstRating both present in ratings
- [ ] ReviewRating objects have ratingValue between 1-5

---

## Testing and Launch

- [ ] Schema tested in Google Rich Results Test (https://search.google.com/test/rich-results)
- [ ] Schema tested in MapAtlas GEO Checker (https://mapatlas.eu/geo-checker)
- [ ] Schema tested by pasting URL into ChatGPT with relevant query
- [ ] Schema tested by pasting URL into Perplexity with relevant query
- [ ] No major errors or warnings in any test
- [ ] Warnings reviewed and addressed or justified
- [ ] Schema deployed to live website (not just staging)
- [ ] Schema accessible at hotel's main domain (not just booking pages)

---

## Freshness and Maintenance

- [ ] Pricing updated monthly at minimum
- [ ] Review data updated quarterly at minimum
- [ ] Amenities updated if any changes occur
- [ ] Room details updated if renovations occur
- [ ] Location data updated if nearby attractions change or close
- [ ] Images refreshed yearly
- [ ] Description reviewed and updated yearly
- [ ] Star rating updated if official rating changes
- [ ] Contact information verified current (phone, email)
- [ ] Website links verified not broken

---

## Advanced: GeoEnrich API Integration (Optional)

- [ ] GeoEnrich API account created at MapAtlas
- [ ] API key obtained and secured
- [ ] Hotel coordinates sent to GeoEnrich API
- [ ] Nearby attractions automatically pulled from API
- [ ] Location scores automatically populated from API
- [ ] Commute times verified against API results
- [ ] API results integrated into additionalProperty fields
- [ ] API refreshed quarterly to catch new attractions/closures
- [ ] API integration documented in maintenance procedures

---

## Performance and Technical

- [ ] Schema file size under 50KB (keeps page load fast)
- [ ] Schema does not delay page rendering
- [ ] Schema minified for production deployment
- [ ] Website loads in under 3 seconds (PageSpeed Insights 70+)
- [ ] Mobile responsiveness verified (schema works on mobile)
- [ ] Browser compatibility tested (modern browsers)
- [ ] No console errors when page loads
- [ ] Schema remains valid if page design changes

---

## Accessibility and Compliance

- [ ] Accessible room information clearly labeled
- [ ] Mobility assistance details provided
- [ ] Contact information for special needs documented
- [ ] Website WCAG 2.1 AA compliant
- [ ] Images have alt text for screen readers
- [ ] Form fields labeled for accessibility
- [ ] All external links have title text

---

## Competitive Analysis

- [ ] Competitor hotel schemas reviewed (1-3 similar properties)
- [ ] Competitor amenity lists compared
- [ ] Competitor location data assessed
- [ ] Your amenities match or exceed competitors
- [ ] Your descriptions are more specific than competitors
- [ ] Your location enrichment is more detailed than competitors
- [ ] Your review count meets or exceeds competitors

---

## Final Checklist Sign-Off

- [ ] All schema fields completed accurately
- [ ] All validation tests passed
- [ ] Website content matches schema data (no contradictions)
- [ ] Images are high quality and representative
- [ ] Data is current and accurate as of this date: ________
- [ ] Ready for launch to live website
- [ ] Maintenance schedule established
- [ ] Team trained on updating schema
- [ ] Quarterly review scheduled (add to calendar)

---

**Estimated Completion Time:** 4-8 hours for schema setup, 1-2 hours monthly for updates.

**Expected Results:**
- Visibility in AI search results within 2-4 weeks
- 20-40% increase in AI-referred traffic within 3 months
- Higher ranking for hotel-specific queries within 6 months
