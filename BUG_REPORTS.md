# BUG REPORTS - KALTIM WEBSITE TESTING
## Actual Bugs Found During Manual Testing

**Testing Date:** 5-17-2026  
**Tester:** Igfirlii
**Website:** https://kaltimprov.go.id/  
**Total Bugs:** 4

---

# BUG REPORT #1

```
═══════════════════════════════════════════════════════════════════

BUG ID:              BUG-001
Title:               Search returns irrelevant results
Date Found:          [Your Testing Date]
Found By:            [Your Name]
Status:              NEW / OPEN

───────────────────────────────────────────────────────────────────

SEVERITY:            MEDIUM
PRIORITY:            P2
Component:           Search Functionality
Assigned To:         Development Team

───────────────────────────────────────────────────────────────────

ENVIRONMENT:
  Browser:          Chrome (Latest)
  OS:               Windows 10 / macOS / Linux
  Device:           Desktop
  URL:              https://kaltimprov.go.id/
  Screen Size:      1920x1080

───────────────────────────────────────────────────────────────────

DESCRIPTION:
The website search functionality does not filter results accurately.
When searching for common words, the results returned have no 
connection to the search term. This indicates the search algorithm 
is broken or not properly configured.

───────────────────────────────────────────────────────────────────

STEPS TO REPRODUCE:
1. Navigate to https://kaltimprov.go.id/
2. Locate search bar (top of page)
3. Click on search field
4. Type: "satu"
5. Press Enter key
6. Observe search results page

───────────────────────────────────────────────────────────────────

EXPECTED RESULT:
Search results should display:
- Articles containing the word "satu", OR
- Message: "No results found", OR
- Relevant results based on search term

Results should be logically connected to "satu"

───────────────────────────────────────────────────────────────────

ACTUAL RESULT:
Search displays:
- Article: "Libur Lebaran 2025, Pengunjung IKN Capai 8 Ribu Orang"
- This article contains NO mention of "satu"
- Completely irrelevant to search query
- No logical connection to search term

───────────────────────────────────────────────────────────────────

EVIDENCE:
  Screenshot: BUG-001-search-irrelevant.png
  
  Search Term: "satu"
  Result Shown: "Libur Lebaran 2025, Pengunjung IKN Capai 8 Ribu Orang"
  
  Status: MISMATCH ❌

───────────────────────────────────────────────────────────────────

IMPACT:
- Users cannot find relevant information using search
- Search feature is unreliable
- Users frustrated when search doesn't work
- May prevent users from finding important content
- Loss of usability for information discovery

Impact Level: MEDIUM - Core search feature broken

───────────────────────────────────────────────────────────────────

ROOT CAUSE (Analysis):
Possible causes:
1. Search algorithm broken/disabled
2. Database not indexed properly for search
3. Search query not matching content correctly
4. Backend search function not implemented
5. Irrelevant articles being returned by default

Recommendation for developer:
- Check search algorithm implementation
- Verify database indexing
- Test search with keywords from articles
- Implement proper keyword matching
- Consider using search library (Elasticsearch, Solr, etc.)

───────────────────────────────────────────────────────────────────

REPRODUCIBILITY:
- 100% reproducible
- Occurs consistently
- Affects all users
- Can be verified immediately

───────────────────────────────────────────────────────────────────

NOTES:
- Bug is consistent and repeatable
- Search bar itself works (accepts input)
- The issue is in the search algorithm/results filtering
- Feature is broken at core level
- Users affected: All users trying to search

───────────────────────────────────────────────────────────────────

ATTACHMENTS:
- BUG-001-search-irrelevant.png (screenshot of irrelevant search result)

═══════════════════════════════════════════════════════════════════
```

---

# BUG REPORT #2

