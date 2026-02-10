# Crime Analytics Dashboard 🚔

A comprehensive **Crime Data Analysis and Visualization** project built with **Power BI**, designed to analyze crime patterns, demographics, and geographic trends. This dashboard provides actionable insights into crime rates, resolutions, and victim demographics across multiple countries.

---

## 📊 Project Overview

This project utilizes real-world crime data to create an interactive Power BI dashboard that helps law enforcement agencies, policymakers, and analysts understand:

- **Crime Distribution** by type, location, and time
- **Resolution Rates** and case status tracking
- **Geographic Patterns** using latitude/longitude mapping
- **Demographic Analysis** of victims and persons involved
- **Temporal Trends** in crime occurrence

The dashboard enables data-driven decision-making for crime prevention strategies and resource allocation.

---

## 📁 Dataset Structure

### **Crimes Data.xlsx**
Main dataset containing **2,500 crime records** with the following attributes:

| Column | Description |
|--------|-------------|
| **Crime ID** | Unique identifier for each crime incident |
| **Crime Date** | Date and time when the crime occurred |
| **Country** | Country where the crime took place |
| **Latitude** | Geographic latitude coordinate |
| **Longitude** | Geographic longitude coordinate |
| **Crime Type ID** | Reference ID linking to crime type classification |
| **Person ID** | Reference ID linking to person/victim information |
| **Resolved** | Case resolution status (Yes/No) |

### **Other Data.xlsx**
Supplementary reference data organized across **5 sheets**:

1. **Crime Persons** - Relationships between crimes and involved persons
2. **Crime Types** - Classification and categorization of crime types (e.g., Bicycle Theft, Assault, Burglary)
3. **Country** - Geographic reference data for countries
4. **Person** - Demographic information about victims and persons involved
5. **Victim** - Detailed victim-specific data

---

## 🎯 Key Features

### **Interactive Visualizations**
- 🗺️ **Geographic Heatmaps** - Crime distribution by country and coordinates
- 📈 **Trend Analysis** - Time-series visualization of crime patterns
- 🎯 **Crime Type Breakdown** - Classification and frequency of different crime types
- ✅ **Resolution Tracking** - Case closure rates and pending investigations
- 👥 **Demographic Insights** - Victim and person demographics analysis

### **Dashboard Capabilities**
- Dynamic filtering by country, crime type, date range, and resolution status
- Drill-down functionality for detailed crime investigation
- Cross-filtering across multiple visualizations
- Real-time data insights and KPI tracking

---

## 🛠️ Technical Stack

- **Power BI Desktop** - Primary dashboard development tool
- **Microsoft Excel** - Data storage and preprocessing
- **Data Sources**: 2 Excel workbooks (Crimes Data.xlsx, Other Data.xlsx)
- **Power Query** - Data transformation and modeling
- **DAX (Data Analysis Expressions)** - Calculated measures and KPIs

---

## 📋 Prerequisites

Before opening this project, ensure you have:

```
✅ Microsoft Power BI Desktop (Latest version recommended)
   Download: https://powerbi.microsoft.com/desktop/

✅ Microsoft Excel (for viewing/editing data files)

✅ Windows 10/11 or compatible OS
```

---

## 🚀 Getting Started

### **Step 1: Clone or Download the Project**
```bash
git clone <repository-url>
cd "Crime Project"
```

### **Step 2: Verify Data Files**
Ensure the following files are present in the project directory:
- `Crimes Data.xlsx` (134 KB)
- `Other Data.xlsx` (595 KB)
- `Project.pbix` (235 KB)
- `Editable Background.png` / `Editable Background.pptx` (Dashboard background assets)

### **Step 3: Open the Power BI Dashboard**
1. Double-click `Project.pbix` to open in Power BI Desktop
2. If prompted, allow data connections to the Excel files
3. The dashboard will load with all visualizations

### **Step 4: Refresh Data (Optional)**
To update with latest data:
1. Go to **Home** tab → **Refresh**
2. Power BI will reload data from Excel files
3. All visualizations will update automatically

---

## 📂 Project Structure

