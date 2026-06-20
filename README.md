[Florida Contract License Scraper](https://apify.com/iridiumsoftworks/florida-contract-license-scraper?fpr=data)

# Florida Contractor License Scraper

Search and verify Florida contractor licenses from the official Florida Department of Business & Professional Regulation (DBPR) database.

## Features

- **Search by Name** - Find contractors by last name, first name, or business name
- **Search by License Number** - Look up specific licenses (e.g., CGC1504076)
- **Search by City** - Find all licensed contractors in a specific Florida city
- **Filter by Board** - Construction, Electrical, Architecture, Engineering, Real Estate, etc.
- **Filter by County** - Narrow results to specific Florida counties

## Output Data

Each record includes:

- License Type (e.g., Certified General Contractor)
- Licensee Name
- License Number & Rank
- License Status (Current, Null and Void, Suspended, etc.)
- Expiration Date
- Business Address

## Use Cases

- **Verify contractors** before hiring for construction projects
- **Lead generation** for construction industry services
- **Compliance checking** for insurance/bonding companies
- **Market research** on Florida contractor demographics

## Example Input

```
{
    "searchType": "name",
    "lastName": "Smith",
    "board": "construction",
    "maxResults": 50
}
```

## Example Output

```
{
    "licenseType": "Certified General Contractor",
    "name": "SMITH, JOHN DOE",
    "nameType": "Primary",
    "licenseNumber": "CGC1234567",
    "licenseRank": "Cert General",
    "status": "Current",
    "expires": "08/31/2025",
    "address": "123 MAIN ST, MIAMI, FL 33101",
    "scrapedAt": "2024-01-15T10:30:00.000Z",
    "source": "myfloridalicense.com"
}
```

## Pricing

This actor charges per result returned. See the Apify pricing page for current rates.

## Legal

This scraper accesses publicly available data from the Florida DBPR website. All data is public record under Florida's Sunshine Law.