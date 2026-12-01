# 📊 Qlik to Power BI Migration - Load Performance Report

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=powerbi&logoColor=white)
![Migration](https://img.shields.io/badge/Migration-Success-brightgreen?style=for-the-badge)

Complete migration of a freight brokerage's load performance report from Qlik to Power BI, providing executives, managers, and brokers with identical analytical insights and enhanced interactivity using SQL Server as the backend.

> **Note:** Portfolio case study of a migration I delivered at a US freight brokerage. All screenshots are anonymised: company names, customers, report names and every figure are replaced with sample data. No client data is published.

## 📸 Dashboard Preview

<table>
<tr>
<td><img src="images/qlik-summary.jpg" alt="Dashboard View 1" width="400"/></td>
<td><img src="images/qlik-filters.jpg" alt="Dashboard View 2" width="400"/></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="images/qlik-shippers.jpg" alt="Dashboard View 3" width="400"/></td>
</tr>
</table>

## 🎯 Objective

Recreate a freight brokerage's load performance report from Qlik in Power BI to provide the same analytical insights to executives, managers, and brokers using SQL Server as the backend, ensuring seamless transition and enhanced user experience.

## ✨ Key Features

### 📈 Performance Metrics
- **Load Count Analysis** - Track loads by office and broker
- **Earnings Tracking** - Monitor revenue and profitability
- **Load Time Trends** - Analyze operational efficiency
- **Multi-Period Analysis** - Daily, weekly, monthly, quarterly, and yearly views

### 🎛️ Interactive Capabilities
- **Executive Filters** - High-level strategic views
- **Manager Dashboards** - Operational oversight tools
- **Broker Insights** - Individual performance tracking
- **Dynamic Drill-Down** - Detailed data exploration

## 🛠️ Technical Architecture

### Data Sources
- **MS SQL Server** - Staging tables replicating the Qlik data layer
- **Office Score Card Dataset** - Performance benchmarking data

### Technology Stack
- **Power BI Desktop** - Report development
- **SQL Server** - Database backend
- **DAX** - Advanced calculations and measures
- **Power Query** - Data transformation and ETL

## 📊 Dashboard Components

### KPI Cards
- Total Load Count
- Earnings Summary
- Average Load Time
- Performance Score

### Visualizations
- **Time Series Charts** - Load and earnings trends
- **Office Comparison** - Multi-location performance
- **Broker Rankings** - Individual performance metrics
- **Period Analysis** - Comparative period-over-period insights
- **Drill-Through Reports** - Detailed transaction views

## 🔄 Migration Process

### Phase 1: Data Migration
- ✅ Replicated the Qlik data layer into SQL Server staging tables
- ✅ Validated data integrity and completeness
- ✅ Established refresh schedules

### Phase 2: Report Recreation
- ✅ Replicated all Qlik visualizations in Power BI
- ✅ Maintained identical layout and user experience
- ✅ Enhanced with Power BI interactive features

### Phase 3: DAX Implementation
- ✅ Converted Qlik expressions to DAX
- ✅ Optimized calculations for performance
- ✅ Added new calculated measures

### Phase 4: User Acceptance Testing
- ✅ Validated accuracy against Qlik reports
- ✅ Gathered feedback from stakeholders
- ✅ Implemented refinements

## 📈 Business Impact

- ✅ **Seamless Transition** - Zero disruption to business operations
- ✅ **Enhanced Performance** - Faster load times and better responsiveness
- ✅ **Cost Optimization** - Reduced licensing costs
- ✅ **Improved Collaboration** - Better sharing and distribution capabilities
- ✅ **Modern Platform** - Easier maintenance and updates

## 🎯 Key Insights Delivered

### Office Performance
- Load volume by office location
- Earnings comparison across offices
- Efficiency metrics and benchmarking

### Broker Analytics
- Individual broker performance tracking
- Load assignment and completion rates
- Earnings per broker analysis

### Time-Based Analysis
- Daily operational trends
- Weekly performance patterns
- Monthly and quarterly comparisons
- Year-over-year growth analysis

## 🚀 Getting Started

### Prerequisites
- Power BI Desktop (latest version)

### Opening the Report
1. Clone this repository
2. Review the screenshots and the approach below
3. Note: the .pbix is not published, as it was built on client data

## 📁 Project Structure

```
Qlik-To-Power-BI-Migration/
│
├── README.md                      # This file
├── images/qlik-summary.jpg      # Summary page (sample data)
├── images/qlik-filters.jpg      # Filter page
├── images/qlik-shippers.jpg     # Shipper table (sample data)
└── [Load Performance Report.pbix]        # Main Power BI file
```

## 🎓 Skills Demonstrated

- **Data Migration** - Qlik to SQL Server migration expertise
- **Power BI Development** - Advanced report design
- **DAX Programming** - Complex measure creation
- **SQL Server** - Database integration
- **ETL Processes** - Power Query transformations
- **Business Intelligence** - Requirements analysis and translation
- **Change Management** - User adoption and training

## 🔍 Technical Highlights

### Data Model
- Star schema design for optimal performance
- Efficient relationships between fact and dimension tables
- Date table with complete time intelligence

### DAX Measures
- Custom calculations matching Qlik logic
- Period-over-period comparisons
- Running totals and cumulative metrics
- Dynamic calculations based on user selections

### Performance Optimization
- Query folding for efficient data load
- Aggregations for large datasets
- Optimized visual rendering

## ✅ Validation & Testing

- **Data Accuracy** - 100% match with Qlik source
- **Calculation Verification** - All measures validated
- **User Acceptance** - Approved by all stakeholder groups
- **Performance Testing** - Meets SLA requirements

## 🔄 Future Enhancements

- [ ] Real-time data streaming
- [ ] Mobile-optimized layouts
- [ ] Predictive analytics integration
- [ ] Automated alerting system
- [ ] Enhanced drill-through capabilities

## 📧 Contact

**Abhishek Zine**
- Email: abhishekzine201@gmail.com
- GitHub: [@Abhishek-zine](https://github.com/Abhishek-zine)

## 📄 License

This project is available for portfolio and educational purposes.

---

**Migrated with Power BI** | **Last Updated: December 2025**
