# Student Volunteer Opportunity Dashboard

An interactive **Power BI dashboard** for exploring student volunteer and fellowship opportunities by sector, location, and duration. The report brings together summary cards, a minimum-age visual, a geographic map, interactive slicers, and a detailed opportunity table.

<p align="center">
  <img src="images/dashboard-preview.png" alt="Student Volunteer Opportunity Dashboard preview" width="100%">
</p>

## Project Overview

Finding suitable volunteering opportunities can involve checking multiple organizations and comparing program details. This project organizes opportunity information in an Excel dataset and presents it through an interactive Power BI report.

The dashboard allows viewers to filter the available records and review details such as the sector, organization, program, duration, location, certificate availability, and deadline.

## Dashboard Highlights

- **Sector, Location, and Duration slicers** to filter the report.
- **Total Sectors card** displaying the summary value shown in the report.
- **Minimum-age gauge** showing the minimum-age measure and its scale.
- **Sector and Location chart** displaying the sum of minimum age by sector and location.
- **Location and HQ map** showing geographic information for locations and organization headquarters.
- **Opportunity details table** with sector, website, certificate, deadline, duration, location, organization, and program.

## Dashboard Preview

The screenshot above is included in the `images/` folder. To explore the interactive report, open the `.pbix` file included in `dashboard/`.

## Dataset

**File:** `data/volunteer data collection.xlsx`

The workbook contains two worksheets, `Table1` and `Sheet1`. Each worksheet has 30 records and 20 columns.

| Column | Description |
|---|---|
| `ID` | Opportunity record identifier |
| `Organization` | Organization offering the program |
| `Type` | Opportunity type |
| `Sector` | Sector or focus area |
| `Program` | Program name |
| `HQ` | Organization headquarters |
| `Location` | Opportunity location or coverage |
| `Mode` | Program delivery mode |
| `Duration` | Program duration |
| `Eligibility` | Intended participant group |
| `Min Age` | Minimum age recorded for the opportunity |
| `Stipend` | Stipend information |
| `Certificate` | Certificate availability |
| `LOR` | Letter of recommendation information |
| `Mentorship` | Mentorship availability |
| `International Exposure` | International exposure information |
| `SDG Goal` | Related Sustainable Development Goal |
| `Skills Gained` | Skills associated with the program |
| `Deadline` | Application deadline information |
| `Website` | Organization or program website reference |

## Tools & Technologies

- **Microsoft Power BI Desktop** — report creation, data visualization, slicers, and map.
- **Microsoft Excel** — dataset storage and preparation.

## Repository Structure

```text
Student-Volunteer-Opportunity-Dashboard/
├── dashboard/
│   └── volunteer dashboard.pbix
├── data/
│   └── volunteer data collection.xlsx
├── images/
│   └── dashboard-preview.png
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open `dashboard/volunteer dashboard.pbix` using Power BI Desktop.
3. If Power BI requests the source workbook, point it to `data/volunteer data collection.xlsx`.
4. Refresh the data if required.
5. Use the **Sector**, **Location**, and **Duration** slicers to filter the dashboard.
6. Explore the charts, map, and opportunity details table.

## Notes

- The dashboard and dataset in this repository are the project files supplied for this project.
- The workbook has two worksheets with the same column structure. If you update the data, make sure you update the worksheet used by the Power BI report.
- Opportunity details and application deadlines may change. Check the relevant organization’s official information before applying.
- The map and charts depend on the location and other values available in the dataset.

## Future Scope

- Add more verified volunteer and fellowship opportunities.
- Add additional filters for mode, eligibility, stipend, and certificate availability.
- Add verified clickable links to organization and program websites.
- Include a last-verified date for opportunity information.
- Improve comparisons between programs and locations.

## Author

**PTarmale**

- GitHub: [https://github.com/PTarmale](https://github.com/PTarmale)

---

If you find this project useful, feel free to explore the report and dataset.
