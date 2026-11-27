# Smart Anganwadi Monitoring System (React + Vite)

Smart Anganwadi Monitoring System is a web-based application developed using React and Vite to digitize and simplify the management and monitoring of Anganwadi centres. The application focuses on improving the efficiency of daily operations, child registration, nutritional growth tracking, attendance monitoring, and supervisory activities through an intuitive and responsive interface.

The system provides two dedicated user interfaces: **Anganwadi Worker** and **Supervisor**, each offering relevant tools for managing and monitoring centre activities.

## Key Features

- **Worker Dashboard:** Access Home, Register, Growth, Children, and Activities screens.
- **Child Registration:** Maintain and manage children's records.
- **Growth Monitoring:** Track child nutritional status through MUAC measurements.
- **Nutritional Alerts:** Identify potential malnutrition risks using WHO MUAC thresholds for children aged 6–59 months.
- **Supervisor Dashboard:** Monitor centre performance through Overview, Alerts, and Reports.
- **Automated Centre Alerts:** Detect missing registers, attendance below 60%, children marked present but not fed, and low stock.
- **Multilingual Support:** Hindi and Punjabi language labels.
- **Local Data Management:** Store and manage application data using LocalStorage.
- **Progressive Web App:** Includes a web app manifest, service worker for production, and application icon.
- **Interactive UI:** Confetti effects, child profile sheets, and responsive application styling.

## Technology Stack

- React
- Vite
- JavaScript (JSX)
- HTML5
- CSS3
- LocalStorage
- Progressive Web App (PWA)
- Service Workers

## Nutritional Monitoring Rules

MUAC-based nutritional alerts for children aged 6–59 months:

- **Severe:** Below 11.5 cm.
- **Moderate:** Below 12.5 cm.

## Project Structure

- `src/App.jsx` – Main application screens and child profile sheet.
- `src/data.js` – Seed data, alert rules, and LocalStorage hook (`useDB`).
- `src/i18n.js` – Hindi and Punjabi language labels.
- `src/fx.js` – Confetti effects.
- `src/index.css` – Application styling.
- `public/` – PWA manifest, service worker, and application icon.

## Future Enhancements

- Backend API and database integration.
- Authentication and role-based access for workers and supervisors.
- Centre-specific data management.
- Offline data synchronization queue.

## Project Objective

To build an accessible and efficient digital monitoring platform that simplifies Anganwadi operations, supports child growth and nutrition monitoring, and helps supervisors identify operational issues through centralized alerts and reporting.
