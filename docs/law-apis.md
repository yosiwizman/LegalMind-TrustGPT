# Law APIs

## CourtListener

### Overview
CourtListener provides free access to U.S. case law, opinions, and legal citations through their REST API.

### REST API Documentation
https://www.courtlistener.com/help/api/rest/

### Endpoints Used

#### Search Opinions
```
GET https://www.courtlistener.com/api/rest/v3/search/?q={query}&type=o
```

**Parameters:**
- `q`: Search query (e.g., "trustee resignation")
- `type`: Result type (`o` = opinions, `r` = oral arguments, `p` = people)

**Example Request:**
```bash
curl "https://www.courtlistener.com/api/rest/v3/search/?q=trustee%20resignation&type=o"
```

**Example Response:**
```json
{
  "count": 1234,
  "next": "https://www.courtlistener.com/api/rest/v3/search/?cursor=...",
  "results": [
    {
      "id": 12345,
      "caseName": "Smith v. Jones",
      "court": "Supreme Court",
      "dateFiled": "2023-01-15",
      "citation": ["123 F.3d 456"],
      "snippet": "...discussion of trustee resignation...",
      "absolute_url": "/opinion/12345/smith-v-jones/"
    }
  ]
}
```

### Rate Limits
- Free tier: 5,000 requests/day
- Authentication: Optional (increases rate limits)

---

## eCFR (Electronic Code of Federal Regulations)

### Overview
eCFR provides access to the full text of federal regulations, including Title 26 (tax/estate regulations).

### API Documentation
https://www.ecfr.gov/developers/documentation/api/v1

### Endpoints Used

#### Get Full Title/Part
```
GET https://www.ecfr.gov/api/versioner/v1/full/{title}/{part}?format=json
```

**Parameters:**
- `title`: CFR Title number (e.g., 26 for Internal Revenue Code)
- `part`: Part number (e.g., 20 for estate tax)
- `format`: Response format (`json` or `xml`)

**Example Request (Title 26, Part 20 - Estate Tax):**
```bash
curl "https://www.ecfr.gov/api/versioner/v1/full/26/20?format=json"
```

**Example Response:**
```json
{
  "title": "26",
  "part": "20",
  "name": "Estate Tax; Estates of Decedents Dying After August 16, 1954",
  "sections": [
    {
      "section": "20.2001-1",
      "subject": "Valuation of adjusted taxable gifts...",
      "content": "..."
    }
  ]
}
```

### Common CFR Titles for Legal Work
- **Title 12**: Banks and Banking
- **Title 26**: Internal Revenue Code (tax/estate)
- **Title 29**: Labor (ERISA, retirement plans)

### Rate Limits
- No authentication required
- No official rate limit (fair use policy)

---

## GovInfo (U.S. Government Publishing Office)

### Overview
GovInfo provides access to official U.S. government publications including the U.S. Code, Federal Register, and Congressional documents.

### API Documentation
https://www.govinfo.gov/features/api

### API Key Required
Get your free API key at: https://api.data.gov/signup/

### Endpoints Used

#### Get U.S. Code Collections
```
GET https://api.govinfo.gov/collections/USCODE/mostrecent?api_key={YOUR_API_KEY}
```

**Parameters:**
- `api_key`: Your api.data.gov API key

**Example Request:**
```bash
curl "https://api.govinfo.gov/collections/USCODE/mostrecent?api_key=YOUR_API_KEY"
```

**Example Response:**
```json
{
  "count": 54,
  "message": "54 packages found",
  "packages": [
    {
      "packageId": "USCODE-2022-title11",
      "title": "United States Code, 2022 Edition, Title 11 - BANKRUPTCY",
      "congress": "117",
      "dateIssued": "2023-01-04",
      "packageLink": "https://api.govinfo.gov/packages/USCODE-2022-title11/summary"
    }
  ]
}
```

#### Get Specific Title Details
```
GET https://api.govinfo.gov/packages/{packageId}/summary?api_key={YOUR_API_KEY}
```

**Example (U.S. Code Title 11 - Bankruptcy):**
```bash
curl "https://api.govinfo.gov/packages/USCODE-2022-title11/summary?api_key=YOUR_API_KEY"
```

### Useful Collections
- `USCODE`: United States Code
- `CFR`: Code of Federal Regulations
- `FR`: Federal Register
- `BILLS`: Congressional Bills
- `STATUTE`: United States Statutes at Large

### Rate Limits
- 1,000 requests per hour per API key
- Contact GovInfo for higher limits

---

## Integration Notes

### Error Handling
All three APIs should be wrapped with try-catch blocks in Flowise:
- CourtListener: May return 429 if rate-limited
- eCFR: Generally stable, but may have downtime
- GovInfo: Requires valid API key, returns 403 if unauthorized

### Caching Strategy
Consider caching API responses:
- CourtListener: Cache search results for 24 hours
- eCFR: Cache full sections for 7 days (regulations change slowly)
- GovInfo: Cache U.S. Code packages for 30 days

### Citation Formatting
Ensure all citations link back to source:
- CourtListener: Use `absolute_url` field
- eCFR: Construct URL as `https://www.ecfr.gov/current/title-{title}/part-{part}`
- GovInfo: Use `packageLink` or construct permalink

### Fallback Behavior
If API calls fail:
1. Log error to Flowise console
2. Continue with available data (don't block response)
3. Inform user which sources are unavailable
4. Suggest manual verification
