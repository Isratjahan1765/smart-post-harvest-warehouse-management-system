# Smart Post-Harvest Warehouse Management System (SPHWMS)

A web application that streamlines post-harvest warehouse operations: product management, arrival tracking, inventory and stock alerts, buyers and sales, driver and transport management, revenue reporting, and surplus food donation.

## Features
- **Login** with JWT and role-based access control
- **Dashboard** with live summaries and a monthly arrivals chart
- **Products**: catalogue with add, update, search and category filter
- **Arrivals**: record and confirm new arrivals (Pending / Confirmed), with quality check
- **Warehouses**: warehouse records and stock per warehouse
- **Buyers and Sales**: buyer records, purchases, due payments and payment history
- **Donations**: donate surplus food to receivers (NGOs), with receipt
- **Drivers**: driver records, license tracking and own-profile view
- **Transport Cost**: trip-wise transport cost records
- **Alerts**: Low Stock, Near Expiry, Due Payment and License Expiry alerts, with mark as read
- **Reports**: revenue, expense, net profit, revenue by category, top 5 products, XLSX export
- **Audit log** for important actions

## User Roles
Administrator, Warehouse Manager, Driver

## Technology Used
- **Back end:** Java 17, Spring Boot 3 (Spring MVC), Spring Security with JWT, Spring Data JPA, Maven
- **Front end:** React, Vite
- **Database:** MySQL 8
- **Other:** Apache POI (XLSX export), OpenPDF (receipts)

## Repositories
| Part | Repository |
|---|---|
| Back end | `sphwms-backend` |
| Front end | `sphwms-frontend` |

## How to Run

### Back end (`sphwms-backend`)
1. Clone the repository and install JDK 17, Maven and MySQL 8.
2. Start MySQL. The database `sphwms` is created automatically on first run.
3. Copy `src/main/resources/application-example.properties` to `src/main/resources/application.properties`, then set your MySQL username, password and a long random JWT secret.
4. Run `mvn spring-boot:run`.
5. The API runs at `http://localhost:8080`.

### Front end (`sphwms-frontend`)
1. Clone the repository and install Node.js.
2. Copy `.env.example` to `.env` (`VITE_API_URL=http://localhost:8080`).
3. Run `npm install`, then `npm run dev`.
4. Open `http://localhost:5173`.

### Test users (development only)
| Username | Password | Role |
|---|---|---|
| manager | Manager@123 | Warehouse Manager |
| admin | Admin@123 | Administrator |
| driver1 | Driver@123 | Driver |

These users are created automatically on first startup. Change the passwords for real use.

## Team Members
| Name | Student ID | GitHub |
|---|---|---|
| Mst. Israt Jahan | 2230968 | Isratjahan1765 |
| Fahrin Kabir Sehrin | 2211099 | Fahrin01 |
| Sadiyah Sultana Nishat | 2210020 | Nishat314567 |
| Bandhan Karmakar | 2111522 | Bandhan69 |

## Supervisor
Dr. Md. Mushfique Anwar, Independent University, Bangladesh (CSE-451)

## Documentation
- Step-by-step feature flow: `docs/features.md`
- API collection (Postman): `docs/api-collection.json`
See the [Wiki](https://github.com/Isratjahan1765/smart-post-harvest-warehouse-management-system/wiki)