```
Crime Project/
│
├── Crimes Data.xlsx           # Main crime records dataset (2,500 rows)
├── Other Data.xlsx            # Supplementary reference data (5 sheets)
├── Project.pbix               # Power BI dashboard file
├── Editable Background.png    # Dashboard background image
├── Editable Background.pptx   # Editable background template
└── README.md                  # Project documentation (this file)
```

---

## 💡 Usage Guide

### **Navigating the Dashboard**

1. **Filters Panel** - Use slicers to filter by:
   - Country
   - Crime Type
   - Date Range
   - Resolution Status

2. **Geographic View** - Click on map visualizations to drill down by location

3. **Trend Analysis** - Hover over line/bar charts to see detailed metrics

4. **Interactive Tables** - Click on data points for detailed crime records

### **Updating Data**

To add or modify crime records:

1. Open `Crimes Data.xlsx` or `Other Data.xlsx` in Excel
2. Add/edit records following the existing column structure
3. Save the Excel file
4. Return to Power BI and click **Refresh**

---

## 📊 Data Model

The project uses a **star schema** data model:

```
        Crime Persons
               ↓
Country ← [Crimes Data] → Crime Types
               ↓
          Person/Victim
```

**Relationships:**
- `Crimes Data[Crime Type ID]` → `Crime Types[Crime Type ID]`
- `Crimes Data[Person ID]` → `Person[Person ID]`
- `Crimes Data[Country]` → `Country[Country]`
- Many-to-many relationships via `Crime Persons` bridge table

---

## 🎨 Customization

### **Changing Dashboard Theme**
1. Go to **View** tab → **Themes**
2. Select from built-in themes or import custom JSON theme

### **Modifying Background**
1. Edit `Editable Background.pptx` with your design
2. Export as PNG
3. In Power BI: **Format** → **Canvas Background** → Upload new image

### **Adding New Visualizations**
1. Click **Visualizations** panel
2. Drag fields from **Fields** panel
3. Configure formatting in **Format** panel

---

## 📈 Key Metrics & KPIs

The dashboard tracks the following key performance indicators:

- **Total Crimes Reported**: 2,500
- **Resolution Rate**: Percentage of cases marked as "Resolved"
- **Crime Types**: Multiple categories (Bicycle Theft, Assault, etc.)
- **Geographic Coverage**: Multi-country analysis
- **Temporal Range**: Based on Crime Date column

---

## 🔧 Troubleshooting

### **Issue: Data source errors when opening Project.pbix**
**Solution:** Ensure Excel files are in the same directory as the .pbix file

### **Issue: Visualizations not displaying data**
**Solution:** Click **Refresh** in the Home tab to reload data

### **Issue: Performance is slow**
**Solution:** 
- Close unnecessary applications
- Reduce filters/slicers selection
- Consider aggregating data for large datasets

---

## 🤝 Contributing

To contribute to this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-analysis`)
3. Make your changes to data or dashboard
4. Commit changes (`git commit -m 'Add new crime type analysis'`)
5. Push to branch (`git push origin feature/new-analysis`)
6. Open a Pull Request

---

## 📝 License

This project is created for educational and analytical purposes. Please ensure compliance with data privacy regulations when using real crime data.

---

## 📧 Contact & Support

For questions, issues, or suggestions:

- **GitHub Issues**: Use the Issues tab for bug reports and feature requests
- **Documentation**: Refer to this README for setup and usage guidance

---

## 🙏 Acknowledgments

- **Data Source**: Crime data compiled for analytical purposes
- **Tools**: Microsoft Power BI Desktop, Excel
- **Visualization Inspiration**: Best practices in crime analytics and public safety dashboards

---

## 📚 Additional Resources

- [Power BI Documentation](https://docs.microsoft.com/power-bi/)
- [DAX Formula Reference](https://docs.microsoft.com/dax/)
- [Crime Data Analysis Best Practices](https://www.bjs.gov/)

---

**Last Updated**: February 2026  
**Version**: 1.0  
**Dashboard Type**: Crime Analytics & Public Safety