```
═══════════════════════════════════════════════════════════════════

BUG ID:              BUG-002
Title:               Layanan Publik button text appears overlapped/doubled
Date Found:          [Your Testing Date]
Found By:            [Your Name]
Status:              NEW / OPEN

───────────────────────────────────────────────────────────────────

SEVERITY:            MEDIUM
PRIORITY:            P2
Component:           UI/Layout - Service Buttons
Assigned To:         UI/Design Team

───────────────────────────────────────────────────────────────────

ENVIRONMENT:
  Browser:          Chrome (Latest)
  OS:               Windows 10 / macOS
  Device:           Desktop
  URL:              https://kaltimprov.go.id/
  Screen Size:      1920x1080

───────────────────────────────────────────────────────────────────

DESCRIPTION:
The "Layanan Publik" (Public Services) button in the service buttons 
section displays text that appears doubled or overlapped. The text is 
not clearly readable and appears stacked on top of itself. This is a 
visual/CSS rendering issue.

Location: Homepage, service buttons section

───────────────────────────────────────────────────────────────────

STEPS TO REPRODUCE:
1. Navigate to https://kaltimprov.go.id/ (homepage)
2. Scroll down or look for service buttons section
3. Locate the "Layanan Publik" button
4. Observe the text on the button

───────────────────────────────────────────────────────────────────

EXPECTED RESULT:
- Button text should display clearly
- Text should be readable without overlap
- Text should be centered and properly aligned
- Professional appearance
- No text stacking or doubling

───────────────────────────────────────────────────────────────────

ACTUAL RESULT:
- Button text appears doubled or overlapped
- Text is stacked on top of itself
- Text is hard to read clearly
- Looks unprofessional
- Visual presentation is broken

───────────────────────────────────────────────────────────────────

EVIDENCE:
  Screenshot: BUG-002-button-text-overlap.png
  
  Shows clearly:
  - Layanan Publik button with overlapping text
  - Text not cleanly displayed
  - Visual distortion

───────────────────────────────────────────────────────────────────

BUTTON STATUS:
  Clickability: ✅ YES - Button is still clickable
  Functionality: ✅ YES - Navigation works
  Visual Issue: ❌ YES - Text overlap problem
  
This is a VISUAL issue, not a functional issue.

───────────────────────────────────────────────────────────────────

IMPACT:
- Visual/cosmetic issue
- Unprofessional appearance
- May confuse users about button content
- Button still works but looks broken
- Affects user perception of website quality

Impact Level: MEDIUM - Visual issue, not functional

───────────────────────────────────────────────────────────────────

ROOT CAUSE (Analysis):
Possible causes:
1. CSS text overflow not handled properly
2. Button padding/sizing issue
3. Font rendering issue
4. Text shadow or duplicate text in HTML
5. CSS overflow property not set

Recommendation for developer:
- Check button CSS styling
- Verify text overflow handling
- Adjust button height/padding
- Test text rendering at different sizes
- Fix CSS for clean text display

───────────────────────────────────────────────────────────────────

REPRODUCIBILITY:
- 100% reproducible
- Consistent on homepage
- Visible every time page loads
- Affects visual presentation only

───────────────────────────────────────────────────────────────────

NOTES:
- Button still functions (clickable)
- Compare: "Layanan Informasi" button next to it (different issue)
- This is purely a CSS/rendering issue
- Affects professional appearance of website
- Quick fix likely possible with CSS adjustment

───────────────────────────────────────────────────────────────────

ATTACHMENTS:
- BUG-002-button-text-overlap.png (screenshot showing text overlap)

═══════════════════════════════════════════════════════════════════
```

---

# BUG REPORT #3

