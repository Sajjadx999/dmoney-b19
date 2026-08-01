# Nine B19 API Testing Project

## Project Summary
This project automates API testing using a Postman collection and Newman. It runs the collection stored in the Collection folder and generates an HTML test report in the Reports folder.

## Technologies
- Node.js
- Newman
- newman-reporter-htmlextra
- Postman Collection

## Prerequisites
Make sure you have the following installed on your machine:
- Node.js (v14 or newer)
- npm

## Clone the Project
```bash
git clone <repository-url>
cd nine-b19
```

## Install Dependencies
```bash
npm install
```

## Run the Project
Run the test collection with:
```bash
node report.js
```

This will execute the Postman collection and generate the HTML report at:
```bash
Reports/report.html
```

## Project Structure
- Collection/dmoney-b19.json - Postman collection used for API testing
- report.js - Newman script that runs the collection and exports the report
- Reports/ - Output folder for generated HTML reports

## Reports
<img width="560" height="595" alt="test8" src="https://github.com/user-attachments/assets/fa20e667-abd9-4815-8087-66a1c8a090fe" />

## Documentation
https://documenter.getpostman.com/view/38014443/2sBY4TpxgC