# 📱 MobSF Static Analysis UI

A lightweight **React + Node.js proxy UI** for [MobSF (Mobile Security Framework)](https://github.com/MobSF/Mobile-Security-Framework-MobSF).  
The backend securely proxies all API calls to MobSF — your **MobSF API key never touches the frontend**.  
It also **caches JSON/PDF reports** locally for faster access and offline review.

---

## 🚀 Features
- Secure proxy for MobSF API (hides API key)
- Upload & scan APK/IPA files from a simple UI
- View scan progress and logs
- Download or view cached JSON/PDF reports
- Automatically saves reports to `/reports` folder

---

## 📁 Project Structure

mobsf-project/
├─ mobsf-ui-backend/
│ ├─ server.js
│ ├─ package.json
│ └─ ...
├─ mobsf-frontend/
│ ├─ src/
│ │ ├─ api.js
│ │ ├─ components/
│ │ │ ├─ UploadForm.js
│ │ │ ├─ ScansList.js
│ │ │ ├─ ReportView.js
│ │ └─ App.js
│ ├─ package.json
│ └─ ...
└─ README.md


---

## 🧩 Prerequisites
Before you start:
- **Node.js 18+** and npm
- **MobSF** running locally or accessible (default: `http://localhost:8000`)
- (Optional) Git & GitHub for version control

---
ensure docker is installed in your system if not download it here
https://www.docker.com/products/docker-desktop/

run your docker and minimize to run in background

then open ypur terminal
and run these commands
##
docker pull opensecurity/mobile-security-framework-mobsf:latest
docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
##

## 🖥️ Backend Setup (mobsf-ui-backend)
```bash
# 1. Go to backend folder
cd mobsf-project/mobsf-ui-backend

# 2. Copy environment file
create a .env file in backend root

# Default username and password: mobsf/mobsf
 then open localhost:8000 in browser
 you can see mobsf is running in port 8000
 then login with credentials given above 
 then opn API DOCS and copy mobsf api key and paste in .env backend folder

# 3. create or Open .env and set your MobSF details
MOBSF_URL=http://localhost:8000
MOBSF_API_KEY=your_mobsf_api_key
PORT=4000

#4. create package.json in backend folder root
# add the content given below
{
    "name": "mobsf-ui-backend",
    "version": "1.0.0",
    "description": "Backend proxy for MobSF UI",
    "main": "server.js",
    "type": "commonjs",
    "scripts": {
      "start": "node server.js",
      "dev": "nodemon server.js"
    },
    "dependencies": {
      "axios": "^1.7.4",
      "cors": "^2.8.5",
      "dotenv": "^16.3.1",
      "express": "^4.18.3",
      "form-data": "^4.0.0",
      "multer": "^1.4.5-lts.1"
    },
    "devDependencies": {
      "nodemon": "^3.1.4"
    }
  }
  

# 5. Install dependencies
npm install

# 6. Create reports folders
create reports folder in that create json folder and pdf folder
like
    backend/
    |_reports/
        |_json/
        |_pdf/

# 7. Start backend (development mode)
npm run dev

# OR start backend (production mode)
node server.js

# 8. Verify backend -> MobSF connectivity
curl "http://localhost:4000/api/scans?page=1&page_size=1"

---

## 🖥️ frontend Setup (mobsf-frontend)
```bash
# 1. Go to frontend folder
cd mobsf-project/mobsf-frontend

# 2. create environment file
create .env.local in frontend folder root

# 3. Open .env.local and set backend API base
REACT_APP_API_BASE=http://localhost:4000

# 4.create a package.json file in frontend folder
#add below content
{
    "name": "mobsf-frontend",
    "version": "0.1.0",
    "private": true,
    "dependencies": {
      "@testing-library/dom": "^10.4.1",
      "@testing-library/jest-dom": "^6.9.1",
      "@testing-library/react": "^16.3.0",
      "@testing-library/user-event": "^13.5.0",
      "axios": "^1.12.2",
      "bootstrap": "^5.3.8",
      "bootstrap-icons": "^1.13.1",
      "react": "^19.2.0",
      "react-bootstrap": "^2.10.10",
      "react-dom": "^19.2.0",
      "react-scripts": "5.0.1",
      "recharts": "^3.3.0",
      "web-vitals": "^2.1.4"
    },
    "scripts": {
      "start": "react-scripts start",
      "build": "react-scripts build",
      "test": "react-scripts test",
      "eject": "react-scripts eject"
    },
    "eslintConfig": {
      "extends": [
        "react-app",
        "react-app/jest"
      ]
    },
    "browserslist": {
      "production": [
        ">0.2%",
        "not dead",
        "not op_mini all"
      ],
      "development": [
        "last 1 chrome version",
        "last 1 firefox version",
        "last 1 safari version"
      ]
    }
  }
  
# 4. Install dependencies
npm install

# 5. Start frontend (development mode)
npm start

# OR build frontend for production
npm run build

# 6. Open the app in browser
# URL: http://localhost:3000
---

🔄 How It Works
| Step | Description                                                                  |
| ---- | ---------------------------------------------------------------------------- |
| 1️⃣  | User uploads APK/IPA → `POST /api/upload`                                    |
| 2️⃣  | Backend forwards to MobSF, returns `hash`                                    |
| 3️⃣  | Backend triggers scan → `POST /api/scan`                                     |
| 4️⃣  | Frontend polls `POST /api/scan_logs` for progress                            |
| 5️⃣  | When complete, backend fetches reports (JSON/PDF) and saves under `/reports` |

mobsf-ui-backend/reports/
├─ json/<hash>.json
└─ pdf/<hash>.pdf

🔗 Key Endpoints
| Method   | Endpoint                             | Description                       |
| -------- | ------------------------------------ | --------------------------------- |
| **POST** | `/api/upload`                        | Upload file (multipart/form-data) |
| **POST** | `/api/scan`                          | Start scan `{ hash }`             |
| **POST** | `/api/scan_logs`                     | Get scan progress logs            |
| **GET**  | `/api/report_json/save?hash=<hash>`  | Fetch & cache JSON report         |
| **GET**  | `/reports/json/<hash>`               | Access cached JSON report         |
| **GET**  | `/api/download_pdf/save?hash=<hash>` | Fetch & cache PDF                 |
| **GET**  | `/reports/pdf/<hash>`                | Access cached PDF report          |
| **GET**  | `/api/reports`                       | List cached reports               |

🧰 Troubleshooting

| Problem                | Solution                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `401 Unauthorized`     | Check `MOBSF_API_KEY` and restart backend                                          |
| `404 Report not Found` | Wait for MobSF to finish analysis — keep polling `/api/scan_logs`                  |
| Report too large       | Use `/api/report_json/save?hash=<hash>` to save locally and open the JSON manually |

🧾 Example Workflow

# Upload APK and start scan
curl -F "file=@/path/to/app.apk" http://localhost:4000/api/upload

# Poll logs until "Generating Report" or "Completed"
curl -X POST http://localhost:4000/api/scan_logs -d "hash=<hash>"

# Save JSON report
curl "http://localhost:4000/api/report_json/save?hash=<hash>"

# Download PDF report
curl "http://localhost:4000/api/download_pdf/save?hash=<hash>"

🧠 Next Steps

✅ Test full flow (upload → scan → report)

🔒 Add authentication before deploying publicly

🧹 Create scripts/setup-local.sh for one-click environment setup

🚀 Optionally deploy on internal network for team use

🏷️ License

This project is for educational and research purposes.
Always comply with MobSF’s license and your organization’s security policies.

---