```
═══════════════════════════════════════════════════════════════════

BUG ID:              BUG-003
Title:               Layanan Informasi button is not clickable
Date Found:          [Your Testing Date]
Found By:            [Your Name]
Status:              NEW / OPEN

───────────────────────────────────────────────────────────────────

SEVERITY:            HIGH ⚠️⚠️
PRIORITY:            P1
Component:           Service Buttons - Functionality
Assigned To:         Development Team (URGENT)

───────────────────────────────────────────────────────────────────

ENVIRONMENT:
  Browser:          Chrome (Latest)
  OS:               Windows 10 / macOS
  Device:           Desktop
  URL:              https://kaltimprov.go.id/
  Screen Size:      1920x1080

───────────────────────────────────────────────────────────────────

DESCRIPTION:
The "Layanan Informasi" (Information Services) button is visible on 
the homepage but is NOT clickable. Clicking on the button produces 
no response - no navigation, no error message, nothing happens. 

Comparison: The "Layanan Publik" button right next to it IS clickable 
and works properly. This indicates the issue is specific to Layanan 
Informasi button only.

───────────────────────────────────────────────────────────────────

STEPS TO REPRODUCE:
1. Navigate to https://kaltimprov.go.id/ (homepage)
2. Find service buttons section
3. Locate two buttons: "Layanan Publik" and "Layanan Informasi"
4. Click on "Layanan Publik" button
   → Result: ✅ Navigation works
5. Click on "Layanan Informasi" button
   → Result: ❌ Nothing happens (not clickable)

───────────────────────────────────────────────────────────────────

EXPECTED RESULT:
- "Layanan Informasi" button should be clickable
- Clicking should navigate to information services page
- Should work same as "Layanan Publik" button
- No errors should occur

───────────────────────────────────────────────────────────────────

ACTUAL RESULT:
- Button appears visible but is NOT clickable
- No cursor change on hover (should show pointer)
- Clicking produces no response whatsoever
- No navigation occurs
- Button appears disabled or broken
- No error message displayed

───────────────────────────────────────────────────────────────────

COMPARISON TEST:
Layanan Publik:      ✅ Clickable - Works
Layanan Informasi:   ❌ Not Clickable - Broken
Status: Issue specific to Layanan Informasi button

───────────────────────────────────────────────────────────────────

EVIDENCE:
  Screenshot: BUG-003-button-not-clickable.png
  
  Shows:
  - Both buttons visible on homepage
  - Layanan Publik button clickable ✅
  - Layanan Informasi button not clickable ❌
  - Clear difference between the two

───────────────────────────────────────────────────────────────────

IMPACT:
- Users CANNOT access Information Services
- Feature is completely unavailable
- Functionality broken
- Service inaccessible to all users
- Loss of ability to provide information via this path

SEVERITY JUSTIFICATION:
This is HIGH priority because:
✗ Core functionality broken
✗ Users cannot access service at all
✗ Affects all users clicking on button
✗ No workaround available
✗ Button appears but doesn't work (confusing)

Impact Level: HIGH - Feature unavailable

───────────────────────────────────────────────────────────────────

ROOT CAUSE (Analysis):
Possible causes:
1. Missing or incorrect href/link in button
2. JavaScript event handler not attached
3. Button disabled via CSS or HTML
4. Link points to non-existent page
5. Event listener not preventing default or navigating

Recommendation for developer:
- Check button HTML - verify href/onclick attribute
- Check if link target exists
- Verify JavaScript event handlers are attached
- Check browser console for JavaScript errors
- Compare with working "Layanan Publik" button code
- Enable button or fix link destination

───────────────────────────────────────────────────────────────────

REPRODUCIBILITY:
- 100% reproducible
- Consistent every time
- Can be verified immediately
- Affects all users
- No intermittent issues

───────────────────────────────────────────────────────────────────

NOTES:
- Button is visible but non-functional
- Very confusing for users (appears clickable but isn't)
- Need to either:
  a) Fix the link, OR
  b) Remove button if not available yet, OR
  c) Disable button visually
- Urgent fix needed as this blocks user access to service

───────────────────────────────────────────────────────────────────

ATTACHMENTS:
- BUG-003-button-not-clickable.png (screenshot comparing buttons)

═══════════════════════════════════════════════════════════════════
```

---

# BUG REPORT #4

