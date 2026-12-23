# Resumely · Resume analysis and applicant tracking

Resumely is a full-stack recruitment project built around a React client and an Express API. Its resume analysis workflow connects document processing, Gemini-assisted analysis and stored results. The backend exposes separate routes for authentication and resume analysis.

Developed during the **MyAnatomy Industry Architecture Workshop**, 19–21 November 2026.

## Architecture

```mermaid
flowchart LR
    UI[React client] --> API[Express API]
    API --> Auth[Authentication]
    API --> Analysis[Resume analysis]
    Auth --> DB[(MongoDB)]
    Analysis --> DB
    Analysis --> AI[Google Gemini]
    Analysis --> Files[Cloudinary]
```

The API applies security headers, checks browser origins and rate-limits requests under `/api`. The client and API run as separate processes during development.

| Layer | Tools |
| --- | --- |
| Browser client | React 18, Redux Toolkit, React Router |
| Development and bundling | esbuild, live-server, concurrently |
| REST API | Node.js, Express, Mongoose |
| Authentication and security | JSON Web Tokens, bcryptjs, Helmet, express-rate-limit |
| Document handling | Multer, pdf-parse, Mammoth |
| External services | MongoDB Atlas, Google Gemini, Cloudinary |

## Run locally

Install Git, Node.js and npm. Have a MongoDB connection and credentials for the external services ready before testing analysis and uploads.

```bash
git clone https://github.com/DEEP171819/Resumely-ATS.git
cd Resumely-ATS
```

### 1. Configure the backend

Create `backEnd/.env` locally. Use the following configuration as a starting point. Fill in the blank values with your own credentials and check the service configuration for the variable names used by your checkout.

```dotenv
PORT=4000
CLIENT_ORIGIN=http://localhost:3000
MONGO_URI=
MONGO_DATABASE=resumely
JWT_SECRET=
GEMINI_API_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Use a randomly generated JWT secret. The production startup check requires `JWT_SECRET`. Keep `.env` out of version control and never place private keys in the browser bundle.

### 2. Start the API

From the repository root:

```bash
cd backEnd
npm install
npm run dev
```

Open [the health endpoint](http://localhost:4000/) and look for `"status": "ok"`. This checks that the API responds, not that every external integration works.

### 3. Start the client

Open a second terminal at the repository root:

```bash
cd frontEnd
npm install
npm run dev
```

Open [the React client](http://localhost:3000/). The development command watches the source files and serves the `public` directory. Run `npm run build` inside `frontEnd` to generate a minified `public/app.js` bundle.

## API entry points

| Path | Purpose |
| --- | --- |
| `GET /` | Service health and endpoint discovery |
| `/api/auth` | Authentication routes |
| `/api/analyses` | Analysis router |
| `POST /api/analyze` | Direct analysis endpoint retained for client compatibility |

See the [API entry point](backEnd/index.js), [route registrations](backEnd/routes/index.js) and [analysis handlers](backEnd/routes/analysis.routes.js) for implementation details.

## Testing with resume data

Start with a fictional resume. Check the extracted information against the original document and review the generated analysis for unsupported claims. Before using real applicant data, confirm authorization and review what is sent to external services. Treat generated feedback as an aid to human review, not a hiring decision.
