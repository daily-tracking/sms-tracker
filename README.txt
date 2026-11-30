SMS Confirmation Tracker - standalone website

FILES (keep all four in the same folder)
  index.html          the page
  data.json           the data the page shows (no phone numbers)
  xlsx.full.min.js    Excel reader used by the preview button

PUBLISH
  Upload the folder to any web hosting. Everyone with the link can view it.
  Only people who can change files on that hosting can change the data.
  Options: GitHub Pages (free; edit rights = repo collaborators),
  Netlify Drop, or your IT team's internal web server / SharePoint site.

DAILY UPDATE
  1. Open the page, click "Check a new Excel file", pick the updated workbook
     (sheets named CC, PL, PF, same columns as before).
  2. Review the numbers, click "Download data.json".
  3. Replace data.json on your hosting with the downloaded file.

Do not open index.html by double-clicking: browsers block it from reading
data.json that way. Use it from a web server or hosting.