```
═══════════════════════════════════════════════════════════════════

BUG ID:              BUG-004
Title:               Maps location data is inaccurate/wrong
Date Found:          [Your Testing Date]
Found By:            [Your Name]
Status:              NEW / OPEN

───────────────────────────────────────────────────────────────────

SEVERITY:            HIGH ⚠️⚠️
PRIORITY:            P1
Component:           Maps/Location Data
Assigned To:         Database/Content Management Team (URGENT)

───────────────────────────────────────────────────────────────────

ENVIRONMENT:
  Browser:          Chrome (Latest)
  OS:               Windows 10 / macOS
  Device:           Desktop
  URL:              https://kaltimprov.go.id/
  Reference Tool:   Google Maps
  Location:         Balikpapan, Kalimantan Timur

───────────────────────────────────────────────────────────────────

DESCRIPTION:
The website contains location information for "Samsat Drive Thru" 
in a maps section. The address displayed on the website DOES NOT 
MATCH the actual location. This is a DATA INTEGRITY issue.

Users relying on this website for location information will be 
directed to the WRONG location.

───────────────────────────────────────────────────────────────────

STEPS TO REPRODUCE:
1. Navigate to https://kaltimprov.go.id/
2. Find maps section on homepage
3. Locate "Samsat Drive Thru" location on map
4. Click or hover to view address details
5. Note address shown: 
   "QV5Q+52X, Gn. Bahagia, Kecamatan Balikpapan Selatan, 
    Kota Balikpapan, Kalimantan Timur 76114"

VERIFICATION STEPS:
6. Open Google Maps in new tab
7. Search for: "Samsat Drive Thru Balikpapan"
8. Compare location on Google Maps
9. Note actual address shown by Google Maps:
   "Dekat Le Grandeur Hotel (Balikpapan Permai), 
    Balikpapan, Kalimantan Timur"

───────────────────────────────────────────────────────────────────

EXPECTED RESULT:
- Website location should match actual location
- Address data should be accurate
- GPS coordinates should be correct
- Users should be able to navigate to correct location
- Website data should match Google Maps verification

───────────────────────────────────────────────────────────────────

ACTUAL RESULT:
- Website address: QV5Q+52X, Gn. Bahagia...
- Google Maps address: Dekat Le Grandeur Hotel...
- ADDRESSES DO NOT MATCH
- Location data is INCORRECT
- Users will navigate to WRONG location

───────────────────────────────────────────────────────────────────

DATA COMPARISON:
┌──────────────────┬────────────────────────────────────────────┐
│ Source           │ Address                                    │
├──────────────────┼────────────────────────────────────────────┤
│ Website (Wrong)  │ QV5Q+52X, Gn. Bahagia, Kec. Balikpapan... │
│ Google Maps      │ Dekat Le Grandeur Hotel (Balikpapan       │
│ (Correct)        │ Permai), Balikpapan, Kalimantan Timur     │
├──────────────────┼────────────────────────────────────────────┤
│ Status           │ ❌ MISMATCH - Data is incorrect            │
└──────────────────┴────────────────────────────────────────────┘

───────────────────────────────────────────────────────────────────

EVIDENCE:
  Screenshot 1: BUG-004-website-location.png
  - Shows website map with Samsat Drive Thru location
  - Shows address: QV5Q+52X, Gn. Bahagia...
  
  Screenshot 2: BUG-004-google-maps-verification.png
  - Shows Google Maps with correct Samsat Drive Thru location
  - Shows correct address: Dekat Le Grandeur Hotel...
  
  Comparison: Clear mismatch between two sources

───────────────────────────────────────────────────────────────────

IMPACT:
- Users will be LOST if using website location data
- GPS/Google Maps will direct to wrong location
- Satellite navigation will fail
- Users cannot find the actual service
- Waste of time and fuel for users
- Negative impact on government credibility

IMPACT LEVEL: CRITICAL for location-based services

This affects:
✗ All users trying to visit Samsat Drive Thru
✗ GPS navigation systems
✗ Third-party apps using website data
✗ Service accessibility and reputation

───────────────────────────────────────────────────────────────────

SEVERITY JUSTIFICATION:
This is HIGH priority because:
✗ Data integrity issue
✗ Affects user navigation directly
✗ Users will physically travel to wrong location
✗ Impacts service accessibility
✗ Damages government credibility
✗ May affect multiple locations on website

───────────────────────────────────────────────────────────────────

ROOT CAUSE (Analysis):
Possible causes:
1. Location data entered incorrectly
2. Outdated location information
3. Service moved but database not updated
4. Wrong coordinates in database
5. Service has multiple locations, wrong one displayed

Recommendation for developer:
1. Verify CORRECT address in official sources
2. Update database with accurate location
3. Use Google Maps API to verify coordinates
4. Check ALL locations on website for accuracy
5. Implement location verification process
6. Consider using Google Places API for real data

───────────────────────────────────────────────────────────────────

REPRODUCIBILITY:
- 100% reproducible
- Consistent on website
- Verified against Google Maps (reliable source)
- Affects all users

───────────────────────────────────────────────────────────────────

NOTES:
- This is NOT a UI issue, but DATA issue
- Affects usability significantly
- Users will get lost if following this address
- May require checking ALL locations on maps
- Critical to fix before major updates
- Government website data should be authoritative

VERIFICATION SOURCE:
Google Maps is considered reliable authority for 
location data. If website doesn't match Google Maps,
website data should be corrected.

───────────────────────────────────────────────────────────────────

ATTACHMENTS:
- BUG-004-website-location.png (screenshot of website map location)
- BUG-004-google-maps-verification.png (screenshot of actual location)

═══════════════════════════════════════════════════════════════════
```

---

## SUMMARY OF ALL BUGS

| Bug ID | Title | Severity | Priority | Status |
|--------|-------|----------|----------|--------|
| BUG-001 | Search irrelevant results | MEDIUM | P2 | NEW |
| BUG-002 | Button text overlap | MEDIUM | P2 | NEW |
| BUG-003 | Button not clickable | HIGH | P1 | NEW |
| BUG-004 | Location data wrong | HIGH | P1 | NEW |

**Total Bugs: 4**  
**HIGH Priority: 2**  
**MEDIUM Priority: 2**  

---

## BUG TRIAGE RECOMMENDATIONS

### Immediate Action Required (P1):
1. **BUG-003** - Fix Layanan Informasi button (blocks user access)
2. **BUG-004** - Update location data (affects navigation)

### Soon (P2):
3. **BUG-001** - Fix search algorithm
4. **BUG-002** - Fix button text styling

---

**All bugs documented with evidence and actionable recommendations for developers.**

*Testing completed: 5-17-2026  
*Tester: Igfirlii