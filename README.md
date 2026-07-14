[Get Latest Job Form Last 24 Hours Form Uae](https://apify.com/ayk_6789/get-latest-job-form-last-24-hours-form-UAE?fpr=data)

# LinkedIn GCC Jobs Scraper — Last 24 Hours

Scrapes fresh job postings from LinkedIn across the **GCC region** — UAE, Saudi Arabia, Qatar, Kuwait, Bahrain, and Oman — posted within the last 24 hours. No LinkedIn account required.

---

## Input

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `proxyGroups` | `array` | `["RESIDENTIAL"]` | No | Apify proxy group to use. Residential proxies are recommended for best results. |

**Example:**

```
{
  "proxyGroups": ["RESIDENTIAL"]
}
```

---

## Locations Covered

The actor searches across **52 locations** spanning the entire GCC:

### 🇦🇪 United Arab Emirates

`United Arab Emirates` · `Dubai` · `Abu Dhabi` · `Sharjah` · `Ajman` · `Jebel Ali` · `Ras Al Khaimah` · `Freezone / Free Zone` · `Al Ain`

### 🇸🇦 Saudi Arabia

`Saudi Arabia` · `Riyadh` · `Jeddah` · `Dammam` · `Taif` · `Makkah / Mecca` · `Madina / Medina` · `Yanbu` · `Tabuk` · `Al-Kharj` · `Al-Khobar` · `Najran` · `Khamis Mushait` · `Abha` · `Jizan` · `Hail`

### 🇶🇦 Qatar

`Qatar` · `Doha` · `Al Khor`

### 🇰🇼 Kuwait

`Kuwait` · `Kuwait City` · `Shuwayk` · `Faahil` · `Al Farwaniyah` · `Al Ahmadi`

### 🇧🇭 Bahrain

`Bahrain` · `Manama`

### 🇴🇲 Oman

`Oman` · `Muscat` · `Sohar` · `Salalah` · `Al Buraymi` · `Ibri` · `Haima` · `Sur`

---

## Output

Each run produces up to **400 job records** saved to the Apify dataset. Every record contains:

| Field | Type | Description |
| --- | --- | --- |
| `jobId` | `string` | Unique LinkedIn job identifier |
| `title` | `string` | Job title |
| `company` | `string` | Hiring company name |
| `location` | `string` | Full location string as listed on LinkedIn |
| `searchLocation` | `string` | The GCC location used to find this job |
| `postedTime` | `string` | How recently the job was posted (e.g. `"33 minutes ago"`) |
| `jobUrl` | `string` | Direct link to the job posting on LinkedIn |
| `scrapedAt` | `string` | Timestamp of when the record was collected (ISO 8601) |

**Example output record:**

```
{
  "jobId": "urn:li:jobPosting:4407201905",
  "title": "Office Administrator",
  "company": "Bond & Vale",
  "location": "Dubai, Dubai, United Arab Emirates",
  "searchLocation": "Dubai, United Arab Emirates",
  "postedTime": "33 minutes ago",
  "jobUrl": "https://ae.linkedin.com/jobs/view/office-administrator-at-bond-vale-4407201905",
  "scrapedAt": "2026-05-04T17:38:30.690Z"
}
```

---

## Limitations

- **Last 24 hours only** — this actor is designed exclusively for fresh, same-day postings. It does not collect older listings.
- **Metadata only** — title, company, location, and job URL are collected. Full job description text is not included.
- **~400 jobs per run** — for higher daily volumes, schedule multiple runs throughout the day using the Apify scheduler.