```markdown
# 🚀 Sprint 4 Documentation

---

## 📌 Sprint Goal

The goal of Sprint 4 was to finalise the StokGeld platform into a complete and viable product by introducing advanced reporting functionality, South African financial data integration, export capabilities, and final system polish.

This sprint focused heavily on improving user insights, reporting flexibility, testing coverage, project stability, and overall user experience.

---

## 🧠 System Overview (Updated)

StokGeld is a web-based stokvel management platform that allows users to create, manage, and participate in savings groups.

In Sprint 4, the system was extended to support:

- South African financial data integration
- Prime lending and repo rate viewing
- Contribution compliance reporting
- Payout history and payout projections
- Custom reporting views
- CSV/PDF export functionality
- Advanced reporting dashboards
- Improved analytics and user insights

The platform continues to use a role-based structure:

- **Admin** – manages overall system configuration and oversight  
- **Treasurer** – manages financial records, payouts, and contribution tracking  
- **Member/User** – contributes funds, views reports, and tracks financial activity  

---

## 🛠️ Features Implemented in Sprint 4

The following features were implemented:

- Viewing the current South African prime lending rate
- Viewing the current South African repo rate
- Contribution compliance reports per member
- Payout history reporting
- Upcoming payout projection reporting
- Custom report filtering and views
- CSV export functionality
- PDF export support
- Improved reporting dashboards and analytics

---

## 🇿🇦 South African Data Integration

Sprint 4 introduced South African financial data integration into the platform.

The system now supports displaying:
- Current SA prime lending rate
- Current SA repo rate

This data integration improves the realism and financial relevance of the platform by allowing members to track important economic indicators directly within the system.

---

## 📊 Reporting Features

Sprint 4 introduced advanced reporting functionality to improve financial visibility and member transparency.

### Contribution Compliance Reports

Members can now:
- View contribution compliance over time
- Track missed contributions
- Monitor payment consistency

---

### Payout Reports

Members can:
- View historical payouts
- Monitor payout trends
- View projected upcoming payouts

---

### Custom Report Views

Users can generate custom report views based on:
- Date ranges
- Contribution history
- Member activity
- Payout history

---

### Export Functionality

Reports can now be exported as:
- CSV files
- PDF documents

This improves accessibility and allows members to maintain external financial records.

---

## 🔗 Linked Documentation

More detailed documentation can be found in the following pages:

- [User Stories](User-Stories)
- [Product Backlog](Product-Backlog)
- [System Design](System-Design)
- [Software Architecture](Software-Architecture)
- [Testing](Testing)

---

## 🏗️ Software Architecture Overview

Sprint 4 continued refining the system architecture using the **4+1 architectural model**.

Architecture updates focused on:
- Reporting system integration
- External financial data handling
- Report generation workflows
- Export service functionality
- Dashboard scalability

The following views were updated:

- **Logical View** – updated report entities and data relationships  
- **Development View** – updated reporting modules and services  
- **Process View** – report generation and export workflows  
- **Physical View** – deployment and infrastructure updates  
- **Scenarios** – reporting and export user flows  

Detailed UML diagrams are available in the [Software Architecture](Software-Architecture) page.

---

## 🧪 Testing Approach

Testing coverage was expanded significantly during Sprint 4 to improve reliability and maintainability.

### ✔ User Acceptance Testing (UAT)

Acceptance tests were written for:
- Reporting functionality
- Export functionality
- SA financial data integration
- Contribution compliance tracking

---

### 🔥 Unit Testing

Unit testing focused on:

- Report generation logic
- Export functionality
- Financial data handling
- Filtering and projection calculations
- Backend reporting services

Testing tools used:
- Jest
- React Testing Library
- Supertest

Code coverage was increased significantly to align with Sprint 4 requirements.

---

## 🔄 Continuous Integration & Deployment

GitHub Actions and CI/CD workflows continued to support:
- Automated builds
- Deployment workflows
- Automated testing
- Pull request validation

The system was continuously tested and refined throughout Sprint 4 to maintain stability and reduce regressions.

---

## 🚧 Challenges & Decisions

One major challenge during Sprint 4 was designing flexible reporting systems capable of handling different types of financial data while maintaining good frontend performance.

To address this:

- Reporting logic was modularised
- Filtering systems were optimized
- Export functionality was separated into dedicated services
- Frontend dashboards were simplified for usability

Another challenge involved integrating South African financial data in a reliable and maintainable manner.

---

## 👥 Team Contributions (Summary)

Team members contributed to:
- Reporting dashboard development
- Export functionality implementation
- Backend report generation logic
- Financial data integration
- Testing and debugging
- UI/UX improvements
- UML documentation updates

Detailed task allocation is available in the [Product Backlog](Product-Backlog).

---

## 🔁 Scrum Reference

The team continued following Scrum methodology throughout Sprint 4, including:

- Sprint planning
- Daily standups
- Backlog refinement
- Sprint review meetings
- Sprint retrospective sessions

Evidence of Scrum activities is available in the [Scrum Methodology](Scrum-Methodology) page.

---

## ✨ Project Polish

Sprint 4 placed a strong emphasis on final project polish and usability.

The following improvements were made:
- Improved UI consistency
- Removal of placeholder content
- Improved responsiveness
- Reduced frontend bugs
- Better loading and error handling
- Improved code organisation and comments

The goal was to ensure the platform functioned as a realistic, production-quality application.

---

## ✅ Conclusion

Sprint 4 transformed StokGeld into a more complete and polished financial management platform by introducing advanced reporting systems, South African financial data integration, and export capabilities.

The sprint also strengthened testing practices, improved project stability, and refined the user experience across the platform.

These improvements resulted in a more realistic, scalable, and production-ready stokvel management solution.
```
